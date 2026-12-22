# CHRONOS — Security & Privacy

> **Scope.** This document describes CHRONOS's security posture and privacy guarantees at the level of *what is protected and why*. It intentionally omits implementation details, configuration values, and any information that could be used to weaken or bypass the platform's defenses. CHRONOS is closed-source, proprietary software.

---

## 1. The Local-First Guarantee

CHRONOS is built on a hard local-first constraint: **state, retrieval, embeddings, voice and execution run on the operator's machine.**

- All conversation history, durable memory, embeddings, run checkpoints, schedules and task state persist in **transactional stores on your machine**.
- There is **no external cloud database** and **no telemetry pipeline** carrying workspace content off-box.
- Remote inference is an **optional, explicitly configured capability** — never a dependency. The platform is fully functional with inference running entirely on local hardware.

This makes CHRONOS a natural fit for privacy-sensitive, regulated and air-gapped environments where cloud agent platforms structurally cannot go.

---

## 2. Defense in Depth

CHRONOS enforces layered defenses across filesystem access, shell execution, secrets, network egress and operator approvals.

### 2.1 Workspace containment
File capabilities operate inside an **enforced path sandbox** anchored to the operator's chosen project root. All file traversal is confined to that root **structurally**, not by string heuristics, so path-traversal and symlink-escape attempts are rejected rather than parsed around.

### 2.2 Command execution policy
Command execution sits behind an **explicit policy layer** that evaluates commands before execution, blocks destructive patterns, and enforces permission tiers. Critical system processes are protected against agent-initiated termination.

### 2.3 Declared permission tiers
Every capability is classified by consequence level — **read, write, execute** — with the highest tier governed by explicit configuration. Classification is a property of the capability declaration, not an inference made at call time, so the boundary cannot be argued away at runtime.

### 2.4 Self-protection
The platform's **own program files are read-only to the agent by default**. CHRONOS can read its implementation to explain itself or run tests, but cannot edit, overwrite, redirect into or delete its own source. An **optional OS-level lock** adds filesystem-enforced defense in depth on top of the code-level guard.

### 2.5 Bounded blast radius
Permission tiers, iteration caps, per-operation timeouts, wall-clock turn budgets and delegation-depth limits are **enforced in the execution engine itself**, so they hold regardless of what the model attempts. An agent that runs indefinitely is treated as a failure state, not a feature.

---

## 3. Secrets Handling

- Credentials live in the **operating system's encrypted vault** (platform-native secure storage), never in chat arguments, transcripts or configuration files in the clear.
- Secrets are **never exposed to the model**: they are injected into child commands at execution time and are not part of model context.
- Tool output passes through **automatic redaction**, so a credential that a tool happens to print is scrubbed before it reaches the transcript or logs.
- **Every secret access is audit-logged**, giving a complete accountability trail.

---

## 4. Network Posture

- **Loopback confinement.** The control plane, workspace service, and the local tool-server endpoint that lets external agents drive the agent browser all bind to the local machine only and are not network-reachable by default. Access is gated by a shared secret enforced on every request and compared in constant time to resist timing side channels.
- **Origin allowlisting.** Browser-facing origins are strictly allowlisted to local application contexts, so a remote or arbitrary web page cannot drive the local control surface even while you browse.
- **Egress protection.** Web-retrieval capabilities guard against requests being redirected to private or loopback addresses, limiting server-side request forgery.
- **Private-network operation.** The mobile companion and second-host monitor operate over the home network or a private VPN; the primary host is never exposed to the public internet.

---

## 5. Injection Resistance

Tool output — from retrieved files, fetched pages or command results — passes through a **sanitization stage before entering model context**, limiting indirect prompt-injection and control-character abuse. The agent browser adds a dedicated firewall: all fetched web content is wrapped as untrusted *data* that can never be interpreted as instructions, and every site the agent acts on requires an explicit per-domain capability grant with a durable receipt. High-consequence operations still surface for explicit human approval, so a successfully injected instruction cannot silently trigger a write or execute action when approvals are enabled.

---

## 6. Process Isolation

Speech recognition, native execution, terminal sessions and browser automation run in **separate worker or pseudo-terminal contexts**, so the failure of one capability degrades a single feature instead of terminating the platform. This isolation also contains the blast radius of a misbehaving tool.

---

## 7. Auditable by Construction

Orchestration decisions, tool invocations, delegations, compactions, approvals, secret accesses and self-heals all emit **structured records carrying trace, session and turn correlation identifiers**. What the agent did — and why it stopped — is reconstructable after the fact without runtime instrumentation. Deterministic replay lets an operator reconstruct exact past runs from persisted state for audit, debugging or training, without re-running inference.

---

## 8. Self-Healing Within Strict Bounds

The platform's self-healing (Watchdog) is itself governed by safety rules:

- It invokes only **deterministic, pre-tested healers** — it can choose *which* safe repair to try, never invent a new command or write repair code on the fly.
- Healing is **capped at a bounded number of attempts**, each followed by mandatory verification.
- Any healer that misbehaves is **auto-quarantined** rather than retried.
- Self-healing **never touches operator data** — rollbacks are confined to the platform's own framework configuration snapshots.

The host monitor (Sentinel) likewise **investigates and suggests but never acts without explicit operator approval**.

---

## 9. Testable Without Exposure

The verification suite operates **hermetically with deterministic scripted backends**, exercising routing, handoff, error and budget behaviour without outbound network calls or live credentials. The platform can be validated end-to-end without exposing real secrets or real workspaces.

---

## 10. Classification

CHRONOS is **closed-source, proprietary software**. This document describes the security posture and privacy guarantees, never the implementation. Reproduction, reverse engineering, decompilation, or derivation of implementation details from this document or from distributed binaries is prohibited. All rights reserved.