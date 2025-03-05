### 클론 했다는 가정 하에 진행 ...

## ✅ npm package 설치
```bash
cd FE/
(sudo - MAC의 경우만) npm install
```

### 🔴 위 npm package 설치 과정에서 node version 오류가 생긴다면...
https://nodejs.org/ko/download (<- 노드 최신 LTS 버전으로 업데이트 필요)

## ✅ 파일 권한 설정
`현재 파일 경로 탐색`
```bash
pwd
```

`위에서 나온 경로 붙여넣기`
```bash
sudo chown -R $USER (현재경로) 
```


## ✅ 프론트 서버 실행
무조건 `(root)/FE/` 경로 내 에서 실행되어야 함!
```bash
npm run dev
```