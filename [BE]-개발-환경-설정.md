## ✅ application.properties 설정

```
spring.application.name=stockproject

# MySQL8 ??
spring.datasource.url=jdbc:mysql://localhost:3306/stockproject?serverTimezone=Asia/Seoul
spring.datasource.username=root
spring.datasource.password=**********
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# ??? SQL ?? ??

spring.jpa.database-platform=org.hibernate.dialect.MySQL8Dialect
# ?? ?? ? ???? ??? ??
spring.jpa.hibernate.ddl-auto=update 
# SQL ?? ??
spring.jpa.show-sql=true  

# hibernate
spring.jpa.properties.hibernate.format_sql=true

# server port
server.port=8090

# log level?
logging.level.root=debug

#실전투자 key
# api key
appkey1=PSNkhvWZ5ML3ulaA2cwoahWVMC8E8wrZ0Yzz
appsecret1=s5vQho52yD86Eq9MTTSuRuQWZmj1+CjT4gv6hWyM7uEl0nWtznjcSaBOztioYFZroDbk+VchzvsCcNLnN44D3SRbIcmZdLroSM3vsCvTnfz2B4nz8ATsHaX0w40nzuyzclIOhjrrAJSF5MUMUnZLrzxXNdbCmFyQEpryPVK8RL1/byZ5fEY=
# token
access_token1=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0b2tlbiIsImF1ZCI6ImY2NWNlODZlLTc0NGYtNGYzYy05NmMxLWU0YTI5NDhiY2NkZiIsInByZHRfY2QiOiIiLCJpc3MiOiJ1bm9ndyIsImV4cCI6MTczOTkyNTg0OCwiaWF0IjoxNzM5ODM5NDQ4LCJqdGkiOiJQU05raHZXWjVNTDN1bGFBMmN3b2FoV1ZNQzhFOHdyWjBZenoifQ.Ccsk3RJmW760V7muIcusg6XhqBfzbXGUIhQijluWIGUXruFBzcu_BSuPVyIskCU_puRIKEJ8dsLK-rxAkeZlCw

#모의투자 계좌(8자리)
#50124326

#모의투자 key
appkey2=PSCcHLnuVBHpTwJCYBZEGA5elEzSJ5TmoY4E
appsecret2=Cfgqk7P92+SGpI/jD7dpdseFJZgdptP+MrfIAyHIxcFavoBwr38aA9Z+1JnIp2srL/BohoqHPyzbl1djd0rJNqn5PLAgi6uY7s/+mzL802MTOezkym/3FdAJc+ayyN1Hl3M1RB0d0XnbdDB4TUsTVRTT5qIJ66WkQYMdKqoTMJxrYOUaFRs=


# token
access_token2=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0b2tlbiIsImF1ZCI6Ijg3NDQwMzExLWVhY2YtNDljNi1hMGU0LWM1ZDczODQ5ZDFhMSIsInByZHRfY2QiOiIiLCJpc3MiOiJ1bm9ndyIsImV4cCI6MTczOTkyNTg3MSwiaWF0IjoxNzM5ODM5NDcxLCJqdGkiOiJQU0NjSExudVZCSHBUd0pDWUJaRUdBNWVsRXpTSjVUbW9ZNEUifQ.u2CM0UqwN01OaCvrKiUnzl5RZy9Bgn6qhA1lvMFgMc54h00nWP8wJyZdSADf-Lvb7tIv0AytUD3WWRHChp5yHQ
#Web socket
websocket.approval-key=e590ecd5-88f6-4a1f-84c5-61f0d9e4d1f4

```

***

## ✅ 개발에 필요한 의존성 주입

```
dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
	implementation 'org.springframework.boot:spring-boot-starter-mustache'
	implementation 'org.springframework.boot:spring-boot-starter-web'
	compileOnly 'org.projectlombok:lombok'
	runtimeOnly 'com.mysql:mysql-connector-j'
	annotationProcessor 'org.projectlombok:lombok'
	testImplementation 'org.springframework.boot:spring-boot-starter-test'
	testRuntimeOnly 'org.junit.platform:junit-platform-launcher'

        //WebClient는 비동기 HTTP 요청
	implementation 'org.springframework.boot:spring-boot-starter-webflux'
	developmentOnly 'org.springframework.boot:spring-boot-devtools'
        //MacOS(AArch64, 즉 M1/M2 칩) 환경에서는 기본적으로 네이티브 DNS 해석이 지원되지 않음.
        //io.netty.resolver.dns.DnsResolveContextException: No DNS server found 오류 해결
	runtimeOnly 'io.netty:netty-resolver-dns-native-macos:4.1.104.Final:osx-aarch_64'

	// 웹소켓
	implementation 'org.springframework.boot:spring-boot-starter-websocket'

	//csv파일 
	implementation 'com.opencsv:opencsv:5.5.2'
      
	// 크롤링을 위한 Selinium 의존성
	implementation 'org.seleniumhq.selenium:selenium-java'
}
```


***

## ✅ Mysql설정
Mysql에 stockproject database생성만 해놓으면 됨.<br>

[kospi_list.csv](https://github.com/user-attachments/files/18840356/kospi_list.csv) 다운로드 -> resource파일로 이동

-> 앱 실행 시 csv파일을 stockproject databases에 stock_info table로 데이터 구축하도록 CSVService 코드 작성해놓음.

***

## ✅ 크롤링을 위한 ChromeDriver설치
❗️resource/static 경로에 exe파일 위치
```
// resources 폴더 내 chromedriver 파일 경로 설정
   String driverPath = new File(ExchangeRateService.class.getResource("/static/chromedriver_mac/chromedriver").getFile()).getPath();
// ChromeDriver 경로 설정
   System.setProperty("webdriver.chrome.driver", driverPath);
```
(필요시 경로 설정 바꾸면 됨.)
***

### 🔎 resource폴더 내부
![image](https://github.com/user-attachments/assets/58dca146-5545-437c-b2cd-f7e1de3bc0cb)<br>

