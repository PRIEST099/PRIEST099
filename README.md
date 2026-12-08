<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="Ahadi Cyizere, software engineer and founder of Pluraloop, Kigali, Rwanda" src="assets/header-dark.svg" width="100%">
</picture>

<p align="center">
  <a href="https://linkedin.com/in/cyizereahadi"><img src="https://img.shields.io/badge/LinkedIn-cyizereahadi-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:cyizereahadi@gmail.com"><img src="https://img.shields.io/badge/Email-get%20in%20touch-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://devpost.com/ahadic044"><img src="https://img.shields.io/badge/Devpost-hackathons-003E54?style=flat-square&logo=devpost&logoColor=white" alt="Devpost"></a>
</p>

I'm a software engineer in Kigali who has been building **production systems for Rwandan businesses since 2022**, alongside a degree in Electrical Power Engineering at the University of Rwanda. I founded **Pluraloop Technologies**, an ICT consultancy for local businesses, and I spend my weekends at hackathons building AI agents and MCP servers that ship with a live link, a demo video and a test suite that proves they work.

- 🏆 Solo winner, **Best Assisted Agent** at GitLab's Transcend Hackathon (783 projects)
- 🎓 Mastercard Foundation Scholar · ALX Software Engineering graduate
- 🤝 Technical Lead of the **Claude Builder Club** at the University of Rwanda (CST)
- ⚡ Working where software meets Africa's **energy and commerce** sectors

---

## 🧪 Testing & quality

I treat "it works" as a claim that needs proof. My projects ship with automated test suites, CI quality gates and results measured against a fixed test set, and several of them are testing tools in their own right.

| | |
|---|---|
| **Large automated suites** | 1,127 tests ([The Advocate](https://github.com/PRIEST099/the-advocate)), 974 ([Service Receipt](https://github.com/PRIEST099/service-receipt)), 3,300+ web tests plus XCTest unit and UI tests on iOS ([Strangers' Eyes](https://github.com/PRIEST099/strangers-eyes)) |
| **Property-based testing** | fast-check with Vitest, throwing generated inputs at business rules in both Atlassian Forge apps and in THE UNSEEN |
| **Test tools I built** | [Shakedown](https://github.com/PRIEST099/shakedown): a chaos-customer test harness for PayPal checkouts that runs in CI so a regression can't slip back in · [Countertop](https://github.com/PRIEST099/countertop): a simulator for testing MCP servers · [town-crier-fieldkit](https://github.com/PRIEST099/town-crier-fieldkit): a field test kit for real phones |
| **Accessibility testing** | [THE UNSEEN](https://github.com/PRIEST099/unseen): axe-core, Playwright and a real keyboard walk, with every finding mapped to a WCAG 2.2 criterion · [Night Shift](https://github.com/PRIEST099/night-shift) re-checks each fix before keeping it |
| **Evaluation design** | Aftermath: blind evaluation, 16 of 17 jobs exact, precision 1.0 · Strangers' Eyes: pre-registered, held-out tests on 40 frozen photos |
| **Tests upstream** | [paypal/agent-toolkit#108](https://github.com/paypal/agent-toolkit/pull/108) adds the package's first Jest tests |

**Testing tools:** Vitest · Jest · pytest · fast-check · Playwright · axe-core · XCTest · GitHub Actions · GitLab CI/CD

## 🏆 Awards

| | |
|---|---|
| 🥇 **Winner, Best Assisted Agent ($4,000)**<br>GitLab Transcend Hackathon, Oct 2026 | Solo entry **[Aftermath](https://gitlab.com/gitlab-ai-hackathon/transcend-october-2026/43287016/aftermath)**, chosen from 783 projects and 3,300+ registered developers |
| 🥉 **3rd Place**<br>Umuhinzi Digital Hackathon, hosted by Carnegie Mellon University Africa, 2026 | Team project **Imboni**: AI credit scoring from mobile-money history, and USSD micro-loans for smallholder farmers with no formal credit history |

## 💼 Experience

**Founder & Managing Director · [Pluraloop Technologies](https://pluraloop.rw)** · *Dec 2025 – present*<br>
Built the **inventory and sales system that Elogroup Rwanda's two shops and warehouse use every day**: RWF 5–8 million in daily sales across ~1,139 products, on one auditable stock ledger with confirmed transfers, missing-stock detection, split payments and a one-click daily report. It replaced a manual Excel report (and fixed the errors in it). `Next.js` `Prisma` `Auth.js` `Vitest`

**Full-Stack Engineer · Elohome Ltd** · *Feb – Sep 2026*<br>
Built **[ELOHUBS](https://elohubs.com)**, a B2B/B2C marketplace: a FastAPI + PostgreSQL backend (19 modules, 102 endpoints), a Next.js web app and an offline-first Flutter app, with Stripe, MTN Mobile Money and Airtel Money payments, Docker and GitHub Actions CI. `FastAPI` `PostgreSQL` `Next.js` `Flutter`

**Electrical Power Engineering Intern · EDCL (REG), Distribution & Access** · *Sep – Nov 2026*<br>
Applied the REG Reticulation Standards in the field: as-built verification of an MV hospital supply, LV measurements at the new Kigali airport site, transformer upgrade and siting assessments, and MV design reviews from KMZ/GIS files.

**Technical Lead · Claude Builder Club, University of Rwanda (CST)** · *Jan 2025 – present*<br>
Lead a student club in Anthropic's Claude Campus Program. Organised the Anthropic-sponsored **"Build for Impact" hackathon for 350+ students**, and wrote the tutorials members use to build their first AI apps.

**Software Developer & UI/UX Designer · CP Lab Ltd** (now Capitalist Supply and Logistics) · *Aug 2022 – Jun 2023*<br>
Helped build a production cross-border trade platform connecting Chinese manufacturers with Rwandan businesses, and designed its prototypes.

## ⭐ Featured hackathon projects

<table>
<tr>
<td colspan="2" valign="top">

### 🛡️ [Aftermath](https://gitlab.com/gitlab-ai-hackathon/transcend-october-2026/43287016/aftermath) &nbsp;·&nbsp; 🥇 Winner, GitLab Transcend
When an npm package is hijacked, Aftermath answers **"did it already run in our CI?"** A plain-Python tracer reads each past job's lockfile, CI config and log; AI agents handle only what code can't see and must quote evidence; three human approval gates; then CI rotates only the exposed Google Cloud keys. **Blind evaluation: 16 of 17 jobs exact, precision 1.0.**

`GitLab Duo Agent Platform` `Python` `GitLab CI/CD` `Google Cloud` · 112 unit tests

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⚖️ [The Advocate](https://github.com/PRIEST099/the-advocate)
Before an insurance claim is declined, it builds the **customer's side of the case** from the policy wording they actually agreed to. Jira won't let the decline go out until every argument has an answer.

`Atlassian Forge` `Rovo agent` `Forge SQL` `TypeScript`
<br>**1,127 tests** · in production · Codegeist 2026

</td>
<td width="50%" valign="top">

### 🧾 [Service Receipt](https://github.com/PRIEST099/service-receipt)
Checks **every line of a vendor invoice** against the work actually logged in Jira. Undisputed lines are paid the same day; Jira blocks a short-pay while either side still owes an answer.

`Atlassian Forge` `Rovo agent + MCP` `Jira workflows` `TypeScript`
<br>**974 tests** · in production · Codegeist 2026

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 👁️ [Strangers' Eyes](https://github.com/PRIEST099/strangers-eyes)
See your photo **the way a stalker's AI would**, before you post it. A cloud model plays the attacker; your device holds the answers and masks what gave you away.

`Firebase AI Logic` `Gemini + Gemini Nano` `React PWA` `SwiftUI`
<br>[**Live app**](https://strangers-eyes.web.app) · [**Demo video**](https://youtu.be/-8bMwXZ4rpk) · 3,300+ tests

</td>
<td width="50%" valign="top">

### 💸 [Shakedown](https://github.com/PRIEST099/shakedown)
"Chaos customers" for **PayPal checkouts**: double-clicks, webhook replays, declined payments and refund tests hit a sandbox checkout, then a receipt for every dollar that would have leaked.

`PayPal APIs` `Claude API` `CLI on npm` `TypeScript`
<br>[**Live**](https://shakedown-web.onrender.com) · [**Demo video**](https://youtu.be/vqd__IF8lV0) · [`@shakedown-dev/cli`](https://www.npmjs.com/package/@shakedown-dev/cli)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🌙 [Once Upon Tonight](https://github.com/PRIEST099/once-upon-tonight)
An **Alexa+ add-on (MCP server)** that turns a child's day into tonight's bedtime story: written, illustrated, narrated with read-along, choose-your-path.

`MCP Apps` `Amazon Bedrock` `Amazon Polly` `TypeScript`
<br>[**Demo video**](https://youtu.be/9wnNlLf7Hhw) · tested on [Countertop](https://github.com/PRIEST099/countertop), my open-source simulator

</td>
<td width="50%" valign="top">

### 👻 [THE UNSEEN](https://github.com/PRIEST099/unseen) + [Night Shift](https://github.com/PRIEST099/night-shift)
A **haunted accessibility auditor**: walk a page the way a screen-reader user does. Night Shift is a crew of four Kiro agents that patrol sites overnight and return verified fixes.

`Kiro` `MCP server` `axe-core` `Chromium a11y tree`
<br>[**Try it**](https://priest099.github.io/unseen/) · [**Demo video**](https://youtu.be/eo66tzPamDY) · Kiroween 2026

</td>
</tr>
</table>

<details>
<summary><b>More projects</b></summary>
<br>

| Project | What it is |
|---|---|
| [Rosette](https://developers.reddit.com/apps/rosette-gears) | A daily drawing puzzle on Reddit: every player's lines join one shared doily (Devvit, React, Canvas) · [video](https://youtu.be/TLs8z9VaHC0) |
| [Chalk](https://github.com/PRIEST099/chalk) | A teaching board that draws itself while you talk, with a webcam hand cursor · [live](https://chalk-ebon.vercel.app) |
| [Countertop](https://github.com/PRIEST099/countertop) | Open-source, voice-first smart-display simulator for testing MCP servers the way Alexa+ uses them |
| [HireSense AI](https://github.com/PRIEST099/HireSense) | AI screening that scores and ranks applicants while humans make the final call · [live](https://hire-sense-omega.vercel.app) |
| [Amateka y'u Rwanda](https://amateka-rwanda.vercel.app) | A walkable 3D museum of Rwanda's history, one room per era (Three.js) |

</details>

## 🌍 Open source

- [paypal/agent-toolkit#108](https://github.com/paypal/agent-toolkit/pull/108): sends an idempotency key per call for orders, captures and refunds (fixes #98) and adds the package's first tests. *Open.*
- [Countertop](https://github.com/PRIEST099/countertop), [THE UNSEEN](https://github.com/PRIEST099/unseen), [Night Shift](https://github.com/PRIEST099/night-shift), [Shakedown](https://github.com/PRIEST099/shakedown) and [Chalk](https://github.com/PRIEST099/chalk) are all open source.

## 🧰 Tools I use

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,python,c,dart,kotlin,html,css&perline=14" alt="Languages"><br>
  <img src="https://skillicons.dev/icons?i=nextjs,react,nodejs,express,fastapi,flask,flutter,prisma,tailwind&perline=14" alt="Frameworks"><br>
  <img src="https://skillicons.dev/icons?i=docker,githubactions,gitlab,gcp,aws,firebase,vercel,cloudflare,supabase,postgres,sqlite,linux,figma&perline=14" alt="Platforms">
</p>

**AI & APIs:** Claude API, GitLab Duo Agent Platform, Gemini (Firebase AI Logic), OpenAI API, Model Context Protocol, Atlassian Forge & Rovo, WhatsApp Cloud API, Stripe, MTN MoMo, Airtel Money<br>
**Data & design:** D3.js, Recharts, Mapbox GL JS, Figma, Adobe XD · demo videos made in code with Remotion<br>
**Power engineering:** REG Reticulation Standards, MV/LV distribution networks, KMZ/GIS network designs

<details>
<summary><b>Where I started</b></summary>
<br>

At ALX I learned the fundamentals by rebuilding them: a [Unix shell](https://github.com/PRIEST099/simple_shell_test), [`printf`](https://github.com/PRIEST099/printf), a [Monty bytecode interpreter](https://github.com/PRIEST099/monty), [sorting algorithms](https://github.com/PRIEST099/sorting_algorithms) and [binary trees](https://github.com/PRIEST099/binary_trees) in C, then an [AirBnB clone](https://github.com/PRIEST099/AirBnB_clone), [backend](https://github.com/PRIEST099/alx-backend) and [DevOps](https://github.com/PRIEST099/alx-system_engineering-devops) work in Python and JavaScript.

</details>

<p align="center"><sub>Built in Kigali 🇷🇼 · Kinyarwanda · English · French</sub></p>
