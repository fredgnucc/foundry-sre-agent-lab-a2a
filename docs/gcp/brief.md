# GCP extension: working brief

Status: **plan only, nothing implemented.** Next step: Phase 0.
This file is the contract for whoever codes the GCP part (human or agent). Read it with `README.md`
and the code it names; when the code and this brief disagree, the code wins and this brief gets fixed.

## 1. Goal

Run Part 1's story on Google Cloud: an app nobody operates gets a bad config change, an alert fires, an
agent investigates, asks the architect, applies **one bounded fix** and checks the recovery. Then Part 2
(architect over A2A + MCP). The Azure lab, its commands and its config stay unchanged.

- **Cost:** about USD 20/month at lab traffic, close to zero when idle. A design goal, not a quote.
- **Not a port.** Azure has a managed SRE Agent; on GCP the agent is ours (Google ADK on Cloud Run).
  Say so in the docs. Gemini Cloud Assist investigations is Google's managed counterpart: worth an ADR
  as a comparison, out of scope for v1.
- **Same way of working as the Azure lab:** YAML as the source of truth, plain Python, raw REST, one
  layer at a time, `--dry-run`, `status`, `down`, `leftovers`, a change journal.

## 2. The repo today (audit 2026-12-01)

| Piece | Today | For GCP |
|---|---|---|
| `lab.py` | `LAYERS` / `NEEDS` dicts, `probes()`, `status`, `--env` overlay, `--dry-run`, `--watch` | add a second set of tables behind `--cloud gcp`; Azure path untouched |
| `labkit/arm.py` | `Client` struct, `token()`, `call()`, LRO `_poll()`, `each()` / `parallel()`, `record()` to `logs/changes.jsonl` | `labkit/gcp/rest.py` copies the pattern: Google token, same printing, retries, journal |
| `labkit/config.py` | dataclasses, `load()` / `_merge()` / `_fill()` / `check()`, `names()` / `suffix()` | GCP gets its own dataclasses and reuses the load/merge/check approach |
| `app/app.py` | Flask, fault via `FAULT_MODE` app setting, optional Azure Monitor exporter | same code in a container; stdout logs are enough on Cloud Run |
| `agents/architect/` | Foundry hosted agent (Agent Framework) | new ADK architect, separate folder |
| `sre/*.md` | SRE Agent skill / handler instructions | reused as text for the ADK agent instructions |
| tests, `pyproject.toml`, container build | none | see Phase 0 and the `build` layer |

Gaps between the first draft of this brief and the repo:

1. The draft's `lab.multicloud.example.yaml` was never added. Its name would also clash with the
   `--env` overlay pattern (`lab.<env>.yaml`) and is ignored by `.gitignore` (`lab.*.yaml`).
   The GCP config is **`gcp.yaml`**, with a git-ignored `gcp.local.yaml` and a committed `gcp.local.example.yaml`.
2. The draft's `src/sre_lab/` tree, `Provider` protocol, registry and `pyproject.toml` would move 20 working
   modules with no test net, for no gain in the first slice. Deferred; see section 3.
3. "Freeze the Azure behavior" has nothing to freeze against: there are no tests. Phase 0 adds offline ones.
4. Fault state in Firestore plus a reset endpoint is replaced by Cloud Run revisions (section 4),
   which is closer to the Azure story and needs no extra code in the app.
5. Cross-cloud A2A (Azure SRE Agent with the GCP agents) was missing: added as an option (section 7).

## 3. Folder layout: additive, move nothing that works

```text
lab.py                      # + --cloud azure|gcp (default azure)
lab.yaml                    # Azure, unchanged
gcp.yaml                    # GCP source of truth (new)
gcp.local.example.yaml      # project id / number, region; real gcp.local.yaml is git-ignored
labkit/                     # Azure modules, unchanged
labkit/gcp/                 # one module per layer, each exposing up(c, cfg, n)
    rest.py  config.py  apis.py  identity.py  build.py  app.py
    monitoring.py  pubsub.py  state.py  agents.py  teardown.py
app/                        # same Flask app + Dockerfile
agents/architect/           # Azure hosted agent, unchanged
agents/gcp/sre/             # ADK SRE agent + Dockerfile
agents/gcp/architect/       # ADK architect (A2A server) + Dockerfile
sre/                        # instruction text shared by both clouds
tests/                      # offline: config, names, layer graph
docs/gcp/                   # this brief, layer notes, ADRs
```

Shared helpers (`each`, `parallel`, the journal writer) move to `labkit/common.py` only when GCP needs a
second copy. A `src/` layout or a provider interface comes back only once both clouds work and the tests
pin their behavior.

## 4. GCP design, minimal profile

```mermaid
flowchart LR
    CLI[lab.py fault] -->|PATCH service: FAULT_MODE=errors| APP[Cloud Run app]
    APP -->|request_count 5xx| MON[Cloud Monitoring alert]
    MON --> PS[Pub/Sub topic]
    PS -->|push + OIDC token| SRE[ADK SRE agent, Cloud Run]
    SRE -->|A2A, ID token| ARCH[ADK architect, Cloud Run]
    SRE -->|read| OBS[Logging / Monitoring APIs]
    SRE -->|route traffic to last good revision| APP
    SRE --> FS[Firestore incidents]
    SRE --> GEM[Vertex AI Gemini]
    ARCH --> GEM
```

Layers, in order (each one a module with `up(c, cfg, n)`, a probe for `status`, and teardown):

| Layer | Creates | Needs |
|---|---|---|
| `apis` | enable run, cloudbuild, artifactregistry, monitoring, logging, pubsub, firestore, aiplatform, iam | |
| `identity` | service accounts `app`, `sre`, `architect`, `push`; resource-level role bindings only | apis |
| `build` | Artifact Registry repo (cleanup policy: keep 2), Cloud Build from a GCS source tarball (no local Docker) | identity |
| `app` | Cloud Run `app`: min 0 / max 2, IAM-authenticated (no `allUsers`), first revision tagged `good` | build |
| `state` | Firestore (native mode), collection `incidents`, doc id = incident id | apis |
| `agents` | Cloud Run `sre` and `architect`, Gemini model pinned in `gcp.yaml` | build, state |
| `monitoring` | alert policy on `run.googleapis.com/request_count` 5xx, Pub/Sub channel, push subscription to `sre` | app, agents |

Decisions that come from Cloud Run itself:

- **Fault = a config change, like Azure.** `fault --mode errors` PATCHes the service with
  `FAULT_MODE=errors`. That creates a new revision, which receives 100% of the traffic.
- **The only write tool = rollback.** It sends 100% of the traffic back to the revision tagged `good`.
  The `sre` service account gets `roles/run.developer` on that one service, not on the project.
  Before the call, a plain Python check (not the LLM) verifies: target = `app`, action in the allowlist,
  at most one remediation per incident. No shell, no free-form API calls.
- **Push deadline.** Pub/Sub push waits at most 600 s for the ack. The agent caps its steps and tool calls to
  finish well within that. On a retry, the Firestore record (`open`, `remediated`, `closed`) stops a second
  rollback. The alert's closed notification only closes the record.
- **No background work after the response.** Cloud Run throttles CPU once the response is sent.
- **Known URLs before the first deploy.** A Cloud Run URL is
  `https://<service>-<project-number>.<region>.run.app`, so `names()` can derive the A2A agent card URL.
  No second revision is needed just to learn it.

Private profile (later): internal ingress, Direct VPC egress, Private Google Access, and a gateway on Cloud
Run in front of Vertex. Pub/Sub push counts as internal traffic for internal-ingress services
(Cloud Run ingress doc). Check every private path live, not just its configuration.

## 5. Cost: to measure, not to promise

At lab volume, Cloud Run, Pub/Sub, Firestore and Cloud Build likely stay within the free tiers.
Things that do cost money:
- the alert policy (alerting pricing has changed; read the current page before quoting);
- Gemini tokens;
- Artifact Registry above 0.5 GB;
- logs above the free allotment.

A project budget alert only notifies; it doesn't cap. The real cap is in the code: steps, tokens and
incidents per hour, and Cloud Run max instances. For comparison, the Azure lab's two SRE Agents alone cost
about USD 21/day.

## 6. Phases: one slice at a time, each tested, documented, committed

| Phase | Scope | Done when |
|---|---|---|
| 0 | `tests/` offline: `load()` + `check()` on `lab.yaml`, `names()` stable, every `NEEDS` entry is a layer and the graph has no cycle | `python -m pytest tests` passes; Azure commands unchanged |
| 1 | `gcp.yaml`, `labkit/gcp/config.py` + `rest.py`; `--cloud gcp status`, `up apis` (+ `--dry-run`) | wrong-project guard (project id **and** number from `gcp.local.yaml`); idempotent re-run |
| 2 | Part 1 slice: identity, build, app, state, agents (SRE only), monitoring; `fault`, `down`, `leftovers` | live: fault, alert, push, investigation, rollback, recovery seen; teardown leaves nothing |
| 3 | architect over A2A, knowledge tool over MCP (`architecture.md` packaged in the image) | logs show a real A2A task and an MCP tool call; grounded answer |
| 4 | options: private profile; cross-cloud A2A (section 7) | denied paths denied, intended paths work |
| 5 | costs measured, README section, diagrams (private folder) | commands in the README all ran live |

## 7. Cross-cloud A2A (Phase 4, not verified)

- **GCP agent calls the Azure SRE Agent.** Agent to Agent accepts A2A 1.0 callers that use an Entra
  managed-identity token (scope `https://azuresre.ai/.default`). A Google service account could get one through
  a user-assigned identity with a federated credential that trusts Google.
- **Azure SRE Agent calls the GCP architect.** An outgoing connection sends an Entra token, while Cloud Run IAM
  expects a Google ID token. The ADK service would have to allow the call through and validate the Entra JWT
  itself. First check that outgoing connections accept a non-SRE agent card.

## 8. Open decisions (needed before Phase 1)

- Use a dedicated GCP project and billing account? Deleting the project is a valid teardown, but its id stays
  reserved for 30 days.
- Region and Gemini model: check availability in the chosen region (or the `global` endpoint) and current prices.
- Use the Google Cloud SDK only for `gcloud auth application-default login`, the way `az` is used here only to log in.
- Choose the flag name: `--cloud gcp` in `lab.py` (proposed) or a separate `gcp.py`.

## 9. Rules for the coding agent

- Same as the Azure lab: raw REST with the official auth library for tokens only. Print every call as
  `METHOD url -> status`. Use idempotent PUT/PATCH, poll long-running operations in one place, and log every
  change to the journal.
- ADK and the A2A/MCP libraries are for the agents' runtime, not for provisioning.
- Before coding a layer, check its API version, region support and price on the official page.
  Cite them in the commit message.
- Keep project ids, numbers, billing ids and tokens out of git and out of logs. Don't use service-account keys.
- Don't put a command in the README until it has run live. Record deviations from this brief here.
