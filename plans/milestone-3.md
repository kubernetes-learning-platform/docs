# Plan: Milestone 3

The plan for the third implementation milestone, scenarios: what it builds in each repo, the order of work, the issues, and when it's done. The issues come from this plan in a separate step, and the GitHub milestone is named **Milestone 3**. Once the issues exist, they are the source of truth and this plan is history.

**Status:** brainstormed with Filip on 2026-12-26, approved by him the same day. Labels follow the docs rules: **DECIDED**, **DEFAULT**, **OPEN**, **CALL**.

**Inputs:** [ADR 0002](../adr/0002-learner-driven-scenarios-and-scale-target.md) §4 and §7, the [Milestone 2 plan](milestone-2.md) §14, [DESIGN](../DESIGN.md), contracts `v0.1.4`, and the code in `sandbox`, `api` and `web` on 2026-12-26.

---

## 1. The shape: a learner solves a scenario

**DECIDED** by Filip.

On Home, a learner picks "Fix a broken ingress". They get a cluster where the site is broken, with the goal, the checks and the hints beside the diagram. They look around and fix it, in the terminal or in the inspector. The checks turn green on their own within seconds, **Next** unlocks, and **Reset** takes them back to the start of the step. Home remembers what they finished.

A second scenario, "Stop a crash loop", proves that adding one takes a folder and no code.

- **It runs on the public site**, on the real sandboxes Milestone 2 brought there.
- **No agent** (DECIDED). It's Milestone 4. Its planning starts when Filip's issues here are done, without waiting for Angela's and Matea's.
- **No date.** Order and scope decide.

### Approaches considered

| Choice | Options | Picked |
|---|---|---|
| **Scenarios** | Ingress and crash loop · only ingress · the design's three, with a node down · only crash loop | **Ingress, then crash loop.** Ingress uses every part of the system. Crash loop proves the format. A node-down scenario needs faults. |
| **Images in the sandbox** | A small set in the node image · only what the scenarios use · a registry cache on `oracle` | **A small set.** The cache runs any image, but it's a new service and a hole in the sandbox's firewall. |
| **Inspector and Apply** | Last · from the start · later | **Last,** so it can slip without holding anything up |
| **Faults and the `FaultLedger`** | With the agent · now | **With the agent.** Both scenarios start from broken manifests and need none. |
| **The scenario engine** | Angela and Matea · Filip | **Angela and Matea,** and Filip reviews it, because the agent builds on it |
| **Tests** | New code and scenarios · everything · only the scenarios | **Only the scenarios,** as a CI job (§6) |

## 2. The team

| Who | Feature |
|---|---|
| **Filip** | What a scenario runs on (checks, applying YAML, images, tools, limits), the two scenarios themselves, and the CI job that proves them |
| **Angela** | **Running a scenario:** the engine in `api` and the scenario panel in `web`. api#37 (terminal tabs) comes first. |
| **Matea** | **Picking a scenario:** the catalog, progress and Home. Then **the inspector** with Apply. web#35 (terminal tabs) fits in once api#37 is in. |

The split is DECIDED. CODEOWNERS of `KubernetesLearning.Scenarios` changes to match.

## 3. Decisions made for this milestone

| Topic | Decision | Label |
|---|---|---|
| Format | [ADR 0002 §4](../adr/0002-learner-driven-scenarios-and-scale-target.md)'s `scenario.yaml`, in `api/scenarios/<id>/`, copied into the `api` image. `faults` is refused with a clear error until Milestone 4. | CALL |
| No files in the sandbox | `api` sends a step's manifests as one `ApplyRequest`. The harness needs no `FileHandler` yet. | CALL |
| Checks | The harness runs them on the workstation: `resource` through `kubectl get -o jsonpath`, `http` with its own client, `command` through exec. Each has 5 seconds. | CALL |
| When checks run | Every 3 seconds, and 500 ms after a topology change, never two rounds at once. Not while the link is down or a step is being applied. | CALL |
| A passed step | Stays passed for **Next** only while its checks pass. Breaking it again locks **Next**. | CALL |
| Reset | Delete the scenario's `namespaces` and wait until they're gone, then apply the step's `start`. The panel shows it working. | DECIDED in ADR 0002, details CALL |
| Start over | Ends the session and starts a new one with the same scenario. It asks first. | CALL |
| After an `api` restart | The engine continues at the step in the last stored `ScenarioProgress`. | CALL |
| HTTP checks | Go to `http://cp/` with the `Host` header set. ADR 0002's example says `localhost`, but the workstation isn't a node. | CALL |
| Images | nginx in two versions, so a rollout can be tried, and busybox. Each also gets the `latest` tag. ADR 0002's `demo-web` waits for the traffic probe, because neither scenario needs it. | DECIDED, the list CALL |
| Plain `nginx` | Without a version, Kubernetes sets `imagePullPolicy: Always`, which fails with no internet. A `MutatingAdmissionPolicy` (stable since Kubernetes 1.36; the nodes run 1.37) changes it to `IfNotPresent` on every new pod. | CALL |
| Other images | Still fail with `ImagePullBackOff`. The terminal's greeting names the images that work. | CALL |
| Editor | `EDITOR=nano`, so `kubectl edit` opens something a beginner can leave. `vim` is there too. | CALL |
| `kube-system` | Hidden on the diagram by default in `web`, with a switch beside the legend. The harness still sends it. | DECIDED, the place CALL |
| API server down | The harness reports it as `cp`'s own status, "API server not answering". The diagram then shows it with no change in `contracts`, `api` or `web`. | DECIDED, the way CALL |
| Disk | §7 | DECIDED, the way OPEN |

## 4. The two scenarios

Goals, hints and wording are drafts for Filip's issues.

| | Fix a broken ingress | Stop a crash loop |
|---|---|---|
| Level | Beginner | Intermediate |
| Starts as | An Ingress for `shop.localhost` points at a Service that doesn't exist | A Deployment's container exits at once, because a setting it needs is missing |
| Step 1 | Bring the site back: create the Service | Read the logs, find the setting and add it |
| Step 2 | The site is down again: the Service's selector doesn't match the pods | None |
| Checks | Service `web` exists in `shop` · the site answers 200 | The Deployment has all its replicas ready |
| Images | nginx | busybox |

**Checked** on 2027-01-01 with the nodes' k3s: Traefik answers 404 when the Service is missing and 503 when its selector matches no pod. So step 1 says 404 and step 2 says 503. The design's boards still say 503 for both.

## 5. What each repo gets

### `contracts` (Filip)

One field: `ScenarioProgress.applying`, set while a step's starting state is being applied after **Next** or **Reset**, so the panel can show it. Everything else is already in `v0.1`.

### `sandbox` (Filip)

- **`SandboxClient` and the fake first,** because Angela and Matea need them: `CheckAsync(checks)`, `ApplyAsync(yaml, actor)` and `ReadManifestAsync(entityId)` on `ISandboxSession`. A new fake script, `scenario`, starts with an Ingress and no Service, and its checks fail. Typing `fix` in its terminal repairs it, on the diagram and in the checks. Applying a step's start breaks it again.
- **The harness:** handlers for checks, for applying and for reading manifests (`managedFields` removed), and Ingress in the topology, with a broken edge when its Service doesn't exist.
- **The node image:** the images and the admission policy. The boot time on `oracle` is measured before and after.
- **The workstation image:** `vim`, `jq`, `ping`, `dig`, `k` with completion, and a greeting that names the images. The nodes get `nano` and `vim`.
- **API server down** and **the disk limit** (§3, §7).

### `api` (Angela and Matea)

- **`ScenarioCatalog`** (Matea) loads and checks every folder at startup. A broken one stops `api` with a message that names the file and the field.
- **Endpoints and progress** (Matea): `GET /api/scenarios`, `GET /api/scenarios/{id}`, the `scenario_progress` table, and `scenario_id` accepted when a session starts.
- **`ScenarioRunner`** (Angela), one per live session with a scenario: applies the first step before the session goes live, runs the checks, sends `ScenarioProgress`, and answers `ScenarioNext`, `StepReset` and `HintRequest`. It depends only on `ISandboxSession` and the catalog, so the agent can use it later.
- **The inspector's messages** (Matea): `ManifestRequest` and `ApplyManifest`.

### `web` (Angela and Matea)

- **The scenario panel** (Angela): goal, checks, hints, Next, Reset, Start over and the summary at the end, as the design draws them.
- **Home** (Matea): scenarios by level with their status, and the running session on top.
- **The inspector** (Matea): facts and YAML for the selected resource, then editing with Revert and Apply.
- **`kube-system`'s switch** (Filip).

### `docs` (Filip)

The design gets the `kube-system` switch. ADR 0002 gets a revision for §3's calls. ARCHITECTURE §4.1, §4.3 and §9 change to match.

## 6. Proving the scenarios in CI

A job in `api`'s CI runs every scenario against a real cluster, on each PR:

1. It starts k3s on the GitHub runner, in the version the nodes use, with `cp` pointing at the runner.
2. It starts the released `envmgr` with the process provider, which starts the released harness.
3. `api check-scenarios`, an argument like `migrate`, goes through each step with the real catalog and a real `SandboxSession`: apply `start`, expect the checks to fail, apply `solution`, expect them all to pass within a minute.

So every step must have a `solution`, and a scenario that starts solved or can't be solved never merges (CALL).

## 7. The disk limit

Today a learner can fill `oracle`'s one 96 GB disk, and that stops both sandboxes and `envmgr`. Checked on 2026-12-26: the disk is ext4 and Docker uses containerd's overlayfs snapshotter, so Docker's own size limit for containers can't be used as it is.

**Proposal** (CALL, tried first in the issue): Docker's and Sysbox's data move to a filesystem of their own, so a full one can't stop the host. `envmgr` measures each sandbox every minute and ends one that uses more than 10 GB, with a clear reason.

## 8. Order of work

1. **First, to unblock Angela and Matea** (Filip): the `contracts` field, then `SandboxClient` and the `scenario` fake. The ingress folder comes early too, so the catalog has something real to load.
2. **Side by side:** Angela finishes api#37. Matea builds the catalog, which the engine needs.
3. **Angela** builds the engine on the fake, then the panel. **Matea** builds progress and Home.
4. **Filip** builds the harness side: checks, apply, Ingress, images, tools. Then he tries the ingress scenario for real on the public site.
5. **Filip:** the crash loop, the CI job, `kube-system`, the API server's status and the disk limit.
6. **Matea:** the inspector.

Once Filip's part is done, he plans the agent and starts it.

## 9. Issues

Created on 2026-12-26, each in its repo's **Milestone 3**, on the board as Todo, with GitHub's blocked-by links. The issues are the source of truth from here.

| Issue | Blocked by | Who | Priority |
|---|---|---|---|
| contracts#26 Show when a scenario step is being applied |  | Filip | High |
| sandbox#55 Add checks, apply and manifests to `SandboxClient` and the fake |  | Filip | High |
| api#44 Write the scenario "Fix a broken ingress" |  | Filip | High |
| sandbox#56 Run a step's checks in the harness | sandbox#55 | Filip | High |
| sandbox#57 Apply and read manifests in the harness | sandbox#55 | Filip | High |
| sandbox#58 Show Ingress in the topology |  | Filip | High |
| sandbox#59 Put a small set of images on the nodes |  | Filip | High |
| sandbox#60 Add the missing shell tools and an editor |  | Filip | Medium |
| sandbox#61 Limit how much disk a sandbox can use |  | Filip | Medium |
| sandbox#62 Show when cp's API server is down |  | Filip | Low |
| docs#10 Design the `kube-system` switch |  | Filip | Low |
| web#39 Hide `kube-system` on the diagram | docs#10 | Filip | Low |
| api#49 Write the scenario "Stop a crash loop" | sandbox#56, sandbox#57, sandbox#59, api#47 | Filip | Medium |
| api#50 Prove every scenario in CI | api#44, sandbox#56, sandbox#57, api#45 | Filip | Medium |
| api#45 Load scenarios and list them | api#44 | Matea | High |
| api#46 Remember progress per account | api#45 | Matea | Medium |
| web#40 Show scenarios on Home | api#45 | Matea | High |
| api#47 Run a scenario's steps | contracts#26, sandbox#55, api#45 | Angela | High |
| api#48 Reset a step | api#47 | Angela | High |
| web#41 Add the scenario panel | api#47 | Angela | High |
| api#51 Read and apply manifests from the inspector | sandbox#55 | Matea | Medium |
| web#42 Add the inspector with Apply | api#51 | Matea | Medium |

That's 14 for Filip, 3 for Angela and 5 for Matea.

## 10. Not in Milestone 3

- **Milestone 4, the agent:** the agent loop, its tools and chat, faults and the `FaultLedger`, and first sandbox#26 (commands that can't read the sandbox's token).
- **Milestone 5:** more scenarios, `demo-web` and the traffic probe, replay, the load test.
- **Not placed yet:** Learn (the lessons) and the teaching ideas inside a step ([frontend ideas](frontend-ideas.md)), and tests for existing code with platform#42.
- **Left alone on Filip's word** (2026-12-26): backups, monitoring, the recovery runbook, port 80, deployment records and the QEMU path.

## 11. Risks

| Risk | What we do |
|---|---|
| More images make every boot slower. Booting already limits `oracle` to 2 sandboxes. | Measure in sandbox#59. If a boot takes over 15 seconds longer, the second nginx version goes. |
| Checks load the workstation, which has one CPU | Measure `kubectl`'s cost in sandbox#56. If it's too high, read through the harness's `kubectl proxy`. |
| A namespace hangs while it's deleted, so Reset never ends | Reset gives up after 60 seconds and offers Start over. |
| Learners change things outside the scenario's namespaces | Reset doesn't undo that. Start over does, and the panel says so. |
| Angela waits on Matea's catalog | It's Matea's first issue, and Angela has api#37 meanwhile. |

## 12. Done when

- [ ] On the public site, a learner solves "Fix a broken ingress" from Home to the summary with only the terminal.
- [ ] The same scenario can be solved from the inspector.
- [ ] Reset brings a step back to its broken start, and Start over gives a new cluster.
- [ ] Home shows each account what it finished and what it has in progress.
- [ ] Restarting `api` during a scenario keeps the step and its checks.
- [ ] "Stop a crash loop" was added with a folder and no code.
- [ ] CI fails a scenario whose solution doesn't pass, and one that starts solved.
- [ ] `kubectl create deployment web --image=nginx` and `kubectl edit` work in a blank cluster.
- [ ] A learner who fills their disk loses only their own sandbox.
- [ ] Both scenarios run on the fake on `localhost:8080`, on Windows and on the Mac.
