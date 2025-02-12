# 크롤링을 이용하기

***

## 방법 2가지
1. Selenium을 이용한 크롤링 방법 
2. Jsoup을 이용한 크롤링


방법 | 실시간 데이터 가능 여부 | 사용 라이브러리 | 추천 용도 | 작동 방식
-- | -- | -- | -- | --
Selenium | ✅ 가능 | Selenium, ChromeDriver | 실시간 환율 크롤링 | 실제 브라우저를 실행해서 JavaScript 데이터까지 가져옴
Jsoup | ❌ 불가능 (정적 HTML만 가능) | Jsoup | 기본적인 크롤링 | HTML 정적 데이터를 가져오지만, JavaScript 실행 결과는 못 가져옴

❗주의: Jsoup은 JavaScript가 실행된 후의 데이터를 가져올 수 없기 때문에, 실시간 환율이 아니라 페이지 처음 로드 시점의 값만 가져온다.<br>
 따라서,  실시간 환율 정보를 가져오려면 Selenium을 사용하는 것이 가장 확실한 방법.

***

## Slenium 사용
### 📌 1. 의존성 추가<br>
### 📌 2. WebDriver 설치 -> chromedriver.exe 파일 경로 확인<br>
### + 실행 권한 부여 명령어(권한 오류 해결)
```
chmod +x /usr/local/bin/chromedriver
```

💡 예제 코드
```
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import io.github.bonigarcia.wdm.WebDriverManager;

public class NaverExchangeRate {
    public static void main(String[] args) {
        WebDriverManager.chromedriver().setup();
        WebDriver driver = new ChromeDriver();

        try {
            driver.get("https://finance.naver.com/marketindex/");

            // 환율 정보를 포함하는 요소 찾기
            WebElement exchangeRateElement = driver.findElement(By.cssSelector(".exchange .value"));

            // 텍스트 가져오기
            String exchangeRate = exchangeRateElement.getText();
            System.out.println("현재 환율: " + exchangeRate);
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            driver.quit();
        }
    }
}
```

### 📌 정리: 각 함수의 역할
코드 | 설명
-- | --
driver.findElement(...) | 웹 페이지에서 특정 요소를 찾음 (WebElement 반환)
By.cssSelector("...") | CSS 선택자로 특정 요소를 찾는 방식
WebElement exchangeRateElement = ... | 찾은 HTML 요소를 WebElement 객체로 저장
exchangeRateElement.getText() | 해당 요소의 텍스트(값)를 가져옴


***

### 개발자 페이지 소스 (https://finance.naver.com/marketindex/)

![image](https://github.com/user-attachments/assets/1dbfc417-70e8-48c6-9098-0973ee1b5948)

####  🔎 HTML 구조 분석
✅ 환율 정보는 span class="value" 안에 있음.<br>
✅ 이 요소는 li class="on" 안에 포함되어 있음.<br>
✅ a class="head usd" 요소가 "미국 USD" 환율 정보를 포함함.<br>

#### CSS 선택자 수정
📌 올바른 CSS 선택자:
```
#exchangeList li.on .head_info .value
```

***
## 📚참고자료
[Selenium을 이용한 크롤링 방법 ]<br>
https://es2sun.tistory.com/245<br>
https://velog.io/@shzero211/%EC%8A%A4%ED%94%84%EB%A7%81%EB%B6%80%ED%8A%B8%EC%97%90%EC%84%9C-%EC%85%80%EB%A6%AC%EB%8B%88%EC%9B%80%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0

