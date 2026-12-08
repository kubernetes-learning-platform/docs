# Staging hosts and the infra repo: implementation plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create the private `infra` repo, put the staging sandbox host (`home-sbx`) and the staging stack host (`hetzner`) under one Ansible playbook, and bring the issues and docs in line with the staging plan.

**Architecture:** One playbook (`site.yml`) run by Filip from the Mac, with our own small roles (`base`, `docker`, `sysbox`, `runner`) chosen by inventory groups. Hosts are SSH aliases, so neither repo holds an IP. `home-sbx` is a nested Ubuntu 24.04 VM on the home Proxmox server, created by hand. `hetzner` gets only `base` in Milestone 1.

**Tech stack:** Ansible from Homebrew with pinned `ansible.posix` and `community.general`, ansible-lint 26.10.1 (in CI, from the pinned Ansible dev-tools image), gitleaks 8.30.1 through pre-commit, Docker CE 29.x from Docker's apt repo, Sysbox CE 0.7.1, the GitHub Actions runner, and GitHub Actions for lint-only CI.

**Spec:** [staging-and-infra.md](staging-and-infra.md). Read it first: this plan only says how.

**Not in this plan:** the third `infra` issue, "Deploy `sandbox` releases to staging", which is blocked by platform#20 and sandbox#10 and gets its own plan when those land. Also not in it: the `sandbox` doc changes, which go in sandbox#11's PR, and the swap file, which waits for the stack in Milestone 2.

## Global constraints

- Every host runs Ubuntu 24.04. Never 25.04 or later, which Sysbox 0.7.1 doesn't support.
- Sysbox CE `0.7.1`, from its GitHub release `.deb`, checked against its sha256.
- Docker CE from Docker's apt repo at a pinned 29.x version. Never the snap.
- No IP addresses or LAN ranges in a public repo, this plan included. `infra` names hosts only by the SSH aliases `hetzner` and `home-sbx`. The LAN range lives only in `infra`'s `host_vars`.
- No secrets committed anywhere. The runner registration token is fetched while the play runs, under `no_log: true`, and never stored.
- Ansible connects as `root` with `~/.ssh/id_vm`. The one exception is `home-sbx`'s first run, which connects as `ubuntu`.
- Our own roles only. No Galaxy roles.
- No pip, npm or Python scripts of our own (Filip, 2026-11-21). Ansible needs Python, but it comes bundled: from Homebrew on the Mac, as `python3` on the Ubuntu hosts, and inside the pinned dev-tools image in CI. Checks and helpers are shell, with `jq` where JSON needs parsing.
- Commits and PR titles follow Conventional Commits: one line, no body, no attribution, titles at most 72 characters. Ask Filip before every branch, commit, push and merge. Filip merges, with `gh pr merge <n> --squash --delete-branch --subject "<title> (#<n>)" --body ""`; add `--admin` only in repos with rulesets.
- Config files get at most one short comment. Explanations go in `README.md` or `AGENTS.md`.
- Third-party actions are pinned to commit SHAs, as in `platform`, for example `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1`. `platform`'s reusable workflows are called at `@main`.
- On the home server, the only allowed change is creating, starting and snapshotting `home-sbx`. Everything else there is read-only.
- In `docs`: teammates by name (Filip, Angela and Matea), the DECIDED / DEFAULT / OPEN / CALL labels, and plain wording.

## Review focus

1. **Locking ourselves out of SSH.** A bad `sshd` drop-in, `ufw` enabled before its SSH rule, or an `exclusive` root key list must never cut off access. Pinned by Task 5's check run, the second session and the password-refusal test, and by Task 6's check run before the switch to root.
2. **Published ports on a public address.** `docker run -p` must bind only to `127.0.0.1`. Pinned by Task 7's port test.
3. **Re-registering the runner.** A second run must not register a second runner or fetch a new token. Pinned by Task 9's second run and runner count.
4. **Sysbox rewriting Docker's config or restarting Docker.** After `sysbox` is installed, a `docker` role run must report no change. Pinned by Task 8's re-run and Docker start-time check.
5. **One host unreachable.** With Tailscale off, `home-sbx` fails as unreachable while `hetzner` still converges. Pinned by Task 10's run with Tailscale off.

---

### Task 1: Commit the staging plan and this plan to `docs`

**Files:**
- Add: `docs/plans/staging-and-infra.md`, `docs/plans/staging-and-infra-implementation.md`

- [ ] **Step 1:** Show Filip the commit message `docs: add the staging and infra plans` and wait for his go.
- [ ] **Step 2:** `git -C docs add plans/staging-and-infra.md plans/staging-and-infra-implementation.md && git -C docs commit -m "docs: add the staging and infra plans" && git -C docs push`
- [ ] **Step 3:** Verify that `git -C docs log -1 --show-signature` shows a good signature and `git -C docs status` is clean.

### Task 2: Read the home server, Hetzner and the Mac

Nothing changes on any host. The output fixes the values the later tasks use.

**Interfaces:**
- Produces: `vm_id` (the next free VMID), `vm_ram_mb`, `vm_disk_gb`, `vm_storage`, `vm_bridge`, `lan_cidr`, and the Hetzner root key list.

- [ ] **Step 1:** Ask Filip to turn on Tailscale. Then `ssh -o ConnectTimeout=8 home-server true` succeeds.
- [ ] **Step 2:** Run `ssh home-server 'free -m; qm list; qm config 100 | grep -E "^(memory|balloon|cores)"; pvesm status; ip -br addr show; ip route show default; pvesh get /cluster/nextid'`.
  - Record `vm_storage` (the storage with images and the most free space), `vm_bridge` (the bridge holding the LAN address, usually `vmbr0`), `lan_cidr` and `vm_id`.
  - Set `vm_ram_mb = min(5120, total − VM 100's memory − 1536)`.
  - Set `vm_disk_gb = 30` if the storage has at least 40 GB free; otherwise stop and ask Filip.
- [ ] **Step 3:** Run `ssh hetzner 'cat /etc/ssh/sshd_config.d/01-keys-only.conf; awk "{print \$1, \$NF}" /root/.ssh/authorized_keys; grep -rh Automatic-Reboot /etc/apt/apt.conf.d/ || true; ufw status numbered'`. Record the directives and every key comment. If root has keys other than the one in `~/.ssh/id_vm.pub`, ask Filip whether to keep them.
- [ ] **Step 4:** With Filip's go, run `brew install ansible ansible-lint gitleaks`.
  - Expected: `ansible-lint --version` reports 26.10.1 and `gitleaks version` reports 8.30.1. `pre-commit` is already installed.

### Task 3: Create the repo and update the issues

**Interfaces:**
- Produces: `infra#1` "Create the infra repo" (branch `chore/scaffold`), `infra#2` "Set up the staging hosts with Ansible" (branch `feat/staging-hosts`), `infra#3` "Deploy sandbox releases to staging" (branch `feat/deploy-sandbox`), and the moved issues.

- [ ] **Step 1:** With Filip's go, run `gh repo create kubernetes-learning-platform/infra --private --description "Ansible setup and deploys for the kubernetes-learning machines"`.
  - Read `gh api repos/kubernetes-learning-platform/sandbox --jq '{allow_squash_merge,allow_merge_commit,allow_rebase_merge,squash_merge_commit_title,squash_merge_commit_message,delete_branch_on_merge}'`.
  - PATCH the same values onto `infra`.
  - Turn on Dependabot alerts: `gh api -X PUT repos/kubernetes-learning-platform/infra/vulnerability-alerts`.
- [ ] **Step 2:** Clone it beside the other repos (`git clone https://github.com/kubernetes-learning-platform/infra.git`) and set `user.email` to Filip's noreply address, copied from `git -C sandbox config user.email`.
  - With Filip's go, commit a one-line `README.md` as `chore: initial commit` straight to `main`, and push.
  - An empty repo can't take a PR, so this is the only commit that skips one.
- [ ] **Step 3:** Show Filip the three issue texts and the edits and moves of Steps 5 and 6, and go on only after his go. Then create milestone "Milestone 1" in `infra`, with the same description as `sandbox`'s. Create the three issues: a one-line description, "Done when" checkboxes taken from the spec's §5 and §6 (infra#1, infra#2) and §3 and §7 (infra#3), and a `Branch:` line. Add them to the org board with Status Todo, Priority High and Area matching the other infra issues.
- [ ] **Step 4:** Add the "blocked by" links through `POST /repos/{owner}/{repo}/issues/{n}/dependencies/blocked_by` with the blocker's `issue_id`:
  - sandbox#11 by infra#2 and by infra#3
  - infra#3 by platform#20 and by sandbox#10
- [ ] **Step 5:** Edit the issues as the spec's §7 says:
  - **sandbox#11:** the new title "Set up the staging sandbox host", and the new body.
  - **sandbox#12 to #16:** "the test VM" becomes "the staging sandbox host".
  - **sandbox#12 and #13:** a new item, "the `sandbox` release publishes the image to GHCR, tagged with the release version".
  - **platform#19:** a note that its reusable workflow comes before sandbox#12's release step.
- [ ] **Step 6:** Move platform#8, #9, #10, #14, #15, #16 and #46 to `infra`, each with `gh issue transfer <n> kubernetes-learning-platform/infra -R kubernetes-learning-platform/platform`. Reword the moved platform#15 for Helm (ADR 0005 §6): the workflow runs `helm upgrade --install --atomic --wait` with the image SHAs.
- [ ] **Step 7:** Verify:
  - `gh issue list -R kubernetes-learning-platform/infra --milestone "Milestone 1"` lists three issues.
  - `gh issue list -R kubernetes-learning-platform/infra --search "no:milestone"` lists the seven moved issues.
  - `gh issue view 11 -R kubernetes-learning-platform/sandbox --json title` shows the new title.

### Task 4: Scaffold the repo (infra#1)

**Files:**
- Create in `infra/`:
  - `.gitignore` (`collections/`, `*.retry`)
  - `.editorconfig` (a copy of `docs/.editorconfig`)
  - `ansible.cfg`, `requirements.yml`, `site.yml`
  - `inventories/staging/hosts.yml`, `inventories/prod/hosts.yml`
  - `.pre-commit-config.yaml`
  - `.github/workflows/ci.yml`; `pr-title.yml` and `pr-assign.yml` (copies of `docs`' files)
  - `README.md`, `AGENTS.md`, and `CLAUDE.md` (a symlink to `AGENTS.md`)

**Interfaces:**
- Produces:
  - Groups: `stack_hosts` (`hetzner`), and `sandbox_hosts`, `sysbox_hosts` and `runner_hosts` (`home-sbx`).
  - The prod inventory: the same four groups, empty.
  - `ansible.cfg`, `[defaults]`: `inventory = inventories/staging/hosts.yml`, `collections_path = ./collections`, `roles_path = ./roles`, `interpreter_python = auto_silent`.
  - `ansible.cfg`, `[ssh_connection]`: `pipelining = True`.
  - The CI job named `Ansible checks`.

- [ ] **Step 1:** With Filip's go, run `gh issue develop 1 -R kubernetes-learning-platform/infra --name chore/scaffold --checkout`.
- [ ] **Step 2:** Write `requirements.yml` with `ansible.posix` and `community.general`, each pinned to its newest release on Galaxy. Run `ansible-galaxy collection install -r requirements.yml -p collections`. Expected: both install into `collections/ansible_collections/`.
- [ ] **Step 3:** Write the inventories and `ansible.cfg` as the Interfaces block says. Write `site.yml` as one play: `hosts: all`, `gather_facts: false`, a single `ansible.builtin.ping` task. Task 5 replaces it.
- [ ] **Step 4:** Write `.pre-commit-config.yaml` with one `repo: local` hook: `id: gitleaks`, `entry: gitleaks git --pre-commit --redact --staged --verbose`, `language: system`, `pass_filenames: false`. Then run `pre-commit install`.
- [ ] **Step 5:** Test the hook. Write a scratch file containing `ghp_` followed by 36 random alphanumerics, stage it and run `pre-commit run`.
  - Expected: it fails and names the GitHub token rule.
  - Unstage and delete the file.
- [ ] **Step 6:** Write `ci.yml`. It runs on `pull_request`, with `permissions: {}`, and has two jobs.
  - **`Ansible checks`** runs on `ubuntu-24.04` with `contents: read`, inside the container `ghcr.io/ansible/community-ansible-dev-tools:v26.10.1@sha256:13c96bd005f156fb48ac9913545f3b56b265ba20824b0be7ef33fba1125c6b1d`, which already has `ansible-core` and `ansible-lint`. It checks out the repo at the pinned SHA, then runs:
    - the collection install
    - `ansible-lint`
    - `ansible-playbook site.yml --syntax-check -i inventories/staging/hosts.yml`, and the same for `inventories/prod/hosts.yml`
  - **`Secret scan`** checks out with `fetch-depth: 0`, downloads `gitleaks_8.30.1_linux_x64.tar.gz` from the gitleaks release, checks it against the release's checksums file, and runs `gitleaks git --redact --verbose`. Use the CLI, not `gitleaks/gitleaks-action`, which needs a license for organization repos.
- [ ] **Step 7:** Write `README.md`: what the repo is, the hosts table from the spec's §2, how to run it (`ansible-galaxy` install, `ansible-playbook site.yml`, `--limit`, `--check --diff`), and the pre-commit setup. Write `AGENTS.md`: what the repo is, the layout tree from the spec's §5, how to check it, and the conventions from the global constraints, including "only Filip runs the playbook" and "pipelines never run it". Then `ln -s AGENTS.md CLAUDE.md`.
- [ ] **Step 8:** Verify locally:
  - `ansible-lint` passes.
  - Both syntax checks pass.
  - `ansible-playbook site.yml --limit hetzner` gives `ok=1 changed=0`.
  - `pre-commit run --all-files` passes.
- [ ] **Step 9:** With Filip's go, commit `chore: scaffold the infra repo` and push. Open the PR with the same title and the description "Adds the repo layout, lint-only CI and the gitleaks hook. Closes #1". Expected: `Ansible checks`, `Secret scan` and `check / Conventional Commit title` pass. Wait for Filip's "merge".

### Task 5: The `base` role, on Hetzner (infra#2)

**Files:**
- Create in `infra/roles/base/`:
  - `defaults/main.yml`, `tasks/main.yml`, `handlers/main.yml`
  - `templates/01-keys-only.conf.j2`
  - `files/20auto-upgrades`, `files/52kubelab-unattended-upgrades`, `files/99-kubelab.cfg`
- Create: `infra/inventories/staging/group_vars/all.yml`
- Modify: `infra/site.yml`

**Interfaces:**
- Consumes: the groups from Task 4.
- Produces:
  - `base_ssh_allow_from`: the default is `any`; `home-sbx` gets `lan_cidr` in Task 6.
  - `base_root_authorized_keys`: in `group_vars/all.yml`, `["{{ lookup('file', '~/.ssh/id_vm.pub') }}"]`.
  - `site.yml`'s first play: `hosts: all`, `roles: [base]`.

- [ ] **Step 1:** With Filip's go, create the linked branch: `gh issue develop 2 -R kubernetes-learning-platform/infra --name feat/staging-hosts --checkout`.
- [ ] **Step 2:** Write the role. Its tasks and files pin these values:
  - **SSH:** `/etc/ssh/sshd_config.d/01-keys-only.conf` sets `PasswordAuthentication no`, `KbdInteractiveAuthentication no` and `PermitRootLogin prohibit-password`, plus any other directive Task 2 found there. The file is named `01-` so that it wins over `50-cloud-init.conf`. The template has `validate: /usr/sbin/sshd -t -f %s`, and the handler reloads `ssh`.
  - **Root's keys:** `ansible.posix.authorized_key` for `root`, with `exclusive: true` and the keys from `base_root_authorized_keys`. This also removes cloud-init's "Please login as ubuntu" prefix.
  - **Cloud-init:** `/etc/cloud/cloud.cfg.d/99-kubelab.cfg` sets `disable_root: false`.
  - **Upgrades:** `unattended-upgrades` is installed. `20auto-upgrades` sets `APT::Periodic::Update-Package-Lists "1";` and `APT::Periodic::Unattended-Upgrade "1";`. `52kubelab-unattended-upgrades` sets `Unattended-Upgrade::Automatic-Reboot "false";`.
  - **ufw:** with `community.general.ufw`, first `rule: allow`, `name: OpenSSH`, `from_ip: "{{ base_ssh_allow_from }}"`, then incoming deny, outgoing allow, logging `low`, and `state: enabled`, in that order.
- [ ] **Step 3:** Run `ansible-lint` and the syntax check. Expected: pass.
- [ ] **Step 4:** Run `ansible-playbook site.yml --limit hetzner --check --diff`. Read the diff.
  - Expected: only the drop-in files, and possibly the SSH drop-in's wording.
  - Stop and ask Filip if it would remove a key from root, or remove or change a `ufw` rule.
- [ ] **Step 5:** Keep an open SSH session to `hetzner`, then run `ansible-playbook site.yml --limit hetzner`. Expected: no failed tasks.
- [ ] **Step 6:** Check for lockout from a new terminal:
  - `ssh hetzner true` succeeds.
  - `ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password hetzner true` fails with `Permission denied (publickey)`.
  - `ssh hetzner ufw status` shows only `OpenSSH ALLOW IN Anywhere`, for v4 and v6.
- [ ] **Step 7:** Run `ansible-playbook site.yml --limit hetzner` again. Expected: `changed=0`.
- [ ] **Step 8:** With Filip's go, commit `feat: add the base role`.

### Task 6: Create `home-sbx` and run `base` on it (infra#2)

**Files:**
- Create: `infra/inventories/staging/host_vars/home-sbx.yml` (`base_ssh_allow_from: <lan_cidr>`)
- Modify: `infra/README.md` (a "How home-sbx was created" section with the exact commands below and Task 2's values)
- Modify, on the Mac, outside any repo: `~/.ssh/config`

**Interfaces:**
- Consumes: `vm_id`, `vm_ram_mb`, `vm_disk_gb`, `vm_storage`, `vm_bridge` and `lan_cidr` from Task 2. The `base` role from Task 5.
- Produces: a reachable host `home-sbx` with `/dev/kvm`.

- [ ] **Step 1:** Filip runs these on the home server, or tells Claude to run them over `ssh home-server`. Skip the `wget` if the image is already there.
  - `wget -O /var/lib/vz/template/iso/noble-server-cloudimg-amd64.img https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img`
  - `qm create <vm_id> --name kubelab-sbx --memory <vm_ram_mb> --cores 4 --cpu host --net0 virtio,bridge=<vm_bridge> --scsihw virtio-scsi-pci --ostype l26 --serial0 socket --vga serial0`
  - `qm set <vm_id> --scsi0 <vm_storage>:0,import-from=/var/lib/vz/template/iso/noble-server-cloudimg-amd64.img --boot order=scsi0 --ide2 <vm_storage>:cloudinit`
  - `qm resize <vm_id> scsi0 <vm_disk_gb>G`
  - `qm set <vm_id> --ciuser ubuntu --sshkeys /root/id_vm.pub --ipconfig0 ip=dhcp`, after copying `~/.ssh/id_vm.pub` to `/root/id_vm.pub` on the server
  - `qm start <vm_id>`
- [ ] **Step 2:** Find the VM's address:
  - Read the MAC address from `qm config <vm_id> | grep net0`.
  - After about a minute, `ssh home-server "ip neigh | grep -i <mac>"` gives the address.
  - Tell Filip to add a DHCP reservation for that MAC on the router.
- [ ] **Step 3:** Add to `~/.ssh/config`: `Host home-sbx`, with `HostName <address>`, `User root`, `IdentityFile ~/.ssh/id_vm`, `IdentitiesOnly yes` and `ProxyJump home-server`.
  - Expected: `ssh -l ubuntu home-sbx 'lsb_release -ds; nproc; test -e /dev/kvm && echo kvm'` prints Ubuntu 24.04, `4` and `kvm`.
- [ ] **Step 4:** Write `host_vars/home-sbx.yml`. Run `ansible-playbook site.yml --limit home-sbx -e ansible_user=ubuntu -e ansible_become=true --check --diff`, then the same without `--check --diff`.
  - Expected: root's keys are rewritten without the cloud-init prefix, and `ufw` allows OpenSSH only from the LAN.
- [ ] **Step 5:** Verify:
  - `ssh home-sbx true` (as root) succeeds.
  - The password test from Task 5's Step 6 fails with `Permission denied (publickey)`.
  - `ansible-playbook site.yml --limit home-sbx` (as root) gives `changed=0`.
- [ ] **Step 6:** With Filip's go, commit `docs: describe how home-sbx was created`.

### Task 7: The `docker` role (infra#2)

**Files:**
- Create in `infra/roles/docker/`: `defaults/main.yml`, `tasks/main.yml`, `handlers/main.yml`, `templates/daemon.json.j2`
- Modify: `infra/site.yml`, adding a second play: `hosts: sysbox_hosts`, `roles: [docker, sysbox]`. Add `sysbox` in Task 8.

**Interfaces:**
- Produces these variables:
  - `docker_version`: the newest `5:29.*~ubuntu.24.04~noble` in Docker's repo.
  - `docker_bip: 172.20.0.1/16` and `docker_address_pool: {base: 172.21.0.0/16, size: 24}`. If `lan_cidr` overlaps `172.20.0.0/15`, pick another free `/16` pair in `172.16.0.0/12`.
  - `docker_containerd_snapshotter`: unset by default, which keeps Docker's default; Task 8 may set it to `false`.

- [ ] **Step 1:** Write the role, in this order:
  1. Fail if `snap list docker` succeeds.
  2. Download Docker's key to `/etc/apt/keyrings/docker.asc`, and add the repo with `ansible.builtin.deb822_repository`: `https://download.docker.com/linux/ubuntu`, suite `noble`, component `stable`.
  3. Write `/etc/docker/daemon.json` from the template, before the install, so Docker starts with it. It has `bip`, `default-address-pools`, `"ip": "127.0.0.1"`, `"runtimes": {"sysbox-runc": {"path": "/usr/bin/sysbox-runc"}}`, and `features.containerd-snapshotter` only when that variable is set.
  4. Install `docker-ce`, `docker-ce-cli` and `containerd.io` at `docker_version`, plus `docker-buildx-plugin` and `docker-compose-plugin`.
  5. Enable and start `docker`. A handler restarts it when `daemon.json` changes.
- [ ] **Step 2:** Run `ansible-lint` and the syntax check, then `ansible-playbook site.yml --limit home-sbx`. Expected: no failed tasks, and `ssh home-sbx docker info --format '{{json .Runtimes}}'` includes `sysbox-runc`. If `dockerd` won't start while `/usr/bin/sysbox-runc` is missing, change the fix in three parts and note it in `AGENTS.md`. Docker reads only the one `daemon.json`, so there's no drop-in to use.
  - The template writes `runtimes` only when a `stat` finds `/usr/bin/sysbox-runc`.
  - The `sysbox` role notifies a `reload docker` handler, which sends SIGHUP and is enough for a new runtime.
  - The next run rewrites the file once to the template's formatting, and after that reports no change.
- [ ] **Step 3:** Port test (review focus 2):
  - Run `ssh home-sbx 'docker run -d --name portcheck -p 8080:80 nginx:alpine && sleep 2 && ss -tlnH sport = :8080; docker rm -f portcheck'`.
  - Expected: only `127.0.0.1:8080`, nothing on `0.0.0.0` or `[::]`.
  - Repeat on a user-defined network, which `ip` alone doesn't cover: `docker network create portnet && docker run -d --name portcheck2 --network portnet -p 8081:80 nginx:alpine && sleep 2 && ss -tlnH sport = :8081; docker rm -f portcheck2; docker network rm portnet`. Expected: only `127.0.0.1:8081`.
- [ ] **Step 4:** Address pool test:
  - Run `ssh home-sbx 'docker network create poolcheck >/dev/null && docker network inspect poolcheck --format "{{(index .IPAM.Config 0).Subnet}}"; docker network rm poolcheck'`.
  - Expected: a `/24` inside `docker_address_pool.base`.
- [ ] **Step 5:** Run the playbook again. Expected: `changed=0`. Then, with Filip's go, commit `feat: add the docker role`.

### Task 8: The `sysbox` role (infra#2)

**Files:**
- Create in `infra/roles/sysbox/`: `defaults/main.yml`, `tasks/main.yml`
- Modify: `infra/site.yml` (add `sysbox` to the second play)

**Interfaces:**
- Consumes: Docker with `bip`, `default-address-pools` and the runtime already in `daemon.json` (Task 7).
- Produces:
  - `sysbox_version: 0.7.1`
  - `sysbox_deb_url: https://github.com/nestybox/sysbox/releases/download/v0.7.1/sysbox-ce_0.7.1-0.linux_amd64.deb`
  - `sysbox_deb_sha256`: from the v0.7.1 release notes

- [ ] **Step 1:** Record Docker's start time: `ssh home-sbx systemctl show docker -p ActiveEnterTimestamp`.
- [ ] **Step 2:** Write the role:
  1. Install `jq`.
  2. `get_url` the `.deb` to `/var/cache/kubelab/` with `checksum: sha256:{{ sysbox_deb_sha256 }}`.
  3. `ansible.builtin.apt: deb=` that file.
  4. Enable and start `sysbox`.
- [ ] **Step 3:** Run `ansible-lint`, the syntax check and `ansible-playbook site.yml --limit home-sbx`.
  - Expected: `systemctl is-active sysbox` says `active`.
  - Docker's `ActiveEnterTimestamp` is unchanged from Step 1.
  - A second run reports `changed=0` for both `docker` and `sysbox` (review focus 4).
- [ ] **Step 4:** Sysbox check:
  1. Run `docker run --runtime=sysbox-runc -d --name sysbox-check nestybox/ubuntu-jammy-systemd`. Use the `noble` tag instead if Docker Hub has one.
  2. `docker exec sysbox-check systemctl is-system-running --wait` prints `running` or `degraded`.
  3. `docker exec sysbox-check cat /proc/self/uid_map` shows a mapping that doesn't start at host UID 0.
  4. `docker rm -f sysbox-check` and remove the image.
- [ ] **Step 5:** If Step 4 fails with a snapshotter or overlay mount error, set `docker_containerd_snapshotter: false` in `group_vars/sysbox_hosts.yml`, run the playbook and repeat Step 4. Record which image store works in `README.md`.
- [ ] **Step 6:** With Filip's go, commit `feat: add the sysbox role`.

### Task 9: The `runner` role (infra#2)

**Files:**
- Create in `infra/roles/runner/`: `defaults/main.yml`, `tasks/main.yml`
- Modify: `infra/inventories/staging/host_vars/home-sbx.yml` (`runner_label: staging-sandbox`)
- Modify: `infra/site.yml`, adding a third play: `hosts: runner_hosts`, `roles: [runner]`

**Interfaces:**
- Produces:
  - `runner_version`: the newest `actions/runner` release, and `runner_sha256` for `actions-runner-linux-x64-<runner_version>.tar.gz`, from its release notes.
  - `runner_user: gha-runner`, `runner_dir: /opt/actions-runner` and `runner_repo: kubernetes-learning-platform/infra`.
  - The systemd unit `actions.runner.kubernetes-learning-platform-infra.<inventory_hostname>.service`.
  - The runner name is `inventory_hostname`.

- [ ] **Step 1:** Write the role:
  1. Create the system user `gha-runner` with a home directory. It's in no extra groups and gets no sudo.
  2. Create `runner_dir`, owned by it.
  3. `get_url` the tarball with its checksum and unarchive it into `runner_dir` as `gha-runner`.
  4. Install with `apt` the runtime packages that `bin/installdependencies.sh` lists for Ubuntu 24.04.
  5. `stat` `{{ runner_dir }}/.runner`. Only when it's missing, register:
     - Fetch a token on the Mac: `gh api -X POST repos/{{ runner_repo }}/actions/runners/registration-token --jq .token`, with `delegate_to: localhost`, `become: false`, `no_log: true` and `changed_when: false`.
     - Run `./config.sh --unattended --url https://github.com/{{ runner_repo }} --token <token> --name {{ inventory_hostname }} --labels {{ runner_label }} --replace` as `gha-runner`, with `no_log: true`.
  6. `./svc.sh install {{ runner_user }}` with `creates:` set to the unit file, then enable and start the unit.
- [ ] **Step 2:** Run `ansible-lint`, the syntax check and `ansible-playbook site.yml --limit home-sbx`.
  - Expected: `gh api repos/kubernetes-learning-platform/infra/actions/runners --jq '.runners[] | {name, status, labels: [.labels[].name]}'` lists exactly one `home-sbx`, `online`, with `self-hosted`, `Linux`, `X64` and `staging-sandbox`.
  - The role also looks the runner up on GitHub, and registers it again if GitHub removed it, for example after 14 days offline.
- [ ] **Step 3:** Check its rights: `ssh home-sbx 'id gha-runner; sudo -l -U gha-runner'`. Expected: no `docker` or `sudo` group, and "not allowed to run sudo".
- [ ] **Step 4:** Run the playbook again (review focus 3). Expected: `changed=0`, and the runner list still holds exactly one `home-sbx`.
- [ ] **Step 5:** With Filip's go, commit `feat: add the runner role`.

### Task 10: Finish infra#2

**Files:**
- Modify: `infra/README.md` (the roles table from the spec's §4, the image store from Task 8, the snapshot)
- Modify: `infra/AGENTS.md` (the layout, now with the roles)

- [ ] **Step 1:** Run `ansible-playbook site.yml`, which covers both hosts. Expected: `changed=0` on both.
- [ ] **Step 2:** Review focus 5: ask Filip to turn Tailscale off, then run `ansible-playbook site.yml`.
  - Expected: `home-sbx` shows `unreachable=1`, and `hetzner` finishes with `changed=0`.
  - Then ask Filip to turn Tailscale back on.
- [ ] **Step 3:** With Filip's go, run `ssh home-server qm snapshot <vm_id> clean --description "after the first playbook run"`. Expected: `qm listsnapshot <vm_id>` lists `clean`.
- [ ] **Step 4:** Update `README.md` and `AGENTS.md`. Run `ansible-lint`, the syntax checks and `pre-commit run --all-files`. With Filip's go, commit `docs: describe the staging hosts`.
- [ ] **Step 5:** With Filip's go, push and open the PR `feat: set up the staging hosts with ansible`, with the description "Adds the base, docker, sysbox and runner roles and sets up hetzner and home-sbx. Closes #2". Expected: all checks pass. Wait for Filip's "merge".

### Task 11: Update the `docs` repo

**Files:**
- Create: `docs/adr/0006-staging-and-infra-as-code.md`
- Modify:
  - the status lines of `docs/adr/0003-course-vm-hosting.md`, `docs/adr/0004-node-machines-in-the-sandbox.md` and `docs/adr/0005-stack-on-k3s-with-helm.md`
  - `docs/ARCHITECTURE.md` (§0, §2, §7, §8)
  - `docs/README.md`, `docs/AGENTS.md` and `docs/.github/copilot-instructions.md`
  - `docs/plans/milestone-1.md` (§1, §4 "The test VM", §7, §8, §10)

- [ ] **Step 1:** Write ADR 0006 in the shape of ADR 0005: Context, Decision (the spec's §1 to §5, with their labels), Consequences, Labels changed, Alternatives considered (the spec's approach tables) and Still OPEN (the spec's §10). Its status lines say what it revises: ADR 0003 §6 and §7, and ADR 0004 §5. It refines ADR 0005: "the private deploy repo" becomes `infra`, and §8's check 3 moves to `home-sbx`.
- [ ] **Step 2:** Make the changes the spec's §8 lists for ARCHITECTURE, the README, the Milestone 1 plan and the ADR status lines. Fix the stale OrbStack line in ARCHITECTURE §8 at the same time. In `AGENTS.md`, the `adr/` line lists 0005 and 0006, and the `plans/` line lists both new plans.
- [ ] **Step 3:** Check every relative link and `#anchor` in the changed files. Expected: none broken.
  - For links: a shell loop that resolves each `](path)` from the file's own folder.
  - For anchors: match each one against the GitHub slugs of the target file's headings.
- [ ] **Step 4:** Run `grep -rnE '([0-9]{1,3}\.){3}[0-9]{1,3}' adr plans ARCHITECTURE.md README.md` and check that only the documented ranges appear: `100.64.0.0/10`, the k3s, libvirt and Docker ranges, and `127.0.0.1`.
- [ ] **Step 5:** With Filip's go, commit `docs: add adr 0006 for staging and the infra repo` to `main` and push.

### Task 12: Point `platform`'s docs to `infra`

**Files:**
- Modify: `platform/README.md`, `platform/AGENTS.md`, `platform/.github/copilot-instructions.md`

- [ ] **Step 1:** With Filip's go, create the branch `docs/infra-repo`.
- [ ] **Step 2:** Make the changes:
  - Remove `deploy/vm/` from the layout tables and trees, the `## deploy/vm/` section, and the "No infrastructure code" lines.
  - Say that machine setup and deploys live in the private `infra` repo, set up with Ansible ([ADR 0006](https://github.com/kubernetes-learning-platform/docs/blob/main/adr/0006-staging-and-infra-as-code.md)).
  - Change "the private deploy repo" to `infra`.
- [ ] **Step 3:** `grep -rn -E 'deploy/vm|install\.sh|deploy repo' README.md AGENTS.md .github/copilot-instructions.md` returns nothing.
- [ ] **Step 4:** With Filip's go, commit `docs: point vm setup to the infra repo` and open a PR with the same title. Expected: `Platform checks` and `Conventional Commit title` pass. Wait for Filip's "merge".

### Task 13: The workspace notes

**Files:**
- Modify: `CLAUDE.md` at the workspace root, which isn't in git
- Modify: `memory/hosting-course-vm.md` and `memory/MEMORY.md` in Claude's project memory

- [ ] **Step 1:** In the workspace `CLAUDE.md`, rewrite "Start here" and "Test machines" for staging:
  - `hetzner` is the stack host and `home-sbx` the sandbox host. Add the snapshot and the SSH alias.
  - Filip's order goes: platform#20 and sandbox#7 → sandbox#8 to #10 → infra#3 and sandbox#11 → sandbox#12 onward.
  - Record the `infra` repo and its issues, including the moved ones.
  - Add the AWS finding: the account is a "project" in AWS's new experience, so the region lock to `eu-north-1` comes from SCPs that AWS manages.
  - Record that the AWS Agent Toolkit was checked on 2026-11-21 and skipped for now. It works from the account with the `login` profile.
- [ ] **Step 2:** Update the `hosting-course-vm` memory (real sandboxes run on `home-sbx`, and the stack's staging is on `hetzner`), and its line in `MEMORY.md`.
