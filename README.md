# Tyvez Woodberry

**Supply chain operator who builds and ships software and AI agents.**

I run order operations for 30+ national accounts at The Coca-Cola Company, where I've worked for 5+ years, in SAP and Power BI every day. On my own time I build and ship software: live sites, an iOS and Android app, and a 16-agent AI system. I have an MBA, I'm self-taught as a developer, and I build with AI-assisted development (Claude Code).

[Portfolio](https://tyvezwoodberry.vercel.app) · [LinkedIn](https://www.linkedin.com/in/tyvezwoodberry)

> My code lives in private repos. This page shows what each project is and how it's built. Happy to walk through any of it live.

---

## The Empty Halls: a YouTube channel run by 16 AI agents (paused)

[![The Empty Halls](assets/emptyhalls.jpg)](https://www.youtube.com/@TheEmptyHalls)

A faceless true-crime channel run end to end by a team of 16 AI agents I built: research, scripts, fact-checks, narration, editing and posting.

- 16 Claude Code agents with set jobs: producer, researcher, scriptwriter, fact-checker, archivist, editors, judges and a final reviewer
- A local Python and ffmpeg pipeline turns official footage, court documents and maps into long videos and 9:16 Shorts
- ElevenLabs narration with automatic pronunciation, pacing and audio checks
- 20+ automatic quality checks (captions, safe areas, sound, names) before anything reaches me
- Blind AI judges score every Short, and I approve each post from a private studio page on my phone
- Posts to YouTube, TikTok, Instagram and Facebook after my approval
- Blender 3D reconstructions, with RunPod GPUs for the heavy renders

`Claude Code` `Python` `ffmpeg` `ElevenLabs` `Blender` `RunPod`

The agent files, rules and one video traced end to end: [empty-halls-agents](https://github.com/TyWood16/empty-halls-agents)

---

## Clean Cut Bookkeeping: a business run with AI agents

I run my bookkeeping business for hair stylists and barbers with a team of Claude Code agents I built, plus a small Node server that does the sending and the alerts.

- A lead agent, Nia, runs the schedule and launches the rest of the team
- Leo finds stylists who publish a business email and writes the one personal line in each first email
- Quinn reads every first email before it can go out, and code checks it again at send time
- Replies are checked in code and ping my phone, and I can hold or edit any of them before they send
- Sam writes a game plan before each sales call and reviews the recording after
- Finn tracks every dollar the business spends, and content, video and design agents handle Instagram and the site
- Daily send limits, stop and bounce handling and a pause switch are all enforced in code

`Claude Code` `Node.js` `Gmail API` `Calendly` `Instagram API`

The agent files and playbooks: [clean-cut-agents](https://github.com/TyWood16/clean-cut-agents)

---

## Trading Desk: a multi-agent research desk with hard loss limits

A Chief of Staff agent, Clara, ran a team of specialist desks: forex and futures, Kalshi prediction markets, crypto, a CFO for money and risk, and content.

- Every agent reads the same shared context and its own job description, and works from written skills
- No rule reaches real money without a replay test on real prices and fees and a pass bar written before the results
- Kill switches in code: daily stops, exposure caps, a win-rate brake and a losing-streak stop
- I decide every move to real money, every higher limit and anything public

`Claude Code` `Node.js` `Kalshi API` `backtesting`

The agent briefs, skills and what we learned: [trading-desk-agents](https://github.com/TyWood16/trading-desk-agents)

---

## Grounded Studios: app, website and backend for an Atlanta Pilates studio

**Founding Engineer, May 2026 to now.** I built and run the studio's whole technology platform.

| Member app | Website |
|---|---|
| [![Grounded Studios app](assets/grounded-app.jpg)](https://apps.apple.com/us/app/grounded-studios/id6796486554) | [![Grounded Studios ATL](assets/grounded.jpg)](https://www.groundedstudios.fit) |
| [App Store](https://apps.apple.com/us/app/grounded-studios/id6796486554) · [Google Play](https://play.google.com/store/apps/details?id=fit.groundedstudios.app) | [groundedstudios.fit](https://www.groundedstudios.fit) |

- An iOS and Android app (React Native, Expo) with 194 member accounts
- A Next.js and Supabase (Postgres) backend: about 95 API endpoints, with every table locked down by row-level security
- Square bookings synced with webhooks and a 15-minute job, so new classes are announced automatically and waitlisted members get a push alert the moment a spot opens
- Paper waivers replaced with in-app e-signatures and an iPad check-in kiosk that scans members' QR codes
- A collectible class passport with a stamp for every class attended
- A 20-page admin dashboard the owner runs from her phone
- A Shopify merch store where members earn discount codes from their stamps
- Over-the-air app updates (EAS Update). I found and fixed a hidden build fault (Windows line endings) that had silently stopped every update from reaching phones

`TypeScript` `React Native` `Expo` `Next.js` `Supabase` `Postgres` `Square API` `Shopify API` `Firebase Cloud Messaging` `Vercel`

---

## Dynasty Hub: a full platform for online college football leagues

**2025 to 2026, retired.** My most in-depth build.

[![Dynasty Hub](assets/dynastyhub.jpg)](https://dynasty-hub-farewell.vercel.app)

I built this in 2025, before AI could build a project like this from one prompt. AI helped me write code, but I planned the architecture, built it feature by feature and debugged it myself, then ran it for paying subscribers until it closed in 2026.

- 700+ routes and 76 database tables
- Real-time updates with Socket.IO, SSE and Redis
- Paid plans on Stripe with a 14-day free trial and a customer portal
- Leagues, drafts, rankings, awards, a Hall of Fame, commissioner tools and transfers
- Inbox and messaging, a notification center, push notifications, league reviews and a ban system
- Discord and Twitch stream alerts, plus an AI gameplan feature
- Staging and production environments, AI code review with CodeRabbit, and a full user guide

`Flask` `Postgres` `Redis` `Socket.IO` `Stripe`

---

## GTA Car Club

[![GTA Car Club](assets/gtacarclub.jpg)](https://gtacarclub.app)

A car club for GTA 6: a searchable database of 440+ vehicles, 3D garage showcases, an interactive map and leaderboards. [gtacarclub.app](https://gtacarclub.app)

---

## More live work

| | |
|---|---|
| [![Clean Cut Bookkeeping](assets/cleancut.jpg)](https://www.cleancutbk.com) | [![HEX REGS](assets/hexregs.jpg)](https://www.hexleagues.com) |
| **[Clean Cut Bookkeeping](https://www.cleancutbk.com):** my bookkeeping business for hair stylists and barbers. I built the site, client portal and online quotes. | **[HEX REGS](https://www.hexleagues.com):** a paid client project. The site for a 32-team Madden 27 league with a $5,000 prize: live standings, a commissioner dashboard, and new YouTube episodes found automatically. |

---

## What I work with

- **Supply chain:** SAP (P08, P40), order management, discrepancy resolution, logistics and transportation, multi-site rollouts
- **Analytics:** Power BI, SQL, Excel, Salesforce, Microsoft Copilot, Google Analytics, Vercel Analytics
- **Web and mobile:** Next.js, React, TypeScript, Tailwind, React Native, Expo
- **Data and backend:** Supabase, Postgres, Firebase (Realtime Database, Cloud Messaging), Prisma, Node.js, Python
- **AI and automation:** Claude Code, AI agents, Gmail API, Google Calendar
- **Auth, payments and infrastructure:** Clerk, Stripe, Resend, Vercel, DigitalOcean (always-on servers for my agent teams)
