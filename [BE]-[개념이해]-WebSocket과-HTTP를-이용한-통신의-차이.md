<p>웹소켓(WebSocket)은 <strong>클라이언트(예: 웹 브라우저)와 서버 간의 실시간, 양방향 통신을 가능하게 하는 프로토콜</strong> 기존의 HTTP 기반 통신 방식과 비교하면 여러 가지 장점이 있음.</p>
<h3>✅ <strong>웹소켓의 특징</strong></h3>
<ol><li><p><strong>양방향 통신 (Full-Duplex)</strong></p><ul><li>HTTP는 클라이언트가 요청을 보내야 서버가 응답하는 구조이지만, 웹소켓은 서버와 클라이언트가 <strong>자유롭게</strong> 메시지를 주고받을 수 있음.</li></ul></li><li><p><strong>실시간 통신에 최적화</strong></p><ul><li>HTTP는 요청-응답 방식이라 실시간으로 데이터를 가져오려면 클라이언트가 계속 요청해야 함(폴링 방식).</li><li>웹소켓은 한 번 연결이 열리면 <strong>별도의 요청 없이도 서버가 즉시 데이터를 보낼 수 있음</strong>, 그래서 <strong>주식 시세 조회, 채팅, 게임</strong> 같은 실시간 서비스에 적합함.</li></ul></li><li><p><strong>연결 유지 (Persistent Connection)</strong></p><ul><li>HTTP는 요청을 보낼 때마다 새 연결을 맺고 끊지만, 웹소켓은 <strong>한 번 연결을 맺으면 계속 유지</strong>돼서 <strong>네트워크 오버헤드가 줄어들어 속도가 빠름</strong>.</li></ul></li><li><p><strong>헤더 크기가 작음</strong></p><ul><li>웹소켓은 HTTP보다 <strong>헤더 크기가 작아 네트워크 비용이 절감</strong>됨. (HTTP 요청은 보통 몇 백 바이트지만, 웹소켓 프레임은 몇 바이트 수준)</li></ul></li></ol><hr><h3>
✅ <strong>웹소켓 동작 방식</strong></h3><ol><li><p><strong>핸드셰이크(Handshake)</strong></p><ul><li>처음에 클라이언트는 서버에 <code>HTTP 요청</code>을 보내 웹소켓 연결을 요청함. (<code>Upgrade: websocket</code> 헤더 포함)</li><li>서버가 이를 승인하면 <strong>HTTP 연결이 웹소켓 연결로 업그레이드</strong>됨.</li></ul></li><li><p><strong>데이터 송수신 (Full-Duplex 통신)</strong></p><ul><li>클라이언트와 서버는 <strong>자유롭게 메시지를 주고받음</strong> (JSON, 바이너리 데이터 등).</li></ul></li><li><p><strong>연결 종료</strong></p><ul><li>클라이언트나 서버가 필요하면 <strong>연결을 종료</strong>할 수 있음.</li></ul></li></ol><hr><h3>✅ <strong>웹소켓 vs HTTP 비교</strong></h3>

특징 | HTTP | 웹소켓
-- | -- | --
통신 방식 | 요청-응답 (Request-Response) | 양방향 (Full-Duplex)
연결 유지 | 요청마다 새 연결 | 연결 유지
실시간성 | 느림 (Polling 필요) | 빠름 (Push 지원)
데이터 전송 효율 | 헤더 크기 큼 | 헤더 크기 작음
주로 사용되는 서비스 | 웹페이지, API 호출 | 주식 시세, 채팅, 게임, IoT

***


<h3><strong>✅ 한국투자증권 API에서 웹소켓 활용</strong></h3><br>
한국투자증권에서 실시간 데이터를 조회하려면 웹소켓을 이용해서 실시간 시세 스트리밍을 받을 수 있음.
API 문서를 참고해서 웹소켓 엔드포인트와 메시지 형식을 확인한 후 구현하면 됨.

예를 들어, 웹소켓을 사용하면 특정 종목의 가격이 바뀔 때마다 자동으로 업데이트를 받을 수 있음.
HTTP API로는 주기적으로 요청해야 하지만, 웹소켓은 연결만 하면 새로운 데이터가 즉시 전송됨.

