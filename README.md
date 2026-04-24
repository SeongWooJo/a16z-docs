# a16z 포트폴리오 블로그

a16z가 투자한 AI·기술 기업 151곳의 **핵심 가치 역추적 분석**을 블로그 형태로 공개하기 위한 MkDocs Material 기반 정적 사이트.

원본 마크다운 파일(`../output/`)은 그대로 두고, 이 폴더의 `docs/` 안으로 복사해 빌드합니다.

## 폴더 구조

```
blog/
├── mkdocs.yml            # 사이트 설정
├── requirements.txt      # 의존성 (mkdocs-material)
├── docs/
│   ├── index.md          # 홈 (summary.md 복사본)
│   └── companies/        # 회사별 원본 + *_2.md 분석 파일
└── site/                 # 빌드 산출물 (gitignore)
```

## 로컬 미리보기

```bash
cd blog
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# 또는 bash
source .venv/Scripts/activate

pip install -r requirements.txt
mkdocs serve
```

브라우저에서 <http://127.0.0.1:8000> 접속.

## 정적 사이트 빌드

```bash
mkdocs build
# → blog/site/ 폴더에 HTML·CSS 등 정적 자산 생성
```

## 배포 옵션

### 1) GitHub Pages (가장 간단)

```bash
# 1. GitHub에 빈 리포지토리 생성 (예: a16z-blog)
# 2. blog/ 폴더를 루트로 푸시
cd blog
git init
git add .
git commit -m "initial blog"
git branch -M main
git remote add origin https://github.com/<username>/a16z-blog.git
git push -u origin main

# 3. 한 줄 배포 — gh-pages 브랜치에 자동 업로드
mkdocs gh-deploy
```

- 공개 URL: `https://<username>.github.io/a16z-blog/`
- GitHub 리포지토리 Settings → Pages → Source를 `gh-pages` 브랜치로 설정하면 몇 분 내 반영.

### 2) Netlify / Vercel

- 빌드 커맨드: `mkdocs build`
- 퍼블리시 디렉토리: `site`
- 리포지토리 연결 후 푸시하면 자동 재배포.

### 3) Cloudflare Pages

- 빌드 커맨드: `pip install -r requirements.txt && mkdocs build`
- 출력 디렉토리: `site`

## 원본 파일과 동기화

원본 `output/summary.md`나 `output/companies/`가 갱신되면 아래 스크립트로 다시 복사:

```bash
# 프로젝트 루트에서
cp output/summary.md blog/docs/index.md
cp output/companies/*.md blog/docs/companies/
```

## 커스터마이즈 팁

- 색상: `mkdocs.yml` → `theme.palette.primary`
- 홈 콘텐츠: `docs/index.md` 수정 (원본 summary.md는 건드리지 않음)
- 네비 추가: `mkdocs.yml` → `nav:` 섹션에 페이지 추가
- 로고/파비콘: `docs/assets/logo.png`을 추가하고 `theme.logo`, `theme.favicon` 지정
