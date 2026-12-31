# IncidentIQ: MVP specification

Status: DRAFT, waiting for founder approval.
Scope: the four-week MVP. Later phases are listed under NICE.

## 1. Problem

When a service fails, the evidence is spread across logs, metrics, deployments and runbooks. An engineer under pressure has to collect it, form theories and rule out the wrong ones. Alerting tools say that something is abnormal. They rarely say why, or what proves it.

## 2. Solution

IncidentIQ takes an incident alert for a fictional e-commerce platform and carries out the first investigation. It collects evidence, compares possible causes, and writes a root cause report that links each claim to its evidence and says how certain it is. It recommends a fix, and simulates it only after a person approves.

Three investigators take the same input and return the same report format, so they can be compared fairly:

1. Rules only, no LLM.
2. An LLM that calls tools in a loop.
3. A LangGraph workflow with saved state and an approval pause.

## 3. MUST

1. **Simulator.** Generates logs, metrics, deployments and service dependencies for a fictional shop. The same seed always gives the same data. Covers healthy operation and at least five failure scenarios, each with a recorded true cause.
2. **Hidden answers.** The recorded true cause is never available to an investigator, its tools or its prompts. Only the benchmark reads it.
3. **Storage.** Telemetry, incidents, investigations and approvals are kept in PostgreSQL, with versioned migrations.
4. **API.** FastAPI endpoints to list incidents, read telemetry, start an investigation, read its progress and report, and approve or reject a fix. Inputs are validated and errors have one consistent shape.
5. **Anomaly detection.** A statistical baseline flags abnormal metrics and gives the affected time window. Precision, recall and detection delay are measured against the scenarios.
6. **Rules-only investigator.** Produces a complete report without an LLM.
7. **Investigation tools.** Fixed, read-only functions for logs, metrics, deployments, dependencies and runbooks. Inputs and outputs have schemas. No tool runs commands or free-form SQL.
8. **LLM investigator.** Has hard limits on steps, tool calls and tokens. Handles invalid tool requests, empty results, tool failures and model failures without crashing. The model provider is chosen by configuration.
9. **LangGraph investigator.** Has explicit state, conditional routing and retry limits. A paused investigation can continue after a restart.
10. **Root cause report.** Contains the ranked possible causes, the evidence for and against each, a certainty level and a recommended fix with its risks. Every evidence reference must point to a stored record. "Not enough evidence" is a valid conclusion.
11. **Human approval.** No simulated fix runs without a recorded approval. This is enforced in the backend, not only in the UI.
12. **UI.** Shows the incident list, metrics and logs, investigation progress from real execution events, the report with its evidence, and the approval step.
13. **Benchmark.** Runs all three investigators on the same scenarios. Reports cause accuracy, valid evidence references, time taken and, for the LLM versions, token use. Only measured results are published.
14. **CI.** Every pull request runs formatting, lint, tests and a secret scan. No pull request check needs a paid model call.
15. **Local setup.** A new developer can start the project by following the README.

## 4. NICE (after the MVP)

- RAG over runbooks and past incidents: embeddings, pgvector, citations and retrieval evaluation. This is the first stage after the MVP.
- Machine learning detection compared with the statistical baseline.
- Live dependency map and an evaluation dashboard.
- OpenTelemetry tracing of investigations.
- Sign-in and roles, caching, rate limits and provider fallbacks.
- MCP server exposing the investigation tools.
- Staging deployment, versioned releases and rollback procedure.
- Demo video and full portfolio material.

## 5. WON'T

- Use real, employer or client data.
- Connect to real production systems or carry out real fixes.
- Let a model run commands, write SQL or change data.
- Split the backend into microservices.
- Train or fine-tune a language model.
- Support several organisations or tenants.

## 6. Decisions

| Topic | Decision | Reason |
|---|---|---|
| Backend | Python, FastAPI, Pydantic, SQLAlchemy, Alembic; one application | Simple to run and explain |
| Frontend | React, TypeScript, Vite | Existing experience, common in industry |
| Database | PostgreSQL in Docker | One store now, and pgvector can be added later |
| Local running | Only PostgreSQL in Docker for daily work; the apps run directly | The laptop has 16 GB of memory |
| Order of AI work | Rules, then a plain tool loop, then LangGraph | Each step shows why the next is needed |
| Runbooks in the MVP | Keyword lookup | A small set does not need vector search |
| LangChain | Used only where it saves work on model integration | Avoids hiding the tool loop we want to learn |
| Untrusted data | Logs and runbooks are passed to the model as data, never as instructions | Log text could contain a prompt injection |
| Sign-in | None in the MVP; the app listens on the local machine only | No public hosting yet |

**Open, needs an answer before week 3:** which model provider to use, and the spending limit. Local `qwen3:4b` is available as the free option.

**Planning assumption, not confirmed:** about 7 hours a week. If time runs short, cut UI polish first and the benchmark last.

## 7. Testing

- **Simulator:** the same seed gives identical output, and each scenario shows its intended symptoms.
- **API:** tested through HTTP against a test database, including bad input, missing records and conflicts.
- **Detection:** measured against scenarios with known abnormal windows, including healthy data to count false alarms.
- **Tools:** valid requests, invalid requests, empty results and failures.
- **LLM and LangGraph investigators:** scripted model responses in CI, including malformed output and limits being reached.
- **Report:** a reference to evidence that does not exist is rejected.
- **Approval:** a fix without approval is refused by the backend, and a paused investigation continues after a restart.
- **Hidden answers:** a test proves the true cause does not appear in tool output or prompts.
- **Live model runs:** started by hand, with a spending limit, and never part of pull request checks.
