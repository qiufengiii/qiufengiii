## SixteenFolio · MBTI心理志 (`yj-ai.xyz`)

**Live Site**: [SixteenFolio (English)](https://yj-ai.xyz/en?utm_source=github&utm_medium=bio&utm_campaign=github_bilingual_readme) · [MBTI心理志 (中文主站)](https://yj-ai.xyz/?utm_source=github&utm_medium=bio&utm_campaign=github_bilingual_readme)

I built **SixteenFolio** (Chinese edition: **MBTI心理志**, hosted at `yj-ai.xyz`) as an independent, zero-account 16-type Jungian personality assessment and reference platform designed for clarity rather than clickbait quizzes.

### What Makes It Different
- **Zero Signup & Privacy-First**: Take any of three free assessments—Standard (93 items), Professional (145 items), or Complete (200 items)—without creating an account or entering an email. Drafts auto-save locally in the browser, and first-party analytics use zero cookies.
- **Borderline Clarity Instead of Rigid Labels**: Results immediately show your 4-letter type alongside four-axis preference clarity bands (`Borderline 50–54%`, `Slight 55–61%`, `Clear 62–72%`, `Strong 73%+`) and your closest neighboring type.
- **186 Bilingual Canonical Reference Pages (93 EN/ZH Pairs)**:
  - All 16 personality profiles (`/en/personality-types` · `/personality-types`)
  - 26 curated commonly confused type comparisons with 4-scenario self-checks (`/en/compare/INTJ-vs-INTP` · `/compare/INTJ-vs-INTP`)
  - Complete 8 Jungian cognitive functions atlas & 16 conscious/shadow stacks (`/en/cognitive-functions`)
  - 16×16 compatibility matrix (`/en/compatibility`)
  - 6 bilingual deep-dive methodology guides covering mistyping, Big Five/Enneagram validity, Trickster blind spots, career burnout, golden-pair myths, and stress loops (`/en/guides` · `/guides`)
- **Transparent Optional Monetization**: Every test and reference page is free. Readers who want a full 8-chapter personalized dossier + A4 print-ready PDF can unlock it via a one-time payment (starting at `$4.99` / `¥6.9`, 30-day refund policy, zero subscriptions).

### Engineering Highlights
- **Frontend**: React, TypeScript, Vite, Tailwind CSS, `react-helmet-async`
- **Backend**: Node.js, Koa, MongoDB
- **SEO / SSR Architecture**: Server-side HTML shell & JSON-LD `@graph` injection (`WebSite`, `Organization` with bilingual `alternateName` + verified `sameAs`, `WebApplication`, `Article`, `FAQPage`, `BreadcrumbList`), strict single-hop 301 canonicalization, true 404 responses, byte-identical dynamic/static `sitemap.xml` & `robots.txt`, and automated IndexNow + Baidu rolling quota submission.

> *Disclaimer: SixteenFolio (MBTI心理志) is an independent educational platform grounded in Carl Jung's psychological type theory and is not affiliated with, endorsed by, or sponsored by The Myers-Briggs Company.*
