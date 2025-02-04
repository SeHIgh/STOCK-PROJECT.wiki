## 1️⃣ WebSocket 연결 설정 (클라이언트 & 서버)
### 📌 WebSocketConfig.java

* 애플리케이션이 실행되면 웹소켓 클라이언트를 생성하고 서버에 연결한다.<br>
* PriceStockSocketHandler를 사용하여 메시지를 처리할 수 있도록 설정한다.

```
@Bean
public WebSocketConnectionManager webSocketConnectionManager() {
    WebSocketClient webSocketClient = new StandardWebSocketClient();
    WebSocketConnectionManager connectionManager = new WebSocketConnectionManager(
            webSocketClient,
            new PriceStockSocketHandler(approvalKey, trKey), // 핸들러 등록
            "ws://ops.koreainvestment.com:21000/tryitout/H0STASP0"
    );

    connectionManager.setAutoStartup(true); // 애플리케이션 시작 시 자동 연결
    return connectionManager; // Spring이 관리하도록 Bean으로 등록
}
```
📍 흐름

1. WebSocketConnectionManager가 웹소켓을 ws://ops.koreainvestment.com:21000/tryitout/H0STASP0에 연결함.
2. PriceStockSocketHandler가 WebSocket 핸들러로 등록됨.
3. 연결이 완료되면 afterConnectionEstablished()가 실행됨.<br>

## 2️⃣ WebSocket 연결 성공 시 초기 요청 전송
### 📌 PriceStockSocketHandler.java

WebSocket 연결이 성공하면 실행되는 메서드
```
@Override
public void afterConnectionEstablished(WebSocketSession session) throws Exception {
    this.session = session;
    super.afterConnectionEstablished(session);

    logger.info("✅ WebSocket 연결 성공! 세션 ID: {}", session.getId());
    
    // 요청 메시지 생성 및 전송
    buildRequest();
}

```
📍 흐름

1. WebSocket 연결이 성공하면 afterConnectionEstablished() 실행.
2. 세션 정보를 저장하고, buildRequest()를 호출하여 구독 요청을 보냄.<br>


## 3️⃣ 구독 요청 메시지 전송
### 📌 PriceStockSocketHandler.java
buildRequest()에서 구독 요청을 전송
```
protected void buildRequest() {
    try {
        sendSubscriptionRequest(); // 구독 요청 전송
    } catch (Exception e) {
        logger.error("❌ 구독 요청 전송 중 오류 발생", e);
    }
}

```
📍 흐름

1. buildRequest()에서 sendSubscriptionRequest()를 호출.
2. sendSubscriptionRequest()에서 서버에 구독 요청 JSON 메시지를 전송.<br>


## 4️⃣ 서버로 구독 요청 전송
### 📌 sendSubscriptionRequest()
```
private void sendSubscriptionRequest() throws Exception {
    // 요청 헤더 생성
    Map<String, String> header = new HashMap<>();
    header.put("approval_key", approvalKey);
    header.put("tr_type", "1");
    header.put("custtype", "P");
    header.put("content-type", "utf-8");

    // 요청 바디 생성
    Map<String, Map<String, String>> body = new HashMap<>();
    Map<String, String> input = new HashMap<>();
    input.put("tr_id", "H0STASP0");
    input.put("tr_key", trKey);

    body.put("input", input);

    // 최종 요청 데이터
    Map<String, Object> request = new HashMap<>();
    request.put("header", header);
    request.put("body", body);

    // JSON 변환 후 전송
    String jsonRequest = objectMapper.writeValueAsString(request);
    logger.info("📤 구독 요청 전송: {}", jsonRequest);

    session.sendMessage(new TextMessage(jsonRequest));
}
```
📍 흐름

1. 서버에 보낼 JSON 메시지를 구성함.
2. session.sendMessage()를 이용해 JSON 데이터를 서버에 전송.<br>


## 5️⃣ 서버에서 응답 수신
### 📌 handleTextMessage()
```
@Override
protected void handleTextMessage(WebSocketSession session, TextMessage message) throws Exception {
    // 메시지 수신 로그
    logger.info("📩 메시지 수신: {}", message.getPayload());

    // JSON 파싱
    Map<String, Object> responseMap = objectMapper.readValue(message.getPayload(), Map.class);
    Map<String, Object> header = (Map<String, Object>) responseMap.get("header");
    Map<String, Object> body = (Map<String, Object>) responseMap.get("body");

    if (body == null) {
        logger.warn("⚠️ body가 존재하지 않습니다. 메시지를 확인하세요: {}", message.getPayload());
        return;
    }

    // "SUBSCRIBE SUCCESS" 확인 후 추가 요청 처리
    String msg1 = (String) body.get("msg1");
    if ("SUBSCRIBE SUCCESS".equals(msg1)) {
        logger.info("✅ 구독 성공! 실시간 데이터를 수신할 준비 완료.");
    }

    // 메시지에서 원하는 데이터 추출
    String trId = (String) header.get("tr_id");
    String trKey = (String) header.get("tr_key");
    String messageCode = (String) body.get("msg_cd");
    String messageText = (String) body.get("msg1");

    // output 데이터 (실시간 주식 데이터)
    Map<String, Object> outputData = (Map<String, Object>) body.get("output");

    logger.info("📌 응답 데이터 - TR ID: {}, TR Key: {}, Message: {}, Output: {}", trId, trKey, messageText, outputData);
}

```
📍 흐름

1. 5초마다 sendPingMessage()가 실행됨.
2. WebSocket 세션이 열려 있으면 PINGPONG 메시지를 전송하여 연결 유지.<br>


## 6️⃣ 5초마다 PING 메시지를 보내 연결 유지
### 📌 WebSocket Ping 유지 로직
```
@Scheduled(fixedRate = 5000)
public void sendPingMessage() {
    try {
        if (session != null && session.isOpen()) {
            String pingMessage = "{\"header\":{\"tr_id\":\"PINGPONG\"}}";
            session.sendMessage(new TextMessage(pingMessage));
            logger.info("📤 PING 메시지 전송");
        }
    } catch (Exception e) {
        logger.error("❌ PING 메시지 전송 실패", e);
    }
}
```
📍 흐름

1. 5초마다 sendPingMessage()가 실행됨.
2. WebSocket 세션이 열려 있으면 PINGPONG 메시지를 전송하여 연결 유지.<br>


***
## 🔹 전체 흐름 요약<br>
1️⃣ 클라이언트(WebSocketConfig)가 서버에 연결을 요청<br>
2️⃣ 연결이 성공하면 afterConnectionEstablished() 실행<br>
3️⃣ 구독 요청을 buildRequest()를 통해 서버에 전송<br>
4️⃣ 서버에서 응답(SUBSCRIBE SUCCESS)을 수신<br>
5️⃣ 응답에서 output 데이터를 추출하여 로깅 및 추가 처리<br>
6️⃣ 5초마다 PING 메시지를 전송하여 연결 유지

***
## 📚참고자료
[스프링부트 웹소켓연결]<br>
https://duljji.tistory.com/61<br>
https://adjh54.tistory.com/573

