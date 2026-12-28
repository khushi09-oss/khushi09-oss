<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/profile-redesign/v2/hero-dark.svg">
    <img src="assets/profile-redesign/v2/hero-light.svg" width="840" alt="Khushi Sahni — I build things that think. Machine learning, software engineering and product design.">
  </picture>
</p>

I'm an ML engineer who builds complete products, from models and backend systems to the interfaces people use. Previously at **Recollia**, I led development of an AI tutor for medical exam preparation. I also teach Python to school kids.

## Featured products

<p align="center">
  <a href="https://journalcorner.me"><img src="assets/profile-redesign/v2/journal-corner-hd.webp" width="840" alt="Journal Corner — live privacy-first journal. One question a day, one more star in your sky. Preview shows three interface screens with demo data. Open the journal."></a>
</p>

<p align="center">
  <a href="https://hapaxy.amplify.app"><img src="assets/profile-redesign/v2/hapaxy-hd.webp" width="840" alt="hapaxy — live social trivia game. Ten questions a day, rare answers, better stamps. Preview shows question, answer and stamp screens with demo data. Play today's questions."></a>
</p>

<sub><a href="https://journalcorner.me">Journal Corner — open app</a> · <a href="https://hapaxy.amplify.app">hapaxy — play now</a><br>Full-size screenshots: <a href="assets/cards/journal-corner.webp">Journal Corner</a> · <a href="assets/cards/hapaxy.webp">hapaxy</a></sub>

## Engineering & experiments

<p align="center">
  <a href="https://github.com/khushi09-oss/inkfield"><img src="assets/profile-redesign/v2/inkfield-hd.webp" width="49%" alt="Inkfield — early open-source schema-driven document intelligence. FastAPI and PostgreSQL. Example invoice field extraction with demo data."></a>
  <a href="https://github.com/khushi09-oss/github-mcp"><img src="assets/profile-redesign/v2/github-mcp-hd.webp" width="49%" alt="GitHub MCP — open-source, source-grounded repository tooling. Python and MCP. Demo repository evidence."></a>
</p>
<p align="center">
  <a href="https://khushi09-oss.github.io/jev-town/?v=living-simulation-1"><img src="assets/profile-redesign/v2/tiny-town-hd.webp" width="49%" alt="Tiny Town — public demo of recorded agent simulation with Python and Phaser. Cropped high-resolution desktop screenshot from a staged mock recording."></a>
  <img src="assets/profile-redesign/v2/galilearn-hd.webp" width="49%" alt="GaliLearn — interactive ML education, in development. A screenshot of a lesson about linear models.">
</p>

<sub><a href="https://github.com/khushi09-oss/inkfield">Inkfield source</a> · <a href="https://github.com/khushi09-oss/github-mcp">GitHub MCP source</a> · <a href="https://github.com/khushi09-oss/jev-town">Tiny Town source</a> · GaliLearn (in development)</sub>

## Under the hood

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

**Intelligence** — embeddings, hybrid retrieval, evaluation, guardrails, LangGraph, LiteLLM, pgvector

**Infrastructure** — Python, FastAPI, Pydantic, SQLAlchemy, PostgreSQL, Redis, Temporal, Docker

**Interfaces** — TypeScript, JavaScript, React, Next.js, Tailwind CSS, Phaser, Node.js

**Delivery & tooling** — MCP, GitHub Actions, Cloudflare Workers, AWS Amplify, AWS

## Contribution activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="profile-3d-contrib/profile-pink-night.svg">
    <img src="profile-3d-contrib/profile-pink-day.svg" alt="GitHub contributions visualized as a 3D city of pink blocks, with activity and language totals." width="680">
  </picture>
</p>
