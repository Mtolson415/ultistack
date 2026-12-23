# Distributed Intelligence Operating System (DIOS)

DIOS is a proposed local-first AI system. It plans tasks locally, checks what data may leave the device, and routes eligible work to cloud models. Local models handle sensitive tasks and verify returned results.

**Architecture in progress.** An earlier local build demonstrated chat, vision, tool calls, tested code edits and file-based voice. The full privacy and routing pipeline remains a design. The repository URL retains the original project name.

[Design](#design) · [Model roles](#planned-model-roles) · [Delivery plan](#delivery-plan) · [Project status](docs/status.md)

## Design

```mermaid
flowchart LR
  Input[Chat / code / voice / notes] --> Plan[Local planning and retrieval]
  Plan --> Privacy[Privacy eligibility gateway]
  Privacy --> FCC[FCC: eligible free cloud models]
  Plan --> Local[Large-context local fallback]
  FCC --> Verify[Local restoration and verification]
  Local --> Verify
  Verify --> Output[Results and reversible knowledge updates]
  Verify --> Trust[Provider-model-task evidence]
  Trust --> Plan
```

- **Single-host first:** design the initial platform to operate independently; validate memory requirements for selected models before installation.
- **Offload progressively:** use [Free Claude Code](https://github.com/alishahryar1/free-claude-code) for eligible tasks and increase allocation using measured outcomes.
- **Keep privacy separate from accuracy:** Presidio, Piiranha, secret scanning, contextual anonymization, and policy checks are planned layers. None guarantees perfect redaction.
- **Maximum usable native contexts:** validate filled inputs, output allowance, memory peaks, quality, and responsiveness rather than quoting configured capacity.
- **Integrated notes:** source-linked retrieval, active Obsidian organization, action history, and undo.
- **Scale incrementally:** optional supporting hosts can provide persistent services and monitoring; a larger inference server is a later iteration.

## Planned model roles

| Role | Candidate / baseline |
|---|---|
| Local multimodal orchestrator | mudler Qwen3.6-35B-A3B APEX-I-Quality + matching projector; exclusive heavy-model slot |
| Heavy local coding | mudler Qwen3-Coder-Next APEX-I-Quality; on demand, 262K context target |
| Code and notes indexing | Qwen3-Embedding-0.6B and 4B, separate Qdrant collections |
| Retrieval ranking | Qwen3-Reranker-0.6B |
| Document extraction | Dedicated OCR candidate, exact artifact pending validation |
| Anonymization / note assistance | Qwen3-4B-Instruct-2507; deterministic restoration in application code |
| Advisory screening / task classification | Guard and router candidates, pending artifact and capability validation |
| Voice | Compare Qwen3-ASR-0.6B / Qwen3-TTS 0.6B with Whisper / Kokoro; independently validated Linux NPU runtimes |
| Cloud execution | FCC-configured free-tier provider models |

Model names describe intended roles; artifact compatibility, licensing, context, quantization, and acceleration require validation. No throughput, instant-swap, or complete-privacy guarantee is claimed.

## Delivery plan

1. Linux migration with backup, hardware checks, and rollback.
2. Recover local chat/coding/voice baseline and validate maximum contexts.
3. Validate optional supporting-host backups, persistent services, and monitoring.
4. Add retrieval and reversible Obsidian changes.
5. Validate a synthetic privacy gateway and bounded FCC pilot.
6. Expand eligible offloading with independent tests and provider/task evidence.
7. Publish measured case studies; scale inference capacity when justified.

See [corrected stack](docs/stack.md), [voice/NPU reassessment](docs/voice-migration.md), [project status](docs/status.md) and [publication policy](docs/publication.md). Detailed engineering records are maintained in a separate private repository. This public repository has independent Git history and contains no personal vault, raw conversations, credentials, or operational databases.

Author: Michael Tolson. No software license has been selected yet.

## Publication maintenance — 2026-11-15

Public documentation was generalized to separate reusable project information from owner-specific operational context. Private handoffs retain necessary continuity. Review future public changes for personal identifiers, device inventory and private repository names. Earlier Git revisions are unchanged.

---

[Michael Tolson](https://github.com/Mtolson415) · [Portfolio](https://miketolson.com/)
