<div align="center">

# ⧗ CHRONOS

**A closed-source, local-first autonomous AI engineering & desktop orchestration platform.**

*Plans multi-step engineering work · edits live code · runs and verifies what it built · remembers what it learned across sessions · resumes cleanly after a crash — entirely on your own hardware.*

> **⚠ PROPRIETARY / CLOSED SOURCE.** CHRONOS is closed-source, proprietary software. All source code, algorithms, orchestration heuristics, prompt and persona materials, model-routing logic, retrieval-ranking strategy, verification tooling, and configuration assets are the confidential intellectual property of the project owner. This repository is provided for reference and grants no license to the underlying implementation.

</div>

---

## Executive Summary

CHRONOS is a **persistent, self-directed technical collaborator** that runs entirely on the operator's own hardware. It is not a chat assistant with a code window attached — it is an **execution platform with an agent in the middle of it**. Hand it an engineering objective and it will decompose the objective, gather context, apply real edits, execute the result, inspect what actually happened, correct itself, and keep going across many bounded work segments until the objective is met — or until it can state precisely which quality gate it could not clear, and why.

The platform is built on four convictions that together form its durable advantage:

| Conviction | What it means in practice |
| --- | --- |
| **Autonomy must be bounded, not unlimited** | Every action runs inside iteration caps, per-operation timeouts and wall-clock turn budgets. |
| **Memory is a substrate, not a feature** | Transcripts, compressed context, durable facts, archival search and crash-recovery state form a layered persistence stack. |
| **Verification is part of generation** | A claim is not complete when the model asserts it — it is complete when it has been exercised against reality through defined gates. |
| **Local-first is a hard constraint** | State, retrieval, embeddings, voice and execution run on your machine. Remote inference is optional, never a dependency. |

A dedicated local GPU compute service extends the platform from source code to **compiled machine code**: code and text fingerprinting, a private embedding model behind memory search, a compiler-idiom classifier, and a multi-console translation factory whose output correctness is *proven by recompilation rather than asserted*.

**Why it matters commercially:** CHRONOS addresses the reliability gap in autonomous AI agents — the reason most agent deployments stall at demos — by making verification, bounded autonomy and crash-consistent recovery first-class architectural properties. Because everything runs on the operator's hardware, it is naturally suited to privacy-sensitive, regulated and air-gapped environments where cloud agent platforms cannot go.

---

## 1. What CHRONOS Is

CHRONOS is a **persistent, self-directed technical collaborator** that runs entirely on the operator's own hardware.

It is built around the four convictions above. A newer capability layer extends that reach from source code to compiled machine code. A dedicated GPU compute service runs locally and always-on, taking on fingerprinting of code and text, running the private embedding model behind memory search, and hosting the classifier for compiler idioms. On top of that service sits a multi-console translation factory — interpreters for the classic consoles, a shared intermediate representation, and output whose correctness is proven by recompilation rather than asserted — plus a detective toolkit for reading artifacts CHRONOS did not author: compiler fingerprinting, jump-table resolution, and vtable scanning.

None of it changes the contract above. Every translation, every identity claim and every inference still has to be exercised against reality through a gate before it counts, and none of the work ever leaves the machine.

---

## 2. What CHRONOS Can Do

### 2.1 Run long, autonomous engineering sessions
- **Plan → act → observe → decide** loops under hard iteration, timeout and wall-clock bounds.
- **Multi-segment continuation** — when a segment ends on a budget rather than on completion, the engine autonomously opens the next segment against the same persisted state and continues. This yields coherent multi-hour sessions without weakening any safety bound, because each segment stays independently bounded, checkpointed and cancellable.
- **Stall-loop prevention** — detects repetitive tool-call patterns, near-identical consecutive responses, provider streams that stop producing output, and delegation cycles that fail to advance state. Each maps to a distinct named terminal condition, so *why the work stopped* is always knowable after the fact.
- **Graceful recovery** — run state, segment boundaries and turn authority persist transactionally, so a run interrupted by cancellation, process termination or system crash resumes from a deterministic checkpoint rather than from the beginning or from a half-written state.
- **Mid-run cancellation** honored at execution checkpoints, not merely between turns.
- **Liveness and streaming progress** — in-flight activity is visible as it happens, not only at completion.

### 2.2 Delegate bounded sub-work
- Spawns isolated child runs, each with its own queryable transcript, restricted capability allowlist, own system framing and own budget.
- Delegation depth is finite and enforced structurally: children at maximum depth are simply never granted the ability to delegate further, so delegation trees always terminate.
- Every delegation lands in a durable parent→child ledger recording budget consumed and final outcome.

### 2.3 Edit your workspace live — without wrecking it
- Live structural view of the active project, streamed to the interface as it changes.
- Real-time streaming of edits into an embedded code editor — continuous visibility rather than a post-hoc diff.
- Changes applied as targeted, validated patches wherever possible, preserving your authored content, unsaved buffers and editor undo history.
- Atomic writes, so an interrupted edit cannot leave a truncated file.
- Embedded interactive terminal — a real pseudo-terminal session synchronised to the active workspace root, so you can run builds and probe state in the same context the agent occupies.
- Exactly one project root is active at a time, chosen by you and persisted; all file traversal is confined to it structurally, not by string heuristics.
- High-consequence operations surface for explicit approval. Human-in-the-loop authority is retained throughout.

### 2.4 Remember across sessions
- Durable, append-only session transcripts that survive process exit and remain the authoritative record.
- Automatic context compaction past a high-water mark into a dense structured synopsis — while the summarised turns are preserved and remain searchable, never deleted.
- Scoped long-term memory for facts and learnings that outlive any single session, deduplicated at write time by semantic similarity so the store converges instead of accumulating near-duplicates.
- **Hybrid recall** — lexical full-text ranking fused with vector-similarity ranking into a single relevance order, so a session from months ago surfaces from either an exact token or a conceptual paraphrase. Fusion depth and candidate breadth are operator-tunable.
- **Safe degradation** — if the embedding backend is unreachable, writes fall back to lexical-only indexing without error, and a background reconciliation pass backfills the semantic gap automatically once the backend returns. An agent turn never fails because an embedding service is down.

### 2.5 Talk to it, and listen back
- Fully local speech input: energy-plus-model voice-activity gating, streaming recognition in an isolated worker process with quantised inference, and model pre-warming so the first interaction is never the slow one.
- An engineering-aware domain prompt materially improves recognition of technical vocabulary.
- An explicit *listen → think → speak* state machine: microphone ingestion is suppressed while CHRONOS is reasoning or speaking, so it never interrupts itself and produces no feedback artefacts.
- Sentence-level streamed text-to-speech, so speech begins before a full response exists, backed by an audio buffer-health monitor that keeps playback from under-running or over-running the output device.
- Live screen and window capture as a first-class visual observation channel.

### 2.6 Use your hardware efficiently
- Multi-GPU aware: speech, embedding and inference workloads can be pinned to specific accelerator devices independently, keeping heavy interactive work off the primary compute path.
- Every accelerator path degrades automatically to a quantised CPU path when no suitable device is present, so the platform stays fully functional on modest hardware instead of failing to start.
- Interchangeable inference backends — fully local, self-hosted and remote-compatible — treated as first-class peers, with behaviour validated across all three so capabilities do not silently differ by runtime.
- **A universal autonomous-model harness** sits above the backends: native adapters for the major provider families (not only one wire format), automatic local-runner detection, capability-aware tool packing, structured tool-call fallback with schema-guided self-repair, and role- and studio-aware failover chains. A conformance benchmark scores any candidate backend across five autonomy dimensions — tool calling, multi-step autonomy, edit accuracy, loop recovery and browser grounding — so a backend is trusted only after it is measured.

### 2.7 Orchestrate the desktop, not just files
- Inspects and verifies live window state: whether an application survives several seconds of real execution, owns a correctly sized top-level window with the expected identity, and is not an error dialog masquerading as the application.
- Automated browser interaction and web retrieval as observation channels.
- Sandboxed command execution under an explicit policy layer, with critical system processes protected against agent-initiated termination.

### 2.8 Automate and schedule
- Persistent scheduled and automated tasks dispatched by the control plane with durable run state.
- Runtime configuration adjustable live, without dropping active sessions or losing state.
- Interface preferences persist durably and replay on startup, so the environment you configured is the environment that returns after a restart.

### 2.9 Work in purpose-built Studios, not one generic chat
- **A Studio OS with six task-specific workspaces** — coding, binary translation, operations, everyday assistance, research & planning, and an agent web browser — each launched from a mission launcher with deterministic intent routing and one-click cross-studio handoffs.
- **Each Studio narrows, never widens, what the agent may do.** A Studio can only subtract capabilities from the operator's configured ceiling — it can never grant a permission the host policy withholds — and focused working directives are injected so the agent stays on-task with less supervision.
- **Custom Studios without code changes.** New task workspaces can be declared as user-defined manifests and discovered at runtime, so the workspace set grows with your workflows.
- **The agent web browser** gives the agent its own isolated browser: per-tab session partitions, accessibility-first page grounding, a strict prompt-injection firewall around fetched web content, per-domain capability grants, action receipts, recorded-and-replayable workflow skills, named persistent profiles with human login handoff, and smart waits with console/network capture.
- **A local tool bridge for other agents.** The browser workspace also exposes a local, token-authenticated tool-server endpoint over a standard open protocol, so external coding agents on your machine can drive authenticated browser tabs directly — without anything leaving the box.

### 2.10 Rebuild compiled code, not just source
- **Fingerprint anything** — every function or passage is reduced to a numeric fingerprint on local hardware, so anonymous code can be matched against known libraries in milliseconds instead of hours of manual review.
- **Translate console machine code into clean C++** — per-console interpreters feed a single shared intermediate representation, and generated output is compiled and compared against the original behavior before it is accepted.
- **Recover intent from stripped binaries** — neural/heuristic compiler fingerprinting, structural vtable scanning, and algebraic jump-table resolution verified by a mathematical solver under a strict propose-and-prove rule.
- These capabilities are described in full in section 11, and every one of them runs on the operator's own hardware.

---

## 3. How It Is Put Together

```mermaid
graph TD
    subgraph SURFACE[Operator Surfaces]
        DESKTOP[Desktop Interface<br/>editor · terminal · voice]
        CONSOLE[Command-Line Surface]
        MOBILE[Mobile Companion<br/>approvals · alerts · supervision]
    end

    subgraph CONTROL[Gateway Control Plane]
        ROUTING[Session Routing &amp; Turn Arbitration]
        LEASES[Durable Turn Leases<br/>single-writer guarantee]
        RUNS[Run Registry &amp; Segment Checkpointing]
    end

    subgraph BRAIN[Autonomous Orchestrator]
        LOOP[Plan → Act → Observe → Bound]
        SEG[Multi-Segment Continuation]
        GUARD[Stall / Loop / Budget Guardians]
        DELEG[Bounded Sub-Agent Delegation]
    end

    subgraph MEMORY[Multi-Layer Memory Engine]
        T1[Session Transcript]
        T2[Compacted Context]
        T3[Durable Long-Term Memory]
        T4[Hybrid Lexical + Semantic Recall]
        T5[Recovery &amp; Checkpoint State]
    end

    subgraph TOOLS[Native Tooling &amp; Verification Suite]
        WS[Workspace File &amp; Patch]
        TERM[Sandboxed Execution]
        VIS[Window &amp; Visual Verification]
        ABI[Native Export &amp; Telemetry Validation]
        WEB[Browser &amp; Web Retrieval]
        DECOMP[Translation Factory &amp; Detective Toolkit]
    end

    subgraph INFER[Inference Backends]
        LOCAL[Local Model Runtime · multi-GPU aware]
        REMOTE[Remote Compatible Provider]
        EMB[Embedding Service]
        COMPUTE[GPU Compute Service<br/>fingerprints · embeddings · idiom classifier]
    end

    subgraph OPS[Autonomous Operations]
        SENTINEL[Host &amp; Service Anomaly Detection]
        WATCHDOG[Self-Healing &amp; Self-Monitoring]
        WATCHMAN[Out-of-Band Availability Monitor]
    end

    DESKTOP --> CONTROL
    CONSOLE --> CONTROL
    MOBILE --> CONTROL
    CONTROL --> BRAIN
    SEG --> T5
    LOOP --> TOOLS
    DELEG --> SEG
    BRAIN <--> MEMORY
    BRAIN <--> INFER
    TOOLS --> MEMORY
    EMB -. runs on .-> COMPUTE
    OPS -. observes .-> CONTROL
```

**The defining structural property is a single long-lived control plane** to which every operator surface attaches as a thin client. Because authority to act on a session is arbitrated centrally through durable leases, multiple surfaces can watch the same conversation concurrently while only one writer can ever drive it — eliminating duplicate or contradictory responses, and letting a dead process's held authority be reclaimed automatically through lease expiry so the system cannot wedge itself into an unresponsive session.

---

## 4. The Verification Discipline

CHRONOS encodes an explicit **pre-completion verification discipline**: an engineering task is not complete when the model says it is complete. It is complete when five independent gates pass — or when it states precisely which gate it could not satisfy and why.

| # | Gate | What it catches |
| --- | --- | --- |
| 1 | **Live target execution** | The real production path must be exercised end-to-end. Mocked, demo-mode or simulation-only confirmation does not count as completion for anything meant to run for real. |
| 2 | **Native interface & export validation** | Bound entry points verified to exist verbatim in the actual binary's export surface, with signatures, layouts, widths and constants grounded against authoritative definitions rather than recalled. Catches the failure class invisible to a compiler: bindings that look right and are wrong. |
| 3 | **Value sanity & ground-truth cross-checking** | Reported telemetry compared field-by-field against authoritative system tooling, with unavailable-value sentinels, impossible magnitudes and self-contradictory states caught by automated assertion — so a sentinel can never be rendered as a plausible number. |
| 4 | **Visual & window-state inspection** | Survives real seconds of execution, owns a visible correctly sized window, is not an error dialog, and then a live capture is visually inspected for layout integrity, clipped content and collapsed regions. |
| 5 | **Workspace hygiene** | Probes, scratch scripts and verification captures confined to isolated temporary locations and removed before handoff, with the version-control working tree audited at the end so every remaining change is an intended deliverable. |

The architectural significance is that quality standards are **externalised into executable checks** rather than left in prose. The same tools used to build are the tools used to prove the build is correct.

The discipline extends to the recompilation toolchain described in section 11: no translation is accepted until its generated output has been compiled and compared against the original behavior, and jump-table reconstructions are not accepted until a mathematical solver has proved them.

---

## 5. The Memory Model

| Tier | Role | Retention behaviour |
| --- | --- | --- |
| **1 · Session transcript** | Append-only record of everything that happened | Never lost to process exit; authoritative source of record |
| **2 · Compacted context** | Dense synopsis replacing older turns past a high-water mark | Older turns leave the active window but stay fully archived and searchable |
| **3 · Durable long-term memory** | Explicitly persisted facts and learnings | Outlives any session; deduplicated on write by semantic similarity |
| **4 · Hybrid recall** | Unified retrieval across archive and durable memory | Fuses lexical and vector ranking into one relevance order |
| **5 · Recovery & checkpoint state** | Leases, run/segment checkpoints, liveness, delegation ledger | Guarantees crash-consistent resumption and single-writer integrity |

Compaction is **lossless at the archive level**: the model works from a dense synopsis while you and the retrieval layer still hold the complete record.

---

## 6. Security, Privacy & Local-First Guarantees

- **Local-first state.** All conversation history, durable memory, embeddings, run checkpoints, schedules and task state persist in transactional stores on your machine. No external cloud database, and no telemetry pipeline carrying workspace content off-box.
- **Loopback confinement.** The control plane and workspace service bind to the local machine only and are not network-reachable. Access is gated by a shared secret enforced on every request and compared in constant time to resist timing side channels.
- **Air-gapped inference.** The dedicated GPU compute service — code and text fingerprinting, the private embedding model and the compiler-idiom classifier — runs on the operator's machine only, keeps every model and fingerprint index on local storage, and serves nothing from outside the box.
- **Origin allowlisting.** Browser-facing origins are strictly allowlisted to local application contexts, so a remote or arbitrary web page cannot drive the local control surface even while you browse.
- **Sandboxed execution.** File capabilities operate inside an enforced path sandbox anchored to your chosen root; command execution sits behind an explicit policy layer.
- **Self-protection.** The platform's own program files are read-only to the agent by default, so it cannot be talked into modifying or deleting its own implementation. An optional OS-level lock adds defense in depth.
- **Injection-resistant context.** Tool output passes through a sanitization stage before entering model context, limiting indirect prompt-injection and control-character abuse from retrieved files or fetched pages.
- **Bounded blast radius.** Permission tiers, iteration caps, timeouts and delegation-depth limits are enforced in the execution engine itself, so they hold regardless of what the model attempts.
- **Declared permission tiers.** Every capability is classified by consequence level — read, write, execute — with the highest tier governed by explicit configuration. Classification is a property of the capability declaration, not an inference made at call time.
- **Zero-leak secret handling.** Credentials live in the operating system's encrypted vault, are never exposed to the model or transcripts, and are automatically scrubbed from tool output; every access is audit-logged.
- **Process isolation.** Speech recognition, native execution, terminal sessions and browser automation run in separate worker or pseudo-terminal contexts, so their failure degrades a single capability instead of terminating the platform.
- **Auditable by construction.** Orchestration decisions, tool invocations, delegations and compactions all emit structured records carrying trace, session and turn correlation identifiers — so what the agent did, and why it stopped, is reconstructable after the fact without runtime instrumentation.
- **Testable without exposure.** The verification suite operates hermetically with deterministic scripted backends, exercising routing, handoff, error and budget behaviour without outbound network calls or live credentials.

A fuller treatment is in [Security & Privacy](docs/security_and_privacy.md).

---

## 7. Extensibility

- **A validated capability registry, not a hard-coded tool set.** Every capability is schema-described and parameter-validated before execution; malformed calls are rejected before they can touch the system, and every invocation is logged with correlation identity.
- **Portable skill bundles.** Domain expertise ships as declarative, self-describing instruction bundles — organised by category with reference and template material — discovered and loaded without code changes. Capability extends without redeploying the engine.
- **Standard external tool bridging.** Third-party tool servers attach over an established open protocol and integrate through the same registry, permission and validation discipline as native capability.
- **Serving tools to other agents.** The platform can also *be* the tool server: a local, token-authenticated endpoint over the same open protocol lets external coding agents on your machine drive CHRONOS capabilities — such as the agent browser's authenticated tabs — under the same permission and audit discipline.

---

## 8. Interface Surfaces

| Surface | Purpose |
| --- | --- |
| **Desktop interface** | Native shell with embedded code editor, live workspace tree, interactive terminal, voice input/output and visual inspection |
| **Studio launcher** | Mission control for the six task-specific workspaces (coding, binary translation, operations, everyday assistance, research & planning, agent browser) with intent routing and cross-studio handoffs |
| **Agent web browser** | Isolated agent-operated browser with accessibility-first grounding, injection firewall, domain grants, recorded workflow skills, persistent profiles and a local tool-server bridge for external agents |
| **Command-line surface** | Interactive and one-shot operation against the same control plane and the same durable state |
| **Mobile companion** | Remote approvals, alert review and lightweight supervision over a private network — no cloud push dependency |
| **Gateway control plane** | Long-lived host process arbitrates every session, holds all durable state, and dispatches scheduled work |
| **Translation inspector** | Three-pane view of a translation in progress — original code, intermediate representation with clickable correction badges, and generated C++ — with human override of any automatic decision |

All surfaces share one body of state. A task started from the command line is observable from the desktop interface, and vice versa.

---

## 9. Operational Characteristics

| Dimension | Stance |
| --- | --- |
| **State durability** | No critical state lives only in process memory; everything commits to a transactional embedded store with write-ahead durability |
| **Concurrency** | Single-writer per session by construction; unlimited concurrent observers |
| **Interruptibility** | Cancel honored at execution checkpoints; interruption is a normal, recoverable path |
| **Failure posture** | Per-subsystem degradation preferred over platform termination; accelerator features fall back to CPU rather than failing to start |
| **Observability** | Structured, correlation-identified audit records for every orchestration decision and tool invocation |
| **Inference coupling** | Provider-agnostic; local, self-hosted and remote backends interchangeable |

---

## 10. Autonomous Operations

Three cooperating monitors keep the platform — and the machine it runs on — healthy, each with a deliberately narrow mandate:

- **Sentinel — host & service anomaly detection.** Quietly watches system event logs, running processes, open network ports, disk headroom and hardware telemetry. It learns rolling per-metric baselines, deduplicates repeat alerts by signature, correlates against past incidents, and prepares suggested remediation runbooks — but **never changes the system or runs a repair without explicit operator approval**.
- **Watchdog — self-healing & self-monitoring.** Watches CHRONOS itself: gateway heartbeats, scheduler lag, database integrity, stuck turns, leaked leases, failing tools and provider errors. It invokes only **deterministic, pre-tested healers**, capped at a bounded number of attempts with mandatory verification, and **auto-quarantines** any healer that misbehaves. It never touches operator data.
- **Watchman — out-of-band availability monitor.** A standalone, zero-dependency monitor that runs on a *second* machine and pages the operator directly (push, messaging or email) if the primary host goes dark — distinguishing "the application crashed" from "the whole machine went dark." Strictly detection and paging; never remediation.

Together they form an operations story most agent platforms lack: the system monitors itself, heals itself within strict bounds, and still alerts you from outside when the box itself fails.

---

## 11. GPU Similarity & Recompilation Toolchain

A dedicated set of local-only subsystems extends CHRONOS from code *reading* to code *rebuilding*. Everything below runs on the operator's own hardware; nothing is uploaded anywhere.

### 11.1 Dedicated Compute Service

One GPU is reserved exclusively for CHRONOS similarity work and hosts a local-only inference service that:

- **Fingerprints code and text** — every function or passage is reduced to a numeric fingerprint, so anonymous code can be matched against known SDK and middleware libraries in milliseconds instead of hours of manual review.
- **Runs a private text-embedding model** — an always-available local fingerprinter for written text, powering CHRONOS's cross-session memory search.
- **Hosts a compiler-idiom classifier** — recognizing how a program was built, used by the detective tools below.

The service starts automatically alongside the gateway, is health-checkable at any time, and keeps all models and fingerprint indexes on the operator's data drive.

### 11.2 Multi-Console Translation Factory

A modular lift-and-rebuild pipeline turns console machine code into clean, compilable C++:

- **Per-console interpreters** (PS3 CPU and SPU, GameCube/Wii, Xbox 360, N64, PS1/PS2, Dreamcast) model each architecture's quirks faithfully instead of glossing over them.
- **One shared intermediate representation** — every console is translated through a single tidy IR before reaching output, so adding a new console means adding one interpreter, not rebuilding the pipeline.
- **Automatic passes** remove stale CPU bookkeeping flags, resolve endianness per value by usage analysis, and rebuild console vector math with modern fast-math instructions.
- **Proven output** — generated C++ is compiled into a real program and compared against the original behavior before any translation is accepted.

A three-pane inspection view (original code → intermediate representation with clickable correction badges → final C++) lets a human override any automatic decision, and the same factory is available to the AI through commands.

### 11.3 Detective Toolkit

Three cooperating analyzers recover intent from stripped binaries:

- **Compiler fingerprinting** — identifies which compiler produced a function, and at what confidence.
- **Jump-table resolution** — reconstructs hidden indirect-jump tables algebraically, verifies every destination points to real code, and rewrites them as readable switch logic.
- **VTable scanning** — recovers scrambled object tables, candidate class names, and inheritance stubs.

Compiler fingerprinting combines neural classification with heuristic fallback, vtable scanning performs structural binary and RTTI analysis, and jump-table resolution follows a strict propose-and-prove rule in which a mathematical solver proves target bounds and completeness before rewriting switch logic. All findings persist in the local database and are reused across sessions.

### 11.4 Verification & Reach

Every accepted lift passes the same quality gates as the rest of the platform, and each successful translation is logged with its inputs, outputs, and test results — passively building a dataset that could one day fine-tune CHRONOS's own models. Because nothing here is hard-wired to games, the same toolchain applies to reviving abandoned software with lost source, malware and security analysis, firmware and IoT auditing, security patch diffing, and license/supply-chain auditing.

---

## 12. Why Now — Market Context

Three converging trends make local-first autonomous engineering timely:

1. **Open-weight models crossed the capability threshold.** Local and self-hosted inference is now genuinely competitive for a wide range of engineering and analysis tasks, removing the historical reason agents had to live in the cloud.
2. **The agent reliability gap is the real bottleneck.** Most autonomous-agent deployments stall because they cannot *prove* their work, recover from failure, or stay within safe bounds. Verification, bounded autonomy and crash-consistent recovery — not raw model intelligence — are what productionize agents.
3. **Privacy, regulation and air-gap requirements are expanding.** Legal, medical, financial, defense and industrial environments increasingly cannot send proprietary source code or sensitive data to third-party clouds. A platform that runs entirely on owned hardware meets a requirement that cloud agents structurally cannot.

CHRONOS is positioned at the intersection of all three: capable local inference, provable autonomous execution, and a hard local-first guarantee.

---

## 13. Competitive Advantage

| Moat | Why it is durable |
| --- | --- |
| **Verification as architecture** | Quality gates are externalised into executable checks the agent must pass before completion — not prose it can talk around. This is the single hardest thing to replicate and the core of the reliability story. |
| **Bounded autonomy** | Iteration caps, timeouts, delegation-depth limits and approval gates are enforced in the execution engine itself, so safety holds regardless of model behavior. |
| **Local-first by construction** | State, retrieval, embeddings and inference all run on owned hardware — a structural fit for regulated and air-gapped markets that cloud agents cannot serve. |
| **Memory as a substrate** | A five-tier persistence stack with hybrid recall and crash-consistent recovery turns an agent from a stateless chatbox into a durable collaborator. |
| **Self-healing operations** | Sentinel, Watchdog and Watchman give the platform an operations and resilience story most agent frameworks lack entirely. |
| **Unique recompilation toolchain** | A proven-by-recompilation translation factory and propose-and-prove detective toolkit open software-preservation, security-analysis and supply-chain markets with no direct local-first competitor. |
| **Closed-source IP** | Orchestration heuristics, routing logic, retrieval strategy and verification tooling are proprietary and not disclosed here. |

---

## 14. Documentation

| Document | Audience & scope |
| --- | --- |
| [Technical Overview](docs/technical_overview.md) | Architecture, design philosophy, verification discipline, memory model and operational characteristics — *what* the system does and *why*, never *how* it is implemented. |
| [Studios](docs/studios.md) | The Studio OS: the six task-specific workspaces, the narrowing-only safety model, mission launcher, cross-studio handoffs, and custom user-declared workspaces. |
| [Agent Browser & Local Tool Bridge](docs/agent_browser.md) | The agent's isolated browser: accessibility-first grounding, injection firewall, domain grants, workflow skills, persistent profiles, and the local tool-server endpoint for external agents. |
| [Model & Provider Support](docs/model_support.md) | The universal autonomous-model harness: supported local runners and cloud APIs, capability profiles, tool-call fallback, role-based failover, and the conformance benchmark. |
| [Autonomous Operations](docs/operations.md) | Sentinel, Watchdog and Watchman in depth: baselines, deterministic healers, quarantine, argument-bound approvals, scheduling, and the operations dashboard. |
| [Use Cases](docs/use_cases.md) | Fourteen real-world application domains across engineering, preservation, operations, security, knowledge work and accessibility. |
| [Product Guide](docs/product_guide.md) | A plain-English tour of the platform, its safety guards and everyday operation — no jargon assumed. |
| [Security & Privacy](docs/security_and_privacy.md) | The local-first security posture, permission model and privacy guarantees. |
| [FAQ](docs/faq.md) | Direct answers on safety, privacy, reliability, model support, hardware requirements, and extensibility. |

---

## 15. Roadmap — Direction of Travel

The following directions follow naturally from the architecture already in place; they are stated as intent, not commitment.

- **Packaging & distribution.** Streamlined installation and lifecycle management so the platform is as easy to deploy as the cloud agents it replaces.
- **Mobile companion maturation.** Deeper supervision, richer alerting and tighter offline resilience for the on-the-go operator surface.
- **Multi-host orchestration.** Extending the single-control-plane model across several machines, with the out-of-band monitor as the resilience anchor.
- **Skill ecosystem growth.** A richer catalog of portable, declarative skill bundles that extend the platform without engine changes.
- **Backend breadth.** Continued expansion of interchangeable local, self-hosted and remote inference backends, validated to behavioral parity.
- **Translation factory reach.** Additional console targets and broader application of the similarity toolchain to preservation, security and supply-chain analysis.

---

## 16. Classification

CHRONOS is **closed-source, proprietary software**. This document describes *what the system does and why it is designed that way*, never *how it is implemented*. It intentionally contains no source code, no internal module or symbol names, no database schemas, no prompt or persona text, no wire-protocol identifiers, and no configuration values.

Reproduction, reverse engineering, decompilation, or derivation of implementation details from this document or from distributed binaries is prohibited. All rights reserved.

---

<div align="center">

**CHRONOS** — *state must survive, execution must be bounded, claims must be verified.*

</div>

Made with intention. Los Angeles, CA.