# barofit-admin

**barofit** 관리자 웹입니다. 운영자가 회원을 조회하고, 운동·루틴 콘텐츠(공개 여부, AI 판정 상태, 불편 부위 등)와
변경 이력을 관리하는 콘솔입니다.

React SPA와, 그 SPA를 서빙하면서 백엔드 API를 대신 호출하는 Node.js BFF 서버(`server/`)로 구성됩니다.
브라우저는 BFF와만 통신하고, BFF가 `barofit-identity`·`barofit-routine`의 관리자 API를 서버 쪽에서 호출합니다.
따라서 JWT는 브라우저에 노출되지 않고 백엔드 CORS 설정도 필요하지 않습니다.

## 기술 스택

- React 19 + TypeScript 6, Vite 7(번들·개발 서버)
- Node.js 22(`.nvmrc`, `engines: >=22.13.0`), `node:http` 기반 BFF. 런타임 의존성은 React뿐입니다
- 테스트: `node --test`, 포맷: Prettier
- 컨테이너: `node:22-alpine` 멀티 스테이지 빌드

## 주요 기능(화면)

`src/main.tsx`의 메뉴 기준입니다.

| 메뉴 | 내용 | 호출 API(BFF 경로) |
|---|---|---|
| 운영 요약 | 회원 수 요약, 콘텐츠 운영 현황, 확인이 필요한 루틴 | `GET /admin-api/identity/summary`, `/routine/exercises`, `/routine/templates` |
| 회원 조회 | 닉네임 검색, 페이지 단위 목록(역할·상태·온보딩 여부·가입/최근 로그인) | `GET /admin-api/identity/members?query=&page=&size=20` |
| 운동 관리 | 운동 이름 검색, 설명·준비·방법·주의사항·안내 TTS 문구, AI 판정 상태(`assessmentStatus`, `READY`일 때만 노출 배지), 노출 여부, 불편 부위 수정 | `PUT /admin-api/routine/exercises/{id}` |
| 루틴 관리 | 템플릿 구성(운동·세트·휴식) 수정, 노출 여부 | `PUT /admin-api/routine/templates/{id}` |
| 변경 이력 | 최근 콘텐츠 변경 50건(변경 전/후 상태) | `GET /admin-api/routine/history` |
| 비밀번호 변경 | 관리자 비밀번호 변경. 성공 시 해당 관리자의 모든 세션 종료 | `PUT /admin-api/identity/password` |

## BFF 서버 (`server/app.mjs`)

| 경로 | 설명 |
|---|---|
| `GET /healthz` | 헬스체크(`{"status":"ok"}`) |
| `POST /auth/login` | 아이디·비밀번호 → identity `POST /api/v1/auth/admin-login` 호출 후 `GET /api/v1/admin/identity/session`으로 관리자 권한 확인. 성공 시 불투명 세션 ID만 HttpOnly 쿠키로 발급 |
| `GET /auth/session` | 현재 관리자 정보 |
| `POST /auth/logout` | 세션 삭제 + identity `POST /api/v1/auth/logout`으로 refresh token 폐기 |
| `/admin-api/*` | 허용 목록에 있는 경로만 `/api/v1/admin/*`으로 프록시(`identity/*` → identity, `routine/*` → routine). 그 외는 404 |
| 그 외 `GET` | `dist/` 정적 파일, 확장자 없는 경로는 `index.html`(SPA) |

보안 동작:

- 세션은 **서버 메모리**(`Map`)에 저장하고 8시간 후 만료됩니다. 최대 1,000개입니다. 재시작하면 다시 로그인해야 하므로 단일 인스턴스로 운영합니다
- 운영 모드(`NODE_ENV=production`)에서는 `ADMIN_ORIGIN`이 HTTPS여야 기동되고, 쿠키 이름이 `__Host-barofit-admin`이 되며 `Secure`가 붙습니다. CSP 헤더도 추가됩니다
- `GET`/`HEAD`가 아닌 요청은 `Origin` 헤더가 `ADMIN_ORIGIN`과 같아야 합니다(CSRF 방지)
- 매 요청마다 identity에서 관리자 권한을 다시 확인하고, 권한이 사라지면 세션을 지웁니다
- access token 만료 30초 전에 refresh하며, 동시 요청이 와도 refresh는 한 번만 보냅니다
- 업스트림 호출은 10초 타임아웃, 리다이렉트 금지, 요청 본문은 256KB로 제한합니다

## 환경 변수

`.env.example` 기준입니다.

| 변수 | 기본값 | 설명 |
|---|---|---|
| `ADMIN_ORIGIN` | `http://localhost:5173` | 브라우저가 접속하는 관리자 주소(origin). 운영은 HTTPS 필수 |
| `PORT` | `3100` | BFF 포트 |
| `HOST` | `127.0.0.1` | 바인드 주소(컨테이너에서는 `0.0.0.0`) |
| `IDENTITY_URL` | `http://localhost:3004` | barofit-identity 주소 |
| `ROUTINE_URL` | `http://localhost:3005` | barofit-routine 주소 |

최초 관리자 계정은 이 웹이 아니라 **identity 서비스**에서 `ADMIN_BOOTSTRAP_ENABLED`/`ADMIN_BOOTSTRAP_USERNAME`/
`ADMIN_BOOTSTRAP_PASSWORD`로 1회 생성한 뒤 끕니다. 비밀번호는 identity DB에 BCrypt 해시로만 저장됩니다.
자세한 절차는 [SETUP.txt](SETUP.txt)를 참고하세요.

## 로컬 실행

```bash
npm ci
cp .env.example .env   # IDENTITY_URL, ROUTINE_URL을 실행 중인 백엔드로 설정
npm run dev:all        # BFF(3100) + Vite 개발 서버(5173) 동시 실행
```

`http://localhost:5173`에 접속해 관리자 아이디·비밀번호로 로그인합니다. Vite 개발 서버가 `/auth`, `/admin-api`를
BFF(`127.0.0.1:3100`)로 프록시합니다.

| 스크립트 | 내용 |
|---|---|
| `npm run dev` / `npm run server` | Vite 개발 서버 / BFF만 실행 |
| `npm test` | BFF 테스트(`server/app.test.mjs`: 로그인 쿠키, 교차 출처 차단, 비관리자 거부, refresh 직렬화, 로그아웃·비밀번호 변경 시 세션 무효화, 운영 HTTPS 강제) |
| `npm run build` | 타입 체크(`tsc --noEmit`) + `dist/` 빌드 |
| `npm start` | 운영 모드로 BFF 실행(`dist/` 필요) |
| `npm run format:check` | Prettier 검사 |

백엔드 의존성: identity의 관리자 회원·아이디/비밀번호 API(V7 마이그레이션), routine의 관리자 운동/루틴 API와
변경 이력(V12 마이그레이션)이 먼저 배포되어 있어야 합니다.

## 빌드·배포 (CI/CD)

```bash
docker build -t barofit-admin .
docker run --rm -p 3100:3100 --env-file .env barofit-admin
```

컨테이너는 `node` 사용자로 실행되고, `/healthz`로 `HEALTHCHECK`를 합니다.

`.github/workflows/ci.yml`(Admin CI)은 `dev`·`main` 대상 PR/push에서 실행됩니다.

1. `npm ci` → `format:check` → `npm test` → `npm run build`
2. `linux/amd64` 운영 이미지 빌드
3. 컨테이너를 띄워 `/healthz`와 `/` 응답을 확인하는 스모크 테스트

현재 CI는 검증만 하며 이미지 푸시나 배포 단계는 없습니다. EKS 배포 매니페스트는 이 README 작성 시점에
[PR #1](https://github.com/Barofit-team/barofit-admin/pull/1)(`feat/eks-admin-deployment`)에서 진행 중입니다.

브랜치 규칙: 기능 브랜치 → `dev` PR → 검증 후 `main` PR

## 디렉터리 구조

```
barofit-admin/
├─ src/
│  ├─ main.tsx        화면 전체(로그인, 운영 요약, 회원, 운동, 루틴, 변경 이력, 비밀번호 변경)
│  ├─ api.ts          BFF 호출 헬퍼(401이면 세션 만료 이벤트 발생)
│  ├─ types.ts        Exercise / Template / Member / Summary / History 타입
│  └─ style.css
├─ server/
│  ├─ app.mjs         BFF: 세션, 인증, 관리자 API 프록시, 정적 파일 서빙
│  ├─ app.test.mjs    BFF 테스트
│  ├─ index.mjs       환경 변수로 서버 기동
│  └─ dev.mjs         BFF + Vite 동시 실행
├─ .github/workflows/ci.yml
├─ Dockerfile
├─ vite.config.mjs
├─ SETUP.txt          설치·운영 메모(최초 관리자 생성 절차 포함)
└─ .env.example
```

## 관련 레포

- [barofit-identity](https://github.com/Barofit-team/barofit-identity) — 관리자 로그인, 회원 조회, 비밀번호 API
- [barofit-routine](https://github.com/Barofit-team/barofit-routine) — 운동·루틴 관리 API, 변경 이력
- [barofit-infra](https://github.com/Barofit-team/barofit-infra) — Helm 차트, ArgoCD 배포
