<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/profile-redesign/hero-dark.svg">
    <img src="assets/profile-redesign/hero-light.svg" width="840" alt="Khushi Sahni — From models to products. Machine learning engineer and independent product builder.">
  </picture>
</p>

I build AI products across models, backend systems and interfaces. Previously a Machine Learning Engineer at **Recollia**, where I led development of an AI tutor for medical exam preparation. I also teach Python to school kids.

## Selected work

<table width="100%">
<tr>
<td width="50%" valign="top">

<a href="https://journalcorner.me"><img src="assets/cards/journal-corner.webp" width="100%" alt="Journal Corner: a pink notebook, star calendar and green garden theme, using demo data."></a>

### Journal Corner

**Live app · Privacy-first journaling**

A journal for your phone's home screen. One question each day, one more star in your month's sky.

<sub>PWA · Cloudflare Workers · D1 · Encrypted sync</sub>

[Open app ↗](https://journalcorner.me)

</td>
<td width="50%" valign="top">

<a href="https://hapaxy.amplify.app"><img src="assets/cards/hapaxy.webp" width="100%" alt="hapaxy: a daily question, a rare-answer reveal and a collectible stamp, using demo data."></a>

### hapaxy

**Live app · Social trivia**

Ten questions a day, collectible stamps and small communities. Uncommon answers earn better rewards.

<sub>Node.js · PostgreSQL · AWS Amplify</sub>

[Play hapaxy ↗](https://hapaxy.amplify.app)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/khushi09-oss/inkfield"><img src="assets/cards/inkfield.webp" width="100%" alt="Inkfield demo: an example invoice alongside the extracted fields."></a>

### Inkfield

**Open source · Early development**

A schema-first document intelligence platform. Define what to extract, review fields from digital PDFs and export structured data.

<sub>Python · FastAPI · PostgreSQL · React</sub>

[Source ↗](https://github.com/khushi09-oss/inkfield) · [Architecture](https://github.com/khushi09-oss/inkfield/blob/main/docs/architecture/overview.md) · [Setup](https://github.com/khushi09-oss/inkfield#quick-start)

</td>
<td width="50%" valign="top">

<a href="https://github.com/khushi09-oss/github-mcp"><img src="assets/cards/github-mcp.webp" width="100%" alt="GitHub MCP example: a source-grounded response from a made-up repository."></a>

### GitHub MCP

**Open source · Developer tooling**

A local, read-only MCP server that helps assistants explore repositories using commit-pinned source evidence.

<sub>Python · MCP · Static analysis</sub>

[Source ↗](https://github.com/khushi09-oss/github-mcp) · [Client setup](https://github.com/khushi09-oss/github-mcp#connect-an-mcp-client) · [Evaluation](https://github.com/khushi09-oss/github-mcp/blob/main/docs/RELEASE.md)

</td>
</tr>
</table>

## Experiments & explorations

<table width="100%">
<tr>
<td width="50%" valign="top">

<a href="https://khushi09-oss.github.io/jev-town/?v=living-simulation-1"><img src="https://raw.githubusercontent.com/khushi09-oss/jev-town/main/frontend/browser-tests/visitors.spec.ts-snapshots/welcome-desktop-win32.png" width="100%" alt="Tiny Town screenshot showing the pixel village and welcome controls, from a staged mock recording."></a>

### Tiny Town

**Public demo · Agent simulation**

A tiny pixel village where 30 neighbors go about their days. Follow their personalities and choices through a recorded simulation.

<sub>Python · Phaser · Agent decisions</sub>

[Explore the town ↗](https://khushi09-oss.github.io/jev-town/?v=living-simulation-1) · [Source](https://github.com/khushi09-oss/jev-town)

</td>
<td width="50%" valign="top">

<img src="assets/cards/galilearn.webp" width="100%" alt="GaliLearn lesson preview explaining a linear model with an interactive prediction exercise.">

### GaliLearn

**In development · ML education**

An interactive machine learning study app with a concept map, lessons, quizzes and spaced reviews.

<sub>Learning design · Machine learning</sub>

</td>
</tr>
</table>

## Under the hood

Engineering decisions, implementation constraints and the trade-offs behind these projects.

<details>
<summary><b>Journal Corner — keeping a personal journal private</b></summary>

<p><img src="assets/profile-redesign/journal-corner-flow.svg" width="100%" alt="Device reminder settings go to a Cloudflare Worker with D1; Web Push returns a reminder. Journal contents remain on the device."></p>

**Problem:** journaling becomes harder to maintain when it requires an account or a long entry every day.

**Decision:** keep entries and photos on the device; the server stores only the data required for scheduled reminders. Accounts are off by default. Optional sync is end-to-end encrypted, with the key in the user's own Google Drive and devices.

Nine themes, offline support and daily reminders are part of the app.

[Try Journal Corner](https://journalcorner.me)

</details>

<details>
<summary><b>hapaxy — enforcing game rules under concurrent saves</b></summary>

<p><img src="assets/profile-redesign/hapaxy-flow.svg" width="100%" alt="Guest or authenticated player sends an answer to a Node.js API; the server scores it and persists it in PostgreSQL."></p>

**Problem:** daily quiz games reward the obvious answer, and concurrent requests can break daily limits if saves race.

**Decision:** answer matching and scoring run on the server. A PostgreSQL advisory lock serializes saves so daily limits remain enforced under load. An earlier retry-based approach failed for 10 of 30 new guests in a busy local test; the lock was introduced to address that issue.

Guest play is supported, with optional sign-in to keep stamps.

[Play hapaxy](https://hapaxy.amplify.app)

</details>

<details>
<summary><b>Inkfield — extracting documents without hard-coding every schema</b></summary>

<p><img src="assets/profile-redesign/inkfield-flow.svg" width="100%" alt="A digital PDF and versioned schema go through the FastAPI application and worker, then rule-based or optional AI field extraction, review and JSON export."></p>

**Decision:** describe each document type through versioned schemas rather than custom code for every format. Saved schema versions are immutable. A modular monolith separates the web app, API and document-reading worker.

**Implemented:** schema management, document upload, digital PDF reading, rule-based invoice extraction, optional Gemini gap filling (off by default), single-value corrections and JSON export.

**Limits:** no OCR for scans or photos, no line-item correction and no login. Local, unencrypted storage; use made-up documents.

[Architecture](https://github.com/khushi09-oss/inkfield/blob/main/docs/architecture/overview.md) · [Source and setup](https://github.com/khushi09-oss/inkfield)

</details>

<details>
<summary><b>GitHub MCP — making repository explanations traceable</b></summary>

<p><img src="assets/profile-redesign/github-mcp-flow.svg" width="100%" alt="An MCP client uses a local stdio server to read GitHub at a pinned commit and return evidence with source links."></p>

**Decision:** resolve a repository revision once and pin subsequent reads to it, so a source citation can be checked against the exact version. The server offers fifteen tools, optional graph analysis and focused diagrams. It does not execute or edit repository code or call an AI model.

**Evaluation:** on a small ten-question test, the assistant scored 20/20 both with and without the server. The test did not show an accuracy gain; some source citation and timing differences were observed.

**Limits:** static relationships are not proof of runtime behavior. Small offline evaluation and Windows/Python 3.12 verification are not broad compatibility guarantees.

[Source](https://github.com/khushi09-oss/github-mcp) · [Evaluation](https://github.com/khushi09-oss/github-mcp/blob/main/docs/RELEASE.md) · [Tests](https://github.com/khushi09-oss/github-mcp/tree/main/tests)

</details>

<details>
<summary><b>Tiny Town — simulate once, replay many times</b></summary>

<p><img src="assets/profile-redesign/tiny-town-flow.svg" width="100%" alt="Resident needs and personality feed a decision model or mock; Python applies world rules and saves a day for Phaser to replay."></p>

**Decision:** separate hourly decisions from deterministic world rules and browser playback. A day is 720 resident decisions (30 × 24); once recorded, pausing, seeking and replaying make no new model calls.

**Limits:** the public demo uses mock decisions and scripted route changes. Live simulation is not available, and nothing learns during a run.

[Demo](https://khushi09-oss.github.io/jev-town/?v=living-simulation-1) · [Source and local setup](https://github.com/khushi09-oss/jev-town)

</details>

## How I build

| Area | Tools & practices |
| :--- | :--- |
| **Intelligence** | Embeddings, hybrid retrieval, evaluation, guardrails, LangGraph, LiteLLM, pgvector |
| **Infrastructure** | Python, FastAPI, Pydantic, SQLAlchemy, PostgreSQL, Redis, Temporal, Docker |
| **Interfaces** | TypeScript, JavaScript, React, Next.js, Tailwind CSS, Phaser, Node.js |
| **Delivery & tooling** | MCP, GitHub Actions, Cloudflare Workers, AWS Amplify, AWS |

## Contributions

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="profile-3d-contrib/profile-pink-night.svg">
    <img src="profile-3d-contrib/profile-pink-day.svg" alt="GitHub contributions visualized as a 3D city of pink blocks, with activity and language totals." width="680">
  </picture>
</p>
