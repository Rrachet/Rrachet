# Amarnath Mishra

### Software Engineer · LLM and Agent Applications · Full-Stack

I build AI features that touch real systems: models that call tools, read live data and act inside business rules, with the auth, failure handling and tests that make them safe to ship. By day I work on LLM-driven candidate matching at Thrii. On my own I've built and launched the two products below, and I co-run [Frog Studios](https://frogstudio.onrender.com), a brand and content studio in Hyderabad.

[LinkedIn](https://in.linkedin.com/in/amarnath-mishra) · [Email](mailto:amarnathmishra5200@gmail.com) · [Tarkkash](https://www.tarkkash.com) · [ClinicIT](https://clinicit.vercel.app)

---

## Featured

### [Tarkkash](https://github.com/Rrachet/Tarkaash) · a live local-services marketplace for Hyderabad

<a href="https://www.tarkkash.com"><img src="assets/tarkkash.webp" alt="Tarkkash home page" width="100%"></a>

Customers find trusted independent providers (home bakers, tutors, beauticians, repair technicians) and send one enquiry. Tarkkash coordinates it with the provider and tracks it from request to payment.

- Three apps on one codebase: customer enquiries with live tracking, a vendor portal for orders and earnings, and an admin console for triage, approvals and analytics
- Row-level security on every Postgres table, zod-validated server actions and an append-only audit log
- An order ledger that books commission exactly once, and a boost queue that flags struggling vendors with the reason shown
- Tested with a 33-check SQL acceptance suite run as every role, plus Playwright end-to-end tests in CI

`Next.js 16` `React 19` `TypeScript` `Supabase + RLS` `Tailwind v4` `Vercel`

**[Live site](https://www.tarkkash.com)** · [Code](https://github.com/Rrachet/Tarkaash)

---

### [ClinicIT](https://github.com/Rrachet/ClinicIT) · self check-in, live queues and an AI receptionist for clinics

<a href="https://clinicit.vercel.app"><img src="assets/clinicit.webp" alt="ClinicIT home page" width="100%"></a>

Patients scan a QR code, check in on their own phone and get matched to the least busy doctor for their visit type. Their phone shows their place in the queue, an estimated wait and, when called, which room to go to.

- **AI receptionist:** patients chat in their own words and Claude books or checks them in through four strict-schema tools. The app validates every tool call with its normal rules, so the model can never do more than a patient could through the form
- Built for failure: confirmation before booking, caps on tool calls and messages, rate limiting, and a fallback to the plain form if the model is down
- 300 JUnit tests on real Postgres (including the agent against a fake Messages API), 139 Vitest tests, Playwright end to end, all in GitHub Actions
- A Python wait-time model behind FastAPI, with 38 pytest tests and data leakage checks

`Java 21` `Spring Boot 3.5` `Anthropic SDK` `Next.js 16` `PostgreSQL` `WebSocket` `Python` `FastAPI`

**[Live app](https://clinicit.vercel.app)** · [Code](https://github.com/Rrachet/ClinicIT) · [How the AI receptionist works](https://github.com/Rrachet/ClinicIT/blob/main/docs/AI_RECEPTIONIST.md)

---

## Also built

<table>
<tr>
<td width="50%" valign="top">

### [Frog Studios](https://github.com/Rrachet/FrogStudio)
<a href="https://frogstudio.onrender.com"><img src="assets/frogstudio.webp" alt="Frog Studios home page" width="100%"></a>

Agency site plus a client platform: a free Brand DNA report from a logo and company details, and private dashboards where clients track post, video and campaign performance.

`Java 21` `Spring Boot` `PostgreSQL` `JWT auth` `Render`

[Live site](https://frogstudio.onrender.com) · [Code](https://github.com/Rrachet/FrogStudio)

</td>
<td width="50%" valign="top">

### [AIBOT](https://github.com/Rrachet/AIBOT)

AI-assisted lead conversations and follow-ups. Turns a lead list into a structured pipeline from intake to AI conversation, outcome, follow-up, WhatsApp and analytics.

```text
LEAD → AGENT → CAMPAIGN → CONVERSATION
           → OUTCOME → FOLLOW-UP → ANALYTICS
```

`Next.js` `TypeScript` `Supabase` `Multi-tenant auth`

[Code](https://github.com/Rrachet/AIBOT)

</td>
</tr>
</table>

| Project | What it is | Stack |
|---|---|---|
| [LaunchPad](https://github.com/Rrachet/LaunchPad) | Full-stack platform with Google OAuth 2.0, email OTP, JWT and sessions | React, Node, Express, Prisma, PostgreSQL |
| [APIAtlas](https://github.com/Rrachet/apiatlas) | API discovery, schema validation and health checks | TypeScript |
| [AI Enhancement Tool](https://github.com/Rrachet/AI-enhancement-tool) | Prompt rewriting behind a swappable multi-provider LLM layer | Next.js, LangChain, Gemini |
| [ThriiLocal](https://github.com/Rrachet/ThriiLocal) | Hiring workflow: ticket intake, recruiter operations and SLAs | Full-stack |
| [AirCanvas](https://github.com/Rrachet/AirCanvas) | Draw in the air with hand tracking, streamed in real time | Computer vision, WebSocket |
| [Aether](https://github.com/Rrachet/Aether) | Early foundations of an LLM inference runtime: tensors, matmul, sampling | C++20 |
| [DSA-Forge](https://github.com/Rrachet/DSA-Forge) | LRU/LFU caches, rate limiting, consistent hashing, from scratch with tests | Java |
| [Loggin](https://github.com/Rrachet/Loggin) | Roles, row-level security and attendance validation | Supabase |
| [SupportHub](https://github.com/Rrachet/SupportHub) | Support ticket intake, triage and escalation | Full-stack |
| [TwoFold](https://github.com/Rrachet/TwoFold--App-for-Task-management) | Native Android task manager | Kotlin, Jetpack Compose |

## Toolkit

- **AI:** Claude API (tool use, strict schemas), LangChain, Gemini, FastAPI model serving, scikit-learn
- **Languages:** Python, Java, TypeScript, JavaScript, SQL, C++
- **Backend and web:** Spring Boot, Node.js, Express, Next.js, React, REST, WebSocket, OAuth 2.0
- **Data:** PostgreSQL, Supabase, row-level security, Prisma, Flyway
- **Testing and delivery:** pytest, JUnit, Vitest, Playwright, GitHub Actions, Docker, Vercel, AWS
