# ROADMAP — 개발자 프로필 웹사이트

## 1. 프로젝트 개요

- **목적**: 개발자 본인을 소개하는 단일 페이지(One-Page) 프로필 웹사이트
- **배포 목표**: GitHub 링크 접속만으로 열람 가능 — **GitHub Pages** 호스팅
- **최종 URL 예시**: `https://<username>.github.io/profile-web/`
- **주요 기술**: Next.js 15 (App Router) + TypeScript + Tailwind CSS + shadcn/ui

---

## 2. 기술 스택 결정 근거 — Next.js + GitHub Pages 호환성 검토

**결론: 가능하다.** Next.js 14+ 는 `output: 'export'` 설정으로 완전한 정적 HTML/CSS/JS 번들을 생성할 수 있고, 이 결과물은 GitHub Pages 에서 그대로 호스팅된다.

| 항목 | GitHub Pages 대응 |
|---|---|
| 정적 내보내기 | `next.config.mjs` → `output: 'export'` 로 `out/` 디렉토리 생성 |
| 리포지토리 하위경로 | `basePath`, `assetPrefix` 로 `/profile-web` 프리픽스 처리 |
| Jekyll 비활성화 | `public/.nojekyll` 빈 파일로 `_next/` 폴더 보존 |
| 이미지 최적화 | `images.unoptimized: true` — Next 서버 없이 정적 서빙 |
| 배포 자동화 | GitHub Actions → `actions/deploy-pages@v4` |
| App Router | 정적 export 와 호환 (동적 라우팅은 `generateStaticParams` 필수) |

**제약사항** (정적 사이트이므로 사용 불가):
- API Routes, SSR, ISR, Middleware, Server Actions, `next/image` 서버 최적화

→ 프로필 사이트 요건에는 영향 없음.

**대안 비교**: Vite + React SPA 도 가능하나, (1) 향후 블로그·SEO 확장, (2) 파일 기반 라우팅, (3) 폰트/이미지 최적화 내장을 고려하면 Next.js 가 우위.

---

## 3. 아키텍처 한눈에 보기

```
profile-web/
├── app/
│   ├── layout.tsx          # 루트 레이아웃, 다크모드 provider
│   ├── page.tsx            # 단일 페이지 (섹션 조립)
│   └── globals.css         # Tailwind + shadcn 테마 토큰
├── components/
│   ├── sections/           # Hero, About, Skills, Experience, Contact
│   ├── ui/                 # shadcn/ui (Button, Card, Badge 등)
│   └── theme-toggle.tsx    # 다크모드 토글
├── lib/
│   └── profile-data.ts     # 이력·스킬·링크 데이터 (단일 소스)
├── public/
│   ├── .nojekyll           # Jekyll 처리 방지
│   └── avatar.jpg          # 프로필 이미지
├── .github/workflows/
│   └── deploy.yml          # GitHub Pages 자동 배포
├── next.config.mjs
├── tailwind.config.ts
├── tsconfig.json
├── package.json
└── ROADMAP.md
```

---

## 4. 단계별 실행 로드맵

### Phase 0 — 리포지토리 준비
- [ ] GitHub 에 `profile-web` public 저장소 생성
- [ ] 로컬 `git init`, 원격 연결 (`git remote add origin ...`)
- [ ] Node 20+ 설치 확인 (`node -v`)

### Phase 1 — Next.js 프로젝트 부트스트랩
- [ ] `npx create-next-app@latest . --typescript --tailwind --app --eslint --src-dir=false --import-alias "@/*"`
- [ ] `npm run dev` 로 로컬 서버 구동 확인 (`http://localhost:3000`)
- [ ] 초기 커밋 & 원격 푸시

### Phase 2 — 정적 내보내기 + GitHub Pages 설정
- [ ] `next.config.mjs` 에 아래 설정 추가:
  ```js
  const isProd = process.env.NODE_ENV === 'production';

  /** @type {import('next').NextConfig} */
  export default {
    output: 'export',
    basePath: isProd ? '/profile-web' : '',
    assetPrefix: isProd ? '/profile-web/' : '',
    images: { unoptimized: true },
    trailingSlash: true,
  };
  ```
- [ ] `public/.nojekyll` 빈 파일 생성
- [ ] `npm run build` 실행 → `out/` 디렉토리 생성 확인

### Phase 3 — shadcn/ui 초기화 + 다크모드
- [ ] `npx shadcn@latest init` (스타일: Slate 권장)
- [ ] `npm i next-themes` 설치 후 `ThemeProvider` 를 `app/layout.tsx` 에 래핑
- [ ] 기본 컴포넌트 추가: `npx shadcn@latest add button card badge separator`
- [ ] `components/theme-toggle.tsx` 작성 (sun/moon 아이콘 토글)

### Phase 4 — 데이터 레이어
- [ ] `lib/profile-data.ts` 작성 — 타입 + 데이터를 한 파일에 정의:
  ```ts
  export const profile = { name, title, tagline, avatar, about };
  export const skills = [{ category, items }];
  export const experiences = [{ company, role, period, highlights }];
  export const contacts = [{ label, href, icon }];
  ```
- [ ] 모든 섹션은 이 파일에서만 데이터를 읽음 (편집 지점 일원화)

### Phase 5 — 섹션 컴포넌트 구현
- [ ] `components/sections/Hero.tsx` — 이름·타이틀·태그라인·CTA 버튼
- [ ] `components/sections/About.tsx` — 자기소개 본문
- [ ] `components/sections/Skills.tsx` — 카테고리별 Badge 그리드
- [ ] `components/sections/Experience.tsx` — 타임라인 UI (회사·기간·역할·하이라이트)
- [ ] `components/sections/Contact.tsx` — 이메일·GitHub·LinkedIn 링크 카드
- [ ] `app/page.tsx` 에 순서대로 조립 (`<Hero/><About/><Skills/><Experience/><Contact/>`)

### Phase 6 — 반응형 & 접근성 다듬기
- [ ] 모바일(375px), 태블릿(768px), 데스크톱(1280px) 3단 검증
- [ ] 시맨틱 태그 (`<section>`, `<nav>`, `<main>`), `aria-label` 적용
- [ ] Lighthouse 성능·접근성·SEO 각 90+ 목표

### Phase 7 — SEO & 메타데이터
- [ ] `app/layout.tsx` 의 `metadata` export (title, description, OG 이미지)
- [ ] `public/favicon.ico`, `public/og-image.png`
- [ ] `app/robots.ts`, `app/sitemap.ts` 추가

### Phase 8 — GitHub Actions 자동 배포
- [ ] `.github/workflows/deploy.yml` 작성 (아래 §5 참고)
- [ ] GitHub 저장소 → **Settings → Pages → Source** 를 **GitHub Actions** 로 변경
- [ ] `main` 브랜치 푸시 시 자동 배포 동작 확인
- [ ] 배포 URL 접속: `https://<username>.github.io/profile-web/`

### Phase 9 — (선택) 확장
- [ ] Projects 섹션 추가
- [ ] MDX 기반 블로그
- [ ] 커스텀 도메인 연결 (`public/CNAME` + DNS 설정 + `basePath` 제거)
- [ ] i18n (한국어/영어 토글)

---

## 5. GitHub Actions 워크플로 — `.github/workflows/deploy.yml`

```yaml
name: Deploy Next.js to Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-pages-artifact@v3
        with:
          path: ./out

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

---

## 6. 검증 방법 (End-to-End)

1. **로컬 개발**: `npm run dev` → `http://localhost:3000` 접속
2. **정적 빌드 재현**: `npm run build` → `out/index.html` 존재 확인
3. **로컬 정적 미리보기**: `npx serve out` 으로 production 번들 검증
4. **배포 후 확인**:
   - `https://<username>.github.io/profile-web/` 접속
   - 링크·이미지 404 없는지
   - 다크모드 토글 동작
   - 모바일/데스크톱 반응형
5. **Lighthouse**: Chrome DevTools → Performance / Accessibility / SEO 각 90+ 확인

---

## 7. 주의사항 & 트러블슈팅

| 증상 | 원인 | 해결 |
|---|---|---|
| 배포 후 CSS/JS 404 | `basePath` 누락 | `next.config.mjs` 에 production 조건부 `basePath`, `assetPrefix` 설정 |
| `_next/` 폴더 404 | Jekyll 이 언더스코어 경로 무시 | `public/.nojekyll` 빈 파일 생성 |
| 하드코딩 이미지 경로 깨짐 | `<img src="/avatar.jpg">` 가 basePath 무시 | `next/image` 또는 `process.env.NEXT_PUBLIC_BASE_PATH` 프리픽스 |
| Actions 배포 실패 | Pages Source 가 `Deploy from branch` | Settings → Pages → Source 를 **GitHub Actions** 로 변경 |
| 커스텀 도메인 전환 | `basePath` 가 남아있으면 경로 꼬임 | `CNAME` 추가 + `basePath`/`assetPrefix` 제거 |

---

## 8. 참고 링크

- Next.js Static Exports: https://nextjs.org/docs/app/building-your-application/deploying/static-exports
- GitHub Pages with Next.js: https://github.com/vercel/next.js/tree/canary/examples/github-pages
- shadcn/ui: https://ui.shadcn.com
- `actions/deploy-pages`: https://github.com/actions/deploy-pages
