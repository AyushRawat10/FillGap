# FillGap 🎯
 
**Fill the gap between your resume and your dream job.**
 
FillGap is an AI-powered interview preparation platform. Paste a job description, upload your resume (or just write a quick self-description), and get back a full interview prep report in about 30 seconds — a match score, likely technical and behavioral questions, a skill gap analysis, and a personalized day-by-day learning roadmap.
 
Built solo, end to end: backend architecture, auth security, AI integration, and every pixel of the UI.
 
🔗 **Live demo:** [https://fill-gap.vercel.app]
📐 **Architecture docs:** [ARCHITECTURE.md](./ARCHITECTURE.md)
 
---
 
## Features
 
- 📄 Upload a resume (PDF) or write a self-description — either works, both is better
- 🎯 AI-generated match score against the job description, with a clear explanation
- 💬 Tailored technical and behavioral interview questions with model answers
- 📊 Skill gap analysis with severity ratings (high/medium/low)
- 🗺️ A day-by-day learning roadmap, with a clickable progress tracker
- 🔐 Secure auth — JWT with HTTP-only cookies, email verification, password reset
- 📁 Report history — view and revisit past reports anytime
---
 
## Tech Stack
 
| Layer | Tech |
|---|---|
| Frontend | React (Vite), React Router, plain CSS (custom "Crimson Noir" design system) |
| Backend | Node.js, Express |
| Database | MongoDB (Atlas), Mongoose |
| AI | Google Gemini (GenAI Interactions API), structured JSON output validated with Zod |
| Auth | JWT (access + refresh), HTTP-only cookies, server-side token revocation |
| Email | Brevo Transactional Email API |
| Hosting | Vercel (frontend) + Render (backend) |
 
Full schema definitions, API reference, and detailed flow diagrams live in [ARCHITECTURE.md](./ARCHITECTURE.md).
 
---
 
## The Journey — What I Actually Ran Into
 
I wanted this section to be honest, not just a feature list. Building and deploying FillGap solo meant running into a lot of real, sometimes dumb, sometimes genuinely tricky problems. Here's the log of what actually happened.

---
 
### The AI integration was a moving target
 
I started building against `gemini-2.5-flash` — and mid-project, Google deprecated it for new API keys. My server just started 404ing with "this model is no longer available." Swapped to `gemini-3.5-flash` and moved on, but it was a good early lesson: pin your assumptions loosely when you're depending on a third-party API that's actively evolving underneath you.
 
I also hit the classic "client initialized before env vars loaded" bug — I was creating my `GoogleGenAI` client at the top of my service file, at module-import time, before `dotenv` had actually loaded `.env`. The fix was lazy-initializing the client inside the function that uses it, instead of at module scope. Small fix, but it took a confusing stack trace pointing at Google's auth library (not my code) to figure out what was actually happening.
 
Later, Gemini's free-tier rate limit (5 requests/minute) started throwing 429s while I was testing. Instead of letting that crash the request with a raw SDK error, I caught it specifically and turned it into a friendly "our AI model is currently busy, try again in a moment" message on the frontend.
 
---

### A silent `res.status()` bug cost me an afternoon
 
Early on, my report generation endpoint would just... hang. Forever. No error, no response, Postman spinning endlessly. Turned out I'd written:
```javascript
res.status(201, new ApiResponse(...))
```
`res.status()` only takes the status code — it doesn't send anything. I needed `.status(201).json(...)`. The scary part wasn't the bug itself, it was that nothing threw an error; the request handler just quietly finished without ever closing the HTTP response.

---
 
### Field names have to match. Every time. Everywhere.
 
A recurring theme: I'd generate structured data from Gemini using keys like `technicalQuestions`, `skillGaps`, but my Mongoose schema had `technicalQuestion` (singular) and `skillGap`. Since Mongoose silently drops any field not defined in the schema (rather than erroring), my reports were saving with empty arrays for entire sections — no error anywhere, just missing data. Same thing happened between my frontend and backend function parameter names during the password reset flow (`token` vs `resetPasswordVerificationId`) — a naming mismatch, no crash, just silently broken behavior. The lesson stuck: **naming inconsistencies don't throw errors, they just quietly drop your data.**

---
 
### Frontend routes ≠ backend API paths
 
I copy-pasted my backend route structure into my React Router routes more than once — defining a page at `/api/v1/auth/login` instead of just `/login`. React Router doesn't error on this either; it just renders a blank screen because nothing matches. Took a few rounds of "why is my dashboard a black screen" before I connected the dots each time.

---
 
### Deployment broke almost everything that worked locally
 
This was the real gauntlet. Locally, everything worked. The moment I deployed to Vercel + Render:
 
- **Cookies stopped working.** Frontend and backend on different domains meant my auth cookies needed `SameSite=None; Secure` to even be considered cross-site — and even then, Chrome's third-party cookie blocking killed it anyway. I ended up routing all `/api/*` calls through a Vercel rewrite proxy, so from the browser's perspective, every request looks same-origin. No custom domain purchase needed, just a `vercel.json` config.
- **Reloading any page threw a 404.** Since it's a single-page app, reloading on `/dashboard` had Vercel's server looking for a literal file at that path — which doesn't exist. Fixed with a catch-all rewrite serving `index.html` for any path, letting React Router take over client-side.
- **Email sending timed out.** SMTP (via Nodemailer) worked perfectly on my machine, then reliably threw `ETIMEDOUT` on Render. Turns out PaaS free tiers commonly block or throttle outbound SMTP ports, credentials or not. Switched to Brevo's HTTP API instead — plain HTTPS, same as any other API call, and the problem disappeared entirely.
- **Environment variables weren't applying.** Vercel doesn't auto-rebuild when you change an env var in the dashboard — I had to learn that the hard way after wondering why my updated `VITE_API_URL` wasn't taking effect. A manual redeploy fixed it (Render, by contrast, does auto-redeploy on env var changes).

---

### What I'd tell someone starting a similar project
 
- Log the *shape* of your data at every boundary (API response → hook → component) — most of my worst bugs were silent mismatches, not crashes.
- Don't assume `localhost` behavior predicts deployed behavior for anything involving cookies, cross-origin requests, or outbound network ports.
- When a third-party API changes on you mid-project (deprecated models, changed SDKs), that's normal, not a sign you did something wrong.
- A working demo and a *secure* demo are different bars — token revocation, `httpOnly` cookies, and ownership checks on every resource aren't optional extras, they're the actual point of building auth at all.