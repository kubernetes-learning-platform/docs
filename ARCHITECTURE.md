# kubernetes-learning — Architecture & Repository Plan

> Planning output, 2026-11-02, updated by the decision records. [ADR 0001](adr/0001-hosting-and-harness-transport.md): the harness speaks WebSocket only (its hosting plan is superseded). [ADR 0002](adr/0002-learner-driven-scenarios-and-scale-target.md): the learner drives, the agent is an optional helper that acts when asked, scenarios replace lessons, RabbitMQ handles sandbox start and teardown, and the design target is 30 concurrent sandboxes. [ADR 0003](adr/0003-course-vm-hosting.md): one course-provided VM runs the stack, `envmgr` and the sandboxes, and is reached over Tailscale. [ADR 0004](adr/0004-node-machines-in-the-sandbox.md): the cluster nodes are Sysbox system containers inside the sandbox VM, and the VM is the learner's workstation. [ADR 0006](adr/0006-staging-and-infra-as-code.md): until the course VM arrives, one environment on two of Filip's machines runs everything, and every release deploys itself there. [ADR 0007](adr/0007-public-app-with-provider-sign-in.md): the app is public, behind GitHub and Google sign-in. Builds on the original brief in [PROJECT-BRIEF.md](PROJECT-BRIEF.md), which is still the source for the cluster design and the agent tool list. This document decides **how the work is split into repos, services, machines and code**.
>
> **"kubernetes-learning" is a placeholder name** (the old working name is dropped). See [§12](#12-naming) for where the name appears and when to replace it.
>
> Labels, same as the brief: **DECIDED** = agreed by the team · **DEFAULT** = proposed, not objected to · **OPEN** = not decided. New label: **CALL** = chosen during this planning pass to keep things moving; change freely.

---

## 0. At a glance

| | Count | What |
|---|---|---|
| **Repos** | **7** | `docs` (parent), `contracts`, `sandbox`, `api`, `web`, `platform`, and the private `infra`. An eighth, `scenarios`, is created once the flow is up and working (DECIDED). |
| **Services we write** | **4** | `web`, `api`, `envmgr`, `harness` |
| **Off-the-shelf services** | **3** | Postgres, Traefik (reverse proxy, DECIDED; Caddy in local dev), RabbitMQ (sandbox start and teardown, DECIDED) |
| **Machines** | **2** | One environment on two of Filip's machines: `hetzner` runs the stack, and `oracle` runs `envmgr` and the sandboxes ([ADR 0006](adr/0006-staging-and-infra-as-code.md)). It moves to the course-provided VM (16 vCPU, 32 GB) if that arrives. |
| **Libraries we write** | **4** | Contracts (C# + TS), SandboxClient, Scenarios, Agent |
| **REST controllers** | **4** | Auth, Sessions, Scenarios, Events (+ 1 WebSocket endpoint) |
| **gRPC services** | **1** | EnvironmentManagerService (in `envmgr`) |
| **Other build outputs** | **3** | Sandbox template (a qcow2 image), node image (systemd, sshd, k3s), scenario demo images |
| **Infra code** | **1** | One Ansible playbook in the private `infra` repo sets up every machine. The machines themselves aren't created by code ([ADR 0006](adr/0006-staging-and-infra-as-code.md)). |

### Scope decisions (DECIDED, latest changes in [ADR 0002](adr/0002-learner-driven-scenarios-and-scale-target.md))

| Topic | Decision | Consequence |
|---|---|---|
| **Product** | **One click gives you a ready cluster and a real terminal, with full `kubectl` freedom.** You start with a scenario or a blank cluster (CALL). | The learner drives. Everything except the helper works with no LLM. |
| **Helper** | **Optional, and acts only when asked.** It shows every command, then asks feedback questions it writes itself. | A helper turn only starts from a learner's message or answer. There's no control lock and no take-control step (§6.1). |
| **Scenarios** | **3–5 from simple to complex, one folder each, on one shared sandbox template.** Automatic checks on real behaviour, and reset goes back to the step's start. | Adding a scenario is a folder and a PR. The list, and whether Helm is included, are decided later (OPEN). |
| **Demo shape** | **Final demo by June 2027**, on a projector from Filip's laptop, on the public site, plus 1–2 extra sessions for graders to try | Graders open the public site, with their email on the list ([ADR 0007](adr/0007-public-app-with-provider-sign-in.md)) · no spectator mode · the mobile layout is nice-to-have |
| **Scale** | **Design target: 30 concurrent sandboxes.** Provision only what the demo needs. | A capacity cap and a wait line, no single-host assumptions, a load test in Milestone 5 (§3.3). Multiple `api` instances, high availability and autoscaling stay out of scope. |
| **Work queue** | **RabbitMQ for sandbox start and teardown only.** | Requests wait for capacity and survive `envmgr` restarts. Live streams stay direct. |
| **Progress** | **Saved per account.** No admin tools. | The home screen shows what you've finished and what's next. |
| **Hosting** (2026-12-19, [ADR 0006](adr/0006-staging-and-infra-as-code.md)) | **One environment, `hetzner` and `oracle`, and every release deploys itself to it.** It moves to the course-provided VM ([ADR 0003](adr/0003-course-vm-hosting.md)) if that arrives. The stack is a Helm chart on single-node k3s, and Traefik serves our domain with a DNS-01 certificate ([ADR 0005](adr/0005-stack-on-k3s-with-helm.md)). Sandboxes are VMs if the course VM has nested virtualization (OPEN), with Sysbox node machines inside ([ADR 0004](adr/0004-node-machines-in-the-sandbox.md)). | The app is public, so it has real sign-in ([ADR 0007](adr/0007-public-app-with-provider-sign-in.md)). `api` and `envmgr` are on different machines and talk over Tailscale. vsock is gone ([ADR 0001](adr/0001-hosting-and-harness-transport.md)): the harness speaks WebSocket for every provider. |
| **BYO repo** | **Stretch goal** | MVP sandboxes are fully offline. Registry/package egress, building in the sandbox and opening apps in the browser all come after Milestone 5. |
| **Traffic** | **Static edges + scenario probe** | `routes-to` edges come from Endpoints. demo-web replies with its pod name, and a probe pod lets the canvas animate hits per pod. No network plugin changes. |

---

## 1. Team & ownership

| Person | Owns | DECIDED |
|---|---|---|
| **Filip** | Infra for every repo (CI, lint, releases, deploy), the course VM and the tailnet, `contracts`, `sandbox` (envmgr + harness + sandbox template), the **Agent** and **Scenarios** libraries, and the curated scenarios | ✅ |
| **Angela and Matea** | `api` and `web`, split **by feature across both repos** (2026-11-19): each takes whole features through `api` and `web`, so one person owns each feature and its contract end to end. Together: auth, sessions, the WebSocket gateway, persistence, the event log, queue integration and progress in `api`; the topology canvas, scenario panel, chat and question card, terminal, config inspector and timeline/replay in `web` | ✅ |

People help across lines when needed (DECIDED). Filip owns the most, but most of it (contracts, CI, sandbox) has to exist before `api` and `web` can go far.

Ownership is enforced by repo boundaries. Every repo's `.github/CODEOWNERS` requests Filip's review on every PR; merging needs one approval from anyone else with write access (§8).

---

## 2. Repositories

All seven live in the GitHub organization [`kubernetes-learning-platform`](https://github.com/kubernetes-learning-platform), so container images, packages and releases sit together. GitHub has no nested repos, so the org is the container and `docs` is the parent repo everything links from. An eighth repo, `scenarios`, is created **once the flow is up and working** (DECIDED, [ADR 0002](adr/0002-learner-driven-scenarios-and-scale-target.md)). Until then, the first scenario lives in `api/scenarios/` and its custom images in `sandbox/images/`.

| Repo | Contains | Ships | Owner |
|---|---|---|---|
| **`docs`** (parent) | Architecture, features, the original brief, ADRs. The hub that links every other repo. | Nothing | Filip (everyone contributes) |
| **`contracts`** | Protobuf schema for the whole system + codegen | NuGet `KubernetesLearning.Contracts`, npm `@kubernetes-learning-platform/contracts` → GitHub Packages | Filip |
| **`sandbox`** | `envmgr`, `harness`, `SandboxClient` library, dev CLI, the definition of the sandbox template, scenario demo images | envmgr binary + harness binary → GitHub Releases · NuGet `KubernetesLearning.SandboxClient` · sandbox template → the course VM · scenario images → GHCR | Filip |
| **`api`** | ASP.NET Core backend + Scenarios library + Agent library + the first scenario | `api` image → GHCR | Angela and Matea, by feature (Scenarios + Agent: Filip) |
| **`web`** | Next.js frontend | `web` image → GHCR | Angela and Matea, by feature |
| **`platform`** | Reusable CI workflows, canonical lint configs, dev Compose | Nothing at runtime; other repos call its workflows | Filip |
| **`infra`** (private) | The Ansible playbook, roles and inventories for every machine, and the deploy workflows on self-hosted runners ([ADR 0006](adr/0006-staging-and-infra-as-code.md)) | Nothing; it sets up the machines and deploys releases to them | Filip |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/repos-dark.svg">
  <img src="assets/diagrams/repos-light.svg" width="100%" alt="The five code repositories and the packages that connect them. Every repo calls the CI workflows in platform.">
</picture>

### Why this shape (CALL)

- **Grouped by owner, not one repo per service.** Nine repos for three people is overhead with no payoff.
- **envmgr + harness + SandboxClient share a repo.** They are the two ends of one private protocol and the client for it. A protocol change is one PR, and one CI run can test all three together (the process provider, the real harness, the real client).
- **SandboxClient lives in `sandbox`, not `api`.** Everything about talking to a sandbox belongs to Filip. `api` uses one interface, `ISandboxSession`, and never touches frame correlation, reconnects or relay details.
- **The Agent lives in `api`, not its own repo.** It runs in the api process (DECIDED) and changes constantly during Milestones 4 and 5. A separate repo would mean publishing a package for every prompt or tool tweak.
- **Scenarios get their own library, not part of the Agent** (CALL). They must work with the helper off, so `KubernetesLearning.Scenarios` has no LLM dependency. The Agent references it, not the other way round.
- **`contracts` is its own repo** because everyone depends on it. It gets SemVer versions, `buf lint`, and `buf breaking` against `main` in CI. A bot moves the consumers to each new version (§8), so a schema change needs no follow-up PR.
- **`docs` is separate from `platform`** (DECIDED by Filip: the parent repo holds the documentation). Docs changes like a new ADR or a scenario idea don't go through the CI/deploy repo.
- **`infra` is private** (DECIDED, [ADR 0006](adr/0006-staging-and-infra-as-code.md)). It describes the real machines and runs on self-hosted runners, which must never serve a public repo.
- **`platform` holds anything shared that isn't code a service runs or documentation.** Each other repo's CI file is about 10 lines that call a reusable workflow from here.

### Rejected repo layouts

- **Monorepo with CODEOWNERS.** Simplest for keeping contracts in sync, but the team wants each person's work to be clearly theirs at repo level.
- **One repo per service/library (8–9 repos).** Too much release and versioning overhead for three people.
- **Agent in its own repo.** The publish → bump → test loop is too slow for the most-iterated code in the project.

---

## 3. Runtime architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/system-map-dark.svg">
  <img src="assets/diagrams/system-map-light.svg" width="100%" alt="The runtime architecture: a browser in the tailnet, and on the course VM the stack, envmgr and one sandbox per session.">
</picture>

Everything in the brief's §2–§5 still holds, except hosting, which [ADR 0003](adr/0003-course-vm-hosting.md) replaces, the harness transport, which [ADR 0001](adr/0001-hosting-and-harness-transport.md) replaces, and the product shape, which [ADR 0002](adr/0002-learner-driven-scenarios-and-scale-target.md) replaces. Additions from this plan:

- **Reverse proxy:** k3s's bundled Traefik (DECIDED, [ADR 0005 §2](adr/0005-stack-on-k3s-with-helm.md#2-ingress-k3ss-bundled-traefik-decided)), and Caddy with the same three routes in local dev. One origin for the browser: `/` → web, `/api/*` and `/ws/*` → api. Cookies stay same-origin and there's no CORS setup. It listens on `hetzner`'s public address (DECIDED, [ADR 0007](adr/0007-public-app-with-provider-sign-in.md)) and serves our Cloudflare domain with a certificate that cert-manager gets through the DNS-01 challenge (DECIDED, [ADR 0005 §3](adr/0005-stack-on-k3s-with-helm.md#3-tls-cert-manager-with-cloudflare-dns-01-decided)). The app needs HTTPS for more than privacy: browsers only give secure contexts (clipboard, `crypto.randomUUID`) to HTTPS pages. It's off-the-shelf like Postgres, so the DECIDED rule "only web and api are images we build" still holds.
- **Harness traffic reaches api through envmgr** (brief §5's recommendation, adopted as CALL). envmgr relays each harness connection as one bidirectional gRPC `Connect` stream per session. api has one code path regardless of provider, and the sandbox never needs a route to api.
- **RabbitMQ for sandbox start and teardown only** (DECIDED). Starts arrive in bursts and capacity is limited, so requests wait in a work queue, and `envmgr` takes one only when it has room. Chat, tool calls, terminal, topology, checks and the event log never touch the broker: they're per-session, ordered and latency-sensitive, so they stream directly.

### 3.1 Hosting

**DECIDED** by Filip, 2026-12-19 ([ADR 0006](adr/0006-staging-and-infra-as-code.md)). There is one environment, on two of Filip's machines, with no staging or prod. [ADR 0003](adr/0003-course-vm-hosting.md)'s course-provided VM (16 vCPU, 32 GB RAM, full root access) hasn't arrived. If it does, the environment moves there, and both rows below share that machine.

| Host | Runs |
|---|---|
| **`hetzner`**, a cloud VM (x64, 2 vCPUs, 3.7 GB) | **The stack:** `web`, `api`, Postgres and RabbitMQ from one Helm chart on single-node k3s, behind k3s's Traefik (DECIDED, [ADR 0005](adr/0005-stack-on-k3s-with-helm.md)) |
| **`oracle`**, a cloud VM (arm64, 2 cores, 12 GB) | **`envmgr`**, a systemd service on the host, and **the sandboxes**, one per session, from the `SysboxProvider` (§3.2) |

- **Only the app is public** (DECIDED, [ADR 0007](adr/0007-public-app-with-provider-sign-in.md)). Traefik's 80 and 443 on `hetzner` are open to the internet, and only listed people can sign in. Nobody needs Tailscale to use the app. Apart from SSH with a key, nothing else on either host answers from the internet.
- **Our own domain.** A DNS-only Cloudflare record points at `hetzner`'s public address. cert-manager gets the certificate through DNS-01.
- **The hosts reach each other over Tailscale.** `api` calls `envmgr`'s gRPC service on `oracle` over plain HTTP/2, on a port that admits only `hetzner` (CALL). The address still comes from each `ProvisionResult`, not from a single setting, so nothing assumes one sandbox host.
- `envmgr` connects to RabbitMQ on `hetzner`'s Tailscale address with its own credentials (CALL). Sandboxes can't reach it.
- Services bound to a Tailscale address must start after Tailscale.

### 3.2 Sandboxes and their network

The sandbox type depends on whether the VM supports nested virtualization (**OPEN** until checked, platform#6). The cluster's nodes are the same either way ([ADR 0004](adr/0004-node-machines-in-the-sandbox.md)):

| | KVM available (the plan) | No KVM (the fallback) |
|---|---|---|
| **Sandbox** | A small VM per session, run with QEMU/libvirt by the `QemuProvider`. The VM is the workstation: the learner's shell and the harness. | A Sysbox workstation container per session, on its own Docker network, run by the `SysboxProvider` |
| **Nodes** | `cp`, `w1`, `w2`: Sysbox system containers with systemd, sshd and k3s, in the VM's Docker | The same node image, in the course VM's Docker |
| **Copies** | Linked clones: qcow2 files backed by one template image | One node image and one workstation image, copied on write |
| **Identity** | cloud-init (NoCloud) writes the address and the one-time token | `envmgr` puts the same `harness.env` file in the workstation container |

- The learner has no sudo and no Docker access on the workstation, and root only inside the nodes, through `ssh` and `sudo` there ([ADR 0004 §3](adr/0004-node-machines-in-the-sandbox.md#3-who-can-do-what-inside-the-sandbox-decided)).

- Sandboxes sit on their own isolated network: a libvirt bridge (`10.67.0.0/24`, CALL) with no route to the internet or the host network.
- `envmgr`'s harness endpoint listens on the host's address on that network, `10.67.0.1:7071` (CALL). It is the **only** thing a sandbox can reach: nftables rules drop traffic to the internet, the Tailscale address, the stack and other sandboxes.
- Each sandbox gets a static address on that network from `envmgr`.
- MVP sandboxes stay fully offline. BYO-repo egress (stretch) would mean NAT on this network with the stack and the tailnet still blocked.

### 3.3 Design target: 30 concurrent sandboxes

**DECIDED** by Filip ([ADR 0002](adr/0002-learner-driven-scenarios-and-scale-target.md)). Planning for more usage than the demo needs leads to better decisions. **Nothing beyond what the demo needs gets provisioned.** Everything below except the target itself is CALL:

| Area | Decision |
|---|---|
| **Machines** | Two roles, the **stack** and the **sandbox host**, connected by configured addresses. Today they're `hetzner` and `oracle`. Nothing may assume they're the same machine, or different ones, or that there's only one sandbox host. |
| **Capacity** | A hard cap per host, `Sandbox__MaxConcurrent`, set from that host's RAM. It counts every sandbox until it's destroyed. Over the cap, a session waits: `SessionStatus{queued, position}`. There is no warm pool ([Milestone 2 plan](plans/milestone-2.md)): every start is a cold one, and the starting screen shows its stages. |
| **RAM** | The real limit. 4 GB per sandbox is an estimate: 30 would need about 120 GB before any sharing between identical clones. Measure real usage on the VM (platform#17), including KSM memory sharing between clones. |
| **`api`** | One instance. 30 sessions should fit, and the load test confirms it. |
| **Event log** | Persist-then-broadcast stays. Terminal output is batched (about 50 ms) before it's written, so typing doesn't mean one database row per chunk. |
| **LLM** | A global limit on concurrent helper turns (`Agent__MaxConcurrentTurns`) on top of the per-session token budget. |
| **Relay drops** | When `envmgr` restarts, every session reconnects at the same moment, so redials use backoff **with jitter**. |
| **Load test** | 30 scripted sessions against `FakeSandboxSession`, plus as many real sandboxes as the course VM holds. |

---

## 4. Services and their entry points

### 4.1 `api` — ASP.NET Core (.NET 10) · Angela, Matea + Filip

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/api-dark.svg">
  <img src="assets/diagrams/api-light.svg" width="100%" alt="Inside the api process: controllers and the socket face the browser, LiveSession holds one running lab, EventFanout persists then broadcasts, and the Scenarios, Agent and SandboxClient libraries sit behind it.">
</picture>

**REST controllers** (JSON bodies, defined as Protobuf messages in `rest.proto`, serialized with proto3 JSON mapping, CALL):

| Controller | Routes | Purpose |
|---|---|---|
| `AuthController` | `GET /api/auth/methods` · `GET /api/auth/login/{provider}` · `POST /api/auth/login` · `POST /api/auth/logout` · `GET /api/auth/me` | GitHub and Google sign-in on the deployed site, name only in local development (DECIDED, [ADR 0007](adr/0007-public-app-with-provider-sign-in.md)). The providers return to `/api/auth/callback/github` and `/api/auth/callback/google`, which their handlers own. |
| `SessionsController` | `POST /api/sessions` (body: `scenarioId?`, none means a blank cluster; `repoUrl?` is stretch) · `GET /api/sessions` · `GET /api/sessions/{id}` · `DELETE /api/sessions/{id}` | Start/list/inspect/end. A start creates a `queued` session. Enforces one active session per user (DEFAULT). One scenario per session: picking another starts a new sandbox (CALL). |
| `ScenariosController` | `GET /api/scenarios` · `GET /api/scenarios/{id}` | Scenario catalog for the home screen, with this account's progress. Goals and hint counts are included. Hint text arrives over the socket (`HintRequest`), and the `helper` notes and `solution` are never sent (CALL). |
| `EventsController` | `GET /api/sessions/{id}/events?afterSeq=&limit=` | Event log pages for timeline + replay. Returns `application/x-protobuf` `EventBatch`. |

**WebSocket endpoint** (minimal API, not a controller): `GET /ws/sessions/{id}`. Binary frames, each one `ClientMessage` or `ServerMessage` from `session.proto`.

| Browser → api (`ClientMessage`) | api → Browser (`ServerMessage`, each with a per-session `seq`) |
|---|---|
| `ChatSend` · `TerminalInput` · `TerminalResize` · `TerminalOpen{terminalId, target}` · `TerminalClose{terminalId}` · `ApplyManifest{requestId, yaml}` · `ManifestRequest{requestId, entityId}` · `HelperStop` · `AgentAnswer{questionId, optionId \| text}` · `HintRequest{stepId}` · `ScenarioNext{stepId}` · `StepReset{stepId}` · `Resync{afterSeq}` | `SessionStatus{queued, position \| starting \| live \| reconnecting \| ended \| failed}` · `HelperState{idle \| acting \| waiting \| off}` · `ChatDelta` · `ChatMessage` · `ToolCallStarted` · `ToolCallFinished` · `AgentQuestion{questionId, text, options[]}` · `AgentQuestionClosed` · `TerminalOutput` · `TerminalOpened{terminalId, target}` · `TerminalClosed{terminalId}` · `TerminalExited{terminalId, exitCode}` · `TopologySnapshot` · `TopologyDiff` · `ClusterEvent` · `ViewIntent` · `FaultMarked` · `FaultReverted` · `TrafficSample` · `ScenarioProgress` · `HintRevealed` · `ManifestResponse` · `ApplyResult` · `Error` |

Every `ServerMessage` also carries its time and an `actor` (learner, helper, scenario or system), which says whose terminal output or chat message it is. The messages are those of contracts `v0.1`. The inspector fetches one resource's YAML on demand with `ManifestRequest`; snapshots and diffs carry no YAML (DECIDED, [schema plan](plans/schema-v0.1.md)).

Health: `MapHealthChecks("/healthz")`, not a controller.

**Internal services** (`KubernetesLearning.Api`, Angela and Matea):

| Area | Classes | Role |
|---|---|---|
| Sessions | `SessionService`, `SessionRegistry`, `LiveSession`, `IdleReaper` | Create/end sessions. Each live session holds its sandbox session, scenario runner, optional agent runner, subscribers and helper state. Terminal input and `ApplyManifest` are refused while the helper is acting (§6.1). `IdleReaper` ends sessions idle > ~30 min (DEFAULT). |
| Provisioning | `ISandboxProvisioner`, `RabbitMqProvisioner` (Real mode), a fake (Fake mode, no broker) | Publishes start and teardown requests with publisher confirms, and consumes results and dead letters. If the broker can't be reached, a start returns "try again". Computes queue positions from its own `queued` sessions in Postgres, because RabbitMQ doesn't report them. |
| Realtime | `SessionSocketEndpoint`, `EventFanout`, `TopologyCache` | Assigns `seq`, **persists first, then broadcasts**, batching terminal output (about 50 ms) before writing it. Keeps the latest topology so a fresh socket gets a snapshot immediately. `Resync` replays from the store. |
| Sandbox link | `LiveSession` + `SandboxClient` | `envmgr` is a separate process and can restart. If the `Connect` stream drops, the session goes `SessionStatus{reconnecting}`, in-flight tool calls fail with a retryable error, `SandboxClient` redials with backoff and jitter, and the fresh `TopologySnapshot` sent on reattach replaces the cached topology (flow 10). |
| Persistence | `AppDbContext` (EF Core + Npgsql), `EventStore`, migrations | Tables below. |
| Auth | `ExternalSignIn`, `Accounts`, `AllowedEmails`, `AuthCookie`, `NameOnlyAuthProvider` | One path for GitHub and Google, and the name-only login, which exists only in Development. Details under **Sign-in** below. |
| Security | `SameOriginRule`, `SignInRateLimit`, `TrustedProxy` | What guards the public site, under **Sign-in** below |

**Scenarios library** (`KubernetesLearning.Scenarios`, Angela and Matea from Milestone 3; Filip reviews). No LLM dependency, so everything here works with the helper off (CALL):

| Area | Classes | Role |
|---|---|---|
| Catalog | `ScenarioCatalog`, `ScenarioDefinition` | Loads scenario folders: `scenario.yaml`, manifests and optional solutions. The format is in [ADR 0002 §4](adr/0002-learner-driven-scenarios-and-scale-target.md#4-scenarios-decided-a-folder-per-scenario-automatic-checks-reset-to-the-steps-start). |
| Runner | `ScenarioRunner` | One per live session with a scenario. Sends the files to the sandbox through the harness, applies a step's `start`, `enter` and `faults`, runs the checks about every 3 seconds and on topology changes, emits `ScenarioProgress`, handles `ScenarioNext` and `StepReset`, and records progress. |
| Seam to sandbox | `ISandboxSession` (from SandboxClient) | Files, exec, faults, checks, cluster state. |

**Agent library** (`KubernetesLearning.Agent`, Filip). No ASP.NET or EF dependency. It's the optional helper:

| Area | Classes | Role |
|---|---|---|
| Loop | `AgentRunner` | One per live session that uses the helper. `RunTurnAsync` only ever starts from a learner's message or answer, so the helper can't act on its own (CALL). Stops at the next tool boundary on `HelperStop`. Each turn starts with what the learner typed and what changed in the cluster since the last turn, built from the event log (CALL). |
| Seam to api | `IAgentEventSink` | Agent emits chat deltas, tool-call events, view intents and questions. api implements it with `EventFanout`. |
| Seam to sandbox | `ISandboxSession` (from SandboxClient) | Exec, files, faults, cluster state. |
| Seam to scenarios | `ScenarioRunner` | The current step's `helper` notes and `solution`, and `reset_step`. |
| LLM | `ILlmClient` + one implementation | Provider **OPEN**. |
| Tools | `ToolRegistry`, `ExecuteTools`, `ObserveTools`, `ViewTools`, `FaultTools`, `InteractionTools` | The typed tool set from brief §6, plus `revert_fault` and `start_traffic(service)` / `stop_traffic()` for the scenario traffic probe. `InteractionTools` holds `ask_user(question, options[])`, which suspends the turn until the answer becomes its result, and `reset_step()`, so the helper can act on a "reset it" answer. The cluster stays fixed at cp/w1/w2 for the MVP. `add_node` / `remove_node` (starting or removing a node container) are stretch goals. The topology is node-agnostic, so new nodes would show up on their own (CALL). |
| Budget | `TokenBudget` | Hard per-session cap (DEFAULT, number **OPEN**), plus a global limit on concurrent turns. When the budget runs out, the helper turns off and says so, and the scenario carries on (CALL). |

**Database** (CALL):

```
users           (id, display_name, email?, created_at)   UNIQUE (email)   -- lower case; name-only accounts have none
user_logins     (provider, subject, user_id, created_at)   PK (provider, subject)
sessions        (id, user_id, sandbox_id?, sandbox_host?, scenario_id?, repo_url?, status, tokens_used, created_at, ended_at?)
                UNIQUE (user_id) WHERE status IN ('queued', 'starting', 'live', 'reconnecting')   -- one active session per user
session_events  (session_id, seq, at, kind, payload bytea)   PK (session_id, seq)  -- append-only
scenario_progress (user_id, scenario_id, step_id, status, helper_demonstrated, updated_at)   PK (user_id, scenario_id, step_id)
data_protection_keys (id, friendly_name, xml)   -- ASP.NET Core Data Protection keys, via PersistKeysToDbContext
```

`user_logins.provider` is `github`, `google` or `name`, and `subject` is the provider's stable ID for the user. An account can have several logins, so GitHub and Google with the same email reach one account (DECIDED).

**Sign-in** (CALL unless marked; the decisions are in [ADR 0007](adr/0007-public-app-with-provider-sign-in.md) and the details in the [sign-in plan](plans/sign-in.md)):

- **Who gets in** (DECIDED). On the deployed site, a GitHub or Google account with a verified email on the list, `Auth__AllowedEmails`. Anyone else goes back to the login page and nothing is stored. The list is checked again on every request.
- **Closed by default** (DECIDED). Every endpoint and the socket answer 401 without a valid cookie, except the sign-in routes and `/healthz`.
- **Names.** In local development, `display_name` is trimmed and must be 1–40 characters with no control characters, or login returns 400 with `Error{INVALID_ARGUMENT}`. Names match without case, so "Alice", "alice " and "ALICE" are one account, which keeps the spelling from the first sign-in.
- **Find or create** runs one sign-in at a time, under a Postgres advisory lock, so two tabs signing in at once get the same account.
- **Cookie.** ASP.NET Core cookie authentication: `HttpOnly`, `SameSite=Lax`, `Secure` outside local dev, sliding expiry of 7 days, and 14 days after the sign-in at most (DECIDED). Logout deletes it.
- **Keys survive restarts.** The cookie is encrypted with Data Protection keys, kept in `data_protection_keys`, so a redeploy or pod restart doesn't sign everyone out.
- **Same origin.** A change, or a socket upgrade, whose `Origin` isn't our own host gets 403. There's no CORS policy.
- **Rate limit.** The provider sign-in routes allow 30 requests a minute per client address, then answer 429.
- **Socket upgrade.** `/ws/sessions/{id}` answers 401 before the upgrade without a valid cookie. Only the session's owner may connect (close code 1008).

`session_events.payload` is the serialized `ServerMessage`, so replay feeds the browser **exactly** what it saw live.

`scenario_progress` drives the home screen. A step the helper demonstrated still counts, and the flag records that it did (CALL).

### 4.2 `envmgr` — .NET 10 self-contained daemon on the course VM · Filip

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/sandbox-dark.svg">
  <img src="assets/diagrams/sandbox-light.svg" width="100%" alt="envmgr on the course VM (gRPC service, relay, reconciler, queue consumers, providers) and a sandbox VM (harness, watchers, three Sysbox node machines).">
</picture>

Runs as a systemd service directly on the course VM (CALL, [ADR 0003](adr/0003-course-vm-hosting.md)), outside the stack, because it needs `/dev/kvm` and libvirt. libvirt runs the sandbox VMs, so they survive `envmgr` restarts.

No REST controllers. **One gRPC service** on a host address only the stack can reach (CALL):

| gRPC `EnvironmentManagerService` | Purpose |
|---|---|
| `CreateSandbox` | Creates a sandbox. Returns sandbox id + status. Used by the `sbx` dev CLI; in Real mode, `api` starts sandboxes through the work queue (CALL). |
| `DestroySandbox` | Stops and deletes the sandbox, and frees its IP lease and token. Used by the `sbx` dev CLI; in Real mode, `api` uses the work queue (CALL). |
| `GetSandbox` / `ListSandboxes` | Status. `ListSandboxes` is for debugging and demo (CALL). |
| `WatchSandbox` | Stream: `booting → cluster_ready → failed / destroyed`. |
| `Connect` | Bidirectional `HarnessFrame` stream. envmgr pipes it to the harness. |

**Harness endpoint** (where the harness dials in, DECIDED): one WebSocket endpoint, `/harness`, for every provider. Each sandbox gets a one-time token at create time, and the harness's first frame is `Hello{sandboxId, token, version}`.
- QEMU provider: listens on the host's address on the sandbox network, `10.67.0.1:7071` (CALL). cloud-init writes the token into the VM.
- Sysbox fallback: the same endpoint, reachable from each session's Docker network. The token is in the same `harness.env` file, never an env var on the workstation container, which every `docker exec` would see.
- Process provider (tests and quick local runs): the harness is a child process with its settings in env vars.

**Work queue** (DECIDED, details CALL, [ADR 0002 §6](adr/0002-learner-driven-scenarios-and-scale-target.md#6-rabbitmq-for-sandbox-start-and-teardown-only-decided); the queue names and settings are in [plans/work-queue.md](plans/work-queue.md)):
- `envmgr` consumes `ProvisionRequest` and `TeardownRequest` with manual acks. It takes one start at a time, only while it has fewer than `Sandbox__MaxConcurrent` sandboxes, and takes teardowns always.
- Redeliveries happen, so it records `requestId` with the sandbox and handles repeats idempotently.
- It publishes `ProvisionResult{requestId, sandboxId, host}`, then acks. `host` is its own gRPC address.
- After repeated failures (the queue's delivery limit), a request dead-letters and `api` marks the session failed.
- Queues are quorum queues with one member, for the delivery limit and dead-lettering. One node gives no fault tolerance, which is accepted.
- A second sandbox host later is one more consumer, with no scheduler to write, plus a teardown queue per host.
- It uses the official `RabbitMQ.Client`, with its own loop to reconnect: the client's automatic recovery covers neither a failed first connection nor a channel the broker closed. The harness never touches the broker, so Native AOT isn't affected.

**QEMU provider** (used if the course VM has KVM, built after the Sysbox provider and tested on a home Proxmox server, [ADR 0003 §3](adr/0003-course-vm-hosting.md#3-the-sandbox-type-depends-on-kvm-open-until-checked)):
- **Template:** a qcow2 image built by Packer with the QEMU builder from `sandbox/images/base/` (Ubuntu, Docker, Sysbox, kubectl, the node image, the harness, every scenario image), by the sandbox-template workflow on the course VM (platform#21).
- **Clone:** a linked clone per sandbox, a qcow2 file backed by the template, so creating one takes seconds. Domains are named `kl-sbx-<id>`, in a dedicated libvirt storage pool.
- **Identity:** a cloud-init NoCloud seed with a static address on `10.67.0.0/24` and user-data that writes `/etc/kubernetes-learning/harness.env` (sandbox id, token, envmgr URL). Every clone is otherwise identical.

Without KVM, the `SysboxProvider` runs the same node containers directly on the course VM, with a Sysbox workstation container per session ([ADR 0004 §4](adr/0004-node-machines-in-the-sandbox.md#4-without-kvm-decided-as-the-fallback)). Then `envmgr` stops node containers and reports their Docker events itself, because the workstation never gets the course VM's Docker socket. `oracle` runs the same provider today, so it was built first ([ADR 0006](adr/0006-staging-and-infra-as-code.md)).

**Internal services**:

| Area | Classes | Role |
|---|---|---|
| Providers | `ISandboxProvider`, `SysboxProvider` (`oracle` now, and the course VM's fallback without KVM), `QemuProvider` (the course VM, once platform#6 confirms KVM), `ProcessProvider` (tests and quick local runs) | Create / destroy / inspect / list |
| QEMU | `Virsh`, `DomainXml`, `CloudInitWriter` | Defines, starts, stops and deletes domains and their qcow2 overlays through `virsh` and generated domain XML (DECIDED). Writes the per-sandbox cloud-init seed. |
| Lifecycle | `SandboxRegistry`, `StateStore` (`/var/lib/kubernetes-learning`), `SandboxSweep` | Creates and destroys sandboxes, never more than `Sandbox__MaxConcurrent`. After a restart it re-adopts the ones it knows and destroys the ones it has no record of (DECIDED). `SandboxSweep` looks every 30 s: it destroys sandboxes past `Sandbox__MaxLifetime`, the hard backstop, set above `api`'s `Session__MaxLifetime`, and retries a destroy that failed. libvirt (or Docker) is the source of truth; `StateStore` keeps only tokens and IP leases. |
| Queue | `WorkQueueWorker`, `WorkQueueChannel` | The work queue above. |
| Relay | `HarnessRelay`, `HarnessWebSocketEndpoint` | Pairs each harness connection with its api `Connect` stream and buffers until both sides are present. If api's stream drops, the harness connection stays open. On reattach, envmgr sends the harness a `SnapshotRequest` (flow 10). |

### 4.3 `harness` — .NET 10 Native AOT, inside every sandbox · Filip

Runs on the workstation, the sandbox VM itself, as its own user, never on a node ([ADR 0004 §2](adr/0004-node-machines-in-the-sandbox.md#2-the-sandbox-vm-is-the-workstation-decided)). No controllers. One connection, one **frame router**:

| Component | Role |
|---|---|
| `Program` / `HarnessHost` | Reads `Harness__Url`, `Harness__SandboxId` and `Harness__Token` (from `/etc/kubernetes-learning/harness.env`, written by cloud-init, or by `envmgr` on the fallback, and readable only by the `harness` user, or from env vars in the process provider), and the optional `Harness__Nodes`, the node names, which the workstation image sets. Dials with retry and sends `Hello{sandboxId, token, version}`. |
| `IHarnessTransport` → `WebSocketTransport` | One `HarnessFrame` per binary WebSocket message. The interface stays so tests can use an in-memory transport. |
| `FrameRouter` | Dispatches by `oneof body` |
| `ExecHandler` · `PtyHandler` · `FileHandler` · `FaultHandler` · `CheckHandler` | The five request handlers. `ExecHandler` runs a command on the workstation, or on a node through `ssh <node>` as the harness's own user. `PtyHandler` opens the learner's terminals, up to 6 at once: a login shell as `learner` on the workstation, or `ssh` to a node from it, through the one sudoers rule that lets `harness` start them ([ADR 0004 §3](adr/0004-node-machines-in-the-sandbox.md)), each on a pseudo-terminal that keeps running when the link drops. `CheckHandler` runs a scenario's `resource`, `http` and `command` checks inside the sandbox, so they test real behaviour without an LLM. |
| `FaultLedger` | Records every fault (id, kind, targets, undo action) so it can be **reverted** and the UI can **mark** it. `StopNode` stops a node's container, `StopService` stops a unit inside a node, plus `DeletePod`, `BadImage` and later `Partition`. |
| `TrafficProbe` | Starts a probe pod (baked image) that curls a service in a loop. It tails the probe's logs, where demo-web replies with its pod name, and emits `TrafficSample{serviceId, hitsByPod}` about once a second. |
| `KubeProxy` · `KubeWatcher` · `ClusterWatch` | Watch nodes, pods, deployments, replicasets, services, endpoint slices and events through one `kubectl proxy` ([risk 1](#10-technical-risks-read-before-milestone-1)). More kinds, such as ingresses and StatefulSets, get added as scenarios need them, and so do Docker events for the node containers. |
| `TopologyModel` → `StatePublisher` | Normalized graph. Sends the cluster's phase, then a snapshot, on connect and on every `SnapshotRequest`, then revisioned diffs and events. |
| `ClusterBootstrap` | Reports `ClusterStatus` as the cluster boots: `BOOTING`, `NODES_UP`, `CONTROL_PLANE_READY`, then `READY` once `cp`, `w1` and `w2` are Ready, or `FAILED` after 5 minutes (CALL). The current phase goes out again on every new connection. A cluster that was up once never becomes `FAILED`, because scenarios stop nodes on purpose. |

### 4.4 `web` — Next.js (App Router) · Angela and Matea

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/web-dark.svg">
  <img src="assets/diagrams/web-light.svg" width="100%" alt="The lab screen: socket.ts feeds a topology store and a view store, which together draw the canvas, next to the terminal, scenario panel, helper chat and config inspector.">
</picture>

No controllers or API routes. It's a pure client of `api` through the proxy: pages that talk to `api` are client components, and the Next server never calls `api` (DECIDED 2026-11-19). Components and theming use **MUI** (DECIDED 2026-11-19), set up with `@mui/material-nextjs`. Every screen follows [DESIGN.md](DESIGN.md) (DECIDED 2026-12-10): one dark theme, white for actions, blue only for the helper. Pages never import each other (DECIDED 2026-12-10): a page's own code stays in its folder under `app/`, and shared code goes in `components/`, `state/` or `lib/`. Biome checks it in CI.

| Route | Screen |
|---|---|
| `/login` | Sign in with GitHub or Google, or with a name in local development |
| `/` | Scenario list with your progress, blank cluster start, resume active session |
| `/session/[id]` | The lab: topology canvas · terminal · scenario panel · helper chat · config inspector |
| `/session/[id]/replay` | The same lab, fed from `GET …/events` instead of the socket |

| Module | Role |
|---|---|
| `lib/socket/` | WebSocket client: protobuf-es encode/decode, reconnect with backoff. A new socket replays from the latest snapshot, so `web` never sends `Resync`. |
| `lib/api/` | REST client |
| `state/` (Zustand, CALL) | `topologyReducer` (applies snapshot/diff by revision), `viewReducer` (intents → camera), scenario, chat, helper state |
| `components/` | `TopologyCanvas` (React Flow + elkjs auto-layout, CALL), `ScenarioPanel` (goal, checks, hints, Next, reset, Start over), `ChatPanel`, `QuestionCard` (the helper's options + free text), `Terminal` (xterm.js), `ConfigInspector` (Monaco), `Timeline`, `QueuedScreen` |

The same reducers run live and in replay. Only the message source differs.

When api reports `SessionStatus{reconnecting}` (the link to `envmgr` dropped), the lab shows a banner and the canvas holds its last state until the fresh snapshot arrives.

The terminal and the editable inspector are the learner's, and read-only with a **Stop** button only while the helper is acting (§6.1). While a session is `queued`, the lab shows its position in line.

---

## 5. Contracts

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/contracts-dark.svg">
  <img src="assets/diagrams/contracts-light.svg" width="100%" alt="Which proto file crosses which boundary, and which package each consumer installs.">
</picture>

```
proto/kubernetes_learning/v1/
  common.proto     ids, timestamps, error
  envmgr.proto     EnvironmentManagerService, Sandbox, SandboxStatus
  harness.proto    HarnessFrame + hello / exec / pty / file / fault / check / snapshot-request messages
  topology.proto   Entity, Edge, TopologySnapshot, TopologyDiff, ClusterEvent, TrafficSample
  view.proto       ViewIntent: focus / highlight / annotate / show_config / clear
  session.proto    ClientMessage / ServerMessage for the browser socket, including helper questions and scenario progress
  jobs.proto       ProvisionRequest, ProvisionResult, TeardownRequest for the RabbitMQ work queue
  rest.proto       REST request/response bodies
```

The starting sketch in brief §5 maps directly onto these files.

- **C#:** one NuGet package with messages + gRPC client and server stubs (`Grpc.Tools`). The harness only uses the messages, and trimming drops the rest.
- **Transports:** the same `HarnessFrame` travels as one binary WebSocket message from the harness to envmgr, and as one gRPC stream message from envmgr to api. `jobs.proto` messages travel as RabbitMQ message bodies, covered by the same `buf lint` and `buf breaking` checks.
- **TypeScript:** protobuf-es generated into `@kubernetes-learning-platform/contracts`.
- **Versioning** (DECIDED 2026-11-14): every merge to `main` that changes the schema publishes a normal release. CI picks the version from the commit subject, which is the squashed PR title: a breaking `type!:` bumps the minor version while on `0.x`, `feat` and `fix` bump the patch, and other types publish nothing. CI pushes the `vX.Y.Z` tag itself, so there are no hand-made tags and no prereleases. A PR fails if `buf breaking` finds a break and its title has no `!`.
- **Consumers follow automatically:** after publishing, `contracts` notifies `sandbox`, `api` and `web`. A reusable bump workflow from `platform` sets the new version, builds and tests, and pushes `build: bump contracts to X.Y.Z` to `main`. If the build fails, it opens a PR for that repo's owner instead (§8).
- **Unblocking others:** `v0.1` was published before Milestone 1 (contracts#9), complete enough that `api` and `web` build the whole lab against real types.

---

## 6. Key flows

Diagrams for flow 1 and for flows 3 to 4:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/session-start-dark.svg">
  <img src="assets/diagrams/session-start-light.svg" width="100%" alt="Starting a session in eight steps, through the RabbitMQ work queue.">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/two-streams-dark.svg">
  <img src="assets/diagrams/two-streams-light.svg" width="100%" alt="The state stream from the cluster to the canvas, and the separate intent stream from the helper to the camera.">
</picture>

1. **Start a session.** web `POST /api/sessions` → `SessionService` creates a `queued` session → `ProvisionRequest` to RabbitMQ with a publisher confirm → `envmgr` takes it when it has room and creates a sandbox → `ProvisionResult` → api stores the host and opens `Connect` → harness sends `TopologySnapshot` → `TopologyCache`. With a scenario, `ScenarioRunner` then applies the first step. web opens `/ws/sessions/{id}` and receives `SessionStatus` (with its queue position while waiting), then the snapshot.
2. **Scenario step.** `ScenarioRunner` applies the step's `start` (or `enter` when arriving from the previous step) and any `faults` → it runs the checks about every 3 seconds and on topology changes → once all pass, `ScenarioProgress` goes out and progress is saved → the panel shows **Next**, and nothing changes in the cluster until the learner sends `ScenarioNext`.
3. **Two streams (DECIDED).** The canvas renders **only** from snapshot/diff, with the helper on or off. The camera moves **only** from `ViewIntent`. The helper's words never change the graph.
4. **Helper turn (DECIDED).** `ChatSend` → `AgentRunner.RunTurnAsync` → `HelperState{acting}`, and the terminal and inspector go read-only → LLM → tool calls through `ISandboxSession`, with every command mirrored into the terminal. View tools emit `ViewIntent` through the sink. Every outgoing message gets a `seq`, is persisted, then fanned out.
5. **Helper question (DECIDED).** The helper calls `ask_user(question, options[])` → `AgentQuestion` → `HelperState{waiting}`, and the terminal and inspector become writable again → the question card shows the options and free text → `AgentAnswer` (a normal chat message also counts as the answer, CALL) → the answer becomes the tool's result and the turn continues. If the answer is "reset it", the helper calls `reset_step()`.
6. **Stop.** `HelperStop` → the turn ends at the next tool boundary → `HelperState{idle}`.
7. **Reset (DECIDED).** `StepReset` or `reset_step()` → `ScenarioRunner` reverts the step's faults through the `FaultLedger`, deletes the scenario's namespaces, and applies the step's `start`. **Start over** is separate: it ends the session and starts a new one with a fresh sandbox (CALL). It's also the only reset for a blank cluster, and for anything changed outside the scenario's namespaces.
8. **Fault.** A fault such as `StopNode`, from the helper on request or from a scenario's `faults` → harness `FaultHandler` records it in `FaultLedger` → `FaultResult{faultId, targetIds}` → api emits `FaultMarked` → the UI badges the target. Meanwhile the watchers independently report the real effect (NotReady, pods rescheduling).
9. **Replay.** `/session/[id]/replay` pages through `EventsController` and feeds the same reducers.
10. **Relay drop** (CALL). The `Connect` stream between api and envmgr breaks when envmgr restarts or the stream fails. envmgr keeps the harness connection open and the sandbox keeps running. api sets `SessionStatus{reconnecting}`, fails in-flight tool calls with a retryable error, and `SandboxClient` redials with backoff and jitter, because every session reconnects at once. On reattach, envmgr sends the harness a `SnapshotRequest`, the fresh `TopologySnapshot` replaces api's cached topology, and the session is live again. Terminal output during the gap is lost. `envmgr`'s RabbitMQ connection recovers on its own, and requests wait in the queue meanwhile.
11. **Teardown.** `DELETE /api/sessions/{id}` or `IdleReaper` → `TeardownRequest` → envmgr stops and deletes the clone, and acks. The request survives an envmgr restart. envmgr's `Reconciler` enforces `Sandbox__MaxLifetime` as the backstop if api dies. A session cancelled while still queued gets a teardown as soon as its result arrives.
12. **Traffic.** The `start_traffic(demo-web)` tool → harness `TrafficProbe` → `TrafficSample` every ~1 s → the canvas animates Service→Pod edges by hit count. In the stuck-rollout scenario, you *see* v1 pods still answering.

### 6.1 Who drives (DECIDED, [ADR 0002](adr/0002-learner-driven-scenarios-and-scale-target.md))

The terminal and the editable config inspector belong to the learner by default. These states shape `session.proto`, which goes into contracts v0.1.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/helper-turn-dark.svg">
  <img src="assets/diagrams/helper-turn-light.svg" width="100%" alt="The helper is idle, acting or waiting. A turn only starts from the learner's message or answer.">
</picture>

| Helper is | Terminal + inspector | Helper can use |
|---|---|---|
| **Idle** | Writable. Input goes to the shared PTY, a real bash in the sandbox. Apply sends `ApplyManifest{yaml}`, and the harness applies it. | Nothing, because no turn is running |
| **Acting** on a request | Read-only, with a **Stop** button (CALL). Commands run on the **Exec channel**, so the LLM gets clean stdout/stderr/exit codes, and they're mirrored into the terminal as `agent$ <cmd>` + output (`TerminalOutput` with actor `helper`). A chat message sent now waits until the turn ends (CALL). | Observe, view, execute and fault tools |
| **Waiting** on its question | Writable | Nothing until the answer arrives |

---

## 7. Folder structure

Each repo keeps its scripts in `scripts/` (DECIDED 2026-11-19). Tool configs, `.github/`, the Dockerfile, and `platform`'s `deploy/`, `lint/` and `dev/` stay where they are.

- **Inside a .NET project** (DECIDED by Filip, 2026-12-12): interfaces go in `Abstractions/`, data types (records, enums, event args, results and EF entities) in `Models/`, exceptions in `Exceptions/` and extension-method classes in `Extensions/`, all at the project's root. Everything else lives in a feature folder. One type per file, named after the type. A type's namespace is the project plus its feature; the four kind folders never appear in a namespace. Documented in each repo's `AGENTS.md`, not enforced in CI.
- **Inside a `web` folder** (DECIDED by Filip, 2026-12-12): components, or a store with its reducer and selectors, sit at the folder's root with `types.ts`, `constants.ts` and `utils.ts`, and hooks live in a `hooks/` subfolder. Biome enforces it.

### `docs` (parent)
```
docs/
├── README.md            # project hub: overview, repo map, diagram, workspace layout
├── ARCHITECTURE.md      # this file
├── FEATURES.md          # every feature: what the user sees + how it works
├── PROJECT-BRIEF.md     # the original brief
├── adr/                 # architecture decision records, one file per decision (0001: harness transport, 0002: learner-driven scenarios + scale target, 0003: course VM hosting, 0004: node machines)
├── plans/               # plans for upcoming work: the v0.1 schema, Milestone 1
├── assets/diagrams/     # generate.py and the SVG sheets it writes; edit the script, never an SVG
└── LICENSE
```

### `contracts`
```
contracts/
├── proto/kubernetes_learning/v1/*.proto
├── buf.yaml                       # lint + breaking rules
├── buf.gen.yaml                   # protobuf-es codegen
├── dotnet/KubernetesLearning.Contracts/
│   └── KubernetesLearning.Contracts.csproj   # Grpc.Tools compiles ../../proto at build time
├── ts/
│   ├── package.json               # @kubernetes-learning-platform/contracts
│   └── src/gen/                   # generated, not committed
└── .github/workflows/            # ci.yml → platform's proto-ci action; pr.yml
```

### `sandbox`
```
sandbox/
├── src/
│   ├── KubernetesLearning.EnvManager/
│   │   ├── Program.cs
│   │   ├── Abstractions/ISandboxProvider.cs
│   │   ├── Grpc/EnvironmentManagerService.cs      # the only "controller"
│   │   ├── Relay/{HarnessRelay,HarnessWebSocketEndpoint}.cs
│   │   ├── Providers/Qemu/{QemuProvider,Virsh,DomainXml,CloudInitWriter}.cs
│   │   ├── Providers/Sysbox/SysboxProvider.cs     # `oracle` now; the course VM's fallback without KVM
│   │   ├── Providers/Process/ProcessProvider.cs   # tests and quick local runs: the harness as a plain process
│   │   ├── Lifecycle/{SandboxRegistry,StateStore,Reconciler}.cs
│   │   └── Queue/{ProvisionConsumer,TeardownConsumer}.cs
│   ├── KubernetesLearning.Harness/                # PublishAot=true
│   │   ├── Program.cs
│   │   ├── Abstractions/IHarnessTransport.cs
│   │   ├── Models/HarnessSettings.cs
│   │   ├── Exceptions/HarnessSettingsException.cs
│   │   ├── Hosting/{HarnessHost,FrameRouter}.cs
│   │   ├── Transport/{WebSocketTransport,HarnessConnection,Backoff}.cs
│   │   ├── Handlers/{Exec,Pty,File,Fault,Check}Handler.cs
│   │   ├── Diagnostics/{Log,HarnessVersion}.cs
│   │   ├── Faults/{FaultLedger,StopNode,StopService,DeletePod,BadImage}.cs
│   │   ├── Watch/{KubeWatcher,DockerWatcher}.cs
│   │   ├── Topology/{TopologyModel,TopologyPublisher}.cs
│   │   ├── Traffic/TrafficProbe.cs
│   │   ├── Cluster/ClusterBootstrap.cs
│   │   └── Native/Pty.cs                          # P/Invoke via LibraryImport
│   ├── KubernetesLearning.SandboxClient/          # NuGet, consumed by api
│   │   ├── Abstractions/{ISandboxSession,ISandboxSessionFactory,IFakeScript}.cs
│   │   ├── Models/{ExecResult,SandboxLink,LinkChangedEventArgs,FakeStep}.cs
│   │   ├── Extensions/SandboxClientServiceCollectionExtensions.cs
│   │   ├── Session/{EnvironmentManagerClient,SandboxSession}.cs   # sandbox#10: correlation, redials, the state stream
│   │   └── Fakes/                                 # FakeSandboxSession and Scripts/: a scripted cluster for api and web
│   └── KubernetesLearning.Sbx/                    # dev CLI: sbx create | list | exec | watch | destroy
├── tests/
│   ├── SandboxClient.Tests/
│   ├── EnvManager.Tests/
│   ├── Harness.Tests/
│   └── Integration.Tests/                         # envmgr + real harness + SandboxClient on the process provider
├── images/
│   ├── node/                                      # the node machine: systemd, sshd, k3s with its airgap images
│   ├── workstation/                               # the workstation for the Sysbox provider: learner and harness users, limits
│   ├── base/                                      # Packer (QEMU builder) → the qcow2 sandbox template, once the course VM has KVM
│   └── scenarios/                                 # custom scenario images, until the `scenarios` repo exists
│       ├── demo-web/                              # v1, v2; replies with its pod name ("typo tag" = a tag that doesn't exist)
│       └── traffic-probe/                         # tiny curl loop used by TrafficProbe
├── scripts/                                       # image builds
├── Directory.Build.props
└── .github/workflows/{ci,release}.yml             # → platform workflows
```

### `api`
```
api/
├── src/
│   ├── KubernetesLearning.Api/                    # Angela
│   │   ├── Program.cs
│   │   ├── Abstractions/{IAuthProvider,ISandboxProvisioner}.cs
│   │   ├── Models/                                # EF entities (User, Session, SessionEvent, ScenarioProgress), their enums, records
│   │   ├── Extensions/ClaimsPrincipalExtensions.cs
│   │   ├── Controllers/
│   │   │   ├── AuthController.cs
│   │   │   ├── SessionsController.cs
│   │   │   ├── ScenariosController.cs
│   │   │   └── EventsController.cs
│   │   ├── Realtime/{SessionSocketEndpoint,SocketConnection,EventFanout,TopologyCache}.cs
│   │   ├── Sessions/{SessionService,SessionRegistry,LiveSession,SessionStatuses,IdleReaper}.cs
│   │   ├── Provisioning/{RabbitMqProvisioner,FakeProvisioner}.cs
│   │   ├── Auth/{SignInSetup,ExternalSignIn,Accounts,AllowedEmails,AuthCookie,NameOnlyAuthProvider}.cs
│   │   ├── Security/{SameOriginRule,SignInRateLimit,TrustedProxy}.cs
│   │   ├── Persistence/{AppDbContext,EventStore}.cs
│   │   ├── Persistence/Migrations/
│   │   └── Formatting/{ApiErrors,ProtoJson,ProtoJsonInputFormatter,ProtoJsonOutputFormatter}.cs
│   ├── KubernetesLearning.Scenarios/              # Filip; no LLM dependency
│   │   └── {ScenarioCatalog,ScenarioDefinition,ScenarioRunner}.cs
│   └── KubernetesLearning.Agent/                  # Filip
│       ├── AgentRunner.cs
│       ├── Abstractions/{IAgentEventSink,ILlmClient}.cs
│       ├── Llm/                                   # the provider implementation (OPEN)
│       ├── Tools/{ToolRegistry,ExecuteTools,ObserveTools,ViewTools,FaultTools,InteractionTools}.cs
│       ├── Budget/TokenBudget.cs
│       └── Prompts/system.md
├── scenarios/                                     # Filip; moves to the `scenarios` repo once the flow works
│   └── broken-ingress/                            # scenario.yaml, manifests/ (format: ADR 0002 §4)
├── tests/{Api.Tests,Scenarios.Tests,Agent.Tests}/  # xUnit v3; Api.Tests on Postgres through Testcontainers
├── Dockerfile
├── compose.yaml                                   # local dev only: includes platform's dev Compose
├── .github/CODEOWNERS                             # * → Filip, review requested on every PR
└── .github/workflows/ci.yml
```

### `web`
```
web/
├── src/
│   ├── app/                                       # one folder per page, with what only that page uses; hooks in hooks/
│   │   ├── layout.tsx                             # MUI providers, the theme, the font
│   │   ├── (home)/                                # scenarios + progress, blank cluster, resume
│   │   ├── login/
│   │   └── session/[id]/{page.tsx,replay/page.tsx}
│   ├── components/                                # what more than one page uses
│   │   ├── {account,header,icon,notice,page,status}/
│   │   ├── topology/{TopologyCanvas,LaneNode,PodNode,BoxNode,MissingNode,TopologyEdge}.tsx
│   │   ├── topology/utils.ts                      # the elkjs layout, and the nodes and edges React Flow draws
│   │   ├── chat/{ChatPanel,QuestionCard}.tsx
│   │   ├── terminal/Terminal.tsx                  # xterm.js
│   │   ├── inspector/ConfigInspector.tsx          # Monaco
│   │   ├── timeline/Timeline.tsx
│   │   └── scenario/ScenarioPanel.tsx
│   ├── lib/{api,session,socket}/
│   ├── state/{account,topology,session,scenario,view}/
│   ├── theme/                                     # design tokens and the MUI theme
│   └── biome.json                                 # this repo's own lint rules: the structure above
├── lint/                                          # Biome plugins for those rules
├── Dockerfile                                     # output: standalone
├── compose.yaml                                   # local dev only: includes platform's dev Compose
└── .github/workflows/ci.yml
```

### `platform`
```
platform/
├── .github/actions/                               # composite actions every repo's ci.yml and pr.yml use
│   ├── pr-title/              # Conventional Commit PR titles
│   ├── copilot-review/        # one Copilot review per feat PR
│   ├── pr-assign/             # assigns each PR to its author
│   ├── dotnet-ci/             # lint copies, format check, build, tests
│   ├── node-ci/               # lint copies, biome ci, build, typecheck, tests
│   ├── proto-ci/              # lint copies, buf lint/format/breaking, generate, both packages
│   └── update-branch/         # the update bot's commit step
├── .github/workflows/                             # `on: workflow_call`, except ci.yml and pr.yml for platform's own PRs
│   ├── ci.yml, pr.yml         # platform's own PRs: actionlint, shellcheck, sync.sh --check, the chart; the PR checks
│   ├── proto-release.yml      # publishes contracts' packages and tag
│   ├── contracts-bump.yml     # sets a new contracts version, builds, tests, pushes to main or opens a PR
│   ├── lint-sync.yml          # syncs the lint copies after a lint/ change, builds, tests, pushes to main or opens a PR
│   ├── container-publish.yml  # buildx → GHCR, multi-arch (sha + semver tags)
│   ├── release-version.yml    # picks the next version from the commit subject; used by proto-release and sandbox-release
│   ├── sandbox-release.yml    # harness (Native AOT), envmgr and sbx for linux-x64 + linux-arm64 → GitHub Release; SandboxClient → GitHub Packages
│   └── sandbox-template.yml   # Packer → qcow2 sandbox template; self-hosted runner, started from `infra`
├── lint/
│   ├── .editorconfig
│   ├── Directory.Build.props  # analyzers, warnings-as-errors, LangVersion
│   ├── biome.json             # TypeScript lint + format rules
│   └── sync.sh                # copy canonical configs into a repo; records the commit and flags in .lint-sync
└── dev/
    ├── docker-compose.dev.yml # Postgres, RabbitMQ and Caddy
    └── Caddyfile.dev          # localhost:8080: / → next dev, /api and /ws → api
```

### `infra` (private)
```
infra/
├── .github/workflows/
│   ├── ci.yml, pr.yml         # PRs: ansible-lint, syntax check, gitleaks; the PR checks
│   ├── deploy-sandbox.yml     # each sandbox release → oracle (infra#3)
│   ├── deploy-stack.yml       # each api or web image, chart or values change → hetzner (infra#15)
│   └── check-secrets.yml      # checks that the deploy can read the parameters
├── inventories/staging/       # the one environment, SSH aliases only: hetzner (the stack), oracle (the sandboxes)
├── roles/                     # base, tailscale, k3s, stack, docker, sysbox, runner, envmgr; later libvirt
├── stack/values.yaml          # the chart's values that aren't secret
├── tailscale/policy.hujson    # the tailnet's access rules, pasted in by hand
├── site.yml                   # the one playbook, run by Filip from the Mac
└── requirements.yml           # pinned collections
```

---

## 8. CI/CD & shared tooling (Filip)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/platform-dark.svg">
  <img src="assets/diagrams/platform-light.svg" width="100%" alt="Which reusable workflow ships what, and which machine it ends up on.">
</picture>

- **Shared checks** live in `platform/.github/actions` as composite actions, and releases, images, deploys and the update bot in `platform/.github/workflows` as reusable workflows. Each repo's `ci.yml` ("CI") and `pr.yml` ("PR") have short jobs that use the actions at `@main`, so a check reads `CI / .NET` or `PR / Title`. File names and job ids are kebab-case, and every `name:` is sentence case. `platform` is public, so every repo can use them.
- **Lint** (CALL): C# uses `.editorconfig` + `dotnet format --verify-no-changes` + `TreatWarningsAsErrors` + `AnalysisLevel=latest-recommended`. TS uses **Biome** for linting and formatting, checked in CI with `biome ci`, plus `tsc --noEmit`. Biome replaces ESLint (DECIDED by Filip) and Prettier (CALL, since Biome formats too). Proto uses `buf lint`. Canonical copies live in `platform/lint/`. Each repo commits its own copies, made by `lint/sync.sh`, which records the `platform` commit and the flags in the repo's `.lint-sync`. The reusable CI compares the copies against `platform` at that commit, so a hand edit fails but a newer `platform` change doesn't block the repo (platform#4). After a change to `lint/` merges, the update bot syncs the code repos (below). `docs` isn't synced and keeps its own `.editorconfig`.
- **Architectures** (CALL): `envmgr`, the harness and `sbx` publish for **linux-x64 and linux-arm64**, and the node image and scenario images are multi-arch. The `api` and `web` images are multi-arch too. The qcow2 sandbox template is x64-only, for the course VM.
- **Releases:** every merge to `main` in `api` or `web` publishes an image to GHCR, tagged with the commit SHA (platform#19). Every `feat` or `fix` merge to `sandbox` `main` publishes a release, versioned from the PR title like `contracts`: the `envmgr`, harness and `sbx` binaries and the `SandboxClient` package (DECIDED 2026-11-19, platform#20). `sandbox-template.yml` then builds a new sandbox template with the matching harness baked in. `contracts` publishes on every schema merge (§5). Nothing pulls from the internet at runtime (DECIDED).
- **Self-hosted runners** (DECIDED, [ADR 0006](adr/0006-staging-and-infra-as-code.md), infra#7): one runner per server, as its own user, with one label per host, registered only to the private `infra` repo. Only the deploy workflows and `sandbox-template.yml`, which needs KVM, use them, and all start from `infra` because the code repos are public. Every other workflow stays on GitHub-hosted runners.
- **Machine setup** (DECIDED, [ADR 0006](adr/0006-staging-and-infra-as-code.md)): one Ansible playbook in `infra`, run by Filip from the Mac, sets up every machine with our own roles: the base system, Tailscale, k3s, the stack's deploy, Docker and Sysbox, `envmgr` and the runner, and libvirt if the QEMU path starts (infra#2, infra#4 to #7). The machines themselves aren't created by code. Packer in `sandbox/images/base/` builds the sandbox template. **Sandboxes themselves are not IaC:** envmgr's reconcile loop owns them, because per-session state files and a plan/apply cycle on every create would be slow and go stale whenever a VM is deleted outside the tool.
- **Deploy** (DECIDED, [ADR 0006](adr/0006-staging-and-infra-as-code.md)): every release deploys itself to the one environment, from the private `infra` repo. Each `api` or `web` image, each change to the chart and each change to `infra`'s `stack/values.yaml` goes to `hetzner` (infra#15), and each `sandbox` release to `oracle` (infra#3). Both workflows can also be started by hand with a version, for example to go back to an older one. The stack deploys with `helm upgrade --install --rollback-on-failure`, which rolls back on its own when a version never becomes ready (DECIDED, [ADR 0005 §6](adr/0005-stack-on-k3s-with-helm.md#6-deploys-decided-refines-adr-0003-6)), and the previous version also comes back if `/api/auth/methods` and `/login` don't answer on the live site afterwards. `envmgr` runs as a systemd unit, and its deploy goes back the same way. Recording each deploy on `api` and `web` through a GitHub App is planned (infra#9).
- **Observability while testing** (CALL, platform#18): Prometheus, Grafana, Loki and a log collector on the VM, with no published port. Grafana is served through Traefik. Harness logs reach Loki through `envmgr`.
- **Update bot** (DECIDED 2026-11-14, lint sync added 2026-11-15, platform#31): when `contracts` publishes, it notifies `sandbox`, `api` and `web` through a GitHub App token. Each runs `contracts-bump.yml` from `platform`: set the new version, build, test, and push `build: bump contracts to X.Y.Z` to `main` with the same App's token. When a change to `platform/lint/` merges, `platform` sends `lint-updated` with the commit to `contracts`, `sandbox`, `api` and `web`. Each runs `lint-sync.yml`: sync the copies at that commit, build, test, and push `chore: sync lint configs`, or nothing when no copy changed. The App is on the `main` ruleset bypass list in those four repos, so these updates need no PR. Its key is an organization secret available only to them and `platform`, and `platform` sends the event only from pushes to `main`, never from a PR. If the build fails, the bot opens a PR for that repo's owner instead. When `sandbox` releases, it notifies `api` the same way, and the bot pushes `build: bump sandbox-client to X.Y.Z` there (DECIDED 2026-12-19).
- **Public repos** (DECIDED 2026-11-14, platform#27): all six repos are public; only `infra` and `.github-private` stay private. Every repo has secret scanning with push protection, Dependabot alerts and security updates, private vulnerability reporting and CodeQL default setup.
- **Branching** (CALL): trunk-based, short-lived branches named in each issue's `Branch:` line, squash merge, Conventional Commit PR titles. A ruleset on `main` in every repo blocks force-pushes and deletion and requires a PR, a passing `pr-title` check on a branch that is up to date with `main`, and one approval from someone other than the author. `CODEOWNERS` requests Filip's review on every PR, `pr-assign.yml` assigns the author, and repo admins can bypass the ruleset.
- **Config** is env vars only (DECIDED). For example, api uses `ConnectionStrings__Db`, `RabbitMq__Url`, `Llm__Provider`, `Llm__ApiKey`, `Session__IdleMinutes`, `Agent__TokenBudget`, `Agent__MaxConcurrentTurns`, `Sandbox__Mode=Real|Fake`, `Sandbox__FakeScript`. envmgr uses `Provider=Qemu|Sysbox|Process`, `Grpc__Listen`, `Harness__Listen`, `RabbitMq__Url`, `Libvirt__Uri`, `Qemu__TemplateImage`, `Qemu__StoragePool`, `Sandbox__Subnet`, `Sandbox__MaxConcurrent`, `StateDir`, `Sandbox__MaxLifetime`. The harness uses `Harness__Url`, `Harness__SandboxId`, `Harness__Token`.
- **Tests** (DECIDED 2026-11-19): xUnit v3 for .NET, with `api`'s database tests on a real Postgres through Testcontainers, and Vitest for `web`. `dotnet-ci` and `node-ci` run them on every PR (platform#42). `sandbox`'s integration tests run `envmgr`, the harness and `SandboxClient` together on the process provider; real sandboxes are tested on `oracle`. The tests start in Milestone 2 or 3, not Milestone 1 (DECIDED 2026-11-20; which of the two is OPEN until Milestone 2 is planned).

### Secrets

**DECIDED** 2026-11-19 (platform#28): CI-only secrets stay in GitHub, and every secret a VM needs lives in **AWS Systems Manager Parameter Store**, as `SecureString` parameters on the standard tier, encrypted with the AWS-managed `aws/ssm` key (DECIDED 2026-12-09, platform#43). It's free, controlled by IAM and logged in CloudTrail; Secrets Manager would add rotation we don't need at $0.40 per secret a month.

| Secret | Used by | Lives in |
|---|---|---|
| Update bot App key | the update bot | GitHub org secret |
| Deployment App key (infra#9) | the deploy workflows | GitHub secret in `infra` |
| Cloudflare DNS token | the certificate's DNS-01 challenge | Parameter Store |
| Tailscale auth key | Ansible, joining a machine | Parameter Store |
| Postgres password, RabbitMQ credentials (one set for `api`, one for `envmgr`) | `api`, `envmgr`, Postgres, RabbitMQ | Parameter Store |
| Backup upload key, `PutObject` under the backup prefix only ([ADR 0005 §5](adr/0005-stack-on-k3s-with-helm.md#5-postgres-and-rabbitmq-decided)) | the nightly `pg_dump` | Parameter Store |
| LLM API key, Grafana admin password | `api`, Grafana | Parameter Store |
| AWS credentials | Filip's Mac | macOS Keychain through `aws-vault`; CI uses GitHub OIDC |

- Everything lives in `eu-north-1`, the account's only region, under `/kubernetes-learning/default/`. There is one set of values, for the one environment (DECIDED, 2026-12-19).
- The VMs hold no AWS credentials except the backup upload key. The deploy workflows read parameters through GitHub OIDC (platform#45) and hand them to the stack, as Kubernetes Secrets under ADR 0005; Ansible writes the host services' env files, mode `0600` (infra#10).
- Nothing is committed in plain text. Break-glass copies of what can't be regenerated stay in Filip's Keychain.
- How the AWS account is set up (Builder ID with a passkey and no root user, `aws-vault` with Touch ID and MFA, the budget) is in `platform`'s README.

### Local development

| Person | Runs locally |
|---|---|
| Filip | No VMs on the Mac. OrbStack runs the dev Compose, and `envmgr` with the process provider runs the harness as a plain process, for quick runs. Real sandboxes run on `oracle`, an arm64 Oracle Cloud VM, which gets every `sandbox` release and runs the `SysboxProvider`. The QEMU path is tested later on `home-sbx`, a nested Ubuntu VM with KVM on a small home Proxmox server ([ADR 0006 §6](adr/0006-staging-and-infra-as-code.md#6-the-sysbox-sandboxes-move-to-oracle-decided-2026-12-08), sandbox#11). |
| Angela and Matea | Windows. `platform/dev` Compose runs Postgres, RabbitMQ and Caddy. `api` (`dotnet run`, port 5149) and `web` (`next dev`, port 3000) run on the host behind Caddy on `localhost:8080`, with the same routes as production. `api` runs with `Sandbox__Mode=Fake`: `FakeSandboxSession` plays a scripted cluster, picked with `Sandbox__FakeScript`, so no broker or sandbox is needed. |

---

## 9. Milestones by person

Milestones are named Milestone 1, Milestone 2 and so on, and each one is planned and created on GitHub when its turn comes (DECIDED 2026-11-19). Milestone 1 is planned in [plans/milestone-1.md](plans/milestone-1.md). The later rows are the draft each plan starts from.

| | Filip | Angela and Matea, by feature |
|---|---|---|
| **Milestone 1** (planned) | `SandboxClient` and the fake first; `envmgr`, the harness and exec, on the process provider and then a real sandbox with Sysbox node machines on the staging sandbox host, through the `SysboxProvider`; re-adoption after restart; releases in CI; the dev Compose (tests move to Milestone 2 or 3) | Sign-in and sessions; the live lab on the fake sandbox: the session socket, the event log with `Resync`, the topology canvas |
| **Milestone 2** (done, [plan](plans/milestone-2.md)) | A real sandbox in the browser: the harness's terminal and watchers, `envmgr`'s queue consumer, the Helm chart, the stack's deploy, the public site | GitHub and Google sign-in, the queue, the terminal, live sessions on the real sandbox, the idle reaper |
| **Milestone 3** (planned, [plan](plans/milestone-3.md)) Scenarios | Checks, apply and Ingress in the harness, images and tools in the sandbox, the first two scenarios and the CI job that proves them | The Scenarios library, the scenario panel, progress, Home with scenarios, the inspector and Apply |
| **Milestone 4** (draft) Helper | Agent loop, `ILlmClient`, tools, `ask_user`, `reset_step`, view tools, fault tools + ledger, token budget | `AgentRunner` in `LiveSession`, `HelperState`, Stop, LLM limits, chat streaming; chat panel with streaming, question card, intent-driven camera and notes on the canvas |
| **Milestone 5** (draft) Scenarios + scale | `scenarios` repo, the full 3–5 scenarios, CI scenario tests, traffic probe, recorded fallback sessions | Load test, `EventsController`; timeline + replay, traffic animation, polish |

The core works and can be demonstrated before any LLM work, because the product must work without the helper (CALL).

**Stretch** (after Milestone 5): BYO repo (egress, in-VM builds, opening apps in the browser), `add_node` / `remove_node`, KubeVirt provider, spectator mode.

---

## 10. Technical risks (read before Milestone 1)

1. **The official Kubernetes .NET client's AOT build has no watch support.** `KubernetesClient.Aot` omits `Watcher` and kubeconfig file loading (verified in the client's docs). Solved in sandbox#30: one `kubectl proxy` on a Unix socket only the harness can open, and one HTTP watch per kind through it, parsed with source-generated `System.Text.Json`. `kubectl get -w` was the plan, but it doesn't mark the end of its first list, so after a restart the harness would keep objects deleted meanwhile, and one process per kind used about three times the memory.
2. **PTY in .NET.** There's no built-in API. Solved in sandbox#29 with `posix_openpt` and `posix_spawn` through P/Invoke, with a new session and a controlling terminal. **Never call `fork()` from a running .NET process.**
3. **envmgr restarts break the `Connect` stream.** Flow 10 (reconnect, `SnapshotRequest`, fresh snapshot) has to work from Milestone 1, not as polish. Test it by restarting envmgr in the middle of a scenario.
4. **Demo day depends on `hetzner`, `oracle` and the Tailscale link between them.** The browser only needs the internet. Test from the venue beforehand and keep a phone hotspot as a backup.
5. **envmgr runs on the VM host and is the only thing a sandbox can reach.** Users get a real bash in the sandbox, so a bug in the harness endpoint is a host bug, on the same machine as the stack. Keep that endpoint tiny (token check, then frames).
6. **Nested virtualization is unknown, twice.** Without `/dev/kvm` on the course VM (platform#6), sandboxes fall back to Sysbox node containers and a workstation container on the course VM, sharing its kernel with the stack ([ADR 0004 §4](adr/0004-node-machines-in-the-sandbox.md#4-without-kvm-decided-as-the-fallback)). Until then, sandboxes run on the Sysbox path on `oracle`, and the QEMU path is tested on `home-sbx`, a nested VM with KVM on a small home Proxmox server, one sandbox at a time. Nested VMs boot slower than on bare metal.
7. **Tailscale start order.** `envmgr`'s gRPC port and RabbitMQ's port for it listen on Tailscale addresses, so what runs them must start after Tailscale, or the port binding fails at boot.
8. **GitHub Packages needs a token to install, even for public packages.** Each person gives the GitHub CLI `read:packages` once and exports `GITHUB_PACKAGES_TOKEN`, which the committed `nuget.config` and `.npmrc` read ([README → The contracts packages](README.md#the-contracts-packages)). CI passes `GITHUB_TOKEN` with `packages: read`, and each consuming repo is granted read access on both packages under **Manage Actions access**; a new consumer needs the same grant, or its restore fails with 403.
9. **The repos are public.** Everything committed is public at once. Push protection blocks known token formats, but real `.env` files, keys and personal data must never be committed. Commits use Filip's noreply address and are signed.
10. **Memory and CPU on the sandbox host.** `oracle`'s 12 GB and 2 cores cap how many sandboxes it holds, and CPU likely runs out first. Measure one sandbox there (sandbox#15) before trusting the 3–4 GB estimate.
11. **RabbitMQ is one more service, and it can be down.** A message published while disconnected is lost, so `api` uses publisher confirms and returns "try again" when the broker can't be reached. Consumers must handle redeliveries. It also shares the VM with the stack and the sandboxes, so measure its memory.
12. **Checks run real commands in every sandbox.** They run every few seconds, so each one must stay cheap.
13. **Scenario reset only covers the scenario's namespaces.** Scenarios must keep their resources inside them. Anything else needs **Start over**.
14. **Sysbox nodes with systemd, sshd and k3s are untried here.** Check them first, with the node image on `oracle` (sandbox#12), before anything depends on them.
15. **The app is public, so everything before sign-in is exposed.** Anyone on the internet reaches the login page, `web`'s static files, the provider callbacks and `api`'s auth endpoints. Everything else answers 401 without the cookie, only listed verified emails get an account, the sign-in routes allow 30 requests a minute per address, and Dependabot keeps the packages current. If a sign-in check fails, `infra`'s `k3s_app_public: false` puts the site back on the Tailscale address until it's fixed.

---

## 11. Open questions

Carried from the brief: LLM provider + token budget · egress policy (deferred with BYO; MVP sandboxes are fully offline).

Resolved by [ADR 0003](adr/0003-course-vm-hosting.md): hosting (one course-provided VM) · the network (Tailscale) · the HTTPS name (our domain, DNS-01) · VM image tooling (Packer with the QEMU builder, CALL).

Resolved by [ADR 0005](adr/0005-stack-on-k3s-with-helm.md): the deploy format (a Helm chart on single-node k3s).

Resolved by [ADR 0006](adr/0006-staging-and-infra-as-code.md): the environments (one, with automatic deploys, 2026-12-19).

Resolved by [ADR 0007](adr/0007-public-app-with-provider-sign-in.md): sign-in (GitHub and Google, listed emails only) · who can reach the app (anyone on the internet, up to the login page).

Resolved by [ADR 0002](adr/0002-learner-driven-scenarios-and-scale-target.md): the final demo date (by June 2027).

Resolved on 2026-11-14 (platform#27): repo visibility. The six repos are public (§8).

Resolved on 2026-11-19 ([plans/milestone-1.md](plans/milestone-1.md)): course requirements and capacity (only the final demo is graded; about 10 hours a week each) · the team split (by feature) · `web` styling (MUI) · the dev origin (Caddy in the dev Compose) · test frameworks (xUnit v3, Testcontainers, Vitest).

New:
- **The scenario list,** and whether Helm is included.
- **Nested virtualization** on the course VM, which decides the sandbox type (platform#6).
- **Real RAM per sandbox,** which sets `Sandbox__MaxConcurrent` for the demo, and how many graders can try at once (platform#17).
- **Event log retention:** how long to keep `session_events` for finished sessions.
- **Final project name:** see below.

## 12. Naming

"kubernetes-learning" is a placeholder. The GitHub org is already `kubernetes-learning-platform`, and the npm scope must match it because GitHub Packages requires that. The placeholder also appears in: NuGet package IDs, C# root namespaces (`KubernetesLearning.*`), the proto package (`kubernetes_learning.v1`), the state/config dirs (`/var/lib/kubernetes-learning`, `/etc/kubernetes-learning`), systemd unit names, and the `kl-` prefix on sandbox names (`kl-sbx-<id>`). **Rename before `contracts` reaches 1.0.** After that, renaming the proto package is a breaking wire change. Before then it's a find-and-replace.
