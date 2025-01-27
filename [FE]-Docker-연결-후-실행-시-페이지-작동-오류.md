## ‼️ 문제 상황
`FE/docker-compose.yml` 파일
```yml
version: "3.8"
services:
  frontend:
    build:
      context: .
      dockerfile: Dockerfile.dev # 개발용 Dockerfile 경로
    ports:
      - "5173:5173" # Vite 개발 서버 포트 매핑
    volumes:
      - .:/app       # 로컬 파일을 컨테이너에 마운트 (코드 변경 실시간 반영)
      - /app/node_modules
    command: npm run dev
```
위와 같이 `FE/docker-compose.yml` 파일내에 제대로 작성이 되어 있으나 도커 연결 실행 성공 후 

![image](https://github.com/user-attachments/assets/ffdd8b84-5cd5-4194-95f4-59b52a79cffc)

http://localhost:5173/ 주소로 접속하여도 로컬호스트에서 전송한 데이터가 없다고 페이지 오류가 나타나는 문제 발생

<img width="700" alt="image" src="https://github.com/user-attachments/assets/36a8acec-d642-4102-b1b8-5be8e3b4634a" />

## 🔎 문제 분석

Docker 및 Vite 공식 문서를 살펴보던 중 
생각과는 달리 전혀 다른 방향에서 문제가 발생 한 것임을 알게 됨.

기본적으로 Vite 개발 서버는 `localhost`(또는 `127.0.0.1`)에서만 수신하도록 설정되어 있음.

`package.json` 파일
```json
{
  ...
  "scripts": {
    "dev": "vite", #(기본설정)
    ...
  }, ...
```

이러한 기본 설정으로 인해 Docker 컨테이너 외부에서 서버에 접근할 수 없는 상황이 발생.

## 😄 문제 해결

이를 해결하기 위해 **Vite 서버의 호스트**를 `0.0.0.0`으로 설정 -> **모든 네트워크 인터페이스에서 수신**할 수 있도록 변환

`package.json` 파일
```json
{
  ...
  "scripts": {
    "dev": "vite --host 0.0.0.0", #(모든 네트워크 인터페이스 에서 수신 가능)
    ...
  }, ...
```

+ 추가 확인 - 포트 맵핑이 제대로 되어있는지 (이전에 설정한 것)
`docker-compose.yml` 파일
```yml
...
services:
  frontend:
    ...
    ports:
      - "5173:5173"
    ...
```

필자는 `package.json` 의 host를 `0.0.0.0` 설정 이후
```zsh
docker-compose down
docker-compose up --build
```
터미널에 위 커맨드를 작성 하자
아래와 같이 정상적으로 Vite 개발 서버 실행 후 웹페이지가 나타남을 확인 하였음

![image](https://github.com/user-attachments/assets/3967dc81-72a6-4c6f-ae99-835047f4e1e9)
<img width="700" alt="image" src="https://github.com/user-attachments/assets/e93a3015-4dba-4093-a869-67d771cbac37" />

## 📚 참고 자료

https://ko.vitejs.dev/config/server-options.html?utm_source=chatgpt.com

https://osg.kr/archives/648?utm_source=chatgpt.com