# 👋🏻 Cafe Kiosk Wiki

## 소개 🙇‍♂️
코드스쿼드 2023-max 그룹 프로젝트인 카페 키오스크입니다. 흔히 접할 수 있는 카페의 키오스크를 모티브로 하고 있습니다.

## 기술 스택 💻

### 공통
![Git](https://img.shields.io/badge/-Git-F05032?style=flat&logo=Git&logoColor=white)
![Github](https://img.shields.io/badge/-Github-black?style=flat&logo=Github&logoColor=white)

### BackEnd
![Java](https://img.shields.io/badge/-Java-FF7800?style=flat&logo=Java&logoColor=white)
![SpringBoot](https://img.shields.io/badge/-SpringBoot-6DB33F?style=flat&logo=SpringBoot&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FA7343?style=flat&logo=AmazonAWS&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=MySQL&logoColor=white)
![GitKraken](https://img.shields.io/badge/GitKraken-179287?style=flat&logo=GitKraken&logoColor=white)

### FrontEnd
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=React&logoColor=white)
![Typescript](https://img.shields.io/badge/Typescript-3178C6?style=flat&logo=Typescript&logoColor=white)

## 협업 전략
## 그라운드 룰 👬
- 스크럼
    - 스크럼 시간
        - 10:00 ~ 10:30
        - 금주 최다 지각자가 책임지고 PR을 작성한다.
    - 스크럼 간 나눌 내용
        - 겪었던 문제점 / 이슈
        - 어제 무엇을 했는가 / 지금까지의 진행상황
        - 오늘 무엇을 할건가
        - 컨디션
- 분위기
    - 응원하는 분위기 😃
    - 슬랙에 의견 제시나 공지를 했을 때 무응답보다는 `이모지`라도 남겨주기!
- 리뷰와 주간 회고
    - 의도한 방향대로 가고 있는가
    - 데모 - 어떤 작업을 언제 어떻게 할 지 서로에게 공유하는 시간
    - 다 같이 이후에 더 잘할 방법을 찾기
- 기타
    - 코어 타임 (10:00 ~ 18:00) 이후에 추가적으로 개발할 경우 줌에 접속해 개발을 진행한다.

## 브랜치 전략 🌴
<img src="https://github.com/codesquad-2023-kiosk-team01/kiosk-max/assets/66981851/3513f48e-8e7b-41cf-86ef-e4b5f9014e15" width=300 heigth=400/>

- `main` : 버전 브랜치
- `release` : 배포 브랜치
- `develop` : 개발 브랜치
  - 브랜치 이름 : feature/[#이슈번호]-[기능]

## 커밋 컨벤션 🗣
- 커밋 메시지 컨벤션
    
    ```
    type #issue-number : subject
    
    body
    ```
    
    ```
    feat #21 : 로그인
    
    세션을 통한 로그인 기능을 개발
    ```
    
    - `feat` : 새로운 기능
    - `design`: CSS 와 같은 사용자 UI 변경
    - `fix` : 버그 수정
    - `docs` : 문서 수정 (README, .gitignore 등)
    - `test` : 테스트 코드 추가
    - `refactor` : 리팩토링
    - `style` : 코드 의미에 영향을 주지 않는 변경사항
    - `chore` : 빌드 부분 수정사항

## 이슈 템플릿 & PR 템플릿 ☘️
- 이슈 템플릿
```markdown
## AS-IS

## TO-BE
```

- PR 템플릿
```markdown
## What is this PR? 👓

## Key changes 🔑

## To reviewers 👋
```