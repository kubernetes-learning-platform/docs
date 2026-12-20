# The Helm chart

**For:** platform#58, the chart that runs the stack on `hetzner`'s k3s, in `platform/deploy/helm/kubelab/`. The workflow that deploys it is infra#15.

**Status:** approved by Filip on 2026-12-19. The choices in §2 are **DECIDED**: the recommended option each time. Everything else is a **CALL**, or was decided in [ADR 0005](../adr/0005-stack-on-k3s-with-helm.md).

**Checked on 2026-12-19:** the current `api` and `web` images, `postgres:18` and `rabbitmq:4`, run locally with the restrictions in §6, and `hetzner`'s cluster, read-only.

## 1. What it installs

One chart, one release called `kubelab`, in the namespace `kubelab`.

| Part | Kind | Image | Reached by |
|---|---|---|---|
| `web` | Deployment, 1 replica | `ghcr.io/…/web:<commit SHA>` | Traefik, `/` |
| `api` | Deployment, 1 replica | `ghcr.io/…/api:<commit SHA>` | Traefik, `/api` and `/ws` |
| `postgres` | StatefulSet, 1 replica, 5 GiB volume | `postgres:18` | `api` only |
| `rabbitmq` | StatefulSet, 1 replica, 1 GiB volume | `rabbitmq:4` | `api`, and `envmgr` on `oracle` through a hostPort on the Tailscale address |

Plus an Ingress with the same three routes as `platform/dev/Caddyfile.dev`, a `Certificate` from the `letsencrypt` issuer, and a Service for each part. Traefik, cert-manager and the issuer are already there, from `infra`'s `k3s` role.

## 2. Decisions (DECIDED)

### A. Where the migrations run

The Milestone 2 plan has a hook Job that Helm runs before an install or upgrade. **That can't work on a first install:** Helm runs the hook before it creates anything, so there's no Postgres yet and the deploy fails.

| Option | For | Against |
|---|---|---|
| **An init container in the `api` pod** (chosen) | Works on the first install and on every upgrade. `api` never starts on an old database. A failed migration is a failed rollout, so Helm rolls back. | Also runs when the pod merely restarts, which does nothing when there's nothing to apply |
| A hook Job, with Postgres and RabbitMQ in a chart of their own | A Job is a clear, separate step. A bad app deploy can never touch the databases' objects. | Two charts and two releases to install in order |

### B. How `api` is replaced on a deploy

`api` keeps live sessions in memory and has to run as one instance.

| Option | For | Against |
|---|---|---|
| **Stop the old one, then start the new one** (chosen) | Never two at once. The lab already handles it: it shows "Reconnecting" and carries on. | The app is down for about 10 seconds on each deploy (measured on the Mac). If the new version is broken, it stays down until the rollback, at most 3 minutes (§5). |
| Start the new one first | No gap | Two instances for a moment, both holding the same sessions and both reading the result queue |

Two instances would clash: both number a session's events from memory, `envmgr` allows one connection per sandbox and drops the older one, and both would read the result queue. A learner's connection drops on a deploy either way, because it belongs to the instance that stops. To catch a broken version before it takes the app down, Helm first runs the new image's `migrate` next to the old `api` (§5).

`web` has no state, so its new pod starts before the old one stops. The old one keeps answering for 5 more seconds, because Traefik needs about 2 to switch. Without that, a deploy of `web` dropped requests for about 2.5 seconds (measured on `hetzner`, 2026-12-20).

### C. Where the chart is tried before `hetzner`

| Option | For | Against |
|---|---|---|
| **OrbStack's Kubernetes on Filip's Mac, then `hetzner`** (chosen) | Quick to break and rebuild, which the rollback tests need | Runs a small cluster on the Mac while testing. It's off otherwise. |
| `hetzner` only | The real thing from the start | Every experiment runs on the one server we have |

## 3. What the deploy passes in

**Values**, in a file in `infra` unless noted. None is secret, but the Tailscale address doesn't belong in a public repo, so the chart fails with a clear message when it's missing.

| Value | Example | Notes |
|---|---|---|
| `host` | `kubelab.filipnikolov.dev` | The Ingress, the certificate |
| `api.tag`, `web.tag` | a commit SHA | From the deploy. No default and never `latest`. |
| `rabbitmq.hostIP` | `hetzner`'s Tailscale address | Where 5672 is published |
| `api.env` | `Auth__Methods=github,google` | Settings that aren't secret |
| `secretsHash` | a hash of the Secrets' contents | Changes when a secret does, which restarts the pods that read it |

The chart sets `Proxy__TrustedNetworks` to `10.42.0.1/32` itself. That's the one address Traefik's requests come from, because it runs on the host's network.

**Secrets.** The deploy creates them before `helm upgrade`. The chart only names them, so nothing secret is ever in a chart, a values file or Helm's release history.

| Secret | Keys |
|---|---|
| `kubelab-api` | `ConnectionStrings__Db`, `RabbitMq__Url`, `Auth__AllowedEmails`, and the four `Auth__GitHub__*` and `Auth__Google__*` values |
| `kubelab-postgres` | `POSTGRES_PASSWORD` |
| `kubelab-rabbitmq` | `definitions.json`: the users `api` and `envmgr`, with the permissions from [work-queue.md §7](work-queue.md#7-who-may-do-what) |

- **RabbitMQ has no default user.** It reads its two users from the file at every start, so a new password needs only a restart. The image has no management UI; `rabbitmqctl` in the pod does the same job.
- **A new Postgres password** is different: `POSTGRES_PASSWORD` counts only when the volume is empty. Changing it means `ALTER USER` first, then the Secret.

## 4. Health checks

| Part | Ready when | Restarted when |
|---|---|---|
| `api` | `/healthz` answers 200, which includes the database | Its port stops answering |
| `web` | `/login` answers 200 | Its port stops answering |
| `postgres` | `pg_isready` | `pg_isready` fails for a minute |
| `rabbitmq` | `check_port_connectivity` | `ping` fails for a few minutes |

- **`api`'s restart check leaves the database out on purpose.** Otherwise a short Postgres outage would restart `api` again and again and drop every session.
- **RabbitMQ runs as its own user**, so its checks can't cause the cookie crash we fixed in the dev Compose.

## 5. Deploying and rolling back

**What starts a deploy** (DECIDED 2026-12-20). It works like the sandbox's: the repo that changed tells `infra`, and `infra`'s workflow runs on `hetzner`'s runner. Nobody has to start it.

| Merge to | Applied |
|---|---|
| `api` or `web`, once its image is published | The chart from `platform`'s `main`, with the new image and the other one as it runs now |
| `platform`, when the chart changed | The new chart, with both images as they run now |
| `infra`, when the values file changed | The chart from `platform`'s `main` with the new values, and both images as they run now |

- **The chart on `main` is what runs,** unless a deploy failed, which shows as a failed run in `infra`. `platform` is public, so the workflow downloads the chart without an extra token. Keeping a fixed chart commit in `infra` was the other option. It was dropped because `platform` would then show a chart that isn't running.
- **A new required value goes into `infra` first,** then the chart that needs it is merged. The other way round, Helm refuses before it changes anything and the app keeps running, but every deploy fails until the value is there.
- **No file says which images run.** The cluster does: `helm get values kubelab --namespace kubelab`.
- **Deploys wait for each other** in one concurrency group with `queue: max`. By default GitHub keeps only one waiting run and cancels the rest, so merging `api` and then `web` during a deploy would lose `api`'s.
- **The first deploy is started by hand** with both SHAs, because nothing runs yet. The same button puts back an older version.

```
helm upgrade --install kubelab <chart> --namespace kubelab \
  --values <infra's file> --set api.tag=<SHA> --set web.tag=<SHA> \
  --rollback-on-failure --timeout 3m
```

- **Helm 4** (4.3.3 today). It renamed ADR 0005's `--atomic` to `--rollback-on-failure`, which also waits for everything to be ready.
- **Both tags are passed every time.** A deploy of `api` alone reads the running `web` tag first. Relying on Helm to remember old values would hide new defaults from the chart.
- **On an upgrade, Helm first runs the new `api` image with `migrate`,** in a Job with the real settings, while the old `api` still serves. If the image doesn't start, a setting is missing or a migration fails, the deploy stops there and nothing restarts. (Revised 2026-12-20: it was a throwaway pod that started the whole `api`. Two of those would clash, as §2 says, and `migrate` finds the same problems.)
- **The smoke test** asks for `https://<host>/api/auth/methods` and `/login`, and keeps trying for a while: traffic reached the new `api` up to 3.4 seconds after Helm said it was done. `/healthz` can't be used from outside: Traefik doesn't route it to `api`, so `web` answers 404.
- **A rollback doesn't undo a migration.** The old `api` then runs on the new database. So a migration may add things freely, but removing or renaming something waits for a later release, when no version still uses it.

## 6. Limits and safety

`hetzner` has about 2.4 GB of memory free. Measured at rest:

| Part | At rest | Limit |
|---|---|---|
| `rabbitmq` | 193 MiB | 512 MiB |
| `postgres` | 73 MiB | 512 MiB |
| `api` | 61 MiB | 512 MiB |
| `web` | 49 MiB | 256 MiB |
| Together | about 380 MiB | 1.75 GiB |

- **Every container** runs as a non-root user, with no Linux capabilities and no Kubernetes token. `api`, `web` and Postgres also get a read-only filesystem, apart from `/tmp` and Postgres's own folders. All four images work this way.
- **A network policy** lets only `api` reach Postgres. k3s enforces it out of the box.
- **The data outlives the release.** `helm uninstall` keeps both volumes. Deleting the namespace deletes them.
- **Backups aren't part of this chart yet** (platform#29). Until they are, a lost disk loses the accounts and the session history.

## 7. What this needs from others

- **api#21 (Angela):** the init container runs the normal `api` image with one argument, `migrate`. It applies the migrations and exits: 0 when done or when there was nothing to do, anything else on failure. A mode of the same image, rather than a separate program, means nothing extra to build or keep in step.
- **infra#15 (Filip):** adds the three triggers from §5, creates the Secrets, installs Helm 4 on `hetzner`, with one script the runner may run as root, and runs the smoke test.

The chart was written and tried on the Mac on 2026-12-19, with a stand-in for that one step. The results are in `platform`'s README.

## 8. Done when

- `helm lint` passes, and `helm template` renders with infra's kind of values and refuses a missing tag or host, both in `platform`'s CI.
- **On the Mac:** a first install on an empty cluster comes up by itself. An upgrade keeps the data. A broken `api` image and a failing migration each roll back to the version before, with the app working again.
- **On `hetzner`** (with infra#15): the site answers over HTTPS on the tailnet with a real certificate, and a sign-in works. `oracle` reaches RabbitMQ, and nothing else answers from the internet.

## 9. What changed elsewhere

- **ADR 0005 §6:** Helm 4's flag, and the smoke test's address.
- **The Milestone 2 plan §9 and platform#58:** the init container instead of the hook Job.
- **api#21:** the `migrate` argument, instead of "the builder's choice".
