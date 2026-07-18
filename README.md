# Pop Quiz 🎓

A trivia-night style knowledge quiz — six categories, twenty seconds per question, and a letter grade (A–F) at the end. **Every round, Claude generates a fresh set of questions live** through a small serverless function. If the AI is ever unavailable (no key set yet, rate limited, offline), the app automatically and silently falls back to a built-in classic question bank — so it never actually breaks for the person playing.

## Features

- 6 categories: Science & Nature, World History, Technology & AI, Sports, Movies & Pop Culture, General Knowledge
- **Live AI-generated questions** via the real Claude API (your own API key, called server-side only)
- Automatic fallback to a curated 48-question static bank if the AI call fails for any reason
- A small badge on the quiz screen tells you which mode you're in: `✨ AI Round` or `Classic Set`
- 20-second countdown per question, instant feedback, a short "why" explanation per question
- Letter-grade results screen (A/B/C/D/F), answer review, confetti on a B or better
- Per-category best-score tracking via `localStorage`
- Keyboard support (`1`–`4` to answer, `Enter` for next), fully responsive, respects `prefers-reduced-motion`

## How the AI part works

- `index.html` is a static front end — no build step, no framework.
- `api/generate-questions.js` is a **Vercel Serverless Function**. When you start (or replay) a round, the browser calls `POST /api/generate-questions`, which calls `https://api.anthropic.com/v1/messages` server-side using an API key stored as an environment variable — never in the browser.
- If that call fails or the key isn't set, the front end catches it and shuffles the built-in question bank instead. Nothing crashes; you just get the classic set with a "Classic Set" badge.

This means the site is **fully functional the moment you deploy it**, even before you've added an API key. Add the key whenever you're ready for live AI rounds.

## Deploy to Vercel

### 1. Push to GitHub

```bash
git init
git add .
git commit -m "Pop Quiz"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

### 2. Import into Vercel

Go to [vercel.com/new](https://vercel.com/new), import the repo, and click **Deploy**. Leave the Framework Preset as **Other** — no build command, no output directory override needed. Vercel will serve `index.html` as static content and automatically deploy `api/generate-questions.js` as a serverless function, since that's how any file under `/api` is treated on Vercel regardless of framework.

*(Or skip GitHub entirely: `npm i -g vercel` then run `vercel` inside this folder.)*

### 3. Add your API key (for live AI questions)

1. Get a key from [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys).
2. In your Vercel project: **Settings → Environment Variables**.
3. Add `ANTHROPIC_API_KEY` = your key. Apply it to Production (and Preview if you want).
4. Redeploy (Vercel → Deployments → ⋯ → Redeploy) so the function picks up the new variable.

Until you do this, the quiz still works perfectly — it just always shows the `Classic Set` badge.

### Why this still won't break

- No `package.json` dependencies to install, and no build script — Vercel just serves files and deploys the function as-is.
- The one place that could fail (the live API call) is wrapped in a `try/catch`-equivalent on both the server and the client, with a real fallback path, not just an error message.
- A stale AI response arriving after you've already left or restarted a quiz is explicitly ignored (see `requestSeq` in the script), so there's no chance of it popping back up out of nowhere.

## Test the AI locally before deploying

Regular `npx serve .` or opening `index.html` directly will run the front end fine, but `/api/*` routes only exist under Vercel's own runtime. To test the full AI path locally:

```bash
npm i -g vercel
vercel dev
```
This runs both the static site and the serverless function locally. Create a `.env` file (copy `.env.example`) with your real key first — `.env` is already git-ignored so you won't commit it by accident.

## Cost note

Each quiz round that successfully reaches the AI makes **one** call to the Claude API using your key (all 8 questions are requested together, not one call per question). Model used is `claude-haiku-4-5-20251001` by default — fast and inexpensive. You can swap the `MODEL` constant near the top of `api/generate-questions.js` to `claude-sonnet-5` for higher-quality questions at a higher cost per call. Keep an eye on usage in the Anthropic Console if you share the deployed link publicly, since anyone with the URL can trigger a round.

## Customizing

- **Classic question bank:** edit the `QUIZ_DATA` object near the top of the `<script>` block in `index.html`. Each question: `{ q, options: [4 strings], correct: 0-3, explanation }`.
- **Add a category:** add a new key to `QUIZ_DATA` with `name`, `icon` (emoji), `color` (hex), and a `questions` array — it'll automatically get its own AI-generation path too, since the API call uses `cat.name` as the topic.
- **Timer length:** `TIME_PER_QUESTION` near the top of the script.
- **AI prompt / question count / difficulty:** edit the prompt text inside `api/generate-questions.js`.
- **Theme colors:** CSS custom properties at the top of the `<style>` block (`--board`, `--ochre`, etc.).

## File structure

```
popquiz/
  index.html               ← the entire front end (HTML + CSS + JS)
  api/
    generate-questions.js  ← serverless function, calls Claude API server-side
  package.json              ← no dependencies, just an engine hint
  .env.example              ← template for local testing
  .gitignore
  README.md
```

## License

Free to use, modify, and deploy as you like.
# ibmnew
