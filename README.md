# DanBi Astro

DanBi 웹사이트의 Astro 프런트엔드입니다. Hono API는 별도 저장소에서 독립적으로 관리합니다.

## 시작

```sh
npm ci
npm run dev
```

개발 서버는 기본적으로 `http://localhost:4321`에서 실행됩니다. 프로덕션 빌드는 `npm run build`, 로컬 미리보기는 `npm run preview`를 사용합니다.

## 프로젝트 기록

현재 구성과 미결정 항목은 [`PROJECT_CONTEXT.md`](./PROJECT_CONTEXT.md)에 있습니다. 작업을 시작하기 전에 이 파일과 [`AGENTS.md`](./AGENTS.md)를 확인하고, 새로운 점검 결과·계획·결정·규칙을 맥락 문서에 날짜와 상태와 함께 기록하세요.

## 로그인 화면

로컬에서 로그인 화면을 Hono API에 연결하려면 `.env.example`을 `.env`로 복사하고 `PUBLIC_AUTH_API_URL=http://localhost:8787`을 설정합니다. Hono API를 별도로 실행해야 합니다. 신규 가입 UI는 주문 흐름을 뜻하는 `intent=checkout` 쿼리가 있을 때만 표시합니다.
