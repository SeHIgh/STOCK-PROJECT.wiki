## ‼️ 문제 상황
github pages 배포 중 아래와 같은 오류 발생
```
> fe@0.0.0 deploy
> gh-pages -d build

Error: ENOENT: no such file or directory, stat '/Users/sayhi/Desktop/GitHub/STOCK-PROJECT/FE/build'
    at Object.statSync (node:fs:1737:25)
    at Object.statSync (/Users/sayhi/Desktop/GitHub/STOCK-PROJECT/FE/node_modules/graceful-fs/polyfills.js:319:16)
    at Object.publish (/Users/sayhi/Desktop/GitHub/STOCK-PROJECT/FE/node_modules/gh-pages/lib/index.js:98:13)
    at /Users/sayhi/Desktop/GitHub/STOCK-PROJECT/FE/node_modules/gh-pages/bin/gh-pages.js:12:13
    at new Promise (<anonymous>)
    at publish (/Users/sayhi/Desktop/GitHub/STOCK-PROJECT/FE/node_modules/gh-pages/bin/gh-pages.js:10:10)
    at /Users/sayhi/Desktop/GitHub/STOCK-PROJECT/FE/node_modules/gh-pages/bin/gh-pages.js:142:12
```

## 🔎 문제 분석
`Error: ENOENT: no such file or directory, stat '/Users/sayhi/Desktop/GitHub/STOCK-PROJECT/FE/build'`
이 문장으로 보아 ~/FE/ 프로젝트 폴더 내에 bulid/ 디렉토리가 존재하지 않는 것으로 추정

찾아보니 일반적인 react 프로젝트에서는 루트 폴더 내에 bulid/ 폴더가 존재하지만,
Vite 프로젝트는 기본적으로 dist/ 폴더에 빌드를 생성한다고 함...

## 😄 문제 해결
`package.json` 파일의 `script - deploy` 내용을 수정
```
// 이전
"deploy": "gh-pages -d build"
// 이후
"deploy": "gh-pages -d dist"
```

수정 이후 다시 `npm run build` 를 해주면 ~
```
> fe@0.0.0 deploy
> gh-pages -d dist

Published
```
문제 해결!

## 📚 참고 자료
