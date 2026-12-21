<h1 align="center">Hi,
  <img src="https://cdn3.emoji.gg/emojis/2696-hellokitty-sparkle.png" width="40px" alt="Hello Kitty">
  I'm Khushi
  <img src="https://cdn3.emoji.gg/emojis/7745-moon.gif" width="40px" alt="Moon and star">
</h1>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=khushi09-oss&hide_border=true&border_radius=15&background=2c292f&ring=edb4c4&fire=edb4c4&currStreakNum=f0ece4&sideNums=f0ece4&currStreakLabel=edb4c4&sideLabels=f0ece4&dates=beb5bf&stroke=4c454f">
    <img src="https://streak-stats.demolab.com?user=khushi09-oss&hide_border=true&border_radius=15&background=eae6dd&ring=93485d&fire=93485d&currStreakNum=292b2a&sideNums=292b2a&currStreakLabel=93485d&sideLabels=292b2a&dates=65615b&stroke=cec8bd" width="280" alt="GitHub contribution and streak statistics">
  </picture>
</p>

I build AI products across models, backend systems and interfaces. Previously a Machine Learning Engineer at Recollia, where I led development of an AI Tutor for medical exam prep. I also teach Python to school kids.

## Selected projects

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mixtape-night.svg">
    <img src="assets/mixtape-day.svg" width="440" alt="Selected work: Inkfield, Tiny Town and GitHub MCP">
  </picture>
</p>

### Inkfield

**Problem:** useful data is locked in invoices, receipts, forms and reports, and tools built for one document type don't carry over to the next.

**What it does:** an early-stage, schema-driven extraction platform. Today its API can define, check and version schemas, and upload, list and delete documents.

<details>
<summary>How it works, key decision and limitations</summary>

```mermaid
flowchart LR
  A[Schema or document] --> B[FastAPI] --> C[PostgreSQL]
  B --> D[Local file storage]
  B -. planned .-> E[OCR and extraction]
```

**Key decision:** describe each document type with a versioned schema instead of writing code for it. Saved versions never change.

**Limitations:** OCR, extraction, review and export aren't built. It has no login, runs locally and stores files unencrypted.

</details>

[Code](https://github.com/khushi09-oss/inkfield) · [Setup](https://github.com/khushi09-oss/inkfield#quick-start) · [Tests](https://github.com/khushi09-oss/inkfield#tests-and-checks) · [Design decisions](https://github.com/khushi09-oss/inkfield/tree/main/docs/decisions)

### Tiny Town

<p align="center">
  <img src="https://raw.githubusercontent.com/khushi09-oss/jev-town/main/assets/tiny-town.gif" width="260" alt="Residents going about their day in Tiny Town">
</p>

**Problem:** how can you watch and inspect the choices of 30 simulated residents without paying for them again on every viewing?

**What it does:** a pixel village where each resident eats, works, sleeps, socialises or wanders. You can follow one through the day.

<details>
<summary>How it works, key decision and limitations</summary>

```mermaid
flowchart LR
  A[Needs and personality] --> B[Decision model or mock] --> C[Python world rules] --> D[Saved day] --> E[Phaser replay]
```

**Key decision:** simulate once, replay many times. Pausing or seeking makes no new model calls.

**Limitations:** the public demo replays mock decisions. Live simulation isn't available.

</details>

[Code](https://github.com/khushi09-oss/jev-town) · [Play it](https://khushi09-oss.github.io/jev-town/) · [Setup](https://github.com/khushi09-oss/jev-town#run-it-locally) · [Tests](https://github.com/khushi09-oss/jev-town#test-it)

### GitHub MCP

**Problem:** an AI assistant explaining a repository can mix files from different versions of the code.

**What it does:** a local, read-only MCP server with fourteen tools for reading files, inspecting Python imports and dependencies, and drawing diagrams.

<details>
<summary>How it works, key decision and limitations</summary>

```mermaid
flowchart LR
  A[AI client] --> B[Local MCP server] --> C[GitHub API]
  B --> D[Analysis workers] --> E[Results with source links]
```

**Key decision:** reads can be pinned to one commit, so an explanation can be checked against the exact source.

**Limitations:** static analysis isn't proof of runtime behaviour. Verified on Windows with Python 3.12 only.

</details>

[Code](https://github.com/khushi09-oss/github-mcp) · [Setup](https://github.com/khushi09-oss/github-mcp#install-from-this-checkout) · [Tests](https://github.com/khushi09-oss/github-mcp/tree/main/tests)

### Journal Corner

<p align="center">
  <img src="assets/screens/journal-corner-today.webp" width="180" alt="Journal Corner's Today screen in the pink notebook theme: the day's question, a handwritten entry and a Save button. Demo data.">
  <img src="assets/screens/journal-corner-stars.webp" width="180" alt="Journal Corner's Stars screen: a December calendar drawn as a night sky, with a star for each day written. Demo data.">
  <img src="assets/screens/journal-corner-garden.webp" width="180" alt="Journal Corner's Today screen in the green garden theme. Demo data.">
</p>

**Problem:** a journal you have to open, log into and fill with long entries is easy to stop using.

**What it does:** a small daily journal you add to your phone's home screen. Each day it asks one question, and every day you write lights a star in that month's sky. It has nine themes, works offline and can send a daily reminder.

<details>
<summary>How it works and key decision</summary>

```mermaid
flowchart LR
  A[Journal on the phone] -->|push address, time and time zone| B[Cloudflare Worker] --> C[D1]
  B -->|checks every minute| D[Web Push reminder] --> A
  A -. optional .-> E[End-to-end encrypted sync]
```

**Key decision:** entries and photos stay on the device. The server keeps only what a reminder needs, so writing never depends on trusting a server with the journal. Accounts are off by default; when they're on, sync is end-to-end encrypted and the key lives in the person's own Google Drive and devices.

</details>

[Try it](https://journalcorner.me)

### hapaxy

<p align="center">
  <img src="assets/screens/hapaxy-question.webp" width="180" alt="hapaxy's question screen: Name an animal that would be terrible at keeping secrets, with the answer quokka typed in. Demo data.">
  <img src="assets/screens/hapaxy-reveal.webp" width="180" alt="hapaxy's reveal screen: the answer Quokka marked Singular, plus 150 points, with a stamp. Demo data.">
  <img src="assets/screens/hapaxy-stamp.webp" width="180" alt="hapaxy's stamp moment on a red burst: almost nobody would say quokka. Demo data.">
</p>

**Problem:** daily quiz games reward the obvious answer.

**What it does:** ten quick questions a day, plus small communities where people who love the same thing ask each other questions. The rarer your answer, the better the stamp. Anyone can play as a guest and sign in later to keep their stamps.

<details>
<summary>How it works and key decision</summary>

```mermaid
flowchart LR
  A[Player, guest or signed in] --> B[Node server on AWS Amplify] --> C[PostgreSQL]
  B --> D[Answer matching and scoring]
```

**Key decision:** answers are matched on the server, and saves wait in line behind a Postgres advisory lock, so limits like ten questions a day hold under load. Letting saves clash and retry failed for 10 of 30 new guests on a busy computer.

</details>

[Try it](https://hapaxy.amplify.app)

## Technical skills

**In the projects above:** Python · TypeScript · JavaScript · FastAPI · Pydantic · SQLAlchemy · PostgreSQL · MCP · React · Phaser · Node.js · Cloudflare Workers · AWS Amplify · GitHub Actions

**Also:** LangGraph · LiteLLM · embeddings · hybrid retrieval · evaluation · guardrails · pgvector · Redis · Next.js · Tailwind CSS · AWS · Docker · Temporal

I'm also building **Galilearn**, an ML study app with a concept map, lessons, quizzes and spaced reviews. It's in development.
