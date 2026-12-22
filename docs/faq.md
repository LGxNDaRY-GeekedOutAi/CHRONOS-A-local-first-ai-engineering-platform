# CHRONOS — Frequently Asked Questions

---

## Safety & Control

**Can CHRONOS hurt my computer?**
Every action runs inside bounded autonomy: iteration caps, per-operation timeouts, wall-clock budgets, a path sandbox anchored to your chosen workspace root, an explicit command policy, and approval gates for high-consequence operations. CHRONOS's own program files are read-only to the agent by default. The worst case is bounded, visible, and cancellable.

**Can a malicious website hijack the agent?**
Web content is wrapped as untrusted data that can never be read as instructions, every site needs an explicit capability grant before the agent may act on it, and every action leaves a durable receipt. A page can be *read*; it cannot give *orders*.

**Does CHRONOS phone home?**
No. State, memory, embeddings, and execution run on your machine. Remote inference is optional and per-role, never a dependency. There is no telemetry pipeline carrying workspace content off-box.

**What happens if the model goes rogue?**
It can't exceed the permission ceiling — the host tool policy is enforced in the execution engine itself, regardless of what the model attempts. Repetitive or stuck behavior is detected and mapped to a named terminal condition, and high-consequence actions still require your approval.

## Data & Privacy

**Where is my data stored?**
In transactional local databases on your machine, with write-ahead durability. Sessions, memory, checkpoints, schedules, and task state all persist locally and survive crashes and restarts.

**What happens to my API keys?**
They live in the operating system's encrypted credential locker — never in transcripts, never exposed to the model, and automatically scrubbed from tool output. Every access is audit-logged.

**Can I run CHRONOS with no internet at all?**
Yes. Local runners, local embeddings, and local fingerprinting cover the full platform. Air-gapped operation is a first-class scenario, not a degraded mode.

## Reliability

**What happens if my computer crashes mid-task?**
Run state, segment boundaries, and turn authority persist transactionally. The run resumes from a deterministic checkpoint — not from the beginning, and not from a half-written state.

**Can two things edit the same session at once?**
No. Durable turn leases guarantee a single writer per session; unlimited observers can watch. If a process dies holding a lease, the lease expires and its authority is reclaimed automatically.

**How do I know the work is actually done?**
Completion is gated, not asserted: live execution, interface validation, ground-truth cross-checks, visual inspection, and workspace hygiene — or CHRONOS states precisely which gate it could not clear and why. Every verification leaves a receipt.

## Models & Hardware

**Which models can CHRONOS use?**
Local runners (Strata, Basalt, LM Studio, Ollama, llama.cpp/llama-server, vLLM, SGLang, any OpenAI-compatible server) and cloud APIs (OpenAI, Anthropic, Google Gemini, OpenRouter, custom endpoints). See [Model & Provider Support](model_support.md).

**What if my local model is bad at tool calling?**
The harness detects this and switches to a strict prompt-based tool protocol with schema-guided self-repair, so every model can drive the tools. The conformance benchmark scores each backend before you trust it with autonomy.

**Do I need a GPU?**
No. Every accelerator path degrades automatically to a quantised CPU path, so the platform stays fully functional on modest hardware. GPUs make it faster and unlock the dedicated compute service (fingerprinting, embeddings, idiom classification).

## Extensibility

**Can I add my own tools?**
Yes — third-party tool servers attach over a standard open protocol and integrate through the same registry, permission, and validation discipline as native capabilities.

**Can I add my own workspaces?**
Yes — custom Studios are declared as manifests and discovered at runtime, with capability sets that can only narrow the host ceiling.

**Can other AI tools use CHRONOS's browser?**
Yes — a local, token-authenticated tool-server endpoint lets external coding agents on your machine drive the agent browser's authenticated tabs under the same grants, firewall, and audit discipline. See [Agent Browser & Local Tool Bridge](agent_browser.md).

## Operations

**How do I know if my computer died?**
Watchman runs on a second machine and pages you directly — push, messaging, or email — distinguishing "the app crashed" from "the whole machine went dark."

**Will CHRONOS fix problems on its own?**
Only within strict bounds: Watchdog invokes pre-tested healers with bounded attempts and verification, and auto-quarantines any healer that misbehaves. Sentinel never changes your system without your approval.

---

*See also: [README](../README.md) · [Technical Overview](technical_overview.md) · [Product Guide](product_guide.md) · [Security & Privacy](security_and_privacy.md) · [Use Cases](use_cases.md)*