# fitness-tracker-frontend · 운동 기록 관리 웹

운동 기록과 목표를 관리하는 **React 웹 화면**입니다.
백엔드 API는 [fitness-tracker](https://github.com/SinMinu/fitness-tracker)(Spring Boot)를 사용합니다.

## 화면 구성

- **홈** — 오늘의 기록과 요약
- **운동 기록** — 기록 추가·목록·상세·수정·삭제, 상세 페이지 SNS 공유(페이스북/트위터/라인)
- **통계·분석** — 기간별(주/월/연) 통계, 칼로리 추이 차트(Chart.js), 운동 분석, 개인화 추천
- **목표** — 목표 추가·수정·목록, 목표별 진행률과 진행 차트
- **캘린더** — 날짜별 운동 기록 확인(react-calendar)
- **회원** — 회원가입(다음 우편번호 검색으로 주소 입력), 로그인, 프로필 조회·수정, 비밀번호 변경
- **자동 로그아웃** — 5분간 입력이 없으면 로그아웃

## 기술 스택

- React 18 (Create React App), React Router 6
- MUI 6 (@mui/material, icons), Chart.js + react-chartjs-2
- axios, react-calendar, react-daum-postcode, react-share
- STOMP/SockJS (백엔드 WebSocket 연결용)

## 구조

```
src/
├── App.js                 # 라우팅 (14개 화면)
├── context/AuthContext.js # 로그인 상태·JWT 보관
├── createTheme.js         # MUI 테마
└── components/            # 화면·컴포넌트 22개
```

## 실행 방법

백엔드(`fitness-tracker`)를 먼저 `localhost:8080` 에서 띄운 뒤:

```bash
npm install
npm start          # http://localhost:3000
```

```bash
npm run build      # 배포용 빌드
```

> API 주소는 컴포넌트에 `http://localhost:8080` 으로 지정되어 있습니다. 다른 서버에 붙일 때는 이 주소를 바꿔 주세요.
> 구글맵 장소 검색은 `package.json` 의 proxy 설정을 사용합니다.

## 참고

- 로그인 토큰(JWT)은 지금은 `localStorage` 에 보관합니다. XSS 위험을 줄이려면 운영 배포 시
  httpOnly + Secure 쿠키로 옮기는 것이 권장됩니다. (백엔드는 `Authorization: Bearer` 헤더 방식을 함께 지원)
