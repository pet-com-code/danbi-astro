# DanBi Astro 프로젝트 기록

두 앱을 함께 운영하는 배포 계획은 Hono 저장소의 [DEPLOYMENT_PLAN.md](https://github.com/pet-com-code/danbi-hono/blob/main/DEPLOYMENT_PLAN.md)에 기록되어 있습니다. Astro Worker는 현재 Cloudflare adapter 기준 `SESSION` KV와 `IMAGES` binding을 사용합니다.

## 목적과 경계

DanBi 웹사이트의 프런트엔드입니다. Astro와 Cloudflare 어댑터를 사용합니다. 백엔드는 별도 저장소 `danbi-hono`의 Hono Cloudflare Worker이며, 두 앱은 한 프로젝트/패키지로 합치지 않습니다.

## 웹사이트 기획 — 2026-12-02

DanBi는 강아지와 고양이를 위한 쇼핑몰입니다. 주된 서비스는 다음 세 부분입니다.

1. **펫줍** — 유기견 찾아 주기
2. **펫쇼츠** — 반려동물 쇼츠 및 쇼핑 쇼츠
3. **펫쇼핑** — 반려동물 용품과 음식 판매

세 서비스를 하나씩 추가하며 웹사이트를 완성합니다. 추가 순서와 상세 기능 범위는 아직 미정입니다. 이 내용은 제품 기획으로 기록하며, 구현 완료를 뜻하지 않습니다.

2026-12-04에 네 영역(공통·펫줍·펫쇼츠·펫쇼핑)으로 기능을 나눈 초안을 추가했습니다. 상세 목록과 순서 제안은 `PRODUCT_PLAN.md`를 확인합니다. 사용자 지정 공통 우선순위는 분석 기준, 코드 실행 방법, 인증 방법, 예외 처리 방법입니다. 세부안과 서비스 순서는 합의 전입니다.

2026-12-04 결정: Better Auth + Hono + D1/Drizzle을 인증 구조로 선택했습니다. 2026-12-06 결정: 첫 로그인은 이메일·비밀번호, 신규 가입은 주문 단계에서만 유도, SNS provider UI/연동은 보류하고 API 확장 경계를 둡니다. Astro는 로그인 UI와 세션 상태 표현을 맡고, Hono API가 보호 데이터를 최종 인가합니다. 이메일 검증·메일 서비스·도메인은 미정이며 아직 구현하지 않았습니다. 세부 설계는 `AUTH_PLAN.md`에 있습니다.

2026-12-06 구현 현황: `/login` Astro 페이지를 추가하고 홈 화면에 로그인 링크를 넣었습니다. UI는 이메일·비밀번호만 수집하며 가입 폼은 `intent=checkout`일 때만 표시합니다. Hono API 주소는 `PUBLIC_AUTH_API_URL`로 설정합니다. 빌드/런타임 검증과 실제 주문 연결은 아직 안 했습니다.

## 현재 상태 — 2026-12-02

기본 항목을 설치하고 초기 설정한 단계입니다. 제품 기능 구현은 아직 시작하지 않았습니다.

- Astro 7과 `@astrojs/cloudflare`가 설치되어 있습니다.
- Cloudflare adapter, server output, sitemap 통합이 설정되어 있습니다.
- `site` URL은 미설정이며 sitemap 배포 전 실제 도메인을 지정해야 합니다.
- 홈 페이지는 Astro 기본 화면이며 문서 언어와 제목도 기본값(`en`, `Astro`)입니다.
- npm `package-lock.json`이 있습니다. 이 저장소에서는 npm을 패키지 관리자로 사용합니다.
- Git `origin` 확인값: `https://github.com/pet-com-code/danbi-astro.git` (fetch/push).
- 2026-12-02 사용자가 Astro 주소를 `https://github.com/pet-com-code/danbi-astro.git`으로 확인했습니다. 로컬 `origin`과 일치합니다.
- 확인 당시 `src/pages/index.astro`에 커밋되지 않은 변경이 있었습니다. 이를 보존하고 후속 수정 전에 diff를 확인합니다.

## 구조와 연결

- 로컬 Astro 개발 서버 기본 포트: `4321` (`npm run dev`)
- Hono API는 별도 실행 및 배포 단위입니다. 프런트엔드에서 API를 호출할 때 로컬/운영 base URL을 환경별로 관리하고, Hono CORS 허용 origin과 일치시킵니다.
- 비밀값은 저장소에 넣지 않습니다. 로컬 전용 값은 `.env` 등 무시되는 파일로 관리하고, 배포 값은 Cloudflare 설정으로 주입합니다.

## 다음 점검 및 계획

아래는 아직 실행하지 않은 권장 항목입니다. 실행 또는 결정을 마치면 상태와 날짜를 갱신합니다.

1. 제품 도메인과 기본 언어를 결정하고 Astro `site`, 문서 `lang` 및 페이지 제목을 반영합니다.
2. Astro의 `output: "server"`와 이미지 서비스 설정이 제품 요구에 맞는지 확인합니다.
3. 로컬/운영 Hono API URL과 환경 변수 이름을 결정합니다.
4. Astro의 Cloudflare 배포 방법 및 실제 프로덕션 빌드/프리뷰 절차를 정합니다.

## 기록 규칙

사전 점검, 구현 계획, 아키텍처 결정, 프로젝트 규칙, 실행 결과가 생기면 이 파일에 날짜와 상태(예: 미정, 계획, 진행 중, 완료)를 기록합니다. 계획을 완료했다고 추정하지 말고 실제 확인 결과로 갱신합니다. 공유 아키텍처 결정은 Hono 저장소의 `PROJECT_CONTEXT.md`에도 반영하여 각 저장소만 복제해도 맥락이 남도록 합니다. 실행 방법이나 기여 규칙 변경은 `README.md` 및 `AGENTS.md`에도 반영합니다.


2026-12-06 Astro 로그인 페이지 타입 정리: src/pages/login.astro의 setMode(signup) 매개변수에 boolean 타입을 지정해 strict TypeScript의 암시적 any 오류를 제거했습니다. 타입 검사/빌드는 이번 변경 요청에 포함되지 않아 실행하지 않았습니다.



2026-12-06 로그인 연결 안내: Astro 로그인은 PUBLIC_AUTH_API_URL의 Hono API를 호출합니다. 서버에 연결할 수 없습니다 메시지는 API가 실행되지 않거나 브라우저가 CORS/네트워크 오류로 응답을 읽지 못할 때 표시됩니다. Hono 로컬 CORS가 localhost와 127.0.0.1 frontend origin을 처리하도록 보완했습니다. 로컬에서는 Astro/Hono 서버를 모두 실행해야 합니다.



2026-12-06 인증 오류 표시 보완: Astro 로그인 요청이 HTTP 401을 받으면 이메일/비밀번호 불일치 안내를 표시하고, 중복 이메일 가입 오류도 별도 안내합니다. /api/auth/sign-in/email은 POST API이며 브라우저에서 GET /api/auth/sign-in/으로 열면 UI가 아니라 404가 정상입니다. 로그인 화면은 Astro /login입니다.



2026-12-07 인증 복구 UI 구현: 로그인 페이지에서 비밀번호 재설정과 계정 보안 설정으로 이동할 수 있습니다. /forgot-password는 Hono에 reset 메일을 요청하고 /reset-password는 일회용 token으로 비밀번호를 변경합니다. /account/security는 세션이 있는 사용자만 이메일 변경을 요청하며, 변경 완료 전 새 이메일 검증이 필요합니다. 로컬에서는 Hono Wrangler 터미널에 확인 링크가 출력됩니다.



## 발송 자격 증명과 도메인 — 2026-12-07

Resend REST API 발송 어댑터가 Hono에 구현되어 있습니다. 로컬 테스트는 AUTH_EMAIL_MODE=console로 Wrangler 터미널에서 확인하며, 실메일 발송은 AUTH_EMAIL_MODE=resend, RESEND_API_KEY, AUTH_EMAIL_FROM이 필요합니다. 현재 실제 API 키와 발신 주소/도메인은 아직 제공되지 않아 .dev.vars의 키 값은 비어 있습니다. 운영에서 DanBi 도메인 발신 주소를 사용하려면 Resend 대시보드에서 도메인을 등록하고, Resend가 안내하는 DNS 인증 레코드를 Cloudflare DNS에 등록해야 합니다. local/production secret 구성 후 이메일 플로우를 실발송 검증합니다.



2026-12-07 검증 링크 재사용 진단: local D1에서 테스트 계정 이메일은 변경되어 있었고 email_verified는 false였습니다. 동일 이메일 변경 검증 URL이 반복 호출되면 첫 요청이 변경을 반영한 뒤 다음 요청은 이전 주소 기준 토큰이 되어 INVALID_TOKEN으로 돌아올 수 있습니다. 미검증 계정은 이메일 변경 후에도 email_verified=false로 유지되므로 Astro 계정 보안 페이지에 현재 주소 검증 링크 요청 버튼을 추가했습니다. 현재 페이지에서 검증 상태를 확인하고 새 검증 메일을 요청할 수 있습니다.



2026-12-07 비밀번호 재설정 UX 변경: 링크 토큰 직접 열기 방식 대신 Better Auth Email OTP를 선택했습니다. /reset-password에서 이메일 요청, 6자리 코드 요청, 코드 확인 후에만 새 비밀번호 입력란을 보여줍니다. OTP 유효시간은 5분, 허용 실패 시도는 3회, endpoint rate limit은 분당 3회이며 OTP는 해시 저장합니다. 재설정 후 세션을 회수합니다. 코드 메일은 AUTH_EMAIL_MODE=console일 때 Wrangler 터미널에 출력됩니다. Email OTP는 기존 verification 테이블을 사용하며 D1 migration은 추가하지 않았습니다. /forgot-password는 /reset-password로 이동합니다.

# 인증 화면 구현 현황 — 2026-12-07

로그인 화면은 이메일 검증이 안 된 계정의 안내와 가입 확인 링크 발송 안내를 표시합니다. 회원가입 UI는 `intent=checkout`에서만 보여 주며 입력은 이메일·비밀번호로 제한합니다. 계정 보안 화면은 Hono `GET /api/account/me`로 세션을 확인하고, 이메일 검증 재발송, 이메일 변경 요청, 현재 비밀번호를 입력하는 비밀번호 변경, 로그아웃을 제공합니다. 비밀번호 재설정 화면은 OTP 확인 후에 새 비밀번호 입력을 표시합니다.

로컬 메일은 Wrangler 터미널 출력이므로 현재 주소로 메일이 전달되지는 않습니다. Resend 설정 후 실메일 흐름을 확인해야 합니다. 2026-12-07 Astro Cloudflare build 통과; 실제 브라우저 인증 왕복 미검증입니다. sitemap의 `site` 미설정 경고는 기존 설정입니다.
