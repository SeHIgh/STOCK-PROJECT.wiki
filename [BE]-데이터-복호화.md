# 데이터 복호화

## 주식 실시간 체결통보 API사용 (한국투자증권)
<img width="892" alt="스크린샷 2025-02-25 오전 11 12 39" src="https://github.com/user-attachments/assets/35d39bbe-c31c-4da8-8d01-f45ee3a57429" />

❗️한국투자증권의 체결통보 응답은 암호화되어 출력됨. 복호화 방식 중 AES256을 이용한 복호화가 필요.

***

## 데이터 복호화 과정
### 🔑 AES-256 복호화 과정
* AES-256 키(KEY)와 IV(초기화 벡터) 확보
한국투자증권에서 제공하는 AES256 KEY와 IV 값을 가져옵니다.
* AES-256 복호화 수행
AES-256은 CBC 모드로 동작하는 경우가 많으므로, 이를 지원하는 라이브러리를 사용해야 합니다.
Python의 경우 pycryptodome 라이브러리를 사용할 수 있습니다.
Java에서는 javax.crypto 패키지를 활용할 수 있습니다.

### ✅ 확인해야 할 사항
1. AES Key & IV 값이 정확한지 확인
> 한국투자증권 API 문서에서 제공하는 실제 KEY와 IV 값을 사용해야 합니다.
2. 패딩 방식
> PKCS5Padding 또는 PKCS7Padding을 사용해야 합니다. (Spring에서는 PKCS5Padding이 주로 사용됨)
3. Base64 디코딩 필요
> 암호화된 응답값이 Base64로 인코딩되어 있다면, 먼저 디코딩 후 복호화를 진행해야 합니다.
4. 암호화 모드 확인 (CBC 모드 사용)
> 한국투자증권 API는 AES-256 CBC 모드를 사용하므로 AES/CBC/PKCS5Padding을 사용해야 합니다.


***
## 복호화 코드

```
// AES256 복호화 메서드
    public static String decryptAES256(String encryptedText, String key, String iv) throws Exception {
        // 1. 키(Key)와 IV(Initialization Vector)를 바이트 배열로 변환
        byte[] keyBytes = key.getBytes("UTF-8"); // AES 키 (256비트 = 32바이트)
        byte[] ivBytes = iv.getBytes("UTF-8");   // 초기화 벡터 (IV, 128비트 = 16바이트)

        // 2. AES 비밀 키 객체 생성 (SecretKeySpec을 사용하여 AES 키 설정)
        SecretKeySpec secretKey = new SecretKeySpec(keyBytes, "AES");

        // 3. AES CBC 모드에서 사용할 IV(초기화 벡터) 설정
        IvParameterSpec ivSpec = new IvParameterSpec(ivBytes);

        // 4. AES 알고리즘을 CBC 모드와 PKCS5 패딩을 적용하여 초기화
        Cipher cipher = Cipher.getInstance("AES/CBC/PKCS5Padding");

        // 5. 복호화 모드(Cipher.DECRYPT_MODE)로 Cipher 객체 초기화
        cipher.init(Cipher.DECRYPT_MODE, secretKey, ivSpec);

        // 6. Base64로 인코딩된 암호화 데이터를 디코딩하여 바이트 배열로 변환
        byte[] decodedBytes = Base64.getDecoder().decode(encryptedText);

        // 7. AES 복호화 수행 (cipher.doFinal()을 사용하여 복호화)
        byte[] decryptedBytes = cipher.doFinal(decodedBytes);

        // 8. 복호화된 바이트 배열을 문자열(UTF-8)로 변환 후 반환
        return new String(decryptedBytes, "UTF-8").trim();
    }
```

***
## 실행결과

* 포스트맨에서의 실행 결과 (복호화 전)
<img width="796" alt="스크린샷 2025-02-24 오전 10 06 37" src="https://github.com/user-attachments/assets/c4e259ea-d2b4-46e9-a9a2-2738b84b518c" />
<br>
* 복호화 후 '^'로 세부 데이터 분리하고 필요 데이터 정리
<img width="1294" alt="스크린샷 2025-02-25 오전 10 43 02" src="https://github.com/user-attachments/assets/40ce1912-b273-4fb9-9962-52852d58badf" />

***

## 📚참고자료
AES256 복호화 <br>
https://wikidocs.net/164064<br>
https://velog.io/@dainel/AES256-%EC%95%94%ED%98%B8%ED%99%94-%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EB%AC%B8%EC%9E%90%EC%97%B4-%EC%95%94%ED%98%B8%ED%99%94-%EB%B0%8F-%EB%B3%B5%ED%98%B8%ED%99%94