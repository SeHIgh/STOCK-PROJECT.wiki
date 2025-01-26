## ‼️ 문제 상황

Git FE 및 BE 하위 브랜치 생성 시 오류 발생

``` zsh
fatal: cannot lock ref 'refs/heads/FE/#setup/sehyeon': 'refs/heads/FE' exists; cannot create 'refs/heads/FE/#setup/sehyeon'
```

## 🔎 문제 분석

Stack Overflow의 동일한 문제 게시글에 따르면 새로운 브랜치의 이름이 기존 브랜치 이름과 충돌할 때 발생하는 오류

Git은 브랜치 정보를 파일 시스템의 디렉토리 구조로 관리하는데, 브랜치 이름에 슬래시(/)가 포함되면 디렉토리로 해석

위 오류에 따르면
refs/heads/FE는 FE라는 브랜치를 나타내는 파일이며, refs/heads/FE/#setup/sehyeon은 FE 디렉토리 내에 #setup 디렉토리, 그 안에 sehyeon이라는 브랜치를 나타냄

하지만, 기존에 FE 라는 브랜치가 이미 존재하기 때문에 FE/~ 등과 같은 하위 브랜치 생성이 불가.
즉, 디렉토리 구조로 관리하기 위해선 애초에 디렉토리 구조로 만들어야 가능

이전 구조
```
main   # 배포용 브랜치. 최종 안정화된 코드만 포함.
└── develop     # 개발용 브랜치. 모든 작업 브랜치가 이곳으로 통합됨.
    ├── FE                  # 프론트엔드 개발 통합 브랜치. 프론트 개별 작업 브랜치가 이곳으로 통합됨.
    │   └── FE/#기능/이름     # 프론트엔드 개발 개별 작업 브랜치 (예: FE/#Login/sehyeon, FE/#Auth/sehyeon)
    └── BE                  # 백엔드 개발 통합 브랜치. 백엔드 개별 작업 브랜치가 이곳으로 통합됨.
        └── BE/#기능/이름     # 백엔드 개발 개별 작업 브랜치 (예: BE/#Login/juho)
```

## 😄 문제 해결

`FE` -> `FE/main` 으로 FE 및 BE 통합 브랜치 이름 변경

아래 작업을 통해 브랜치 이름을 변경

```zsh
# FE 브랜치 이름 변경
git branch -m FE FE/main
git push origin :FE  # 기존 이름의 원격 브랜치 삭제
git push origin -u FE/main  # 변경된 이름으로 원격 브랜치 생성

# BE 브랜치 이름 변경
git branch -m BE BE/main
git push origin :BE
git push origin -u BE/main
```

#### 이전 구조
```
main   # 배포용 브랜치. 최종 안정화된 코드만 포함.
└── develop     # 개발용 브랜치. 모든 작업 브랜치가 이곳으로 통합됨.
    ├── FE                  # 프론트엔드 개발 통합 브랜치. 프론트 개별 작업 브랜치가 이곳으로 통합됨.
    │   └── FE/#기능/이름     # 프론트엔드 개발 개별 작업 브랜치 (예: FE/#Login/sehyeon, FE/#Auth/sehyeon)
    └── BE                  # 백엔드 개발 통합 브랜치. 백엔드 개별 작업 브랜치가 이곳으로 통합됨.
        └── BE/#기능/이름     # 백엔드 개발 개별 작업 브랜치 (예: BE/#Login/juho)
```
#### 변경 된 구조
```
main   # 배포용 브랜치. 최종 안정화된 코드만 포함.
└── develop     # 개발용 브랜치. 모든 작업 브랜치가 이곳으로 통합됨.
    ├── FE/main             # 프론트엔드 개발 통합 브랜치. 프론트 개별 작업 브랜치가 이곳으로 통합됨.
    │   └── FE/#기능/이름     # 프론트엔드 개발 개별 작업 브랜치 (예: FE/#Login/sehyeon, FE/#Auth/sehyeon)
    └── BE/main             # 백엔드 개발 통합 브랜치. 백엔드 개별 작업 브랜치가 이곳으로 통합됨.
        └── BE/#기능/이름     # 백엔드 개발 개별 작업 브랜치 (예: BE/#Login/juho)
```

## 📚 참고 자료
https://stackoverflow.com/questions/6656619/git-and-nasty-error-cannot-lock-existing-info-refs-fatal/8839866