# Amir Ilyasov

**AI Solutions Architect & Enterprise Systems Builder** — New York, NY  

I bridge **enterprise business domains and hands-on AI systems engineering**. Grounded in advising mid-market and large enterprise IT organizations on cross-functional IT operations, operating models, and business-outcome alignment, I translate manual enterprise workflows into **secure, reliable, deterministic multi-agent systems** — built with least-privilege container runtimes, prompt-injection boundaries, and human-in-the-loop governance.

---

## Featured Open-Source Tools

| Repository | Focus | Summary |
|---|---|---|
| [**`scoped-agent-hitl`**](https://github.com/amirilyasov/scoped-agent-hitl) | Multi-Agent · RBAC · HITL | Fail-closed multi-tenant KB projector and 3-gate Human-in-the-Loop escalation bridge — lets scoped/external agents operate on projected memory without leaking private records or exposing raw chat history to privileged orchestrators. |
| [**`dual-llm-quarantine`**](https://github.com/amirilyasov/dual-llm-quarantine) | AI Security · Prompt Injection | Production Dual-LLM Quarantine pattern combining a zero-token fail-closed TTL sender allowlist, zero-tool triage boundary, header-authority separation, and strict deterministic ticket validation. |
| [**`fortress-compose-lint`**](https://github.com/amirilyasov/fortress-compose-lint) | DevSecOps · Docker · Python | Pre-deploy Docker Compose security linter & live runtime drift auditor that evaluates **rendered** `docker compose config --format json` (defeating YAML anchors, `extends`, overrides, and `.env` masking). |
| [**`safe-doc-fetch`**](https://github.com/amirilyasov/safe-doc-fetch) | AI Security · SSRF · Python | Hardened, read-only HTTPS document extractor built as an allowlisted tool for sandboxed LLM agents — clears `os.environ`, blocks SSRF across every redirect, enforces ZIP-bomb budgets, and neutralizes spoofed prompt-injection delimiters. |

---

## Reference Architecture: Multi-Agent Fortress Pattern

Most agent prototypes collapse security, tool execution, and untrusted external data into one over-privileged runtime. My production architecture separates control, execution, and untrusted ingress across hard container and tool boundaries:

```mermaid
flowchart LR
  subgraph Ingress["Untrusted External Ingress"]
    EXT["Email / Docs / Web / Group Chat"]
  end

  subgraph Quarantine["Quarantine Layer (Zero-Tool)"]
    MAIL["Quarantined Triage Agent\n(No Tools · Schema-Validated Output)"]
    FETCH["safe-doc-fetch\n(Env Scrub · DNS SSRF Guard · ZIP-Bomb Cap)"]
  end

  subgraph Runtime["Sandboxed Agent Runtime (Least-Privilege)"]
    ORCH["Orchestrator Agent\n(Exec Allowlist · Approval Gates)"]
    SPEC["Scoped Specialist Agents\n(Isolated Workspaces · No Cross-Read)"]
    DET["Deterministic Python Pipelines\n(Idempotent · Hard Cost-Cap Ledger)"]
  end

  subgraph Control["Control Plane & Pre-Deploy QA"]
    PROXY["Read-Only Docker Socket Proxy\n(Default-Deny Write/Exec APIs)"]
    LINT["fortress-compose-lint\n(Rendered Compose JSON + Drift Audit)"]
  end

  EXT --> MAIL
  EXT --> FETCH
  MAIL -->|"Validated Ticket Only"| ORCH
  FETCH -->|"Delimited Untrusted Data"| SPEC
  ORCH --> DET
  ORCH -.->|"Human Approval Gate"| SPEC
  LINT -->|"Pre-Deploy Gate"| Runtime
  Control -.->|"Read-Only Telemetry"| PROXY
```

---

## Core Engineering Principles

- **Deterministic pipelines over unconstrained autonomy:** LLMs decide intent and synthesize context; idempotent Python scripts handle file I/O, state transitions, validation, and external API calls.
- **Least-privilege agent isolation:** Specialist agents operate in workspace-locked sandboxes with explicit `exec` allowlists, zero access to host secrets, and fail-closed defaults.
- **Dual-LLM prompt-injection boundaries:** Untrusted inbound content is processed by a zero-tool quarantine stage into strict JSON tickets before reaching any tool-bearing agent.
- **Rendered-graph security verification:** Infrastructure policies are enforced against the fully resolved container runtime graph (`docker compose config --format json`) and audited against live `docker inspect` state.
- **Token & cost discipline as first-class invariants:** Scheduled zero-token watchers replace polling heartbeats, and multi-stage generative workflows enforce hard per-run budget ceilings.

---

## Stack

`Python` · `TypeScript` · `Docker` · `Linux / WSL2` · `Cloudflare Workers` · `SQLite` · `Anthropic / Gemini APIs` · `GitHub Actions`
