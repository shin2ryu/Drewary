# AI-Diary

AI 그림 일기장 프로젝트의 초기 저장소입니다. FastAPI 백엔드와 React 프론트엔드의 기본 실행 구조를 제공합니다. LLM, 이미지 생성 AI, 데이터베이스 기능은 아직 연결되어 있지 않습니다.

## 폴더 구조

```text
AI-Diary/
├── .venv/                      # 로컬 Python 가상환경 (Git 제외)
├── backend/app/                # FastAPI 애플리케이션
│   ├── api/                     # REST API 엔드포인트
│   ├── services/                # 서비스 로직
│   ├── models/                  # 데이터베이스 모델
│   ├── schemas/                 # 요청 및 응답 구조
│   ├── core/                    # 공통 설정
│   └── main.py                  # 애플리케이션 진입점
├── frontend/                    # React 애플리케이션
│   ├── public/
│   ├── src/                     # components, pages, api, store, assets
│   ├── index.html
│   └── package.json
├── static/                      # 아이콘 및 이미지 리소스
└── docs/                        # planning, api, meeting 문서
```

## 초기 실행 환경 설정

### Backend (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
uvicorn backend.app.main:app --reload
```

서버 기본 주소는 `http://127.0.0.1:8000`이며, FastAPI 문서는 `http://127.0.0.1:8000/docs`에서 확인할 수 있습니다.

### Frontend

```powershell
cd frontend
npm install
npm run dev
```

Vite가 출력하는 로컬 주소에서 기본 화면을 확인할 수 있습니다. Tailwind CSS와 Redux Toolkit 패키지는 프론트엔드 의존성에 등록되어 있습니다. 화면 기능과 상태 로직은 아직 구현하지 않았습니다.

### 환경 변수

로컬 개발은 프로젝트 루트의 `.env`에서 환경 변수를 읽습니다. 실제 Cloudflare API Token은 사용자가 Drewary의 온보딩 또는 계정 설정에서 등록하며, 백엔드가 사용자별로 암호화해 저장합니다.

개인 토큰 암호화에 쓸 서버 비밀값을 한 번 생성해 `.env`와 배포 환경변수에 `CLOUDFLARE_CREDENTIALS_ENCRYPTION_KEY`로 설정하세요.

```powershell
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

생성한 값을 백업하고 유지하세요. 이 값이 바뀌면 기존 사용자 토큰을 복호화할 수 없어 다시 등록해야 합니다. 실제 API Token이나 암호화 키를 저장소에 커밋하지 마세요.

## Docker로 실행하기

백엔드(FastAPI)와 프론트엔드(React + nginx)를 Docker Compose로 한 번에 띄웁니다.

### 준비

1. [Docker Desktop](https://www.docker.com/products/docker-desktop/)을 설치하고 실행합니다.
2. 루트에 `.env`(백엔드), `frontend/.env.local`(프론트)을 준비합니다. 형식은 `frontend/.env.example`을 참고하세요.
3. Supabase 대시보드 → Authentication → URL Configuration → Redirect URLs에 `http://localhost:3000`을 추가합니다.

### 실행

```powershell
docker compose up --build
```

| 서비스 | 주소 | 내용 |
|---|---|---|
| frontend | http://localhost:3000 | React 빌드 결과를 nginx로 제공 |
| backend | http://localhost:8000/api/v1/health | FastAPI 서버 상태 확인 |

종료는 `Ctrl + C` 또는 `docker compose down`입니다. 코드를 바꾸지 않았다면 다음부터는 `docker compose up`만으로 실행됩니다.

### 구성

- `docker-compose.yml`: backend, frontend 두 컨테이너를 정의합니다.
- backend: 루트 `Dockerfile`로 빌드합니다. 비밀값은 이미지에 넣지 않고 실행할 때 `.env`로 주입합니다.
- frontend: `frontend/Dockerfile`의 멀티 스테이지 빌드(Node로 빌드 → nginx로 제공)를 사용합니다. `frontend/.dockerignore`로 로컬 `node_modules`가 이미지에 섞이지 않게 합니다.

### 자주 나는 문제

- `port is already allocated`: 로컬에서 uvicorn(8000)이나 다른 서버(3000)가 이미 실행 중입니다. 해당 프로세스를 끄고 다시 실행하세요.
- `pip install` 실패(psycopg2): 컴파일 도구가 없는 이미지로 빌드하면 발생합니다. 빌드 도구(`build-essential`, `libpq-dev`)가 포함된 루트 `Dockerfile`을 사용합니다.
- 로그인 후 다른 사이트로 이동: Supabase Redirect URLs에 `http://localhost:3000`이 빠져 있는지 확인하세요.

