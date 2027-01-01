# Plan: Milestone 2

The plan for the second implementation milestone: what it builds in each repo, the order of work, the issues, and when it's done. It also re-cuts the drafts of Milestones 3 to 5 and records the pace check that was postponed on 2026-12-09. The issues come from this plan in a separate step, and the GitHub milestone is named **Milestone 2**. Once the issues exist, they are the source of truth and this plan is history.

**Status:** brainstormed with Filip on 2026-12-17. Labels follow the docs rules: **DECIDED**, **DEFAULT**, **OPEN**, **CALL**. **Changed on 2026-12-19, DECIDED** by Filip: there is one environment and no prod ([ADR 0006](../adr/0006-staging-and-infra-as-code.md)), so "staging" below is that environment. Its secrets are under `/kubernetes-learning/default/`, not the `test` and `prod` paths in §9, and one pair of OAuth apps serves both the site and local development.

**Inputs:** [ARCHITECTURE](../ARCHITECTURE.md) §9's draft, [ADR 0002](../adr/0002-learner-driven-scenarios-and-scale-target.md) §6 and §8, [ADR 0005](../adr/0005-stack-on-k3s-with-helm.md), [ADR 0006](../adr/0006-staging-and-infra-as-code.md), the [sign-in plan](sign-in.md), the [staging plan](staging-and-infra.md), the [Milestone 1 plan](milestone-1.md), the [frontend ideas](frontend-ideas.md), contracts `v0.1.1`, and the code in `sandbox`, `api` and `web` on 2026-12-17.

---

## 1. The shape: a real sandbox in the browser, on staging

**DECIDED** by Filip.

When Milestone 2 closes, you open the staging site from the internet and sign in with GitHub or Google; only listed emails get in. The site goes public only after sign-in fully works and every route is guarded (§9). You start a session with a blank cluster. If the sandbox host is full, you wait in the queue and see your place. Then you watch the cluster boot, and the lab goes live: a real terminal on the workstation, and the canvas drawing the real cluster and following it. Ending the session, leaving it idle, or reaching the lifetime limit tears the sandbox down.

- **No milestone demos** (DECIDED): only the final demo counts. A milestone ends with a part of the product working, not with a show.
- **Staging only** (DECIDED): the stack on `hetzner`, the sandboxes on `oracle`. The course VM hasn't arrived. Its setup and first deploy go into whichever milestone it arrives in.
- **It builds on Milestone 1:** the real sandbox that `sbx` drives on `oracle` (sandbox#9 to #16) and the lab on the fake (web#8, web#9, api#9, api#10). Angela and Matea start Milestone 2 now, while Filip finishes Milestone 1's chain; most of Filip's Milestone 2 work starts after it.

### Approaches considered

What Milestone 2 makes work:

| Approach | Trade-off | |
|---|---|---|
| **A real sandbox in the browser** | The join, the terminal and real topology, on staging, behind real sign-in. Scenarios wait for Milestone 3. | **Picked** by Filip |
| A real sandbox, and scenarios on the fake | Angela and Matea would build the scenario catalog, runner and screens on the fake meanwhile, so they'd have more to do. A bigger milestone. | Rejected |
| As drafted: "Scenarios" | The join plus the first scenario with real checks and reset, on the course VM. Most of it waits on Filip's Milestone 1 chain, and the course VM hasn't arrived. | Rejected |

The order of the real part:

| Approach | Trade-off | |
|---|---|---|
| **Staging first** | k3s, the chart and the deploy go up on `hetzner` first, and the join is built and tried on staging. Every merge runs on the real hosts early. About six infra issues come before the real path works in the browser. | **Picked** by Filip |
| Local first | The join is proven on Filip's Mac first (RabbitMQ in Compose, `api` in Real mode, `envmgr` on the process provider, the harness against OrbStack's k8s), then staging. Problems that only staging has show up late. | Rejected |

Either way, the pieces that unblock Angela and Matea come first: sign-in's prerequisites and a bigger fake (§10).

## 2. The team

- **Filip keeps all his pieces** (DECIDED): `contracts`, `sandbox` (the fake, the harness, `envmgr`), `platform` (RabbitMQ in the dev Compose, the Helm chart) and `infra`.
- **Angela and Matea** take two features across `api` and `web`, as in Milestone 1:
  - **Sign-in:** GitHub and Google in `api`, and the login page.
  - **The real sandbox in the browser:** the queue, `api` on the real `SandboxSession`, the terminal, the queued and starting screens, and the idle reaper.
- **Assignees** (Filip, 2026-12-17, DECIDED): Angela takes GitHub and Google sign-in, closed by default, migrations, the terminal in `api`, `RabbitMqProvisioner`, `LiveSession` on the real sandbox and the idle reaper. Matea takes the login page, the queue on the fake with the queued and starting screens, and the terminal panel. Everything about infra, the cloud or the VMs is Filip's, the OAuth apps included.
- **The Scenarios library moves to Angela and Matea** (DECIDED), from Milestone 3: `ScenarioCatalog` and `ScenarioRunner` in `api`. Filip keeps the scenario files (`scenario.yaml`, manifests, solutions), the harness's `CheckHandler` and the faults, and reviews. Its CODEOWNERS line changes in Milestone 3.
- **Local machines:** Angela and Matea stay on Windows and on the fake. The harness is Linux-only, so they see the real path on staging (§3, "Staging access").
- **Load** (counted 2026-12-17): Filip has 11 Milestone 1 issues left and 16 in this plan. Angela and Matea have 11. They'll finish first and then pull Milestone 3's work early (scenarios on the fake, Learn, tests), so Milestone 3 is planned before they run out (CALL).

## 3. Decisions made for this milestone

| Topic | Decision | Label |
|---|---|---|
| Scope | A real sandbox in the browser on staging, behind GitHub and Google sign-in. Scenarios and Learn come in Milestone 3. | DECIDED |
| Warm pool | Dropped. Every start is a cold start, and the starting screen shows the cluster's boot stages. If sandbox#15's cold-start numbers are too slow, the pool comes back as one issue in a later milestone. ADR 0002 gets a revision note. | DECIDED |
| Tests | Milestone 3, with platform#42 | DECIDED |
| Deploy target | Staging only | DECIDED |
| Order | Staging first (§1) | DECIDED |
| The learner's shell | Runs as `learner` on the workstation. The harness starts it through one sudoers rule that lets the `harness` user run only `learner`'s login shell as `learner`, with no capabilities and no extra daemon. | DECIDED |
| The learner's rights | Root on their own nodes, since it's their cluster: `ssh` to `cp`, `w1` or `w2`, then `sudo` there ([ADR 0004 §3](../adr/0004-node-machines-in-the-sandbox.md#3-who-can-do-what-inside-the-sandbox-decided), sandbox#13). No `sudo` and no Docker on the workstation, where the harness and its token live. sandbox#13 already makes the `learner` user and keeps the token from its processes. | DECIDED |
| sandbox#26 | Stays in Backlog, to be done before the helper runs commands, as written. The terminal doesn't need it. | DECIDED |
| Sign-in | As the [sign-in plan](sign-in.md) has it, written up as ADR 0007 | DECIDED (approved 2026-12-12) |
| Opening to the internet | Nothing is public until sign-in fully works and every route is guarded (Filip, 2026-12-17). Staging stays on the tailnet until every check of the gate in §9 passes on staging, and goes back to the tailnet if one fails later. | DECIDED |
| Name-only on staging | Never. `api` refuses to start with name-only sign-in outside Development (sign-in plan §3), so `api` reaches staging only after sign-in's `api` issues merge, with GitHub and Google on the tailnet first. | CALL |
| Topology kinds | Nodes, pods, deployments, replicasets, services, EndpointSlices (the `SELECTS` edges' state comes from endpoint readiness) and events. Ingress and the kinds scenarios need come in Milestone 3. | CALL |
| Boot stages | The starting screen shows the design's lines: nodes created, control plane ready, workers joining. `ClusterPhase` gains a control-plane-ready phase between `NODES_UP` and `READY` for the middle one. "Set up the scenario" shows only with a scenario, from Milestone 3. | CALL |
| Migrations outside Development | `api` applies migrations at startup only in Development, so deployed sites get a separate step: `api` ships an EF Core migration bundle (or a migrate-only mode), and the chart runs it as a pre-install and pre-upgrade hook Job before the new pods start. | CALL |
| Watch route | `kubectl get <kind> -A -w --output-watch-events -o json` subprocesses, parsed with source-generated `System.Text.Json`, since `KubernetesClient.Aot` has no watch ([risk 1](../ARCHITECTURE.md#10-technical-risks-read-before-milestone-1)) | CALL |
| The work queue | RabbitMQ as [ADR 0002 §6](../adr/0002-learner-driven-scenarios-and-scale-target.md#6-rabbitmq-for-sandbox-start-and-teardown-only-decided) has it, running on k3s as a StatefulSet ([ADR 0005](../adr/0005-stack-on-k3s-with-helm.md)). AMQP is published like Traefik, a hostPort bound to `hetzner`'s Tailscale address. Traffic to a hostPort is redirected before `ufw`'s INPUT rules see it (ADR 0005 §4), so the tailnet's ACL is what admits only `oracle`. | CALL |
| `api` to `envmgr` | gRPC on `oracle`'s Tailscale address. `envmgr` is a host process, so `ufw` on `tailscale0` and the tailnet's ACL both admit only `hetzner`. The harness endpoint stays on the sandbox network. | CALL |
| Idle | `IdleReaper` ends a session after about 30 minutes with no input (`Session__IdleMinutes`). | DEFAULT |
| Lifetime | `api` owns the limit the learner sees: `Session__MaxLifetime` ends a session with `SESSION_END_REASON_MAX_LIFETIME`, with no contract change. `envmgr`'s `Sandbox__MaxLifetime` is set higher and is only the backstop for when `api` is down (flow 11). When `Connect` finds the sandbox gone, `api` ends the session as failed and says so. | CALL |
| Checking Real mode | Angela and Matea's Real-mode issues (`RabbitMqProvisioner`, `LiveSession` on the real sandbox) merge after a local check: against RabbitMQ in the dev Compose, with a small reply script of theirs standing in for `envmgr`, and on the fake for everything else. Trying them on staging is part of Filip's join issues. | DECIDED |
| Staging access before the port opens | Filip only, until the stack deploy lands. Then Filip shares `hetzner` with Angela and Matea's Tailscale accounts, so they can follow the join and fix their parts there. Sharing is on every plan and reaches only that machine. | DECIDED |
| Inspector and Apply | Milestone 3 | CALL |
| Not on staging | Prometheus, Grafana and Loki (platform#18) and backups (platform#29): `hetzner`'s 3.7 GB has no room, and staging data is disposable | CALL |

## 4. What happens when a learner starts a session on staging

1. The browser posts to `/api/sessions`. `api` creates a `queued` session and publishes `ProvisionRequest` with a publisher confirm, or answers "try again" if the broker can't be reached.
2. `envmgr` on `oracle` takes the request when it's under `Sandbox__MaxConcurrent`. It creates the sandbox through the Sysbox provider, publishes `ProvisionResult{sandboxId, host}`, then acks.
3. `api` stores `sandbox_id` and `sandbox_host`, opens `Connect` to that host over Tailscale, and the session moves to `starting`.
4. The harness reports `ClusterStatus` as the cluster boots. `api` turns each phase into a starting step that the browser shows. At `READY`, the harness's watchers send a `TopologySnapshot`, then revisioned diffs, and the session goes `live`.
5. The terminal: `TerminalResize` and `TerminalInput` go through `api` to the harness as `PtyOpen` and `PtyInput`. The harness runs `bash` as `learner` on the workstation. `PtyOutput` comes back as `TerminalOutput`, batched for about 50 ms before it's written to the event log.
6. Ending the session, the idle reaper or the lifetime limit publishes `TeardownRequest`, and `envmgr` destroys the sandbox. Nothing is left on `oracle`.
7. If `envmgr` restarts, the harness redials, `api` shows `reconnecting` and redials `Connect`, and a `SnapshotRequest` brings a fresh snapshot that replaces `TopologyCache` (flow 10).

## 5. `contracts` (Filip)

- **`AuthMethods`** for `GET /api/auth/methods`, and `LoginRequest`'s comment updated (sign-in plan §7; the shape is the builder's, §13 there).
- **Boot stages while starting.** `ClusterPhase` gains a control-plane-ready phase between `NODES_UP` and `READY` (§3). `StartingStep` gains the cluster's stages, mapped from `ClusterStatus`'s phases, and loses its comment about the warm pool. The value names are the builder's.
- Both add fields or values, so they are `feat` releases, and the update bot bumps `sandbox`, `api` and `web`.

## 6. `sandbox` (Filip)

### The fake

`FakeSandboxSession` grows a canned terminal and the boot stages, so `api` and `web` build the terminal and the starting screen before a real sandbox reaches the browser:

- **The terminal joins `ISandboxSession` here:** open, input, resize and output, so `api` builds against the interface before the harness has a PTY.
- **Terminal:** a prompt that echoes input, answers a few commands with canned output (`kubectl get pods` and the like), and says it's a fake for anything else.
- **Boot stages:** the `ClusterStatus` phases on a timer, before the snapshot.

### The harness

- **PTY:** `openpty` through P/Invoke, spawned with a new session and a controlling terminal, never `fork()` from .NET ([risk 2](../ARCHITECTURE.md#10-technical-risks-read-before-milestone-1)). One terminal per session, on the workstation. Resize, and close on `PtyClosed`. Tabs per node are a later idea ([frontend ideas §6](frontend-ideas.md#6-lab-tools)).
- **As `learner`:** the spawned command is `sudo` to `learner`'s login shell, through the one sudoers rule in the workstation image (§3). The `learner` user, its limits and the token's protection come from sandbox#13, and the learner reaches root on the nodes through `ssh` and `sudo` there, as before.
- **Watchers:** one `kubectl … -w` subprocess per kind (§3), fed into a `TopologyModel` that sends a `TopologySnapshot` first, then revisioned `TopologyDiff`s, and `ClusterEvent`s from events. Entity IDs are the Kubernetes UIDs, and edges follow the [schema plan](schema-v0.1.md). `SnapshotRequest` answers with a fresh snapshot (`envmgr` already sends it on reattach, since sandbox#9).
- **Boot stages:** `ClusterBootstrap` reports every phase on the way to `READY`, the new control-plane-ready one included.

### `envmgr`

- **The RabbitMQ consumer:** `ProvisionRequest` and `TeardownRequest`, manual acks, quorum queues with a delivery limit and dead-lettering, `requestId` recorded with the sandbox so redeliveries are harmless, and the consumer paused at `Sandbox__MaxConcurrent`. `ProvisionResult.host` is this `envmgr`'s gRPC address. `RabbitMQ.Client` with automatic recovery ([ADR 0002 §6](../adr/0002-learner-driven-scenarios-and-scale-target.md#6-rabbitmq-for-sandbox-start-and-teardown-only-decided)).
- **`Sandbox__MaxLifetime`:** destroys a sandbox that outlives it. Set above `api`'s `Session__MaxLifetime`, so it only acts when `api` is down (§3).
- **No warm pool:** `WarmPool__Size` leaves the docs and settings. The reconcile loop keeps only the sandboxes in use.
- **Listening:** gRPC on `oracle`'s Tailscale address.

### `SandboxClient`

- `SandboxSession` implements the terminal that `ISandboxSession` gained with the fake. The real session's other streams already come through `State`.

## 7. `api` (Angela and Matea)

### Sign-in

As the [sign-in plan](sign-in.md) §5 to §8 has it, in two issues:

1. **Accounts and providers:** `user_logins` and its migration, GitHub and Google through ASP.NET Core's external-login handlers, the allow list from `Auth__AllowedEmails`, verified emails only, `GET /api/auth/methods`, and name-only sign-in mapped only in Development.
2. **Closed by default:** the fallback policy, the list checked on every request, the socket's 401 before the upgrade, forwarded headers from the proxy only, the rate limit, and the startup checks.

### The real sandbox in the browser

- **A queue on the fake:** `FakeProvisioner` gets a capacity setting, so sessions over it wait as `queued` with a position, and a start walks through the fake's boot stages. The queued and starting screens are built on it.
- **The terminal:** `TerminalInput` and `TerminalResize` go to the sandbox's terminal, and its output becomes `TerminalOutput`, batched for about 50 ms in `EventFanout` before it's persisted. Refused with `UNAVAILABLE` while reconnecting. Built on the fake first.
- **`RabbitMqProvisioner`** (Real mode): publishes `ProvisionRequest` and `TeardownRequest` with publisher confirms, consumes results and dead letters, answers "try again" when the broker can't be reached, and computes queue positions from its own `queued` sessions in Postgres. Merges after a local check against RabbitMQ in the dev Compose, with a small reply script standing in for `envmgr` (§3).
- **`LiveSession` on the real `SandboxSession`:** `Connect` to the session's `sandbox_host`, the starting steps from `ClusterStatus`, `reconnecting` and redials ([flow 10](../ARCHITECTURE.md#6-key-flows)), and the fresh snapshot after a reattach replacing `TopologyCache`. Merges after review and a check that Fake mode is unchanged; it's tried on staging in Filip's join issues (§3).
- **`IdleReaper` and the lifetime limit:** ends a session with no terminal input for `Session__IdleMinutes` (about 30), with `SESSION_END_REASON_IDLE`, and one older than `Session__MaxLifetime`, with `SESSION_END_REASON_MAX_LIFETIME`. Every end, whatever the reason, tears the sandbox down. When `Connect` finds the sandbox gone, the session ends as failed (§3).

### Migrations

- **Outside Development** (§3): an EF Core migration bundle, or a migrate-only mode of the `api` image, that the chart's hook Job runs before the new pods start. The image's first failure on an empty Postgres (noted with platform#19) is this.

### Config

`Sandbox__Mode=Real`, `RabbitMq__Url`, `Session__IdleMinutes`, `Session__MaxLifetime`, and sign-in's `Auth__*` settings (sign-in plan §11). Local dev keeps `Sandbox__Mode=Fake` and name-only sign-in.

## 8. `web` (Angela and Matea)

- **Login page:** "Continue with GitHub" and "Continue with Google", and the two error lines, after the Sign in screen changes in the design (sign-in plan §9). The name field shows only when `methods` includes `name`.
- **Terminal:** xterm.js in the lab's terminal panel (DESIGN §8), sized from the panel, paused while reconnecting, and fed from `TerminalOutput`, including what `Resync` replays.
- **Queued and starting:** `LabQueued` with the place in the queue, and `LabStarting` with the boot stages, as the design draws them.

## 9. `platform` and `infra` (Filip)

### `platform`

- **RabbitMQ in the dev Compose** (`platform/dev`), with fixed local-only credentials, as Postgres has. `Sandbox__Mode=Fake` still needs no broker.
- **The Helm chart** in `platform/deploy/helm/kubelab/` ([ADR 0005](../adr/0005-stack-on-k3s-with-helm.md)): `web`, `api` with `/healthz` as the readiness probe, Postgres and RabbitMQ as StatefulSets with official images on local-path volumes, and Ingress routes for `/`, `/api` and `/ws`, and an init container in `api`'s pod that runs its migrations (§7; not a hook Job, which would run before Postgres exists on a first install). The design is in [helm-chart.md](helm-chart.md). Values per environment. Secrets come from the deploy, never the chart.
- **Secrets:** platform#44 (the parameters, now with the OAuth apps' values and the allow list) and platform#45 (the deploy reads them through GitHub OIDC). platform#45's role is written for `/kubernetes-learning/prod/*` only, so it's reworded to read `/kubernetes-learning/test/*` too, where the staging values live (ARCHITECTURE §8). platform#28 closes with them and infra#10.

### The OAuth apps (a setup task, by hand)

- **GitHub:** an OAuth App owned by the `kubernetes-learning-platform` org, created by an org owner under the org's Developer settings, with the callback URL `https://<staging host>/api/auth/callback/github` and wildcard matching off. It asks for `user:email` only.
- **Google:** a Google Cloud project for staging, with a "Web application" OAuth client whose authorized redirect URI is `https://<staging host>/api/auth/callback/google`. The audience is External and the publishing status Testing, with only `openid`, `email` and `profile`. With only those scopes, Google's test-user list doesn't restrict who can sign in, so `Auth__AllowedEmails` is the only gate. Listed users see Google's "in testing" notice. The consent screen shows a support email publicly.
- **Separate Google projects for staging and prod**, as Google's OAuth policies require. The prod project comes with the course VM, and may then need Google's brand verification (the domain verified in Search Console through a Cloudflare TXT record) to show the app's name and logo.
- **The hostname is fixed first,** so both apps are made once: opening the port later only moves the DNS record's address.
- **Their client IDs and secrets** go into Parameter Store under `/kubernetes-learning/test/` with platform#44, and the deploy turns them into a Secret.
- **For building sign-in locally** (Filip, 2026-12-17, DECIDED): Filip also makes a dev pair pointed at `http://localhost:8080`, a second GitHub OAuth App and a second Google client, and gives their values to Angela privately, never through a repo, an issue or a chat log. The default stays name-only (sign-in plan §11).

### `infra`

- **`tailscale` role** (infra#5, reworded for every host): `hetzner` and `oracle` join the tailnet. The tailnet's ACL, which infra#5 limits to SSH and the app's HTTPS, also lets `hetzner` reach `oracle`'s gRPC port and `oracle` reach `hetzner`'s AMQP port, and nothing else between them. `ufw` on `tailscale0` admits the gRPC port from `hetzner` only. AMQP sits behind a hostPort, which `ufw` doesn't see, so the ACL alone guards it (§3).
- **`k3s` role** on `hetzner` (platform#12, moved to `infra`): k3s at a pinned version with ADR 0005 §7's flags, ServiceLB off, Traefik's 80 and 443 bound to the Tailscale address (hostPort with `hostIP`), cert-manager with Cloudflare DNS-01, the 2 GB swap file, and the `staging-stack` runner. It runs ADR 0005 §8's checks 1 and 3.
- **The stack deploy:** each `api` or `web` image published from `main`, and each change to the chart or its values, deploys to staging on its own, through `helm upgrade --install --rollback-on-failure` with the image SHAs on `hetzner`'s runner, once the new `api` image has come up in a throwaway pod. Parameter Store values become Secrets first. A smoke test of `/api/auth/methods` and `/login` ends it ([helm-chart.md §5](helm-chart.md#5-deploying-and-rolling-back)).
- **`envmgr`'s settings** (infra#10): its env file on `oracle`, written from Parameter Store, with the RabbitMQ credentials.
- **Opening staging to the internet** (sign-in plan §10): the DNS record moved to the public address (DNS-only), Traefik on the public address, and `ufw` allowing 80 and 443. Last, and only after the gate below passes (§3).

### The gate before the port opens

**DECIDED** by Filip: every check passes on staging, over the tailnet, before anything is public.

- **Sign-in works:** a listed GitHub account and a listed Google account sign in, and sign in to the same account when they share an email. An unlisted account gets `not_allowed`, and nothing is stored for it. An email the provider hasn't verified doesn't count.
- **Everything else is closed:** without a cookie, every route `api` maps answers 401, checked against the route table `api` registers rather than a hand-picked list. The open ones are only the sign-in plan §7's "Anyone" rows and `/healthz`. The socket answers 401 before the upgrade, and name-only `POST /api/auth/login` isn't mapped.
- **Each user sees only their own:** a signed-in user gets 404 for another user's session, can't end it, and the socket refuses it (1008).
- **The list holds:** removing an email signs that user out at their next request, after the redeploy that changes the list.
- **`api` refuses to start** with name-only sign-in, with no provider, or with an empty list, tried once on staging.
- **The rate limit** answers 429 on the sign-in routes.
- **Reviewed:** the two sign-in `api` PRs get a security-focused review before they merge.
- **Only the app is exposed:** after the binding changes, a port scan of the public address from outside the tailnet finds only 80 (a redirect to 443), 443 and SSH. The k3s API, the kubelet, Postgres and RabbitMQ don't answer, and Traefik doesn't route `/healthz`.

## 10. Order of work

1. **Now, to unblock Angela and Matea** (Filip, between Milestone 1 issues):
   - this plan and the issues
   - ADR 0007 and the Sign in screen in the design
   - `AuthMethods` and the boot stages in `contracts`
   - the fake's terminal and boot stages
   - RabbitMQ in the dev Compose

   Meanwhile, Angela and Matea take sign-in in `api`, then the login page, the queue on the fake with the queued and starting screens, and the terminal on the fake with xterm.js.
2. **Filip finishes Milestone 1:** sandbox#9 to #16, sandbox#17, infra#3 and platform#19.
3. **Staging:** the `tailscale` role, the secrets and the OAuth apps, the `k3s` role, the Helm chart, `envmgr`'s settings, then the stack deploy, once sign-in's `api` issues have merged.
4. **The join on staging:** `envmgr`'s consumer, the harness's terminal as `learner`, and the watchers. Angela and Matea's `RabbitMqProvisioner`, `LiveSession` on the real session and the idle reaper, merged earlier after local checks, are tried there, and Filip shares `hetzner` with them so they can follow and fix.
5. **Open staging to the internet,** only once the gate in §9 has passed.

## 11. Issues

Written on 2026-12-17, each in its repo's **Milestone 2**, on the board as Todo, with GitHub's blocked-by links. The issues are the source of truth from here.

| Issue | Blocked by | Who |
|---|---|---|
| contracts#16 Add `AuthMethods` | | Filip |
| contracts#17 Show the cluster's boot stages while a session starts | | Filip |
| sandbox#28 Add a terminal and boot stages to the fake | contracts#17 | Filip |
| sandbox#29 Run the learner's terminal in the harness | sandbox#10, sandbox#13, sandbox#28, infra#15, api#25, api#27 | Filip |
| sandbox#30 Watch the cluster and stream its topology | sandbox#14, contracts#17, infra#15, api#27 | Filip |
| sandbox#31 Take sandbox requests from RabbitMQ in `envmgr` | sandbox#15, platform#56, infra#15, api#26 | Filip |
| platform#56 Add RabbitMQ to the dev Compose | | Filip |
| platform#57 Create the staging OAuth apps for GitHub and Google | | Filip |
| platform#58 Add the Helm chart for the stack | platform#19, api#21 | Filip |
| platform#44 Secrets in Parameter Store | platform#57 | Filip |
| platform#45 The deploy reads secrets through OIDC | platform#44 | Filip |
| infra#5 Join the hosts to Tailscale | | Filip |
| infra#17 Set up k3s, Traefik and cert-manager on the staging stack host (was platform#12) | infra#5 | Filip |
| infra#10 `envmgr`'s env file from Parameter Store | platform#44, infra#3 | Filip |
| infra#15 Deploy the stack to staging | platform#58, infra#17, platform#45, infra#10, api#22, api#23 | Filip |
| infra#16 Open staging to the internet once the gate passes | infra#15, api#22, api#23, web#19 | Filip |
| api#21 Apply migrations outside Development | | Angela |
| api#22 Sign in with GitHub and Google, limited to listed emails | contracts#16, platform#57 | Angela |
| api#23 Close every endpoint by default | api#22 | Angela |
| api#25 Relay the terminal | sandbox#28 | Angela |
| api#26 Add the RabbitMQ provisioner | platform#56 | Angela |
| api#27 Run live sessions on the real sandbox | sandbox#10, contracts#17 | Angela |
| api#28 End idle and expired sessions | api#25 | Angela |
| api#24 Queue sessions and show boot stages on the fake | sandbox#28 | Matea |
| web#19 Sign in with GitHub and Google on the login page | contracts#16, api#22 | Matea |
| web#20 Add the terminal panel | api#25 | Matea |
| web#21 Show the queued and starting screens | api#24 | Matea |

That's 16 for Filip (11 new and 5 existing), 7 for Angela and 4 for Matea. platform#28 stays open until platform#44, platform#45 and infra#10 close. Filip's three join issues (sandbox#29, sandbox#30, sandbox#31) each end with their path working on staging through Angela's Real-mode code (§3). The design's Sign in screen comes before web#19.

## 12. Not in Milestone 2

- **Milestone 3:** scenarios (the catalog and runner, now Angela and Matea's; the `CheckHandler`, faults and reset; the first scenario), Learn and its ADR, the teaching parts of a step, tests (the test projects and platform#42), the inspector and Apply, and Ingress in the topology.
- **Milestone 4:** the helper, and before it sandbox#26 (exec commands as a user that can't read the token).
- **When the course VM arrives:** platform#6, infra#4 and infra#6 to #9, and the QEMU path (sandbox#18, sandbox#19, platform#21) if it has KVM.
- **Dropped:** the warm pool, unless cold starts are too slow (§3).
- **Later:** observability (platform#18), backups (platform#29), the recovery runbook (platform#30), terminal tabs per node and the other [frontend ideas](frontend-ideas.md).

## 13. Done when

- [ ] The gate in §9 passed on staging over the tailnet before the port opened.
- [ ] On the staging site, reached from the internet, a listed GitHub or Google account signs in, and an unlisted one gets "This account isn't on the list for this lab." Every endpoint and the socket refuse anyone not signed in.
- [ ] A start shows the queue when `oracle` is full, then the cluster's boot stages, then the live lab.
- [ ] The terminal runs a real shell as `learner` on the workstation, where `kubectl` works and the harness's token can't be read.
- [ ] The canvas draws the real cluster and follows it: a deployment scaled from the terminal shows up on the canvas.
- [ ] Restarting `envmgr` shows `reconnecting`, then a fresh snapshot, and the terminal works again.
- [ ] Ending the session, the idle reaper and the lifetime limit each tear the sandbox down, with nothing left on `oracle`.
- [ ] Every merge to `api` or `web` `main` deploys to staging on its own.
- [ ] On `localhost:8080`, on Windows and on the Mac, name-only sign-in and the fake still work, now with the canned terminal and the fake queue.
- [ ] The docs describe what was built.

## 14. Milestones 3 to 5, re-cut

Drafts, each planned when its turn comes. They replace ARCHITECTURE §9's rows.

| | Filip | Angela and Matea, by feature |
|---|---|---|
| **Milestone 3** Scenarios | The first scenario's files, the harness's `CheckHandler`, faults and the `FaultLedger`, Ingress in the topology, Learn's ADR and lesson format, platform#42 | The Scenarios library (`ScenarioCatalog`, `ScenarioRunner`), scenario and progress endpoints, the scenario panel, Home with scenarios, the inspector and Apply, Learn's lesson player and first lessons, tests for what exists and for everything new |
| **Milestone 4** Helper | As drafted: the agent loop, `ILlmClient`, tools, `ask_user`, `reset_step`, view and fault tools, the token budget | As drafted: `AgentRunner` in `LiveSession`, `HelperState`, Stop, LLM limits, the chat panel, the question card, the camera and notes |
| **Milestone 5** Scenarios + scale | As drafted: the `scenarios` repo, the full 3 to 5 scenarios, CI scenario tests, the traffic probe, recorded fallback sessions | As drafted: the load test, `EventsController`, timeline and replay, traffic animation, polish |
| **When it arrives** | The course VM: platform#6, its `infra` setup, its first deploy, and the QEMU path if it has KVM | |

## 15. Pace

The check planned for 3 to 4 weeks after 2026-11-20, postponed on 2026-12-09:

- Milestone 1 started on 2026-11-19. On 2026-12-17, 17 of its 28 issues are closed. Angela and Matea's 10 closed between 2026-12-08 and 2026-12-12. Filip's 11 open ones are mostly one chain on the sandbox host.
- The final demo is by June 2027, about 24 weeks away, for Milestones 2 to 5.
- Filip's queue is 27 issues (§2). If it runs into March 2027 (an estimate), Milestones 3 to 5 get about three months, and Milestone 3 is the biggest.
- **What keeps it on track:** Angela and Matea pull Milestone 3's work early, since it doesn't wait on the real sandbox: the Scenarios library on the fake, Learn, tests. The product works without the helper ([ARCHITECTURE §9](../ARCHITECTURE.md#9-milestones-by-person)), so Milestone 4 can shrink if time runs short (CALL).

## 16. What this changes in the other docs

Done in one pass once this plan is accepted:

- **ADR 0007** from the sign-in plan §10: revises ADR 0003 §2 and ADR 0005 §4.
- **ADR 0002:** a revision note for the dropped warm pool, the Scenarios library moving to Angela and Matea, and the re-cut milestones.
- **ARCHITECTURE:**
  - §3.3 and §4.2: capacity and the reconcile loop without the warm pool
  - §4.1: sign-in and the Scenarios library's owner
  - §9: the rows from §14, with Milestone 2 pointing here
  - §10: risk 15 replaced (sign-in plan §10)
  - §11: the open questions
- **ADR 0004 §3 and ARCHITECTURE §4.3:** the harness starts the learner's shell through one sudoers rule.
- **FEATURES** §1: the warm pool line.
- **README:** the roadmap.
- **The design:** the Sign in screen's provider buttons and errors, then `DESIGN.md` and `assets/design/`. `LabStarting`, if the boot stages change it.
- **The staging plan:** the `tailscale` and `k3s` roles' notes, and who reaches staging.
- **The sign-in plan §11:** separate Google projects for staging and prod, and the dev OAuth pair for local work.
- **In the code repos:** each repo's `AGENTS.md`, `README.md` and Copilot instructions in the PRs that change them, as usual.

## 17. Still open

- **Cold starts on `oracle`** (sandbox#15): whether the warm pool comes back.
- **Whether `hetzner`'s 3.7 GB holds the stack.** The fallback is `oracle` joining as a k3s agent and taking Postgres and RabbitMQ (discussed 2026-12-09).
- **The course VM:** when it arrives, and whether it has KVM.
