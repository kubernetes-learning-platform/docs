# ADR 0007: The app is public, behind GitHub and Google sign-in

- **Status:** Accepted · 2026-12-12 · **DECIDED** by Filip: the app is open to the internet, and only listed people can sign in, with GitHub or Google. Planned in the [sign-in plan](../plans/sign-in.md), built in api#22, api#23 and web#19, and public since 2026-12-20 (infra#16). Written down on 2027-01-01, from the plan and the code.
- **Changes:** [ADR 0003](0003-course-vm-hosting.md) §2, where no port was open to the internet, and its rejected alternative "make the app public with real auth". [ADR 0005](0005-stack-on-k3s-with-helm.md) §4, where only the Tailscale address served the app, and §3's DNS record. [ADR 0006](0006-staging-and-infra-as-code.md) §2, where the app was reached only over the tailnet.
- **Builds on:** ADR 0005's Traefik and DNS-01 certificate, and ADR 0006's one environment: the stack on `hetzner`, the sandboxes on `oracle`.

Labels: **DECIDED** by Filip · **CALL** chosen while planning or building, change freely · **OPEN** not decided.

---

## Context

- ADR 0003 kept everything inside the tailnet, so a name was enough to sign in. Everyone who used the app needed Tailscale, graders included.
- Since Milestone 2, starting a session starts a real sandbox: three k3s nodes and a workstation. With name-only sign-in, anyone who reached the app could take any account and start that compute.
- Filip wants the app to open in any browser, without Tailscale, and only for the people he lists.
- Name-only sign-in is still the quickest way to work locally: no OAuth app, no secret, no round trip to a provider.

## Decision

### 1. The app is public, and nothing else is (DECIDED)

- Traefik listens on `hetzner`'s public address, on ports 80 and 443. Port 80 only redirects to 443 (CALL).
- The DNS record points at that address and stays DNS-only, not proxied through Cloudflare (CALL). Certificates still come through DNS-01.
- The k3s API, the kubelet, Postgres and RabbitMQ stay closed to the internet. `api` and `envmgr` reach each other over Tailscale, and nothing opens on `oracle` (CALL).
- The port opened last, only after the sign-in checks in the [Milestone 2 plan](../plans/milestone-2.md) §9 passed over the tailnet (DECIDED, infra#16).

### 2. GitHub or Google, run by `api`, for listed emails only (DECIDED)

- The login page is ours, and `api` runs the sign-in itself. No other service sits in front of the app.
- An account gets in when the provider says one of its emails is **verified** and that email is on the list, `Auth__AllowedEmails`. Anyone else goes back to the login page, and nothing is stored about them.
- The list holds personal data, so it lives in Parameter Store and never in a repo (CALL).
- `api` checks the list on every request, from the email in the cookie. Someone taken off it is signed out at their next request after the deploy (CALL).
- There are no roles and no sign-up.

### 3. One account per email (DECIDED)

GitHub and Google with the same email reach the same account. `users` holds the account and its email, and `user_logins` holds each provider's stable ID for it (CALL).

### 4. Name-only sign-in is for local development (DECIDED)

Its route exists only in Development. Outside Development, `api` refuses to start with name-only sign-in on, with no provider, or with an empty list (CALL).

### 5. A sign-in lasts 7 days, and 14 at most (DECIDED)

The `kubelab_auth` cookie has a sliding expiry of 7 days. It stops working 14 days after the sign-in, however much it's used. It's encrypted, `HttpOnly`, `SameSite=Lax` and `Secure`, and holds the user's ID, name and email, and nothing else from the provider.

### 6. Everything is closed unless it's marked open (DECIDED)

- Every request needs a signed-in user, including one to an endpoint added later and the session socket. Without a valid cookie the answer is 401, for the socket before the upgrade.
- The exceptions are the sign-in methods, the provider start and callbacks, and `/healthz`, which Traefik doesn't route.
- `web`'s pages and static files are public. They hold no data, and their code is in a public repo.

### 7. Two guards for a public site (CALL)

- **Same origin.** A request other than `GET`, `HEAD` or `OPTIONS` whose `Origin` isn't the app's own host gets 403, and so does a socket upgrade. There are no CSRF tokens and no CORS policy.
- **Rate limit.** The provider start and the callbacks allow 30 requests a minute per client address together, then answer 429. `api` believes forwarded addresses only from its own proxy.

## Consequences

**Better:**
- The team and the graders open the app in any browser. Nobody installs Tailscale or joins the tailnet to use it.
- Real accounts: nobody can take someone else's by typing a name.
- A new endpoint is closed without anyone remembering to close it.
- The sign-in doesn't depend on the app being public, because the provider sends the browser back and never calls our server. The same setup works on a tailnet-only site.

**Costs:**
- Everything before sign-in is exposed to the internet: the login page, `web`'s static files and `api`'s sign-in routes ([ARCHITECTURE §10](../ARCHITECTURE.md#10-technical-risks-read-before-milestone-1), risk 15).
- Signing in depends on GitHub or Google being up, and on OAuth secrets to keep.
- Adding or removing a person is a change in Parameter Store and a deploy.
- `hetzner`'s address is visible in DNS, with no proxy in front to absorb a flood.

**If a sign-in check ever fails,** `k3s_app_public: false` in `infra` and the DNS record pointed back at the Tailscale address close the site to the internet until it's fixed.

## Labels changed

| Item | Was | Now |
|---|---|---|
| Who can reach the app | Devices in the tailnet (DECIDED, ADR 0003 and ADR 0005) | Anyone on the internet, up to the login page (DECIDED) |
| The DNS record | The Tailscale address (DECIDED, ADR 0005) | `hetzner`'s public address, DNS-only (CALL) |
| Sign-in on the deployed site | A name only (DECIDED for Milestone 1), a sturdier mechanism later (OPEN) | GitHub or Google, listed emails only (DECIDED) |
| Name-only sign-in | Everywhere | Local development only (DECIDED) |
| Accounts | One per provider and subject (CALL) | One per email, with several logins (DECIDED) |
| How long a sign-in lasts | 7 days, sliding (CALL) | 7 days, sliding, and 14 days at most (DECIDED) |

## Alternatives considered

- **Cloudflare Access with a Tunnel in front.** Strangers would never reach our servers, and no port would open. But Cloudflare would become part of the sign-in, the first screen would be its login page instead of ours, and ADR 0005's TLS setup would change. Not chosen.
- **Both Cloudflare Access and our own sign-in.** Two logins and twice the setup for three people. Rejected.
- **A self-hosted gate,** such as oauth2-proxy or Traefik's forward-auth. It still needs an open port, and `api` would have to trust a header. Rejected.
- **Staying tailnet-only with the new sign-in.** Nothing would be public, but everyone would still need Tailscale. Rejected.
- **The DNS record proxied through Cloudflare.** It would hide the address and absorb floods, but Cloudflare would end TLS and carry the socket. Not worth it for a handful of listed people.

## Still OPEN

- Port 80 doesn't answer from the internet yet, so an `http://` link times out instead of redirecting (infra#16).
- Whether the course VM can take inbound 443, if the environment moves there. If it can't, the site goes back to being tailnet-only, with the same sign-in.
