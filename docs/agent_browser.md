# CHRONOS — The Agent Browser & Local Tool Bridge

*How CHRONOS uses the web safely, and how other local agents can borrow that capability.*

---

## 1. Why the Agent Gets Its Own Browser

Letting an agent drive your personal browser means your logged-in sessions, cookies, and extensions are in scope for every automated action — and every page the agent visits can try to talk it into things you never asked for. CHRONOS instead gives the agent an **isolated browser of its own**, with its own session partitions, its own permission model, and its own audit trail. Your personal browser is never in scope.

## 2. Grounding: Seeing Pages the Safe Way

The agent reads pages **accessibility-first**: it works from the accessibility structure of a page — the same semantic information screen readers use — with a strict fallback chain (semantic references, then structural selectors, then coordinates only as a last resort). This is more reliable than pixel-guessing, cheaper in tokens, and independent of visual layout changes.

## 3. The Injection Firewall

Web pages are untrusted input. CHRONOS wraps **all fetched web content as data that can never be interpreted as instructions**:

- Retrieved page text, console output, and network responses are enclosed in an explicit untrusted-content envelope before entering model context.
- A page cannot promote itself into a system instruction, no matter what it says.
- High-consequence actions still require explicit human approval, so even a successfully "read" injection cannot silently trigger a write or execute.

## 4. Per-Domain Capability Grants & Action Receipts

- **Grants.** Each website requires an explicit capability grant before the agent may act on it. Grants are per-domain, revocable, and audited.
- **Receipts.** Every browser action leaves a durable receipt — what was done, on which tab, grounded how, and what the policy decision was. You can reconstruct exactly what the agent did on the web after the fact.

## 5. Workflow Skills: Record Once, Replay Forever

Repetitive web tasks can be **recorded as workflow skills**: a sequence of grounded steps with parameterized inputs, stored locally, and re-runnable on demand. Skills inherit the same grants, firewall, and receipt discipline as interactive sessions.

## 6. Persistent Profiles & Human Login Handoff

Named browser profiles (for example, a work profile and a personal one) persist across sessions. When a site requires a login, **you perform the login by hand once** — the agent waits for you — and then continues using the authenticated session. Credentials are never typed by the agent, and the human handoff is an explicit, visible step.

## 7. Smart Waits & DevTools Capture

Instead of fixed sleeps, the agent uses **smart waits** (for a specific element, for network quiet, for a URL change) and can capture **console logs and network activity** for debugging and verification. This makes multi-step flows on slow or dynamic sites reliable rather than flaky.

## 8. The Local Tool Bridge: Serving Browser Tabs to Other Agents

The browser workspace also exposes a **local tool-server endpoint** over a standard open protocol, so external coding agents on your machine — IDE assistants, terminal agents, automation tools — can drive the agent browser's authenticated tabs directly:

- **Local only.** The endpoint binds to the loopback interface and is not network-reachable.
- **Token-authenticated.** Every request carries a shared secret, compared in constant time to resist timing side channels.
- **Same discipline.** Bridged actions pass through the same domain grants, injection firewall, approvals, and receipts as native actions.

This turns CHRONOS's browser into shared local infrastructure: one authenticated, audited browser that every agent on the machine can use safely, instead of every tool shipping its own unaudited automation.

---

*See also: [Studios](studios.md) · [Security & Privacy](security_and_privacy.md) · [Use Cases](use_cases.md)*