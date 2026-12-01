<h1 align="center">Hi,
  <img src="https://cdn3.emoji.gg/emojis/2696-hellokitty-sparkle.png" width="40px" alt="Hello Kitty">
  I'm Khushi
  <img src="https://cdn3.emoji.gg/emojis/7745-moon.gif" width="40px" alt="Moon and star">
</h1>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/studio-night.svg">
    <img src="assets/studio-day.svg" width="600" alt="Khushi's notebook desk">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=khushi09-oss&hide_border=true&border_radius=15&background=2c292f&ring=edb4c4&fire=edb4c4&currStreakNum=f0ece4&sideNums=f0ece4&currStreakLabel=edb4c4&sideLabels=f0ece4&dates=beb5bf&stroke=4c454f">
    <img src="https://streak-stats.demolab.com?user=khushi09-oss&hide_border=true&border_radius=15&background=eae6dd&ring=93485d&fire=93485d&currStreakNum=292b2a&sideNums=292b2a&currStreakLabel=93485d&sideLabels=292b2a&dates=65615b&stroke=cec8bd" width="320" alt="GitHub contribution and streak statistics">
  </picture>
</p>

I build AI products across models, backend systems and interfaces. Previously a Machine Learning Engineer at Recollia, where I led development of an AI Tutor for medical exam prep. I also teach Python to school kids.

## Selected projects

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mixtape-night.svg">
    <img src="assets/mixtape-day.svg" width="600" alt="Selected work: GitHub MCP, KiranaLedger and Tiny Town">
  </picture>
</p>

### GitHub MCP

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/card-github-mcp-night.svg">
    <img src="assets/card-github-mcp-day.svg" width="600" alt="GitHub MCP: Every file from one commit.">
  </picture>
</p>

**Problem:** an AI assistant explaining a repository can mix files from different versions of the code.

**What it does:** a local, read-only MCP server with fourteen tools for reading files, inspecting Python imports and dependencies, and drawing diagrams.

```mermaid
flowchart LR
  A[AI client] --> B[Local MCP server] --> C[GitHub API]
  B --> D[Analysis workers] --> E[Results with source links]
```

**Key decision:** reads can be pinned to one commit, so an explanation can be checked against the exact source.

**Limitations:** static analysis isn't proof of runtime behaviour. Verified on Windows with Python 3.12 only.

[Code](https://github.com/khushi09-oss/github-mcp) · [Setup](https://github.com/khushi09-oss/github-mcp#install-from-this-checkout) · [Tests](https://github.com/khushi09-oss/github-mcp/tree/main/tests)

### KiranaLedger

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/card-kiranaledger-night.svg">
    <img src="assets/card-kiranaledger-day.svg" width="600" alt="KiranaLedger: Check the bill before filing it.">
  </picture>
</p>

**Problem:** small shop owners check supplier bills by hand, so duplicates and price jumps slip through.

**What it does:** photograph a bill, extract its rows, and hold it for review if something looks wrong. A two-person hackathon build.

**My part:** S3 uploads, the Textract pipeline, normalisation, arithmetic checks and the capture screen.

```mermaid
flowchart LR
  A[Bill photo] --> B[S3] --> C[Textract] --> D[Normalise and check] --> E[DynamoDB ledger]
```

**Key decision:** don't trust OCR confidence alone. On a degraded test photo, Textract read ₹88 as ₹8 at 99.5% confidence. Checking each row's arithmetic catches it.

**Limitations:** item names can still be misread on poor photos.

[Code](https://github.com/PranavV205/kiranaledger) · [Live app](https://main.d2djabvtfe8b0r.amplifyapp.com) · [Demo video](https://www.youtube.com/watch?v=8-5c6h1pAoA) · [Writeup](https://builder.aws.com/content/3JbJUkMmGCylKQgWUMSqk9pjfX9/textract-read-88-as-8-and-gave-it-995percent-confidence) · [Setup](https://github.com/PranavV205/kiranaledger#getting-started)

### Tiny Town

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/card-tiny-town-night.svg">
    <img src="assets/card-tiny-town-day.svg" width="600" alt="Tiny Town: Thirty residents, one replayable day.">
  </picture>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/khushi09-oss/jev-town/main/assets/tiny-town.gif" width="360" alt="Residents going about their day in Tiny Town">
</p>

**Problem:** how can you watch and inspect the choices of 30 simulated residents without paying for them again on every viewing?

**What it does:** a pixel village where each resident eats, works, sleeps, socialises or wanders. You can follow one through the day.

```mermaid
flowchart LR
  A[Needs and personality] --> B[Decision model or mock] --> C[Python world rules] --> D[Saved day] --> E[Phaser replay]
```

**Key decision:** simulate once, replay many times. Pausing or seeking makes no new model calls.

**Limitations:** the public demo replays mock decisions. Live simulation isn't available.

[Code](https://github.com/khushi09-oss/jev-town) · [Play it](https://khushi09-oss.github.io/jev-town/) · [Setup](https://github.com/khushi09-oss/jev-town#run-it-locally) · [Tests](https://github.com/khushi09-oss/jev-town#test-it)

## Technical skills

**In the projects above:** Python · TypeScript · MCP · Next.js · React · Phaser · AWS (S3, Textract, DynamoDB, Amplify)

**Also:** LangGraph · LiteLLM · embeddings · hybrid retrieval · evaluation · guardrails · FastAPI · PostgreSQL · pgvector · Redis · SQLAlchemy · Tailwind CSS · Docker · GitHub Actions · Temporal · Cloudflare Workers

I'm also building **Galilearn**, an ML study app with a concept map, lessons, quizzes and spaced reviews. It's in development.
