# ADR 0006: Staging on two hosts, set up with Ansible from a private infra repo

- **Status:** Accepted · 2026-11-21 · **DECIDED** by Filip: a staging environment with automatic deploys on two of his machines, prod by hand on the course VM, one self-hosted runner per server, and one Ansible playbook with our own roles in a private `infra` repo. Planned in the [staging plan](../plans/staging-and-infra.md).
- **Changes:** [ADR 0003](0003-course-vm-hosting.md) §6, which had only prod and a private deploy repo, and §7, "no infrastructure code". [ADR 0004](0004-node-machines-in-the-sandbox.md) §5, where one Hetzner test VM ran the Sysbox path and the home server's nested VM only the QEMU path.
- **Refines:** [ADR 0005](0005-stack-on-k3s-with-helm.md): "the private deploy repo" is `infra`, and §8's check 3 moves to the staging sandbox host.

Labels: **DECIDED** by Filip · **CALL** chosen while writing this, change freely · **OPEN** not decided.

---

## Context

- The course VM still hasn't arrived, and real sandboxes need a Linux host now.
- ADR 0003 §7 planned an install script in `platform/deploy/vm/` and sandbox#11 a `scripts/setup-test-vm.sh`. That would be two scripts for the same setup, neither idempotent, and a third for the course VM.
- ADR 0003 §6 deploys only to prod, by hand. Testing on a server meant building and copying by hand.
- Filip has two machines: a Hetzner cloud VM (2 vCPUs, 3.7 GB, no KVM) and a home Proxmox server with nested KVM (4 cores, 7.7 GB).

## Decision

### 1. One way to set up a machine (DECIDED)

Every VM we can reach over SSH gets its setup from one Ansible playbook: the staging hosts now, the course VM later. It replaces the planned `platform/deploy/vm/install.sh` and sandbox#11's `scripts/setup-test-vm.sh`. Staging and prod differ only in their inventories; no role exists only for testing. Sandboxes stay out of it: `envmgr`'s reconcile loop owns them, as before.

### 2. Two staging hosts and one prod (DECIDED)

| Environment | Host | Runs | Gets changes |
|---|---|---|---|
| Staging | `hetzner`, the Hetzner cloud VM | The stack on k3s, from Milestone 2 | Every `api` or `web` merge to `main`, from Milestone 2 |
| Staging | `home-sbx`, a nested Ubuntu 24.04 VM with KVM on the home Proxmox server | The sandboxes: `envmgr` with the Sysbox path now, the QEMU path later | Every `sandbox` release, from Milestone 1 |
| Prod | The course VM | Everything, as in ADR 0003 | A chosen version, started by hand |

- If the stack doesn't fit Hetzner's 3.7 GB, the hosts swap: the stack moves to `home-sbx` and the Sysbox sandboxes to Hetzner (DECIDED). The trigger is running out of memory, or sitting above about 85 % of RAM at rest, with a 2 GB swap file (CALL).
- The course VM is prod, and free to test on until a freeze before the demo (DECIDED). When the freeze starts is OPEN.
- Staging is reached only over the tailnet, like prod (CALL). In Milestone 1, only SSH reaches either host.
- Prod is one VM and staging is two, so staging never runs k3s on the same host as libvirt or Docker. ADR 0005 §8's checks 2 and 3 are one-off checks on `home-sbx`, with k3s installed only for the check. Check 1 stays on Hetzner (CALL).

### 3. Changes reach staging through pipelines (DECIDED)

- Every artifact is built once on GitHub-hosted runners. Staging gets each release on its own, and prod gets the same artifacts by hand. Nobody builds or installs code by hand on a server.
- Each server has a self-hosted runner, as its own user, registered only to `infra`, with one label per host. Runners only connect outbound, so no inbound port opens and no SSH key goes into GitHub.
- `sandbox`'s release sends a `repository_dispatch` to `infra` with the `kubelab-updater` App's token (CALL). The deploy job runs one root-owned script through a sudo rule that allows only that script, and goes back to the previous release if its check fails (CALL; infra#3).
- The node and workstation images are published by the `sandbox` release to GHCR, so the deploy installs them like the binaries (CALL).
- Until the node image first works, it's tried by hand on `home-sbx` (CALL). After that, `home-sbx` changes only through deploys.

### 4. Ansible, run by Filip (DECIDED)

- Filip runs the playbook from the Mac to set up or change a machine. Pipelines only deploy versions and never run it.
- Our own small roles, no Galaxy roles: `base`, `docker`, `sysbox` and `runner` now; `envmgr`, `tailscale`, `k3s` and `libvirt` later.
- Hosts are named by SSH aliases, so neither the public repos nor `infra` hold an IP address outside its host settings (CALL).
- Secrets are never committed, even in `infra`. Later they come from Parameter Store at run time (platform#28).

### 5. A private `infra` repo (DECIDED)

- `kubernetes-learning-platform/infra` holds the playbook, the roles, the inventories and the deploy workflows. It widens ADR 0003 §6's private deploy repo.
- `platform` keeps the reusable CI, the lint configs, the dev Compose and the Helm chart. `platform/deploy/vm/` is never created.
- A free private repo has no rulesets and no push protection, so PRs are by convention and a gitleaks hook and CI job stand in for secret scanning.
- These issues moved from `platform` to `infra`: platform#8 → infra#4, #9 → #5, #10 → #6, #14 → #7, #15 → #8, #16 → #9, #46 → #10.

## Consequences

**Better:**
- The course VM's setup becomes "add it to the prod inventory and run the playbook".
- Real sandboxes run on a host with KVM, so both paths can be tested before the course VM arrives.
- Every `sandbox` release is tested on staging with no hand work.
- A broken staging host is cheap to rebuild: a Proxmox snapshot, or one playbook run on a fresh VM.

**Costs:**
- Two staging hosts and a runner on each to keep up.
- `home-sbx` depends on the home server and the home connection. Its runner waits in the queue while either is down.
- Every try on a real sandbox goes through a merge and a release, about 15 to 20 minutes.
- Staging's two-host shape differs from prod's single VM.
- `infra` is private, so the team sees its issues only with access to it.

## Labels changed

| Item | Was | Now |
|---|---|---|
| Infrastructure code | None; an install script in `platform/deploy/vm/` (CALL, ADR 0003 §7) | One Ansible playbook in `infra` (DECIDED) |
| Test machines | A Hetzner test VM for the Sysbox path, a home-server VM for QEMU (CALL, ADR 0004 §5) | Two staging hosts: the stack on Hetzner, the sandboxes on `home-sbx` (DECIDED) |
| Environments | Prod only (DECIDED, ADR 0003 §6) | Staging with automatic deploys, prod by hand (DECIDED) |
| The deploy repo | A private deploy repo (DECIDED, ADR 0003 §6) | The private `infra` repo (DECIDED) |
| Self-hosted runners | One, on the course VM (DECIDED, ADR 0003 §6) | One per server, registered only to `infra` (DECIDED) |

## Alternatives considered

- **Sandboxes on Hetzner, the stack at home.** Hetzner has no KVM, so it could only run the Sysbox path. Kept as the fallback.
- **Everything on one staging host, like prod.** Hetzner is too small and has no KVM, and the home server can't spare the RAM next to its container. Rejected.
- **PR builds deployable to staging.** Faster tries, but PR CI would build images. Rejected for now.
- **GitHub-hosted runners deploying over Tailscale or SSH.** A Tailscale OAuth client or a root SSH key in GitHub. Rejected.
- **Galaxy roles.** Less YAML, but their settings would have to be bent around Sysbox's `daemon.json`, and third-party code would run as root. Rejected.
- **CI applying the whole playbook.** The runner would need root over its own machine and every secret. Rejected.
- **Creating `home-sbx` with code.** Ansible's Proxmox module or OpenTofu, for one VM, needs a Proxmox API token. A snapshot covers rebuilds. Rejected for now.

## Still OPEN

- When the freeze before the demo starts.
- Which tailnet the staging hosts join, and how Person 2 and Person 3 reach staging (Milestone 2).
- Whether staging runs the tests once they exist (Milestone 2 or 3).
- Where the qcow2 sandbox template is built (sandbox#18): on a self-hosted runner with KVM, or on GitHub-hosted runners if they give Packer KVM.
