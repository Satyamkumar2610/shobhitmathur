# shobhitmathur: personal website

**The production website of Shobhit Mathur, Vice-Chancellor of Rishihood University: writings, talks, gallery and contact, plus the data tooling that built its content archive.**

**Live:** [shobhitmathur.vercel.app](https://shobhitmathur.vercel.app)

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-deployed-000000?style=flat-square&logo=vercel)

## What's in it

| Part | What it does |
|---|---|
| **Website** (`shobhit-website/`) | React + TypeScript SPA with Home, About, Writings (with fuzzy search and category filters), Article, Talks, Gallery and Contact pages |
| **SEO prerendering** (`scripts/prerender.ts`) | After the build, writes one HTML file per route with its own title, meta, canonical, Open Graph/Twitter tags and JSON-LD, so crawlers and link previews get real content. Also regenerates `sitemap.xml`. |
| **Contact API** (`api/contact.ts`) | Vercel serverless function that validates form fields and forwards messages to Web3Forms. Access keys live only in server environment variables. |
| **Video archive** (`scripts/scrape_youtube.py`) | Uses yt-dlp to collect talks and interviews for the Talks page (`npm run update-videos`) |
| **Content pipeline** (`legacy_scrapers/`, `data_exports/`) | Python scrapers that found, de-duplicated and classified 40+ published articles from news sites, search results and LinkedIn into one master sheet |

Security headers (HSTS, `nosniff` and others) and SPA rewrites are set in `vercel.json`.

## Run locally

```bash
cd shobhit-website
npm install
npm run dev      # http://localhost:5173
npm run build    # type-check, build, prerender
```

Articles live in `src/data/articles.ts`, and talks, gallery and profile data sit next to them in `src/data/`.

## Stack

React 19 · TypeScript · Vite · React Router 7 · Fuse.js · Vercel Functions · Python (scraping and classification)

---

Built and maintained by [Satyam Kumar](https://github.com/Satyamkumar2610)
