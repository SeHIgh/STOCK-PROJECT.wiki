# ❗️ 종목코드의 필요성
한국투자증권에서 주식정보에 대한 api 사용시, 종목코드가 많이 쓰임을 알게 됨.<br>

***

## 종목 코드 조회 방법

### 1. 한국투자증권 API를 이용한 종목 코드 조회<br>
### 2. KRX (한국거래소) 데이터 활용
한국거래소(KRX)에서 종목 코드 데이터를 CSV로 제공하기 때문에<br>
한국거래소 홈페이지에서 "상장종목 정보" 데이터를 다운로드해서 DB에 저장하는 방식도 가능.
#### ✅ <strong>DB 설계 예시</strong></h4><p>📌 <strong>Table: <code>stock_codes</code> (종목 코드 테이블)</strong></p>
id | stock_name | stock_code | market_type
-- | -- | -- | --
1 | 삼성전자 | 005930 | KOSPI
2 | 삼성SDI | 006400 | KOSPI
3 | 삼성바이오로직스 | 207940 | KOSDAQ



```
SELECT stock_code, stock_name FROM stock_codes WHERE stock_name LIKE '%삼성%';
```

이렇게 하면 <code>"삼성"</code>을 검색했을 때 <code>LIKE</code> 연산을 사용해서 <code>"삼성"</code>이 포함된 종목을 찾고, 종목 코드 리스트를 반환 가능.<br>
### 3. 크롤링을 활용하는 방법
네이버 금융, KRX 등에서 종목 리스트를 가져오는 크롤링 방법도 가능.
예를 들어, 네이버 금융에서 "삼성"을 검색하고 종목 코드를 파싱하는 방식

***
## **➡️ API가 없기에 KRX 데이터를 기반으로 DB를 구축하는 것으로 결정! 🚀<br>**

👉 방법: CSV로 데이터 저장 & 파싱 후 DB에 적재!<br>
1. [한국 거래서 데이터 정보 시스템](http://data.krx.co.kr/contents/MDC/MDI/mdiLoader/index.cmd?menuId=MDC0201020201)에서 주식종목정보 csv파일을 다운 받는다. <br>
2.  MySQL 데이터베이스(stock_db)를 생성<br>
3.  JPA 엔티티(StockInfo)와 리포지토리(StockRepository) 설정<br>
- ✅ JPA가 테이블을 자동 생성하는 방식 => application.properties 설정 & @Entity와 @Table 애너테이션을 설정하면 JPA가 테이블을 자동 생성<br>
4.  CSV 파일을 읽어 DB에 저장하는 서비스(StockService) 구현<br>


***
## 📌loadDataFromCSV 함수와 DB와 매핑할 DTO(stockInfo객체) 생성 코드
```
@Transactional
    public void loadDataFromCSV(String filename) {
        try {
            // fileName 기준으로 파일을 가져온 후, FileReader 변환 -> 이걸 다시 CSVReader로 변환
            ClassLoader classLoader = getClass().getClassLoader();
            //getClass().getClassLoader().getResource(filename)는 기본적으로 클래스패스(classpath)에서 파일을 찾음.
            //파일이 resources 폴더 내에 존재해야함!
            File file = new File(Objects.requireNonNull(classLoader.getResource(filename)).getFile());
            if (!file.exists()) {
                log.error("❌ CSV 파일을 찾을 수 없습니다: {}", filename);
                return;
            }
            log.info("✅ CSV 파일 존재 확인됨: {}", filename);

            FileReader reader = new FileReader(file, StandardCharsets.UTF_8); // UTF-8 인코딩 지정
            CSVReader csvReader = new CSVReader(reader);

            log.info("📄csv file loaded");
            List<StockInfo> stockList = new ArrayList<>();
            csvReader.readNext(); // 첫 번째 줄(헤더) 스킵

            String[] nextRecord;

            while ((nextRecord = csvReader.readNext()) != null) {
                StockInfo stock = new StockInfo(nextRecord[1], nextRecord[3], nextRecord[6]);
                stockList.add(stock);
                //log.info("stock_info 객체 데이터 저장: {}", stock);  // 저장된 데이터 로그 출력
            }

            stockInfoRepository.saveAll(stockList); // 저장
            log.info("🔖데이터 저장 완료");  // 데이터 저장 후 메시지

            csvReader.close();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
```

```
@Getter
@Setter
@NoArgsConstructor
@Entity
@Table(name = "stock_info")
public class StockInfo {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    //1열
    @Column(name="stock_code", nullable = false, unique = true)
    private String stockCode;   //종목코드

    //2열
    @Column(name = "stock_name", nullable = false)
    private String StockName;   //종목명

    //6열
    @Column(name = "market_type", nullable = false)
    private String marketType;  //시장구분 : 코스피, 코스닥

    public StockInfo(String stockCode, String stockName, String marketType) {
        this.stockCode = stockCode;
        this.StockName = stockName;
        this.marketType = marketType;
    }
}

```

## ️️➡️DB에 저장된 CSV파일
[stock_list.csv](https://github.com/user-attachments/files/18952657/stock_list.csv)


![image](https://github.com/user-attachments/assets/cf3f6727-ce27-4a34-aa99-8bfc6c082ff0)

이 DB를 통해 종목검색 & 종목코드조회가 가능함.

***
## 📚참고자료 
[csv파일 읽고 DB에 저장하기]<br>
https://velog.io/@saewoo1/Spring-Boot-JPA-csv-%ED%8C%8C%EC%9D%BC%EC%9D%84-%EC%9D%BD%EC%96%B4-db%EC%97%90-%EC%A0%80%EC%9E%A5%ED%95%98%EA%B8%B0-opencsv


