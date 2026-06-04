# KAINDLY · The Agent Atelier

A self-contained web app that helps anyone build their own personal AI **writing agent** — a ghostwriter that turns raw ideas into LinkedIn posts and long-form newsletter articles in their own voice.

Each person names their agent, answers a short interview (typing or speaking), and the app generates a finished **master prompt** plus step-by-step instructions to deploy it in a Claude Project, a ChatGPT Custom GPT, or a Copilot agent.

## What's in this repo

```
index.html      ← the entire app (one file, no build step, no server)
README.md       ← this file
vercel.json     ← optional config so Vercel serves the app cleanly
```

That's it. The app is 100% static — all logic runs in the browser, nothing is sent anywhere, and answers are saved locally on each person's own device.

## How to put it online (GitHub → Vercel)

See the step-by-step guide that came with this file, or in short:

1. Create a new GitHub repository and upload `index.html` (and `README.md`, `vercel.json`).
2. Go to vercel.com, sign in with GitHub, and import the repository.
3. Click **Deploy**. Vercel gives you a live link to share.

## Notes

- **Voice input** (the "speak your answers" toggle) uses the browser's built-in dictation. It works best in Chrome and Edge; where it isn't supported, people simply type instead.
- The deployment steps inside the app reflect how Claude, ChatGPT, and Copilot work as of mid-2026. Those product UIs change occasionally, so it's worth a quick check before sharing widely.

---

KAINDLY · *Lead AI. Don't Chase It.™*
