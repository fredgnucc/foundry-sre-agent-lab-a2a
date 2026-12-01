Multi-cloud SRE agent lab — implementation brief
1. Context and objective
Existing repository: https://github.com/fredgnucc/foundry-sre-agent-lab-a2a
The existing Azure lab provisions an Azure SRE Agent, a fault-injectable web application, Azure Monitor alerts, a private Foundry project with hosted and prompt agents, APIM as an AI/MCP gateway, and architecture knowledge retrieval. It also has optional external vendor monitoring through Prometheus and Microsoft 365 integration. Its deployment philosophy is plain Python, raw REST, YAML as source of truth, idempotent incremental steps, dry-run, status and teardown.
Extend this repository to demonstrate the same incident-to-remediation workflow on Google Cloud, while preserving the existing Azure lab and its commands. Do not perform a mechanical service-for-service migration. GCP should be serverless, scale-to-zero, secure and inexpensive. Target a low-traffic development budget of USD 20/month as a design objective, not a verified quote or hard cap. Avoid GKE, permanent VMs, Cloud NAT, dedicated load balancers and managed gateways unless a specific optional scenario requires them.
This is also a portfolio demonstration of cross-cloud architecture, agent interoperability, platform engineering, observability, IAM and FinOps. Prefer working, tested deployments over architectural abstractions that add no value.
2. Design decisions
Preserve Azure's native managed SRE Agent, Foundry and APIM integrations. On GCP implement an equivalent incident workflow using Google ADK on Cloud Run; do not claim that this is the same managed product.
Keep control-plane provisioning separate from application and agent runtime. Use raw REST for infrastructure operations, with official authentication libraries for token acquisition. Use ADK and appropriate protocol libraries for agent runtime rather than reimplementing them.
Separate shared business contracts and fault scenarios from provider-specific API operations. Do not force both providers into identical resource models.
Run GCP app, SRE agent, architect agent and optional gateway as independently deployed Cloud Run services. Use request-based billing and zero minimum instances. Keep long-running work bounded; use a durable incident record, idempotency and retries.
Use Gemini through Vertex AI; pin a supported model and location after checking availability and pricing. No model API keys in git.
Start with a small architecture Markdown document loaded from Cloud Storage or packaged at build time. Add Firestore vector retrieval only as an explicit extension. Firestore may separately store incident state and deduplication records.
Implement native A2A for delegation and MCP for tool invocation. Preserve the current Azure MCP architect bridge as a compatibility scenario; native A2A on Azure is a separate increment, subject to runtime/protocol support.
Make private ingress and workload identity an explicit deployment profile. Authentication is not equivalent to network isolation. Validate actual private paths, not just configuration labels.
3. Target GCP flow
```mermaid
flowchart TD
    APP[Cloud Run fault app] --> MON[Cloud Monitoring]
    MON --> PS[Pub/Sub notification]
    PS --> SRE[ADK SRE agent on Cloud Run]
    SRE -->|A2A via gateway when enabled| ARCH[ADK architect on Cloud Run]
    ARCH -->|MCP knowledge tool| KB[Architecture document / optional vector index]
    SRE -->|MCP or typed tools| OBS[Logging and Monitoring APIs]
    SRE -->|Bounded reset tool| APP
    SRE --> STATE[Firestore incident state]
    SRE --> GW[Optional AI gateway on Cloud Run]
    ARCH --> GW
    GW --> MODEL[Vertex AI Gemini]
```
In the minimal profile the agents call Vertex AI directly and the gateway is omitted. In the private profile, model requests must traverse the gateway. A2A and MCP may be routed through its authenticated proxy endpoints. A2A delegates a task to an agent; MCP exposes tools, not an agent orchestration substitute.
Incident sequence:
CLI sets the demo fault mode and generates authenticated traffic, including enough requests for the alert condition.
Cloud Monitoring detects errors or latency and publishes a notification.
Pub/Sub delivers an authenticated push to the SRE runtime. Validate sender and audience; deduplicate notification retries using a durable incident ID and state transition.
SRE gathers a bounded range of metrics and logs, calls architect over A2A for relevant context and chooses a permitted action.
A deterministic policy layer validates target, action and incident budget. A dedicated remediation identity invokes a narrow authenticated reset endpoint or a tightly controlled provider operation. Never give the LLM arbitrary shell execution or project-wide administrative privileges.
Verify recovery, store evidence and emit a structured incident summary. Handle closure notifications separately to avoid repeated remediation. If a run cannot finish within the delivery deadline, persist work and hand off to an appropriate durable execution mechanism rather than relying on background threads after an HTTP response.
The GCP fault reset may use application-level durable state instead of changing Cloud Run environment variables (which creates revisions). Keep that difference documented. If the app uses multiple instances, do not rely on local process memory for fault state.
4. Proposed repository hierarchy
```text
foundry-sre-agent-lab-a2a/
├── lab.py                          # compatibility entry point / CLI
├── lab.yaml                        # existing Azure config retained initially
├── lab.multicloud.example.yaml     # proposed schema v2
├── lab.local.example.yaml          # local IDs; actual file ignored
├── pyproject.toml                  # packages / optional provider dependencies
├── src/
│   └── sre_lab/
│       ├── cli.py                  # provider selection and commands
│       ├── config.py               # schema, env resolution, validation
│       ├── core/
│       │   ├── contracts.py         # Incident, ToolResult, RemediationAction
│       │   ├── lifecycle.py         # plan, apply, status, destroy
│       │   ├── registry.py          # dependency graph / provider registration
│       │   ├── policy.py            # remediation allowlist / budgets
│       │   └── state.py             # state interfaces, resource ownership
│       ├── providers/
│       │   ├── azure/
│       │   │   ├── provider.py      # adapter to existing implementation
│       │   │   ├── rest.py          # ARM / data plane client
│       │   │   ├── network.py
│       │   │   ├── app.py
│       │   │   ├── monitoring.py
│       │   │   ├── sre.py
│       │   │   ├── foundry.py
│       │   │   ├── gateway.py
│       │   │   └── identity.py
│       │   └── gcp/
│       │       ├── provider.py      # GCP dependency graph
│       │       ├── rest.py          # authenticated Google REST client
│       │       ├── apis.py          # service enablement
│       │       ├── identity.py      # service accounts and scoped IAM
│       │       ├── network.py       # VPC, subnet, private API access
│       │       ├── artifacts.py    # Artifact Registry / build references
│       │       ├── cloudrun.py      # deploy/update/delete services
│       │       ├── monitoring.py   # alerts, notification channels
│       │       ├── pubsub.py        # authenticated delivery
│       │       ├── knowledge.py     # bucket / optional vector index
│       │       └── state.py         # Firestore incident persistence
│       ├── agents/
│       │   ├── sre/                # shared prompts, workflow, GCP ADK entry
│       │   └── architect/          # shared knowledge logic, GCP ADK entry
│       ├── protocols/
│       │   ├── a2a/                # agent card, client, server integration
│       │   └── mcp/                # tool schema, client, server integration
│       ├── tools/
│       │   ├── contracts.py        # typed tool definitions
│       │   ├── azure/              # Azure runtime tool implementations
│       │   └── gcp/                # logs, metrics, knowledge, remediation
│       └── gateway/                # proxy, identity, limits, model routing
├── services/
│   ├── fault-app/                  # existing app or compatible container
│   ├── sre-agent/                  # container entrypoint and Dockerfile
│   ├── architect-agent/            # container entrypoint and Dockerfile
│   └── ai-gateway/                 # container entrypoint and Dockerfile
├── knowledge/
│   └── architecture.md             # shared baseline, provider overlays if needed
├── scenarios/
│   ├── http-errors.yaml
│   ├── latency.yaml
│   └── external-vendor.yaml
├── tests/
│   ├── unit/
│   ├── contract/                   # provider-neutral behavior and schemas
│   ├── integration/                # explicitly opt-in cloud tests
│   └── e2e/                        # fault -> alert -> agent -> verified recovery
└── docs/
    ├── architecture/
    ├── azure/
    ├── gcp/
    └── adr/                        # architecture decision records
```
This is a target layout, not a claim about existing source paths. Inspect the full repository first. Do not move functioning Azure modules immediately: introduce adapters around the current modules, add GCP alongside them, and migrate only when tests protect the old behavior. Container entrypoints should import shared packages, not duplicate agent logic.
5. Configuration and provider contract
Use the companion `lab.multicloud.example.yaml` as a proposed schema, not as an immediately executable configuration. Validate with a typed schema, reject unknown fields, resolve required environment placeholders only for the selected provider, and apply the selected profile as a deterministic deep merge (lists replace). Document provider-specific unsupported options and fail explicitly when a requested feature cannot be honored. Keep the legacy Azure loader until migration is complete. Never resolve secrets into logs or persist access tokens.
Suggested Python interface (illustrative):
```python
from typing import Protocol

class Provider(Protocol):
    def plan(self, config, layers): ...
    def apply(self, config, layers): ...
    def status(self, config, layers): ...
    def destroy(self, config, layers): ...
    def fault(self, config, scenario): ...
```
Provider implementations own resource dependencies, REST operations, polling, retry/backoff and cleanup. Shared lifecycle code handles orchestration, confirmation, output formatting and state locking. Shared runtime contracts should normalize incident records and tool results without discarding native metadata. Verify project/subscription and ownership labels before mutation. No deletion of shared or preexisting resources by default.
6. Proposed CLI
```bash
# Existing Azure commands remain unchanged
python lab.py status
python lab.py up sre-network app sre

# Proposed GCP syntax; implement and test before documenting as usable
python lab.py --provider gcp --config lab.multicloud.example.yaml --profile minimal up core --dry-run
python lab.py --provider gcp --config lab.multicloud.example.yaml --profile minimal up core
python lab.py --provider gcp --config lab.multicloud.example.yaml --profile minimal status
python lab.py --provider gcp --config lab.multicloud.example.yaml --profile minimal fault --mode errors
python lab.py --provider gcp --config lab.multicloud.example.yaml --profile minimal down --yes
```
`core` is a logical layer group: identity, artifacts, state, knowledge, app, agents, monitoring and event delivery; include networking/gateway only when required by profile. Keep dependency checks and dry-run non-mutating. Status should show target, selected profile, actual deployed resources, drift and next steps. Use deployment-specific state so Azure and GCP teardown cannot accidentally overlap.
7. GCP security and cost controls
Profile	Design	Planning envelope, USD/month
minimal	IAM-authenticated public HTTPS endpoints, direct model calls, scale-to-zero	5–15
private	internal ingress, Direct VPC egress, private API access, lightweight gateway	15–40
enterprise	optional PSC, vector index and enterprise integrations	80+; quote separately
These are provisional low-volume planning ranges inherited from the architecture discussion, not checked current SKU prices. Actual cost depends on region, tokens, logs, alert evaluations, state, image storage, builds, network traffic and free-tier eligibility. Do not treat enterprise features as included at the stated lower bound. Benchmark idle and incident costs using measured usage and current GCP pricing before promising savings.
Private profile: design the Cloud Run-to-Cloud Run path with Direct VPC egress, appropriate egress routing and DNS, Private Google Access, and internal ingress. Confirm Pub/Sub authenticated push and the chosen service endpoints satisfy Cloud Run internal ingress requirements in the selected project/topology. Validate private Vertex API access for the chosen model endpoint; use PSC only when required. Access from a developer laptop may need a separate authenticated test path; do not quietly expose agent ingress or add a permanent jump VM. Enforce gateway-only model access with IAM where supported: only gateway identity has model invocation permission. Minimal profile instead grants the required model permissions to agent identities. Separate deployer and runtime identities. Use short-lived credentials; no downloaded service-account keys.
Budget notifications are not hard limits. Cap LLM steps, calls, output, incident rate, Cloud Run instances and retry attempts. Track deduplication and rate limits durably rather than per-instance. Exclude sensitive prompts and secrets from logging. Set bounded logging retention, image cleanup and resource labels. Teardown must remove lab-created billable resources, including images and stored data where explicitly authorized; report shared and retained resources. Avoid assuming all resources are free when idle.
8. Implementation milestones
Phase	Scope	Acceptance criteria
0	Audit Azure repository, freeze behavior, record baseline	Existing commands and documented Azure scenario remain intact
1	Config schema, provider selection, GCP REST auth and lifecycle	Wrong-project guard; dry-run; idempotent deployment/teardown
2	Fault app, Cloud Monitoring, Pub/Sub, state and minimal ADK SRE	Real fault produces alert, authenticated delivery, investigation and verified bounded reset
3	Architect knowledge, MCP and native A2A	Trace shows genuine A2A task plus MCP tool invocation; grounded response
4	Private networking and AI gateway	Unauthorized invocations denied; intended private paths work; direct model bypass denied where enforced
5	FinOps, external vendor, optional managed services	Cost measured; clean teardown; optional features disabled by default
6	Documentation and reproducibility	Architecture diagrams, deployment steps, expected traces, tradeoffs and known limitations
Do not start all phases at once. Deliver Phase 0 and a small end-to-end GCP vertical slice before extracting broad common abstractions. Start with a private test project only; no production or customer resources.
9. Instructions to the coding agent
Inspect actual files, deployment functions, dependencies and tests in the existing Git repository. Report mismatches between this brief and the repository before refactoring.
Propose a small first change set and identify the existing Azure interfaces that can be preserved. Do not overwrite the current implementation or deploy cloud resources solely on the basis of this document.
Implement each phase with tests, clear failure messages and documentation. Verify current GCP API versions, model availability, regional restrictions and pricing from official documentation.
Treat cloud-specific policy and network details as implementation requirements, not assumptions. Demonstrate the real event path and authenticated tools, with positive and negative tests.
Record deviations from this design, cost measurements and outstanding limitations. Keep optional features truly optional and retain backward compatibility throughout the migration.
