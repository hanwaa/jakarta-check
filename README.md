# Jakarta Check!

A digital-literacy platform that helps people stop, check and think before they share. Learn how hoaxes work, practise spotting them, and fact-check claims yourself, including AI-generated images, video and deepfakes.

**Live:** [jakarta-check.vercel.app](https://jakarta-check.vercel.app)

![Jakarta Check! home page](docs/screenshot.webp)

The interface is in Indonesian.

## Features

- **Antihoax Academy** (`/academy`): four levels of short lessons
  1. Getting to know hoaxes: misinformation, disinformation, malinformation and FIMI
  2. Why we get fooled: the psychological tricks behind believing without thinking
  3. Become a fact checker: practical skills to verify information yourself
  4. Recognising AI and deepfakes: images, video, audio and text
- **Quizzes** (`/quiz`) in four modes: *Hoax or Fact?*, *Find the Red Flag*, *Source Battle* and *Spot the Hoax*.
- **Digital Detective** (`/detective`): investigation cases where you follow the clues to expose a fake story.
- **Fact-check flow** (`/cek-fakta`): a guided, step-by-step check for any claim you come across.
- **Challenge** (`/challenge`): five quick questions to test your instinct for fact versus hoax, with a score you can share.
- **Toolkit** (`/toolkit`): curated tools for reverse image search, AI and deepfake detection, fact-check databases, and forensics and metadata.
- **Progress** (`/progress`): XP and badges such as *Source Hunter*, *AI Spotter* and *Hoax Buster*.

Personal progress is stored in the browser (`localStorage`), so no account is needed. The site also shows anonymous, site-wide counters (learners, checks, challengers) through a small API backed by Postgres.

## Tech stack

- Next.js 16 (App Router) and React 19
- TypeScript
- Tailwind CSS 4
- Neon serverless Postgres for the global counters (optional)
- Vercel Analytics
- Deployed on Vercel

## Getting started

Requires Node.js 20 or newer.

```bash
git clone https://github.com/hanwaa/jakarta-check.git
cd jakarta-check
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Global counters (optional)

The counters need a Postgres database. Create `.env.local` with a Neon (or any Postgres) connection string:

```bash
DATABASE_URL=postgres://user:password@host/dbname
```

The table is created automatically on first use. Without `DATABASE_URL` everything else still works: `/api/stats` answers `503` and the counters fall back to this browser's own activity.

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | ESLint |

## Project structure

```
src/
├ app/              routes: academy, quiz, detective, cek-fakta, challenge, toolkit, progress
│ └ api/stats/      global counters (GET to read, POST to record, rate limited)
├ components/       quiz, case and challenge runners, fact-check flow, UI pieces
└ lib/
  ├ content/        all lessons, quizzes, cases and toolkit entries
  ├ store.ts        local progress, XP and badges
  └ db.ts           Postgres access for the counters
```

Lessons, quizzes and cases live as plain data in `src/lib/content/`, so adding a new one does not need any component changes.
