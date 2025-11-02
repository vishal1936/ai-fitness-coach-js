# AI Fitness Coach — Frontend Scaffold

This is a minimal, GitHub-ready Next.js frontend scaffold for the **AI Fitness Coach** project.
It includes:
- Next.js (App Router)
- Tailwind CSS
- Simple client-side form to collect user info
- Placeholder API route at `/api/generate` to plug your LLM / TTS / Image APIs
- PDF export (html2pdf), localStorage save, regenerate button

## How to use

1. Install deps:
```bash
npm install
```

2. Copy `.env.example` → `.env.local` and add your API keys.

3. Run dev:
```bash
npm run dev
```

4. Visit `http://localhost:3000`

## Files of interest

- `app/page.jsx` — main form
- `app/result/page.jsx` — results and actions (calls `/api/generate`)
- `app/api/generate/route.js` — placeholder server route (add your OpenAI/Gemini call here)
- `lib/aiClient.js` — optional client helpers

## Deploy

Deploy on Vercel. Make sure to add the same environment variables in Vercel project settings.

