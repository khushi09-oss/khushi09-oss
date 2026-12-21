<h1 align="center">Hi,
  <img src="https://cdn3.emoji.gg/emojis/2696-hellokitty-sparkle.png" width="40px" alt="Hello Kitty">
  I'm Khushi
  <img src="https://cdn3.emoji.gg/emojis/7745-moon.gif" width="40px" alt="Moon and star">
</h1>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Pixelify+Sans&weight=500&size=24&duration=2600&pause=1400&color=EDB4C4&center=true&vCenter=true&width=520&height=44&lines=ML+engineer;I+also+design+and+ship+whole+apps;Two+live+apps%3A+Journal+Corner+and+hapaxy">
    <img src="https://readme-typing-svg.demolab.com?font=Pixelify+Sans&weight=500&size=24&duration=2600&pause=1400&color=93485D&center=true&vCenter=true&width=520&height=44&lines=ML+engineer;I+also+design+and+ship+whole+apps;Two+live+apps%3A+Journal+Corner+and+hapaxy" alt="ML engineer. I also design and ship whole apps. Two live apps: Journal Corner and hapaxy.">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=khushi09-oss&hide_border=true&border_radius=15&background=2c292f&ring=edb4c4&fire=edb4c4&currStreakNum=f0ece4&sideNums=f0ece4&currStreakLabel=edb4c4&sideLabels=f0ece4&dates=beb5bf&stroke=4c454f">
    <img src="https://streak-stats.demolab.com?user=khushi09-oss&hide_border=true&border_radius=15&background=eae6dd&ring=93485d&fire=93485d&currStreakNum=292b2a&sideNums=292b2a&currStreakLabel=93485d&sideLabels=292b2a&dates=65615b&stroke=cec8bd" width="280" alt="GitHub contribution and streak statistics">
  </picture>
</p>

I build AI products across models, backend systems and interfaces. Previously a Machine Learning Engineer at Recollia, where I led development of an AI Tutor for medical exam prep. I also teach Python to school kids.

## Selected projects

<table>
<tr>
<td width="50%" valign="top">

<p align="center">
<a href="https://journalcorner.me"><img src="assets/cards/journal-corner.webp" width="70%" alt="Three Journal Corner screens: today's question in the pink notebook theme, a month of stars, and the green garden theme. Demo data."></a>
</p>

**Journal Corner** <img src="https://img.shields.io/badge/Live%20app-2f7a57?style=flat-square" alt="Live app" align="absmiddle">

A daily journal for your phone's home screen. One question a day, and every entry lights a star in that month's sky.

<p>
<a href="https://journalcorner.me"><img src="https://img.shields.io/badge/Try%20it-c2185b?style=for-the-badge" alt="Try Journal Corner"></a>
</p>

<details>
<summary>How it works</summary>

**Problem:** a journal you have to open, log into and fill with long entries is easy to stop using.

Nine themes, offline support and daily reminders.

```mermaid
flowchart LR
  A[Journal on the phone] -->|push address, time and time zone| B[Cloudflare Worker] --> C[D1]
  B -->|checks every minute| D[Web Push reminder] --> A
  A -. optional .-> E[End-to-end encrypted sync]
```

**Key decision:** entries and photos stay on the device. The server keeps only what a reminder needs. Accounts are off by default; when they're on, sync is end-to-end encrypted and the key lives in the person's own Google Drive and devices.

</details>

</td>
<td width="50%" valign="top">

<p align="center">
<a href="https://hapaxy.amplify.app"><img src="assets/cards/hapaxy.webp" width="70%" alt="Three hapaxy screens: a question with the answer quokka typed in, the reveal marking it Singular for 150 points, and the stamp moment. Demo data."></a>
</p>

**hapaxy** <img src="https://img.shields.io/badge/Live%20app-2f7a57?style=flat-square" alt="Live app" align="absmiddle">

Ten quick questions a day, plus small communities that ask each other questions. The rarer your answer, the better the stamp.

<p>
<a href="https://hapaxy.amplify.app"><img src="https://img.shields.io/badge/Try%20it-c2185b?style=for-the-badge" alt="Try hapaxy"></a>
</p>

<details>
<summary>How it works</summary>

**Problem:** daily quiz games reward the obvious answer.

Anyone can play as a guest and sign in later to keep their stamps.

```mermaid
flowchart LR
  A[Player, guest or signed in] --> B[Node server on AWS Amplify] --> C[PostgreSQL]
  B --> D[Answer matching and scoring]
```

**Key decision:** answers are matched on the server, and saves wait in line behind a Postgres advisory lock, so limits like ten questions a day hold under load. Letting saves clash and retry failed for 10 of 30 new guests on a busy computer.

</details>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<p align="center">
<a href="https://github.com/khushi09-oss/inkfield"><img src="assets/cards/inkfield.webp" width="70%" alt="Inkfield turning a document page into checked fields."></a>
</p>

**Inkfield** <img src="https://img.shields.io/badge/Open%20source%20%C2%B7%20early-2b6cb0?style=flat-square" alt="Open source · early" align="absmiddle">

Schema-driven data extraction for invoices, receipts, forms and reports. Today its API defines, checks and versions schemas.

<p>
<a href="https://github.com/khushi09-oss/inkfield"><img src="https://img.shields.io/badge/Code-93485d?style=for-the-badge&logo=github&logoColor=white" alt="Inkfield code"></a> <a href="https://github.com/khushi09-oss/inkfield#quick-start"><img src="https://img.shields.io/badge/Setup-93485d?style=for-the-badge" alt="Inkfield setup"></a> <a href="https://github.com/khushi09-oss/inkfield#tests-and-checks"><img src="https://img.shields.io/badge/Tests-93485d?style=for-the-badge" alt="Inkfield tests"></a> <a href="https://github.com/khushi09-oss/inkfield/tree/main/docs/decisions"><img src="https://img.shields.io/badge/Decisions-93485d?style=for-the-badge" alt="Inkfield decisions"></a>
</p>

<details>
<summary>How it works</summary>

**Problem:** useful data is locked in invoices, receipts, forms and reports, and tools built for one document type don't carry over to the next.

```mermaid
flowchart LR
  A[Schema or document] --> B[FastAPI] --> C[PostgreSQL]
  B --> D[Local file storage]
  B -. planned .-> E[OCR and extraction]
```

**Key decision:** describe each document type with a versioned schema instead of writing code for it. Saved versions never change.

**Limitations:** OCR, extraction, review and export aren't built. It has no login, runs locally and stores files unencrypted.

</details>

</td>
<td width="50%" valign="top">

<p align="center">
<a href="https://github.com/khushi09-oss/github-mcp"><img src="assets/cards/github-mcp.webp" width="70%" alt="GitHub MCP: repository files read from one pinned commit."></a>
</p>

**GitHub MCP** <img src="https://img.shields.io/badge/Open%20source-2b6cb0?style=flat-square" alt="Open source" align="absmiddle">

A local, read-only MCP server with fourteen tools for reading a repository, mapping Python imports and drawing diagrams.

<p>
<a href="https://github.com/khushi09-oss/github-mcp"><img src="https://img.shields.io/badge/Code-93485d?style=for-the-badge&logo=github&logoColor=white" alt="GitHub MCP code"></a> <a href="https://github.com/khushi09-oss/github-mcp#install-from-this-checkout"><img src="https://img.shields.io/badge/Setup-93485d?style=for-the-badge" alt="GitHub MCP setup"></a> <a href="https://github.com/khushi09-oss/github-mcp/tree/main/tests"><img src="https://img.shields.io/badge/Tests-93485d?style=for-the-badge" alt="GitHub MCP tests"></a>
</p>

<details>
<summary>How it works</summary>

**Problem:** an AI assistant explaining a repository can mix files from different versions of the code.

```mermaid
flowchart LR
  A[AI client] --> B[Local MCP server] --> C[GitHub API]
  B --> D[Analysis workers] --> E[Results with source links]
```

**Key decision:** reads can be pinned to one commit, so an explanation can be checked against the exact source.

**Limitations:** static analysis isn't proof of runtime behaviour. Verified on Windows with Python 3.12 only.

</details>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<p align="center">
<a href="https://khushi09-oss.github.io/jev-town/"><img src="https://raw.githubusercontent.com/khushi09-oss/jev-town/main/assets/tiny-town.gif" width="70%" alt="Residents going about their day in Tiny Town"></a>
</p>

**Tiny Town** <img src="https://img.shields.io/badge/Public%20demo-93485d?style=flat-square" alt="Public demo" align="absmiddle">

A pixel village where 30 residents eat, work, sleep, socialise or wander. You can follow one through the day.

<p>
<a href="https://github.com/khushi09-oss/jev-town"><img src="https://img.shields.io/badge/Code-93485d?style=for-the-badge&logo=github&logoColor=white" alt="Tiny Town code"></a> <a href="https://khushi09-oss.github.io/jev-town/"><img src="https://img.shields.io/badge/Play%20it-c2185b?style=for-the-badge" alt="Play Tiny Town"></a> <a href="https://github.com/khushi09-oss/jev-town#run-it-locally"><img src="https://img.shields.io/badge/Setup-93485d?style=for-the-badge" alt="Tiny Town setup"></a> <a href="https://github.com/khushi09-oss/jev-town#test-it"><img src="https://img.shields.io/badge/Tests-93485d?style=for-the-badge" alt="Tiny Town tests"></a>
</p>

<details>
<summary>How it works</summary>

**Problem:** how can you watch and inspect the choices of 30 simulated residents without paying for them again on every viewing?

```mermaid
flowchart LR
  A[Needs and personality] --> B[Decision model or mock] --> C[Python world rules] --> D[Saved day] --> E[Phaser replay]
```

**Key decision:** simulate once, replay many times. Pausing or seeking makes no new model calls.

**Limitations:** the public demo replays mock decisions. Live simulation isn't available.

</details>

</td>
<td width="50%" valign="top">

<p align="center">
<img src="assets/cards/galilearn.webp" width="70%" alt="GaliLearn's first lesson card: how many minutes a new 7 km ride will take, showing that a line through past trips is a model and the guess a prediction.">
</p>

**GaliLearn** <img src="https://img.shields.io/badge/In%20development-a15c07?style=flat-square" alt="In development" align="absmiddle">

An ML study app with a concept map, lessons, quizzes and spaced reviews.

</td>
</tr>
</table>

## Technical skills

**In the projects above**

<p>
<img src="https://img.shields.io/badge/Python-93485d?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/TypeScript-93485d?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/JavaScript-93485d?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript"> <img src="https://img.shields.io/badge/FastAPI-93485d?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"> <img src="https://img.shields.io/badge/Pydantic-93485d?style=flat-square&logo=pydantic&logoColor=white" alt="Pydantic"> <img src="https://img.shields.io/badge/SQLAlchemy-93485d?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy"> <img src="https://img.shields.io/badge/PostgreSQL-93485d?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/MCP-93485d?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP"> <img src="https://img.shields.io/badge/React-93485d?style=flat-square&logo=react&logoColor=white" alt="React"> <img src="https://img.shields.io/badge/Phaser-93485d?style=flat-square" alt="Phaser"> <img src="https://img.shields.io/badge/Node.js-93485d?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"> <img src="https://img.shields.io/badge/Cloudflare%20Workers-93485d?style=flat-square&logo=cloudflareworkers&logoColor=white" alt="Cloudflare Workers"> <img src="https://img.shields.io/badge/AWS%20Amplify-93485d?style=flat-square" alt="AWS Amplify"> <img src="https://img.shields.io/badge/GitHub%20Actions-93485d?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

**Also**

<p>
<img src="https://img.shields.io/badge/LangGraph-93485d?style=flat-square&logo=langgraph&logoColor=white" alt="LangGraph"> <img src="https://img.shields.io/badge/LiteLLM-93485d?style=flat-square" alt="LiteLLM"> <img src="https://img.shields.io/badge/pgvector-93485d?style=flat-square" alt="pgvector"> <img src="https://img.shields.io/badge/Redis-93485d?style=flat-square&logo=redis&logoColor=white" alt="Redis"> <img src="https://img.shields.io/badge/Next.js-93485d?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"> <img src="https://img.shields.io/badge/Tailwind%20CSS-93485d?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"> <img src="https://img.shields.io/badge/AWS-93485d?style=flat-square" alt="AWS"> <img src="https://img.shields.io/badge/Docker-93485d?style=flat-square&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/Temporal-93485d?style=flat-square&logo=temporal&logoColor=white" alt="Temporal">
</p>

And the ML work around them: embeddings, hybrid retrieval, evaluation and guardrails.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="profile-3d-contrib/profile-pink-night.svg">
    <img src="profile-3d-contrib/profile-pink-day.svg" width="600" alt="My GitHub contributions drawn as a 3D city of pink blocks, with totals by type and by language.">
  </picture>
</p>
