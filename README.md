# kubernetes-learning-platform

> A live Kubernetes lab with an optional AI helper. Learners work on a real, disposable cluster and see every change as it happens.

University team project · demo only · public, with sign-in for listed people · "kubernetes-learning" is a placeholder name

---

## Overview

Each learner gets a real Kubernetes cluster to work on. A session comes with:

- **A cluster of its own.** Three nodes in a disposable virtual machine, with a terminal and unrestricted `kubectl` access. Nothing is simulated.
- **A live view.** A diagram of the cluster next to the terminal, which updates as nodes, pods, services and ingresses change.
- **Scenarios.** Guided exercises, such as repairing a broken ingress, with automatic checks, optional hints and a reset.
- **An optional AI helper.** It explains and demonstrates on request, shows every command it runs, and asks how to continue. Everything else works without it.

The sandbox is deleted when the session ends.

---

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/system-map-dark.svg">
  <img src="assets/diagrams/system-map-light.svg" width="100%" alt="The whole system. A browser in the tailnet reaches the Traefik proxy on the course VM, which serves web and forwards to api. api uses Postgres, RabbitMQ and an LLM API, and reaches envmgr on the same VM. envmgr relays to the harness inside a sandbox VM, which drives three Sysbox node machines.">
</picture>

A browser opens the public site, and the stack on `hetzner` answers. `oracle` runs `envmgr` and one sandbox per session. The diagram shows the plan for the course-provided VM, where one machine runs both.

| Component | Responsibility |
|---|---|
| **web** | The browser app: cluster view, terminal, scenario panel and helper chat. It has no business logic and gets all its data from `api`. |
| **Traefik** | The reverse proxy. It serves one HTTPS origin and sends page requests to `web`, and API and WebSocket requests to `api`. |
| **api** | The backend. It handles sign-in and sessions, runs scenarios and the optional helper, and records every session event in order. It doesn't run Kubernetes. |
| **Postgres** | Holds accounts, sessions, progress and the session event log that replay reads. |
| **RabbitMQ** | The work queue for sandbox start and teardown requests. Nothing else uses it. |
| **envmgr** | The sandbox manager, a systemd service on the VM. It keeps a pool of ready sandboxes, assigns one per session, deletes it afterwards, and relays messages between `api` and the sandbox. |
| **harness** | The agent inside each sandbox. It runs commands, provides the terminal, runs scenario checks, and watches the cluster to report changes. |
| **Nodes** | The Kubernetes cluster: three nodes (`cp`, `w1`, `w2`), small machines running k3s inside the sandbox that the learner can `ssh` into. The sandbox VM itself is the learner's workstation. |

We write `web`, `api`, `envmgr` and `harness`. Postgres, RabbitMQ and Traefik come off the shelf.

### Design principles

1. **The learner drives.** The terminal is the learner's by default, and scenarios and their checks need no LLM. The helper acts only on request, shows every command, then asks how to continue.
2. **The helper's logic runs in the backend.** The LLM loop runs in `api`. The `harness` only runs commands and watches, so API keys never enter the VM, and losing a VM doesn't lose the conversation.
3. **The canvas shows the real cluster.** It's drawn only from what the harness sees in Kubernetes. The helper can move the camera (`focus`, `highlight`, `annotate`) but can't change what's there.
4. **Faults are typed operations.** Stopping a node or a service, deleting a pod or setting a bad image is recorded and reversible, so the UI knows exactly what was broken.

### Hosting

There is **one environment**, on two of Filip's machines: the stack runs on `hetzner`, and `envmgr` and the sandboxes on `oracle`. Every release deploys itself there ([ADR 0006](adr/0006-staging-and-infra-as-code.md)). Traefik serves the app to the internet on our own domain, with a certificate from the DNS-01 challenge, and only listed people can sign in ([ADR 0007](adr/0007-public-app-with-provider-sign-in.md)). The two machines reach each other over **Tailscale**. The details are in [ARCHITECTURE §3.1](ARCHITECTURE.md#31-hosting) and [ADR 0005](adr/0005-stack-on-k3s-with-helm.md).

If the **course-provided VM** (16 vCPU, 32 GB RAM) arrives, the environment moves there ([ADR 0003](adr/0003-course-vm-hosting.md)). The plan for it:

| On the VM | Runs |
|---|---|
| **The stack** | `web`, `api`, Postgres and RabbitMQ from one Helm chart on single-node k3s, behind k3s's Traefik |
| **envmgr** | A systemd service on the host, because it needs `/dev/kvm` and libvirt |
| **The sandboxes** | One per session, on an isolated network: a QEMU/libvirt VM if the VM supports nested virtualization (OPEN until checked), with three Sysbox node machines inside ([ADR 0004](adr/0004-node-machines-in-the-sandbox.md)). |

The demo laptop, the team and the graders open the public site. Nobody needs Tailscale to use it.

### Services

| Service | Tech | Runs | Entry points |
|---|---|---|---|
| **web** | Next.js (React Flow, xterm.js, Monaco) | The stack on the VM | Routes: `/`, `/login`, `/session/[id]`, `/session/[id]/replay` |
| **api** | ASP.NET Core, .NET 10 | The stack on the VM | **4 controllers**: `Auth`, `Sessions`, `Scenarios`, `Events` · WebSocket `/ws/sessions/{id}` |
| **envmgr** | .NET 10 daemon | systemd on the VM | **1 gRPC service** for `api`: `Create` / `Destroy` / `Get` / `List` / `Watch` sandbox + `Connect` relay · harness WebSocket on the sandbox network · consumes start and teardown requests from RabbitMQ |
| **harness** | .NET 10 Native AOT | inside every sandbox | Frame router → `Exec`, `Pty`, `File`, `Fault`, `Check` handlers + Kubernetes/Docker watchers |
| Postgres | off the shelf | The stack on the VM | Users, sessions, progress, append-only event log |
| RabbitMQ | off the shelf | The stack on the VM | Sandbox start and teardown requests only; live streams stay direct |
| Traefik | off the shelf | The stack on the VM | `/` → web, `/api` + `/ws` → api, HTTPS on the public address |

---

## Session startup

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/session-start-dark.svg">
  <img src="assets/diagrams/session-start-light.svg" width="100%" alt="Starting a session in eight steps, from the browser through api and the RabbitMQ work queue to envmgr and a sandbox, and back to the browser.">
</picture>

1. The browser asks for a session, and `api` creates it as `queued`.
2. `api` publishes a start request to the work queue.
3. `envmgr` takes the request when it has room. Until then the request stays queued, and the learner sees their place in line.
4. `envmgr` creates a sandbox.
5. `envmgr` publishes the result: the sandbox ID and its own address.
6. `api` opens a direct gRPC stream to `envmgr` for the session. The queue isn't used after this point.
7. The harness sends a full snapshot of the cluster.
8. The browser shows the session as live and draws the snapshot.

Teardown uses the same queue, so a teardown request isn't lost while `envmgr` restarts. See [ARCHITECTURE §6](ARCHITECTURE.md#6-key-flows), flows 1 and 11.

## State and intent streams

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/two-streams-dark.svg">
  <img src="assets/diagrams/two-streams-light.svg" width="100%" alt="A command travels from the terminal through api and envmgr to the harness, which runs it. The cluster changes, the harness sees the change through its watches, and a diff travels back through envmgr and api to the canvas. Separately, the helper can only move the camera.">
</picture>

1. The learner types a command in the terminal.
2. `api` and `envmgr` pass it to the harness, which runs it in a shell inside the sandbox.
3. The cluster changes.
4. The harness sees the change through its Kubernetes watches.
5. The harness sends a diff back the same way.
6. `api` gives the message a sequence number, stores it, and sends it to the browser, which redraws the canvas.

The canvas is drawn only from this state stream, never from the command that was typed or from anything the helper says.

The helper has an intent stream of its own. It can focus, highlight and annotate what's on the canvas, but it can't add or change anything there.

Because each message is stored before it's sent, a browser that reconnects catches up from the log, and a finished session can be replayed exactly.

## Helper states

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/helper-turn-dark.svg">
  <img src="assets/diagrams/helper-turn-light.svg" width="100%" alt="The three states of the helper. Idle: the terminal is yours. Acting: the helper is working, the terminal is read-only and a Stop button is available. Waiting: the helper has asked a question and the terminal is yours again. If the token budget is spent, the helper switches off and the scenario carries on.">
</picture>

A helper turn starts only when the learner sends a message or answers a question.

| State | Terminal and inspector | Helper |
|---|---|---|
| **Idle** | Writable | Inactive |
| **Acting** | Read-only, with a **Stop** button | Runs tools. Its commands appear in the terminal as `agent$ …` |
| **Waiting** | Writable | Has asked a question and waits for the answer |

Each session has a token budget. When it runs out, the helper says so and turns off, and the scenario carries on.

See [ARCHITECTURE §6.1](ARCHITECTURE.md#61-who-drives-decided-adr-0002) and [FEATURES §3–4](FEATURES.md#3-the-optional-ai-helper).

---

## Documentation

| Document | What's in it |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | The main reference. Repos, services, controllers, contracts, key flows, per-repo folder trees, CI/CD, milestones, risks |
| [FEATURES.md](FEATURES.md) | Every feature, explained twice: what the user sees and how it works technically |
| [DESIGN.md](DESIGN.md) | How the app looks and speaks: colors, type, components, status shapes, the diagram and every screen |
| [PROJECT-BRIEF.md](PROJECT-BRIEF.md) | The original brief: product intent, sandbox design, agent tools, rejected alternatives |
| [adr/](adr/) | Architecture decision records, one per decision. [0001](adr/0001-hosting-and-harness-transport.md): the WebSocket-only harness; its hosting plan is superseded by 0003. [0002](adr/0002-learner-driven-scenarios-and-scale-target.md): learner-driven scenarios, the optional helper, RabbitMQ, the 30-sandbox design target. [0003](adr/0003-course-vm-hosting.md): one course-provided VM runs the stack and the sandboxes, reached over Tailscale. [0004](adr/0004-node-machines-in-the-sandbox.md): cluster nodes are Sysbox machines inside the sandbox VM, which is the workstation. [0005](adr/0005-stack-on-k3s-with-helm.md): the stack runs as a Helm chart on single-node k3s (Proposed). [0006](adr/0006-staging-and-infra-as-code.md): one environment on two hosts, every machine set up with Ansible from the private `infra` repo. [0007](adr/0007-public-app-with-provider-sign-in.md): the app is public, behind GitHub and Google sign-in |
| [plans/](plans/) | Plans for upcoming work. [schema-v0.1](plans/schema-v0.1.md): every message of contracts v0.1, file by file. [milestone-1](plans/milestone-1.md): what Milestone 1 builds in each repo, and in what order. [staging-and-infra](plans/staging-and-infra.md): the staging hosts, the pipelines and the Ansible playbook, with its [implementation plan](plans/staging-and-infra-implementation.md). [helm-chart](plans/helm-chart.md): how the stack is packaged, deployed and rolled back on k3s. [work-queue](plans/work-queue.md): the RabbitMQ queues `api` and `envmgr` share, with their settings and rules |

[`assets/diagrams/generate.py`](assets/diagrams/generate.py) draws the diagrams. To change one, edit its definition there and run the script.

Decision labels used throughout: **DECIDED** (agreed) · **DEFAULT** (proposed, not objected to) · **OPEN** (not decided) · **CALL** (chosen during planning, change freely).

---

## Repositories

GitHub has no nested repositories, so the organization groups them and this repo links to the others.

| Repo | Purpose | Owner | Status |
|---|---|---|---|
| **[docs](https://github.com/kubernetes-learning-platform/docs)** | This documentation hub | Filip (everyone contributes) | Current |
| **[contracts](https://github.com/kubernetes-learning-platform/contracts)** | Protobuf schema for the whole system → NuGet + npm packages | Filip | Documentation only |
| **[sandbox](https://github.com/kubernetes-learning-platform/sandbox)** | `envmgr` (daemon on the VM), `harness` (agent in each sandbox), SandboxClient library, sandbox template, scenario images | Filip | Documentation only |
| **[api](https://github.com/kubernetes-learning-platform/api)** | ASP.NET Core backend + the Scenarios and Agent libraries | Angela (Scenarios + Agent: Filip) | Documentation only |
| **[web](https://github.com/kubernetes-learning-platform/web)** | Next.js frontend: canvas, scenarios, terminal, helper chat, inspector, replay | Matea | Documentation only |
| **[platform](https://github.com/kubernetes-learning-platform/platform)** | Shared CI workflows, lint configs, dev Compose | Filip | Documentation only |
| **[infra](https://github.com/kubernetes-learning-platform/infra)** (private) | The Ansible playbook that sets up every machine, and the deploy workflows ([ADR 0006](adr/0006-staging-and-infra-as-code.md)) | Filip | Current |
| **[.github](https://github.com/kubernetes-learning-platform/.github)** | Default issue templates (Task and Bug) for every repo; it has to be public for GitHub to use them | Filip | Current |

The `scenarios` repo comes once the whole flow works end to end. Until then, the first scenario lives in `api`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/repos-dark.svg">
  <img src="assets/diagrams/repos-light.svg" width="100%" alt="The five code repositories. contracts publishes a NuGet and an npm package. sandbox and api install the NuGet package, web installs the npm package, and api also installs SandboxClient from sandbox. Every repo uses the CI checks in platform.">
</picture>

An arrow means "installs a package from". `contracts` defines every message the programs send each other, and publishes them as a NuGet package for the .NET repos and an npm package for `web`. Every merge that changes the schema publishes a release, and a bot moves `sandbox`, `api` and `web` to it. `api` also installs `SandboxClient` from `sandbox`. Each repo's CI uses shared checks in `platform`.

---

## Workspace layout

Clone the repositories side by side into one local folder. Full per-repo trees are in [ARCHITECTURE.md §7](ARCHITECTURE.md#7-folder-structure).

```
kubernetes-learning/                          # local workspace
├── docs/                                     # ← this repo
├── contracts/
│   ├── proto/kubernetes_learning/v1/         # common, envmgr, harness, topology, view, session, rest, jobs
│   ├── dotnet/KubernetesLearning.Contracts/  # → NuGet
│   └── ts/                                   # → @kubernetes-learning-platform/contracts (npm)
├── sandbox/
│   ├── src/
│   │   ├── KubernetesLearning.EnvManager/    # sandbox lifecycle, work queue, gRPC service, harness relay
│   │   ├── KubernetesLearning.Harness/       # exec, PTY, files, faults, watchers, topology, traffic probe
│   │   ├── KubernetesLearning.SandboxClient/ # → NuGet, used by api (+ a fake sandbox for dev)
│   │   └── KubernetesLearning.Sbx/           # dev CLI: create | exec | watch | destroy
│   ├── tests/
│   └── images/
│       ├── node/                             # node machine image (systemd + sshd + k3s)
│       ├── base/                             # sandbox template (Ubuntu + Docker + Sysbox + node image + harness)
│       └── scenarios/                        # demo-web v1/v2, traffic-probe
├── api/
│   ├── src/
│   │   ├── KubernetesLearning.Api/           # Controllers/, Realtime/, Sessions/, Provisioning/, Auth/, Persistence/
│   │   ├── KubernetesLearning.Scenarios/     # scenario catalog, runner and checks; no LLM dependency
│   │   └── KubernetesLearning.Agent/         # the optional helper: AgentRunner, tools, LLM client
│   ├── scenarios/                            # the first scenario, until the `scenarios` repo exists
│   └── tests/
├── web/
│   └── src/
│       ├── app/                              # one folder per page, with what only that page uses
│       ├── components/                       # shared: topology, scenario panel, chat, terminal, inspector, timeline
│       ├── lib/                              # REST + WebSocket (protobuf) clients
│       ├── state/                            # topology / view / scenario / session state
│       └── theme/                            # the design's tokens and the MUI theme
├── platform/
│   ├── .github/actions/                      # shared checks: dotnet-ci, node-ci, proto-ci, pr-title, pr-assign, copilot-review
│   ├── .github/workflows/                    # reusable: contracts-bump, lint-sync, container-publish, release-version, proto-release, sandbox-release, sandbox-template
│   ├── lint/                                 # canonical .editorconfig, analyzers, biome.json, sync.sh
│   ├── scripts/                              # labels.json and sync-labels.sh: every repo's labels
│   └── dev/                                  # local dev Compose: Postgres, RabbitMQ and Caddy, one origin on localhost:8080
├── infra/                                    # private: the Ansible playbook, roles, inventories, deploy workflows
└── .github/                                  # default issue templates for every repo
```

---

## Getting started

The code repositories are scaffolded and build. Milestone 1 is planned in [plans/milestone-1.md](plans/milestone-1.md), and its issues are in each repo's **Milestone 1**. Each repo keeps its scripts in `scripts/`.

```bash
mkdir kubernetes-learning && cd kubernetes-learning
for repo in docs contracts sandbox api web platform; do
  git clone https://github.com/kubernetes-learning-platform/$repo.git
done
```

Requirements:
- .NET 10 SDK
- Node.js 24
- Docker Desktop (OrbStack on a Mac), for the dev Compose
- The GitHub CLI (`gh`), signed in as a member of the organization, for the `contracts` packages (below)

You don't need KVM for day-to-day development. `api` runs against a **fake sandbox** that plays a scripted cluster, on Windows and macOS. Real sandboxes run on `oracle` ([ADR 0006](adr/0006-staging-and-infra-as-code.md)), so no VM runs on your machine. The deployed app is public; to sign in, ask Filip to add your GitHub or Google email to the list.

### The contracts packages

`sandbox` and `api` install `KubernetesLearning.Contracts`, and `web` installs `@kubernetes-learning-platform/contracts`, from GitHub Packages, which needs a token even to read. Each repo commits a `nuget.config` or `.npmrc` that reads the token from `GITHUB_PACKAGES_TOKEN`, so nobody adds a package source by hand. Set it up once:

```bash
gh auth refresh --hostname github.com --scopes read:packages
```

```bash
echo 'export GITHUB_PACKAGES_TOKEN="$(gh auth token)"' >> ~/.zshrc
```

Then open a new terminal, and restart Rider or VS Code so they see the variable. `dotnet restore` in `sandbox` or `api` and `npm ci` in `web` should now work. Docker image builds take the token as a build secret:

```bash
docker build --secret id=github-packages-token,env=GITHUB_PACKAGES_TOKEN --tag api .
```

- **Without the GitHub CLI,** a classic personal access token with `read:packages` works as `GITHUB_PACKAGES_TOKEN`. Fine-grained tokens don't work with GitHub Packages.
- **If a restore fails with 401 or 403,** check that `gh auth status` lists `read:packages` and that the variable is set in that shell. If both are fine, your account has no read access to the packages yet; ask Filip.
- **New versions** arrive on `main` as `build: bump contracts to X.Y.Z` commits from the update bot. Pull, and restore again.

---

## Conventions

- **Commits:** strict [Conventional Commits](https://www.conventionalcommits.org/), one line, e.g. `feat: add warm pool`. No body, no co-author trailers.
- **PRs:** the title uses the same format. Every repo only allows squash merges, and the squash commit is the PR title, so `main` gets one clean line per change. A check fails any PR whose title doesn't follow the format.
- **Reviews:** every repo is public, and `main` is protected: PRs only, squash merges, a passing title check on a branch that is up to date with `main`, and one approval from someone other than the author. Filip is requested as reviewer on every PR, and the author is assigned automatically.
- **Copilot:** every PR gets one Copilot review when it opens, except Markdown-only PRs and PRs labelled `skip-copilot`. It needs Copilot on your account, which is free through GitHub Student.
- **Branches:** each issue names its branch in a `Branch:` line, e.g. `feat/warm-pool`. Create it with `gh issue develop <number> --name <branch>`, or with the issue's **Create a branch** button renamed to match. Branches are deleted after merging.
- **Where changes land:** in the code repos, every change goes through a PR, and its README and doc updates go in the same PR as the feature they describe. The `docs` repo is only documentation, so it commits straight to `main`.
- **AI agents:** every repo has an `AGENTS.md` that explains the repo and these rules, and a `CLAUDE.md` symlinked to it. Agents ask before creating a branch or committing.

The full list is in [platform → Conventions](https://github.com/kubernetes-learning-platform/platform#conventions).

---

## Team

| | Owns |
|---|---|
| **Filip** | Infra for every repo (CI, lint, releases, deploy), the VM and the tailnet, `contracts`, `sandbox`, the Scenarios and Agent libraries, curated scenarios |
| **Angela and Matea** | `api` and `web`, split by feature: each takes whole features through both repos, such as sign-in and sessions, or the live lab with its socket, event log and canvas |

## Roadmap

| Milestone | Demoable result |
|---|---|
| **Milestone 1** | A real sandbox with three node machines comes up from the `sbx` CLI on the team's staging sandbox host, and commands run over the harness WebSocket. In the browser, you sign in, start a session and watch the fake cluster live on the canvas ([plan](plans/milestone-1.md)) |
| **Milestone 2** A real sandbox in the browser | On the public site, behind GitHub and Google sign-in, one click starts a queued real sandbox with a real terminal and a live diagram of the real cluster |
| **Milestone 3** Scenarios | A learner picks a scenario on Home, fixes it in the terminal or the YAML inspector, and watches the checks pass, with hints and reset and no LLM ([plan](plans/milestone-3.md)) |
| **Milestone 4** Helper | The optional helper: typed tools, streamed answers, demonstrations with feedback questions, an agent-driven camera |
| **Milestone 5** Scenarios + scale | The full 3–5 scenarios, the `scenarios` repo, a load test, timeline + replay, traffic animation |

The final demo is **by June 2027**. The design target is 30 concurrent sandboxes, and only what the demo needs gets provisioned.

**Stretch:** bring-your-own repo, add/remove nodes, spectator mode.

## License

[MIT](LICENSE)
