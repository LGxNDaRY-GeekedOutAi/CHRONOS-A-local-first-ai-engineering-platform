# CHRONOS — The Studio OS

*What the task-specific workspaces are, how they stay safe, and how they compose.*

---

## 1. Why Studios Instead of One Generic Chat

A single chat window forces every task to share one tool set, one prompt, and one context. That works for demos and fails for real work: a coding session does not need shell-level operations exposed while you draft a letter, and a research session does not need a binary-translation workbench in scope.

CHRONOS therefore organizes work into **Studios** — task-specific workspaces that each bundle a focused tool set, working directives, and a purpose-built interface. Six Studios ship with the platform:

| Studio | Purpose | Representative capabilities |
| --- | --- | --- |
| **Coding** | An AI IDE for real engineering work | Live code editor with streaming edits, embedded terminal, patch review queues, structural code indexing, parallel isolated workbenches, verification receipts |
| **Binary translation** | The recompilation workbench | Multi-console lift-and-rebuild pipeline, shared intermediate representation, proven-by-recompilation output, detective toolkit (compiler fingerprinting, jump tables, vtables) |
| **Operations** | Computer and platform health | Live telemetry dashboards, alert queues, scheduled jobs, approval queue, GPU workload visibility |
| **Everyday assistance** | Non-technical daily work | Document canvas, knowledge shelf, voice conversation, plain-language mode — with no developer tooling in scope |
| **Research & planning** | Grounded knowledge work | Task boards, research runs with inline citations, source notebooks that link claims back to their origins |
| **Agent browser** | The agent's own web browser | Isolated browsing, accessibility-first grounding, workflow skills, persistent profiles, local tool-server bridge |

## 2. The Safety Model: Narrowing, Never Widening

The single most important design rule of the Studio OS is that **a Studio can only subtract capabilities, never add them**:

- The operator's configured tool policy is the **ceiling**. Every Studio profile is computed as an intersection with that ceiling.
- If a permission is withheld at the host level, no Studio, no prompt, and no model can grant it.
- Each Studio injects **focused working directives** — task framing that keeps the agent on-task — without touching the permission model.

This makes Studios safe to compose and safe to extend: a user-declared Studio can never become a privilege-escalation path.

## 3. Mission Launcher & Intent Routing

The **mission launcher** is the entry point: a keyboard-driven launch screen that lists the available Studios, routes natural-language intent to the most plausible one deterministically, and supports **one-click cross-studio handoffs** — for example, sending an operations alert into a coding session with full context, or dispatching a kanban card from research into the coding workspace.

Handoffs carry context, not just text: the receiving Studio sees the originating task, its artifacts, and its verification state, so work continues instead of restarting.

## 4. Custom Studios Without Code Changes

New workspaces can be declared as **user-defined manifests** and are discovered at runtime. A custom Studio declares its name, presentation, and (optionally) a narrowed capability set — again, only ever a subset of the host ceiling. This lets teams encode their own recurring workflows — incident response, content pipelines, lab procedures — as first-class workspaces without touching the engine.

## 5. Persistence & Live Reconfiguration

Studio selection and every workspace preference persist durably and **replay on startup**, so the environment you configured is the environment that returns after a restart. Changes made in one session apply to the running system immediately, without dropping active sessions.

---

*See also: [Agent Browser & Local Tool Bridge](agent_browser.md) · [Technical Overview](technical_overview.md) · [Product Guide](product_guide.md)*