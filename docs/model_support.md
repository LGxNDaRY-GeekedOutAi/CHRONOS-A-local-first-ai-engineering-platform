# CHRONOS — Model & Provider Support

*The universal autonomous-model harness: what runs CHRONOS, and how any backend is validated before it is trusted.*

---

## 1. One Contract, Many Backends

CHRONOS treats inference backends as **interchangeable first-class peers**. A single normalized provider contract covers chat, streaming, tool calling, embeddings, and error handling, so every Studio, every role, and every surface behaves identically regardless of which model or server sits behind it. Capabilities do not silently differ by runtime — behavior is validated across local, self-hosted, and remote backends.

## 2. Supported Backends

**Local runners (first-class parity):**

- **Strata** and **Basalt** — local GPU inference servers.
- **LM Studio** — desktop local-model server, with automatic discovery of the loaded model.
- **Ollama** — native chat and embedding APIs.
- **llama.cpp / llama-server**, **vLLM**, **SGLang** — high-throughput local serving.
- **Any custom OpenAI-compatible endpoint** — if it speaks the common wire format, it works.

**Cloud APIs:**

- **OpenAI**, **Anthropic**, **Google Gemini**, **OpenRouter**, and any custom OpenAI-compatible cloud endpoint.

Local runners are detected automatically; cloud endpoints are configured with keys stored in the operating system's encrypted credential locker, never in transcripts or configuration files in the clear.

## 3. Capability Profiles & Automatic Adaptation

Rather than assuming every model can do everything, the harness maintains a **capability profile** per backend — context window, output limits, native tool-calling support, vision, reasoning channels, structured-output support, prompt caching — probed or declared at configuration time. The harness then adapts:

- **Capability-aware tool packing.** Tool schemas are trimmed and grouped to fit small local contexts (8k–32k tokens) while large cloud models receive the full set.
- **Structured tool-call fallback & self-repair.** When a model lacks native tool calling — or emits malformed tool calls — the harness automatically switches to a strict prompt-based tool protocol with a deterministic parser and schema-guided repair retries. *Every* model can drive CHRONOS's tools autonomously, not just the ones with perfect native function calling.

## 4. Role-Based Routing & Failover

Different roles in the system — controller, architect, worker, critic, vision, browser, embeddings — can be routed to different backends, with **ordered failover chains**. A typical chain might run a local GPU server first, fall back to a second local runner, then to a cloud API on timeout, out-of-memory, or rate-limit errors. Routing is hot-swappable from the settings interface and persists across restarts.

## 5. The Conformance Harness: Measure Before You Trust

Before any backend is promoted to autonomous execution, the **conformance benchmark** scores it across five autonomy dimensions:

| Dimension | What it measures |
| --- | --- |
| **Tool calling** | Does the model emit valid, well-formed tool calls? |
| **Multi-step autonomy** | Can it complete a chained sequence of dependent steps? |
| **Edit accuracy** | Are surgical code edits applied to the right target? |
| **Loop recovery** | Does it recover cleanly from tool errors instead of spiraling? |
| **Browser grounding** | Can it ground actions in real page structure? |

The result is a clear readiness score per backend. A model that scores well on a small context is trusted with small-context roles; one that fails loop recovery is never given unattended autonomy. This is the difference between "the model loads" and "the model can be trusted to run your computer."

## 6. Local-First Is the Default, Cloud Is Optional

Everything above runs with **zero cloud dependency**: local runners, local embeddings, local fingerprinting. Remote inference is an option you can enable per role, never a requirement. In air-gapped or regulated environments, CHRONOS runs entirely on owned hardware with the same capabilities.

---

*See also: [Technical Overview](technical_overview.md) · [Security & Privacy](security_and_privacy.md) · [Use Cases](use_cases.md)*