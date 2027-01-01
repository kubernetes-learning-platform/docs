# Plan: Staging and the infra repo

The plan for the team's staging environment and for setting up every machine with Ansible from a new private `infra` repo. It covers which host runs what, how changes reach staging and prod, the playbook and its roles, the repo, the first setup of both hosts, and what it changes in Milestone 1. The issues come from this plan in a separate step. Once they exist, they are the source of truth and this plan is history.

**Status:** brainstormed with Filip on 2026-11-21, then approved and carried out (ADR 0006). **Revised 2026-12-08:** the Sysbox sandboxes moved from `home-sbx` to `oracle`, an arm64 Oracle Cloud VM, and `home-sbx` keeps only the QEMU path. This plan is history and still says `home-sbx` for both; [ADR 0006 §6](../adr/0006-staging-and-infra-as-code.md#6-the-sysbox-sandboxes-move-to-oracle-decided-2026-12-08) and the issues are the source of truth. **Since 2026-12-19** there is one environment and no prod (ADR 0006's revision), so the prod parts are history too. Labels follow the docs rules: **DECIDED**, **DEFAULT**, **OPEN**, **CALL**.

**Inputs:** [ADR 0003](../adr/0003-course-vm-hosting.md) §6 and §7, [ADR 0004](../adr/0004-node-machines-in-the-sandbox.md) §4 and §5, [ADR 0005](../adr/0005-stack-on-k3s-with-helm.md), the [Milestone 1 plan](milestone-1.md), platform#8 to #10, #14 to #16, #19, #20 and #46, sandbox#11 to #16, the Sysbox install guide, and the state of both machines on 2026-11-21.

---

## 1. Why

**DECIDED** by Filip on 2026-11-21:

- **One way to set up a machine.** Every VM we can reach over SSH gets its setup from the same Ansible playbook: the staging hosts now, the course VM later. It replaces every setup script, both the planned `platform/deploy/vm/install.sh` and sandbox#11's `scripts/setup-test-vm.sh`.
- **Testing goes through pipelines.** Every artifact is built once on GitHub-hosted runners. Staging gets each release on its own, and prod gets the same artifacts when we choose. Nobody builds or installs code by hand on a server.
- **Staging tests the happy path.** The QEMU path needs KVM, which only the home server has, so the home server is part of staging.

**Goals:**

- A fresh Ubuntu 24.04 machine becomes a working staging host in one playbook run, and a second run changes nothing.
- Every `sandbox` release reaches the staging sandbox host without anyone touching it.
- The course VM's setup becomes "add it to the prod inventory and run the playbook".

**Not in this plan:** the stack on staging (k3s, the chart, Traefik, cert-manager: Milestone 2), Tailscale on the staging hosts, secrets from Parameter Store (platform#44, #46), the QEMU path's own work (the libvirt role, the template, sandbox#18 and #19), the course VM, and creating machines with code.

**Must not happen:**

- Secrets committed, even in the private repo.
- A machine's IP in a public repo. The private repo doesn't need them either (§4).
- A pipeline that can change a machine's setup. CI deploys versions; only Filip changes machines.
- Roles that exist only for testing. Staging and prod differ only in their inventories.
- Staging breaking the demo machine.

## 2. Environments

| Environment | Host | Runs | Gets changes |
|---|---|---|---|
| **Staging** | `hetzner`: Filip's Hetzner cloud VM. x86_64, 2 vCPUs, 3.7 GB, 38 GB disk, no KVM, Ubuntu 24.04 | The stack: `web`, `api`, Postgres and RabbitMQ on k3s, from Milestone 2 | Every `api` or `web` merge to `main`, from Milestone 2 |
| **Staging** | `home-sbx`: a nested Ubuntu 24.04 VM on Filip's home Proxmox server, with KVM | The sandboxes: `envmgr` with the Sysbox path now and the QEMU path later | Every `sandbox` release, from Milestone 1 |
| **Prod** | The course VM | Everything, as in ADR 0003 | A chosen version, started by hand |

- **The split** (DECIDED by Filip): the stack on Hetzner, the sandboxes on the home server. If the stack doesn't fit Hetzner's 3.7 GB, the roles swap: the stack moves to `home-sbx` and the Sysbox sandboxes to Hetzner, and the QEMU path stays on `home-sbx`.
- **When to swap** (CALL): when the stack, with a 2 GB swap file, gets killed for lack of memory or sits above about 85 % of RAM at rest. Estimate: k3s, Traefik and cert-manager take 1 to 1.5 GB (ADR 0005 §7), and `web`, `api`, Postgres and RabbitMQ at staging size about 1 GB more.
- **The course VM is prod, and free to test on until a freeze before the demo** (DECIDED by Filip). Nobody uses prod before the demo. When the freeze starts is OPEN.
- **Staging is reached only over the tailnet,** like prod (CALL, as ADR 0003 §2). In Milestone 1 nothing on staging serves anything but SSH.
- **Sizing `home-sbx`** (CALL, an estimate): CPU type `host`, 4 vCPUs, about 5 GB of RAM and 30 GB of disk, set after checking how much RAM VM 100 uses and how much disk the server has free.

**What staging doesn't cover.** Prod is one VM, and staging is two hosts. So staging also tests `envmgr` across the network, but it never runs k3s on the same host as libvirt or Docker. ADR 0005 §8's checks 2 and 3 become one-off checks on `home-sbx`, with k3s installed there only for the check (CALL). Check 1, serving only on the Tailscale address, stays on Hetzner.

### Approaches considered

| Approach | Trade-off | |
|---|---|---|
| **Stack on Hetzner, sandboxes at home** | The sandboxes get the bigger box with KVM, so both paths run where prod's sandboxes would. The sandboxes stay off the box with a public IP. The stack is tight in 3.7 GB. | **Picked** |
| Sandboxes on Hetzner, stack at home | Hetzner has no KVM, so it can only run the Sysbox path. The home server would hold the stack and the QEMU path. | The fallback |
| Everything on one staging host, like prod | Hetzner is too small and has no KVM. The home server's VM would need about 8 GB, more than the server can spare next to VM 100. | Rejected |

## 3. How changes reach staging and prod

- **Build once** (DECIDED by Filip): GitHub-hosted runners build the binaries (platform#20) and the images. The servers only install them.
- **Staging gets every release on its own** (DECIDED by Filip). In Milestone 1 that means each `sandbox` release on `home-sbx`. From Milestone 2, each `api` and `web` image also goes to `hetzner`.
- **Prod gets a chosen version by hand,** through a `workflow_dispatch`, as in ADR 0003 §6 and ADR 0005 §6.
- **A self-hosted runner on each server** (DECIDED by Filip). Each runs as its own user, is registered only to `infra`, and has one label per host: `staging-sandbox`, `staging-stack`, and later `prod`. Runners only connect outbound, so no inbound port opens, and no SSH key goes into GitHub. Only Filip pushes to `infra`, and forks can't reach a private repo's runners.
- **The trigger** (CALL): after a release, `sandbox`'s `release.yml` sends a `repository_dispatch` with the version to `infra`, with a token from the `kubelab-updater` App. The App also gets installed on `infra`. A `workflow_dispatch` that takes a version is there too, for redeploys and rollbacks.
- **One deploy job per host** (CALL). A host that's off doesn't hold up the others: its job waits in the queue until its runner is back. GitHub fails a job that waits more than 24 hours.
- **The deploy job** (CALL) runs one root-owned script, `/usr/local/sbin/kubelab-deploy`, through a sudo rule that allows only that script. The runner's user has no other sudo and isn't in the `docker` group. The script:
  1. checks that the version looks like `X.Y.Z`
  2. downloads that release's `linux-x64` `envmgr` and `sbx` and checks their checksums
  3. pulls the node and workstation images at that version
  4. installs into `/opt/envmgr/releases/<version>`, points `current` at it and restarts `envmgr`
  5. checks that the unit is active and `sbx list` answers, and goes back to the previous release if not
- **Images** (CALL): the `sandbox` release also publishes the node and workstation images to GHCR, tagged with the version. That's added to sandbox#12 and #13. platform#19's reusable workflow moves earlier for it, while the `api` and `web` callers stay at the end of Milestone 1. `infra` gets read access to those image packages.
- **Before the first working release** (CALL): sandbox#12's node image is worked out by hand on `home-sbx`, with `docker build` through a Docker context over SSH and `docker run` under Sysbox. This is trial and error with no release to deploy yet. Once a release works, `home-sbx` changes only through deploys.
- **Deployment records** (platform#16) for staging wait until after Milestone 1 (CALL).

### Approaches considered

| Choice | Picked | Rejected, and why |
|---|---|---|
| When staging changes | Every release, on its own (DECIDED) | PR builds deployable to staging: faster tries, but it reverses "PR CI never builds images". By hand only: staging would lag behind `main`. |
| How pipelines reach the servers | A runner on each server (DECIDED) | A GitHub-hosted runner joining the tailnet: a Tailscale OAuth client in GitHub, and both hosts on the tailnet now. A GitHub-hosted runner over plain SSH: a root key in GitHub secrets, and only Hetzner has a public SSH port. |
| How the trigger arrives | `repository_dispatch` from the release (CALL) | A scheduled check for new releases on the runner: no App on `infra`, but up to one interval of delay on every try. |
| Builds for trying things | None on the servers (DECIDED) | The .NET SDK on the host, or builds in Docker on the host: dropped, because the same artifacts go to staging and prod. |

## 4. Ansible

- **Who runs what** (DECIDED by Filip): Filip runs the playbook from the Mac to set up or change a machine. Pipelines only deploy versions and never run the playbook.
- **On the Mac** (CALL): `ansible` and `ansible-lint` from Homebrew. `requirements.yml` pins the collections (`ansible.posix`, `community.general`), and `ansible-galaxy` installs them into the repo's `collections/` (gitignored), so the pinned versions win. There's no Windows control node.
- **Connection** (CALL): as `root` with Filip's VM key (`~/.ssh/id_vm`) on both hosts, as on Hetzner (Filip's choice, 2026-11-19). On `home-sbx`, cloud-init puts that key on `root`. Ubuntu's cloud-init blocks direct root logins by default (`disable_root`), so the VM's cloud-init config turns that off, or the first run connects as the image's default user and `base` fixes root's key. Hosts are named by the SSH aliases in Filip's `~/.ssh/config`, so the repo holds no IPs. `home-sbx` is reached with `ProxyJump home-server`, so Filip's Tailscale must be on to run the playbook against it.
- **Our own small roles** (DECIDED by Filip): no Galaxy roles. Each role has about 10 to 30 tasks.
- **Two inventories** (CALL): `inventories/staging/` and `inventories/prod/`, so a staging run can't touch prod. Groups pick the roles: `stack_hosts`, `sandbox_hosts`, `sysbox_hosts`, and later `kvm_hosts`.

| Role | What it does | Hosts | When |
|---|---|---|---|
| `base` | SSH by key only, `root` by key only, the config checked with `sshd -t` before a reload. `ufw` denies inbound traffic except SSH; on `home-sbx`, SSH only from the home LAN. Unattended security upgrades, with no automatic reboot. An optional swap file. | All | Milestone 1 |
| `docker` | Docker CE from Docker's apt repo at a pinned version, never the snap. Owns `/etc/docker/daemon.json`: the `sysbox-runc` runtime, `bip`, `default-address-pools` and `"ip": "127.0.0.1"`, so a published port never opens on a public address. | `sysbox_hosts` | Milestone 1 |
| `sysbox` | Sysbox CE 0.7.1 from its GitHub release `.deb`, checked against its sha256, installed after `docker`. Because `daemon.json` already has the runtime, `bip` and the address pools, the installer neither rewrites the file nor restarts Docker. | `sysbox_hosts` | Milestone 1 |
| `runner` | The GitHub Actions runner as its own user, registered to `infra` with a one-time registration token that the Mac fetches with `gh` while the play runs (`no_log`, never stored), with the host's label | Staging hosts (`home-sbx` in Milestone 1) | Milestone 1 |
| `envmgr` | The `envmgr` user, its directories, the systemd unit, the env file, `kubelab-deploy` and its sudo rule. No binary: the deploy installs it. | `sandbox_hosts` | With sandbox#11 |
| `tailscale` | Joins the tailnet | All | Milestone 2 |
| `k3s` | k3s at a pinned version with ADR 0005 §7's flags, the Traefik `HelmChartConfig` and cert-manager | `stack_hosts` | Milestone 2 |
| `libvirt` | libvirt, QEMU, the isolated sandbox bridge, nftables and the qcow2 pool (platform#10) | `kvm_hosts` | With sandbox#18 |
| Env files | Parameter Store values as `0600` env files (platform#46) | Hosts with services that need secrets | Later |

- **Docker's address pools** (CALL) must not clash with the home LAN, the tailnet (`100.64.0.0/10`), k3s's defaults (`10.42.0.0/16`, `10.43.0.0/16`) or libvirt's default (`192.168.122.0/24`). The home LAN's range is read from the server when the role is written.
- **To check while writing `docker`:** Docker 29 made the containerd image store the default on new installs. Check that Sysbox 0.7.1 runs with it, and if not, turn it off in `daemon.json`.

### Approaches considered

| Choice | Picked | Rejected, and why |
|---|---|---|
| Roles | Our own (DECIDED) | Galaxy roles such as `geerlingguy.docker`: less YAML, but their vars would have to be bent to fit Sysbox's `daemon.json`, and third-party code would run as root. |
| Who runs Ansible | Filip from the Mac; pipelines deploy (DECIDED) | CI applying the whole playbook: the runner would need root over its own machine, the runner itself needs setting up first, and CI would need every secret. |
| Creating `home-sbx` | By hand in Proxmox, settings in the README (CALL) | Ansible's Proxmox module or an OpenTofu provider: repeatable, but it needs a Proxmox API token for one VM. A Proxmox snapshot after the first run covers rebuilds. |

## 5. The `infra` repo

`kubernetes-learning-platform/infra`, private (DECIDED by Filip, 2026-11-20). It's the planned private deploy repo (platform#15), widened. Later it also holds the prod deploy, the chart's prod values and, if the template needs a self-hosted runner, the sandbox-template trigger (§10). `platform` keeps the reusable CI, `lint/`, the dev Compose and the Helm chart. `platform/deploy/vm/` was never created, and it won't be.

```
infra/
├── .github/workflows/
│   ├── ci.yml                 # PRs: PR title, ansible-lint, syntax check on both inventories, gitleaks
│   └── deploy-sandbox.yml     # repository_dispatch from sandbox's release, or workflow_dispatch with a version
├── inventories/
│   ├── staging/               # hosts.yml (SSH aliases only), group_vars/, host_vars/
│   └── prod/                  # the course VM, once it arrives
├── roles/                     # base, docker, sysbox, runner, envmgr; later tailscale, k3s, libvirt
├── site.yml                   # the one playbook: roles by group
├── requirements.yml           # pinned collections
├── ansible.cfg                # collections_path = ./collections, inventory default = staging
├── .pre-commit-config.yaml    # gitleaks
├── .editorconfig
├── README.md                  # how to run it, the hosts and how home-sbx was created
├── AGENTS.md
└── CLAUDE.md -> AGENTS.md
```

- **The Free plan's limits on a private repo:** there are no rulesets, so PRs are by convention and Filip merges them. There's no secret-scanning push protection, so a `gitleaks` pre-commit hook and CI job stand in (DECIDED, 2026-11-20). GitHub-hosted minutes are limited, but CI is lint only, a minute or two per PR, and deploy jobs run on the self-hosted runners at no cost.
- **Conventions as in the code repos:** Conventional Commits, one issue per branch, `AGENTS.md` kept up to date. `.editorconfig` is the repo's own, like `docs`, because the lint sync covers only .NET and Node (CALL). No Copilot review on this repo (CALL).
- **Secrets:** none in Milestone 1. The runner's registration token is fetched while the play runs. Later, secrets come from Parameter Store at run time (platform#46).

## 6. Setting up the two hosts

### `home-sbx`, the staging sandbox host

1. With Filip's Tailscale on, check how much RAM VM 100 uses and how much disk the home server has free, then fix the size in §2.
2. Filip creates the VM by hand in Proxmox: the Ubuntu 24.04 cloud image, CPU type `host`, cloud-init with his key on `root`, on the LAN bridge. Its settings go in `infra`'s README.
3. Add `home-sbx` to `~/.ssh/config` with `ProxyJump home-server`.
4. Run the playbook (`base`, `docker`, `sysbox`, `runner`), then run it again and get `changed=0`.
5. Check by hand:
   - a Sysbox system container with systemd as init boots, and `systemctl` works inside it
   - `ufw` lets in only SSH from the LAN
   - the runner shows as online in `infra`'s settings
6. Take a Proxmox snapshot named `clean`, so a broken VM rolls back in a minute and the playbook brings it up to date.

Filip allowed this change to the home server (2026-11-21). Everything else there stays review-only.

### `hetzner`, the staging stack host

- **Milestone 1:** `base` only, run against the VM as it is. A second run reports `changed=0`. It doesn't need a rebuild, because `home-sbx` proves the run from a fresh machine (CALL).
- **Milestone 2:** `tailscale`, `k3s`, the swap file and its runner.

## 7. What this changes in Milestone 1

**New `infra` issues** in a new **Milestone 1** milestone, on the board (DECIDED by Filip):

| Issue | Done when, in short | Order |
|---|---|---|
| Create the `infra` repo | The layout of §5, `ci.yml`, the gitleaks hook, README and `AGENTS.md` | First |
| Set up the staging hosts with Ansible | `base`, `docker`, `sysbox` and `runner`; `home-sbx` created and set up as §6, both hosts idempotent | Blocks sandbox#11 |
| Deploy `sandbox` releases to staging | The `envmgr` role, `kubelab-deploy` with rollback, `deploy-sandbox.yml`, the App on `infra` and the dispatch from `sandbox`'s `release.yml` | Blocked by platform#20 and sandbox#10; blocks sandbox#11 |

**Changed issues:**

- **sandbox#11** becomes "Set up the staging sandbox host". The `infra` playbook sets up `home-sbx`, and `envmgr` and `sbx` reach it through the staging deploy. `scripts/setup-test-vm.sh` and the tailnet item go away (the tailnet comes in Milestone 2). The README and `AGENTS.md` describe the loop: quick runs on your own machine with the process provider, and real sandboxes on `home-sbx` after a release.
- **sandbox#12 to #16:** "the test VM" becomes "the staging sandbox host".
- **sandbox#12 and #13:** the release also publishes the image to GHCR at the release's version.
- **platform#19:** the reusable workflow comes before sandbox#12's release step. The `api` and `web` callers stay at the end of the milestone.

**Moved to `infra`**, with no milestone (CALL): platform#8, #9 and #10 become roles, platform#14 the `runner` role, platform#15 the prod deploy (reworded for Helm, ADR 0005), and platform#16 and #46 go as they are. GitHub allows moving issues from a public repo to a private one. platform#6, a check on the course VM, stays in `platform`.

**Filip's order:** the `infra` repo, then the staging hosts (`home-sbx` first), then platform#20 and sandbox#7, then sandbox#8 to #10 on the process provider, then the staging deploy and sandbox#11, then sandbox#12 onward.

## 8. What this changes in the other docs

- **A new ADR 0006** (CALL), "Staging on two hosts, set up with Ansible from a private infra repo". It revises ADR 0003 §6 (a staging environment with automatic deploys; the deploy repo is `infra`) and §7 (infrastructure code with Ansible), and ADR 0004 §5 (the test VM becomes two staging hosts; the Sysbox path runs on `home-sbx`). It refines ADR 0005: "the private deploy repo" becomes `infra`, and §8's check 3 moves to `home-sbx`.
- **ARCHITECTURE:**
  - §0: "Infra code: 0" changes.
  - §2: the repo table gets `infra` (private).
  - §7: `platform`'s tree drops `deploy/vm/`, and an `infra` tree is added.
  - §8: "No infrastructure code" becomes Ansible, and the section describes staging and the runners. Also the stale OrbStack line in the local-dev table.
- **`docs` README:** the repo table, the plans row and the Milestone 1 line.
- **The Milestone 1 plan:** §1's table, §4's "The test VM", §7, §8's order and §10's done-when, which change from the test VM to the staging sandbox host.
- **`platform`:** the README, `AGENTS.md` and Copilot instructions drop `deploy/vm/` and point to `infra`, in the PR of the first `infra` issue that changes them.
- **`sandbox`:** the README, `AGENTS.md` and Copilot instructions, in sandbox#11's PR.
- **The workspace `CLAUDE.md`**, for the test machines and the order.

## 9. Left to the builder

- The exact Docker CE version, the address pools, the LAN range in `ufw`, the runner version, `home-sbx`'s final size, and the systemd image for the Sysbox check.
- `kubelab-deploy`: the smoke check's exact commands, how it authenticates to GHCR (sudo drops the job's environment, so the token goes in some other way), and where `sbx` finds `envmgr`'s address.
- The App's permission on `infra` (Contents write, which `repository_dispatch` needs). Filip installs the App on `infra` and grants `infra` read access to the image packages once they exist.
- The user `envmgr` runs as, which needs Docker for the `SysboxProvider` (with sandbox#11 and #15).

## 10. Still open

- When the freeze before the demo starts, after which the course VM gets only prod versions (OPEN).
- Which tailnet `hetzner` and `home-sbx` join, and how Angela and Matea reach staging. Decided in Milestone 2 (OPEN).
- Whether staging runs the tests once they exist. Decided with the tests in Milestone 2 or 3 (OPEN).
- Where the qcow2 sandbox template is built (sandbox#18). ADR 0003 §6 puts the build on a self-hosted runner with KVM, started from the private repo. GitHub-hosted Linux runners reportedly support nested virtualization now. If Packer's QEMU builder gets KVM there, `sandbox` can build the template in its own release like every other artifact. One catch: a release file can be at most 2 GiB, so the template may need compressing or storing in GHCR. Checked when sandbox#18 starts (OPEN).
