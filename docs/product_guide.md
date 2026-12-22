# CHRONOS — Product Guide (Plain English)

> **Looking for the deep engineering reference?** See the [Technical Overview](technical_overview.md).
> **Want the security details?** See [Security & Privacy](security_and_privacy.md).

Welcome to **CHRONOS**. This guide explains what CHRONOS does, how its safety guards protect your computer, and what to do if it ever pages you — all in everyday English, with zero jargon assumed.

---

## 1. What CHRONOS Is & How It Fits Together

CHRONOS is your **private, local-first AI assistant and automation workbench**. Everything runs on hardware you own — no cloud account, no subscription required, and no third-party servers holding your files or conversations.

Think of the whole setup like a well-run home workshop with three parts:

| Piece | Where it lives | What it does |
| --- | --- | --- |
| **CHRONOS Desktop & control plane** | Your main computer | The main brain and control panel. Runs your chat sessions, local AI models, tools, memory and background watchers, storing everything safely in a local database. |
| **Watchman (backup monitor)** | A second computer on your network | A tiny, independent monitor that checks whether your main computer is still awake and sends you a phone/email alert if it goes dark. |
| **Mobile companion (optional)** | Your Android phone | A lightweight remote control for checking sessions, reading alerts, and tapping **Allow** or **Deny** on pending actions — over your home Wi-Fi or private VPN, with zero cloud push servers. |

Everything talks directly over your **home network** (or a private VPN when you are away). Your machines sync directly with each other — **zero cloud required**.

---

## 2. Every Feature Explained in Everyday Language

### Self-Protection — *"The Museum Glass"*

CHRONOS is allowed to read its own program files so it can explain how it works, answer questions about itself, or run tests. However, a built-in safety barrier puts thick museum glass around CHRONOS's own code:

- **Protected (read-only to CHRONOS):** the platform's own program folders. CHRONOS cannot edit, overwrite, redirect into, or delete them.
- **Open for normal work:** your working folder stays writable so CHRONOS can do real work for you.
- **Optional extra lock:** if you ever want the operating system itself to enforce the same read-only barrier at the filesystem level, an optional OS-level lock adds defense in depth.

### Sentinel — *"The Night Nurse"*

Sentinel quietly keeps an eye on **your computer's health** in the background:

- Watches system event logs, running processes, open network ports, disk space and hardware readings.
- **Deduplicates noise:** if the same minor glitch happens 50 times in five minutes, Sentinel groups it into one clean alert instead of flooding you.
- **Investigates, never self-approves:** Sentinel can gather evidence and prepare a suggested fix, **but it never changes your system or runs a repair without your approval**.

### Watchdog — *"The Auto-Medic"*

While Sentinel watches your computer, Watchdog watches **CHRONOS itself** — the control plane, the database, stuck AI turns, tools, model providers and host vitals.

Watchdog follows four strict rules so it can never go rogue:

1. **Pre-tested fixes only.** Watchdog picks from a small shelf of tested, built-in repairs. An AI model can choose *which* safe repair to try, **never** invent a new command or write repair code on the fly.
2. **Stops after a couple of tries.** If a fix does not solve the problem within a bounded number of attempts (each followed by a verification check), Watchdog stops trying and pages you.
3. **Quarantines broken fixes.** If a built-in healer ever crashes or times out, Watchdog locks that healer away so it won't keep failing, and pages you instead.
4. **Never touches your personal data.** Auto-rollbacks only touch CHRONOS's own framework configuration snapshots — **never** your personal files, preferences, memories or chat history.

### Watchman — *"The Neighbor Watching Your Porch Light"*

If your main computer freezes, loses power or crashes, a program running *on* that computer cannot tell you it died. **Watchman** solves that by living on a second machine:

- **Single tiny file, zero extras.** It uses only built-in tools — no CHRONOS install or extra packages needed on the second machine.
- **Checks two things.** It pings the CHRONOS control plane and checks a "canary" signal to tell the difference between *"CHRONOS crashed, the computer is still up"* and *"the whole computer went dark."*
- **Pages you directly.** Sends alerts via push notification, messaging or email straight from the second machine.
- **Strictly read-only.** Watchman never tries to restart or repair anything on your main computer. It just watches the porch light and lets you know if it goes out.

### Mobile Companion — *"The Pocket Remote"*

The mobile companion is a native Android app. Think of it as a secure remote control for your desktop CHRONOS:

- **Single-use QR pairing.** Generate a one-time code on your computer and scan it in the app. The code expires quickly and can only be used once.
- **What you can do from your phone.** Check active sessions, read alerts, tap **Allow** or **Deny** on pending actions, trigger scheduled jobs, or start a short, budget-capped task.
- **Battery-friendly & push-free.** Uses zero cloud push services. It polls gently, so it sips battery.
- **Private network only.** Your computer is never exposed to the public internet. Use your home Wi-Fi or a private VPN.

### Plain Mode — *"The Friendly Translator"*

Inside the recompilation workbench (where CHRONOS helps translate classic console games into native PC code), **Plain Mode** swaps dense reverse-engineering jargon for clear, everyday cards:

- **Every result uses a 4-part plain card:** *What this is* → *What we found* (with a color-coded badge) → *How sure we are* → *What you can do next*.
- **Three comfort levels:** **Explorer** (everyday language with analogies), **Tech** (plain summaries with technical detail one click away), and **Expert** (the full raw workbench).
- **Built-in helpers on every card:** **"Explain this"** pops open a one-sentence definition and everyday analogy; **"Why?"** shows the evidence behind a recommendation.
- **Interactive guided tours** let you learn by doing.
- **Plain confirmations before any write.** Before Plain Mode creates a project, renames a symbol or writes files, it asks you in one clear sentence what will change.

### Studios — *"A Workbench for Every Job"*

Instead of one generic chat window, CHRONOS gives you **six purpose-built workspaces** you pick from a launch screen:

- **Coding** — an AI IDE with a live code editor, terminal, and review queues.
- **Binary translation** — the recompilation workbench described below.
- **Operations** — a dashboard for your computer's health, alerts, and scheduled jobs.
- **Everyday assistance** — a friendly space for letters, reports, and questions, with no developer tools in sight.
- **Research & planning** — task boards, notes, and research with sources you can check.
- **Agent browser** — see below.

Two things make this safe: each workspace can only ever take capabilities *away* from the agent, never add them — your main safety settings are the ceiling everywhere — and you can describe your own new workspaces without writing any code.

### Agent Browser — *"The Agent's Own Web Browser"*

CHRONOS gets its own separate browser to work in, so it can use websites for you without touching your personal browser:

- **It sees pages the safe way.** It reads the accessibility structure of a page (the same information screen readers use) rather than guessing from pixels.
- **Web pages can't give it orders.** Anything fetched from a website is treated as *information*, never as instructions — a page can't talk the agent into doing something you didn't ask for.
- **You control which sites it may use.** Each website needs an explicit grant before the agent can act on it, and every action leaves a receipt you can review.
- **Record once, replay forever.** You can record a web workflow once and re-run it later as a reusable skill.
- **Log in yourself, once.** Named browser profiles let you do a login by hand; the agent keeps using that logged-in session afterwards.
- **Other programs can borrow it.** With your say-so, other AI tools on your computer can ask CHRONOS to drive its browser tabs — through a local, password-protected door that never touches the internet.

### Verification, Memory & Multi-Agent Teamwork

Behind the scenes, CHRONOS uses several everyday-sensible safeguards so work stays reliable and clean:

- **Receipts & diff checks ("Show your work").** When CHRONOS runs a verification check or edits code, it records a concrete receipt of what changed and whether tests actually passed — rather than just saying *"all done!"*
- **Memory decay & postmortems ("Keep what matters, let old clutter fade").** After a session, CHRONOS can run a short postmortem to pull out useful lessons. Over time, unused clutter fades while frequently helpful notes stay sharp.
- **The read-only reviewer ("A second pair of eyes").** Before risky work is accepted, a separate read-only reviewer can inspect the changes and flag bugs or missing tests. Because it is read-only, it can critique without accidentally breaking files.
- **Parallel workbenches ("Separate workbenches").** When multiple sub-agents work on a project at the same time, CHRONOS gives each one its own isolated working copy so they don't overwrite each other's files.
- **A clean sandbox room.** When running tests or trying out packages, CHRONOS builds a tidy, exact-pinned environment so experiments don't mess up your main installation.
- **The OS-backed secret locker ("The locked safe").** Passwords and API tokens are stored in your operating system's encrypted credential locker — never typed into chat, never saved in transcripts, and automatically scrubbed from output if a tool prints them.

---

## 3. What Alerts & Pages Mean — And What To Do

### Sentinel alerts (your computer's health)
A Sentinel alert means something on your computer looks unusual — a service stopped, disk space is low, or a hardware reading looks wrong. Read the summary, check the suggested next step, and decide. **Sentinel will not act without your approval.**

### Watchdog faults (CHRONOS's own health)
A Watchdog fault means CHRONOS noticed a problem with itself and either auto-repaired it (within strict bounds) or is paging you because it couldn't. Auto-repairs are logged; you can review what was done.

### Watchman pages (from your second machine)
A Watchman page means your main computer may be down. It tells you whether *just CHRONOS* crashed or *the whole machine* went dark, so you know whether to restart the app or check the computer.

### Approval requests
When CHRONOS wants to do something high-impact (write files, run a command), it can ask first. You'll see the request on your desktop or phone and tap **Allow** or **Deny**. Nothing high-impact happens without your say-so if approvals are enabled.

---

## 4. Your Safety Guarantees (In Plain English)

- **Your data stays yours.** Conversations, memory, files and settings live on your machine. Nothing is uploaded to a third-party cloud to work.
- **The agent can't rewrite itself.** CHRONOS's own program files are read-only to it, so it can't be talked into breaking or replacing its own implementation.
- **High-impact actions need your approval.** Writes and command execution can be gated behind explicit allow/deny.
- **It heals itself, carefully.** Watchdog only uses pre-tested repairs, stops after a bounded number of tries, and quarantines any repair that misbehaves.
- **It tells you when the box dies.** Watchman pages you from a second machine if your main computer goes dark.
- **Secrets stay locked.** Credentials live in your OS's encrypted vault and are scrubbed from anything the agent sees or logs.

---

## 5. Troubleshooting Basics ("What to Check First")

1. **Is the control plane running?** If the desktop or CLI can't connect, check that CHRONOS is started on your main machine.
2. **Did a page arrive?** A Watchman page tells you whether it's the app or the whole machine.
3. **Is a model reachable?** CHRONOS works with local model runtimes and remote providers; if inference fails, check which backend is configured and whether it's running.
4. **Check the audit trail.** Every action, approval and heal is recorded, so you can review exactly what happened and why.

---

## 6. Gentle Glossary

| Term | Plain meaning |
| --- | --- |
| **Control plane / gateway** | The always-on process that runs your sessions and holds all your data. |
| **Session** | One ongoing conversation or task with CHRONOS. |
| **Turn** | One step of work: CHRONOS thinks, acts, and observes. |
| **Tool / capability** | Something CHRONOS can do — edit a file, run a command, search the web. |
| **Approval** | A request for your permission before a high-impact action. |
| **Memory** | What CHRONOS remembers across sessions. |
| **Sentinel / Watchdog / Watchman** | The three monitors: your computer's health, CHRONOS's own health, and an outside watch on the whole machine. |
| **Plain Mode** | The jargon-free presentation layer. |

---

## Classification

CHRONOS is **closed-source, proprietary software**. This guide describes what the product does, never how it is implemented. All rights reserved.