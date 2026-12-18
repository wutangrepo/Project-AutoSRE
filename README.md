# AutoSRE (`thesis-v1.0`)

![Status](https://img.shields.io/badge/Source%20Code-Private%20%28Until%20Feb%202027%20Defense%29-blue)
![Milestone](https://img.shields.io/badge/Milestone-v1.0%20Shipped%20%28256%20Benchmark%20Runs%29-brightgreen)
![Tests](https://img.shields.io/badge/Tests-228%20Passing%20%28mypy%20--strict%29-brightgreen)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-k3d%20%2F%20k3s-326CE5?logo=kubernetes&logoColor=white)
![LangGraph](https://img.shields.io/badge/Orchestration-ReAct%20Loop%20vs.%20LangGraph-FF6F00)

**AutoSRE** is a bachelor's thesis engineering project (*Politechnika Opolska*, `thesis-v1.0` shipped December 2026) evaluating how reliably LLM agents diagnose and remediate Kubernetes microservice incidents when restricted to a least-privilege toolbox, compared against scripted non-LLM baselines under strict experimental parity.

> **Why are source code and full benchmark tables withheld here?**
> The complete codebase (`~6.5K` LOC engine/lab + `~4K` LOC tests across `67` Python files, `228` tests, and `385` archived runs) and full statistical tables/analysis remain private until university B.Eng. thesis submission and defense (**February 2027**), after which the full repository will be published publicly. This showcase mirrors the shipped `v1.0` architecture, engineering guarantees, live demo, and milestone status.

---

## Live Demo (`B0` LangGraph Human-in-the-Loop Approval)

![AutoSRE live B0 human-approval demo](demo.gif)

*Recorded live on `k3d-autosre`: `B0` diagnoses a Redis outage (`S1`) using read-only tools only, pauses at a LangGraph `interrupt()` approval gate (`InMemorySaver`), executes `scale_deployment(redis, 1)` via server-side dry-run after operator confirmation (`y`), verifies recovery, and closes once the shop returns to steady state.*

---

## System Overview

```mermaid
flowchart TB
    subgraph Operator["Operator & Benchmark Plane (Context: k3d-autosre)"]
        LabCLI["Lab CLI (up / reset / check / doctor)"]
        Bench["Seeded Harness, 8 Fault Injectors & External SLO Grader"]
        Report["Scripted Reporter (95% Wilson CIs, Median/IQR, SHA-256 Manifest Audit)"]
    end

    subgraph Cluster["Local Kubernetes Lab (k3d / k3s v1.35) — Namespace: shop"]
        Ingress["Traefik Ingress (:8081)"]
        Loadgen["Synthetic Traffic (5 req/s, hidden from agents)"]
        Shop["FastAPI Microservices (orders, inventory, payments)"]
        Data["Redis (Deployment) & PostgreSQL (StatefulSet, agent read-only)"]

        Ingress --> Shop
        Loadgen --> Shop
        Shop --> Data
    end

    subgraph AgentPlane["Least-Privilege Agent Plane (SA: autosre-agent)"]
        Agents["A0 (Single Loop) | B0 (6-Node LangGraph StateGraph) | Baselines (N0–N3)"]
        LLM["Shared LLM Adapter (glm-5.3-flash, max_retries=0, Budget 20/20/300s)"]
        Toolbox["12-Tool Safety Plane (Bounds → resourceVersion JSON Patch → Dry-Run → Rollout Wait → Journal)"]

        Agents <--> LLM
        Agents <--> Toolbox
    end

    LabCLI --> Cluster
    Bench --> Cluster
    Loadgen -.->|"60–90 s settling SLO stats (operator proxy only)"| Bench
    Bench --> Report
    Toolbox -->|"Ephemeral in-memory TokenRequest (namespace: shop)"| Cluster
```

---

## Key Engineering Highlights

- **Least-Privilege Execution Plane (No Shell / No `exec`):** Agents authenticate with short-lived (`30 min`), in-memory Kubernetes `TokenRequest` tokens scoped to namespace `shop` (`resourceNames`-restricted Deployment `patch`, read-only `StatefulSets`, zero `Secrets` access), verified by `35` live `kubectl auth can-i` and `403` enforcement tests. Every mutation passes Pydantic bounds validation, `resourceVersion`-guarded RFC 6902 JSON Patch server-side dry-runs, bounded rollout waits, and secret-redacted journaling.
- **Strict Single-Loop vs. Multi-Agent Parity:** Compares a single-loop ReAct agent (`A0`) and a 6-node role-separated **LangGraph `StateGraph`** (`B0`: deterministic triage, read-only diagnostician, `InMemorySaver` + `interrupt()` approval gate, write-only remediator, health-probe verifier retry loop, finalize) against `4` scripted baselines (`N0`–`N3`) sharing one code-pinned LLM client, identical tool-catalog SHA-256, identical budget, and AST tests enforcing zero wrapper drift or grading leakage.
- **External SLO Grading & Measurement Isolation:** Recovery is graded externally over a `60–90 s` post-run settling window against steady-state synthetic traffic (`loadgen`, `5 req/s`), which is hidden from agent read tools and blocked from writes.
- **Reproducible Lab & Cross-Platform CI:** One-command `k3d` bootstrap and `<80 s` Server-Side Apply resets, non-root hash-pinned service images, OCI digest-verified node image imports, SHA-pinned Ubuntu + Windows CI (`193` unit/HTTP/AST tests, `mypy --strict`, `ruff`, Docker builds, and Kustomize rendering), plus `35` live cluster RBAC tests.

---

## Benchmark Status (`protocol-v1`)

- **Completed:** `256` controlled cluster runs under frozen tag `protocol-v1` (`160` seeded LLM runs across `A0` & `B0` + `96` scripted baseline calibration runs across `N0`–`N3` over `8` calibrated Kubernetes scenarios, `0` provider failures, `100%` manifest SHA-256 parity verified).
- **Results & Analysis:** Detailed per-scenario tables, figures, and statistical analysis are reserved for the B.Eng. thesis submission (**February 2027**) and will be published alongside the source code immediately after defense. Happy to walk through the architecture, code, and archived traces live during technical interviews.

---

## Milestone Tracker

*Last synced with private repository: **2026-12-18** (tag `thesis-v1.0`).*

| Step | Milestone | Status | Summary |
|---|---|---|---|
| **1** | Setup, CI & LLM Tool-Calling Check | **Done** | Locked `uv` toolchain, Ubuntu + Windows CI, `autosre doctor` live tool-calling round-trip |
| **2** | Fault-Injectable Kubernetes Lab | **Done** | 6 workloads on `k3d`, Kustomize manifests, OCI digest verification, `<80 s` reset, `3,000`-req baseline SLO |
| **3** | Least-Privilege Toolbox & Agent `A0` | **Done** | In-memory `TokenRequest` client, 12-tool safety plane, `35` live RBAC tests, `18,000`-req soak test, effort check |
| **4** | Observability Stack & Alert Webhook | *Deferred to v2* | Prometheus/Alertmanager Helm stack, alert rules, `query_metrics`, `autosre serve` webhook |
| **5** | Benchmark Harness, Grader & Baselines | **Done** | 8 scenarios (`S1`–`S3`, `S5`–`S9`), `N0`–`N3` baselines, external SLO grader, `96/96` passing calibration |
| **6** | Multi-Agent Graph (`B0`), Pilot & Freeze | **Done** | 6-node LangGraph `StateGraph`, live `--approval human` demo, 16-run pilot, frozen `protocol-v1` tag |
| **7** | Runbook Retrieval (`A1` / `B1` RAG) | *Deferred to v2* | Local vector index and `search_runbooks` knowledge-factor evaluation |
| **8** | Main Benchmark & Statistical Reporter | **Done (`v1.0`)** | `160/160` valid main runs, reproducible `autosre report` (Wilson 95% CIs, median/IQR, manifest audit), demo GIF |
| **9–10** | Thesis Writing, Defense & Public Release | **In Progress** | B.Eng. thesis defense (February 2027) and public release of full source code & benchmark artifacts |

---

## Tech Stack

- **Shipped in `v1.0`:** Python 3.12, LangGraph (`StateGraph`, `InMemorySaver`, `interrupt`), FastAPI (with Prometheus `/metrics`), PostgreSQL, Redis, Kubernetes (`k3d` / `k3s`, RBAC, `TokenRequest`, Server-Side Apply, RFC 6902 JSON Patch), Kustomize, Docker, `kubernetes` Python client, OpenAI SDK (Z.ai `glm-5.3-flash`), Pydantic v2, Typer, Matplotlib, `uv`, `pytest`, `mypy --strict`, `ruff`, GitHub Actions.
- **Planned for `v2`:** Prometheus/Alertmanager/Grafana monitoring stack (Helm), alert webhook (`autosre serve`), and local vector search (runbook RAG).

---

## Contact

For technical inquiries or a private walkthrough ahead of the February 2027 public release: **democritushygge@gmail.com** | [LinkedIn](https://www.linkedin.com/in/wu-t-196a3b2b4)
