# Plan: Sign-in with GitHub and Google

The plan for replacing name-only sign-in on the deployed sites with GitHub and Google sign-in, limited to a list of emails, and for opening the app to the internet. It covers who can sign in, how logins map to accounts, the sign-in flow, which endpoints stay open, the login page, the hosting changes and the work split. The issues come from this plan in a separate step. Once they exist, they are the source of truth and this plan is history.

**Status:** brainstormed with Filip and approved on 2026-12-12, built in Milestone 2 (api#22, api#23, web#19), and public since 2026-12-20 ([ADR 0007](../adr/0007-public-app-with-provider-sign-in.md)). **Revised** 2027-01-01 to match the code: accounts (§6), how long a sign-in lasts, the proxy headers and the rate limit (§7), the same-origin rule (§8), the secrets and OAuth apps (§5, §11) and what was left to the builder (§13). Since 2026-12-19 there is one environment ([ADR 0006](../adr/0006-staging-and-infra-as-code.md)), so "staging" below is that environment and "prod" is history. Labels follow the docs rules: **DECIDED**, **DEFAULT**, **OPEN**, **CALL**.

**Inputs:** [ADR 0003](../adr/0003-course-vm-hosting.md) §2, [ADR 0005](../adr/0005-stack-on-k3s-with-helm.md) §3, §4 and §6, [ADR 0006](../adr/0006-staging-and-infra-as-code.md), [ARCHITECTURE](../ARCHITECTURE.md) §4.1 **Sign-in** and §10 risk 15, [DESIGN](../DESIGN.md), and `api`'s and `web`'s sign-in code on 2026-12-12.

---

## 1. Why

From Milestone 2, starting a session in the browser starts a real sandbox: three k3s nodes and a workstation on the staging sandbox host, and later on the course VM. Name-only sign-in lets anyone who reaches the app take any account and start that compute. Filip wants the app reachable from the internet, without Tailscale, and only the team's own accounts able to use it (DECIDED).

Name-only sign-in stays, because it makes local testing quick: no OAuth app, no secret, no browser round trip (DECIDED).

## 2. Goals, non-goals, anti-goals

**Goals**

- On the deployed sites, you sign in with GitHub or Google, and only listed emails get in.
- Every `api` endpoint and the live socket require a signed-in user on the list. Strangers reach only the login page, `web`'s static files and the providers' sign-in start and return.
- One account per allowed email, whichever provider you use.
- Name-only sign-in keeps working on `localhost:8080`.

**Non-goals**

- Roles, admins or per-user limits beyond today's one active session per user.
- A screen for managing the list. It's deploy config.
- Sign-up. There's nothing to sign up for: an email is either on the list or not.
- Hiding `web`'s pages. They're the same code as the public repo and hold no data.

**Anti-goals** (a failure even if sign-in works)

- Any port opened to the internet before every endpoint is closed by default.
- Name-only sign-in reachable on a deployed site.
- An account taken over by matching an email the provider hasn't verified.
- Listed emails committed to a public repo.

## 3. Decisions

| Decision | Label |
|---|---|
| The app is reachable from the internet, without Tailscale | DECIDED |
| Sign-in on the deployed sites is GitHub or Google, run by `api` itself, on the app's own login page | DECIDED |
| Only listed emails get in | DECIDED |
| One account per allowed email, whichever provider | DECIDED |
| Every endpoint the browser can reach requires a signed-in, listed user, the live socket included | DECIDED |
| Name-only sign-in stays, for local dev only | DECIDED |
| The list starts as Filip, Angela and Matea; graders are added later as a config change | CALL (from Filip's "only our GitHub accounts") |
| `api` refuses to start with name-only sign-in outside Development | CALL |
| The list is checked on every request, not only at sign-in | CALL |
| Only emails the provider has verified count | CALL |
| SSH, `api`-to-`envmgr` and every other service stay on the tailnet; only the app's HTTPS opens | CALL |
| Milestone 2, before staging opens to the internet | CALL |

## 4. Approaches considered

| Approach | For | Against | Outcome |
|---|---|---|---|
| **A. GitHub and Google sign-in in `api`** | Fits `IAuthProvider` and `users` as designed. The app keeps its own login page. Same code on every environment. No new vendor in the sign-in path. | The app faces the internet directly, so a bug before sign-in is reachable by anyone. Each host that serves the app needs 443 open. | **Chosen** by Filip |
| B. Cloudflare Access with a Tunnel in front, `api` checking Access's token | Strangers never reach our servers. No inbound port on any host. Free up to 50 users. | Cloudflare becomes part of sign-in. The first screen is Cloudflare's login, not ours. ADR 0005's TLS setup changes. | Not chosen |
| C. Both A and B | The most defense | Two logins and double the setup for three people | Dropped |
| A self-hosted gate (oauth2-proxy, Traefik forward-auth) | No app code | Still needs an open port, and `api` would trust a header | Dropped |
| Stay tailnet-only, add sign-in | Nothing public | Filip wants the app reachable without Tailscale | Dropped |

A doesn't need the app to be public. The provider sends the browser back to us, and never calls our server, so the same sign-in works on a tailnet-only site. That's the fallback for the course VM (§10).

## 5. Who can sign in

- **The list** is a set of emails in `api`'s config, `Auth__AllowedEmails`, comma-separated (CALL). It's personal data, so it lives only in Parameter Store, under `/kubernetes-learning/default/`, never in a repo (CALL). The deploy hands it to `api` as a Secret, like the other values (ADR 0005 §6).
- **Matching** is case-insensitive after trimming, with no other normalising: no dropped dots or `+` tags (CALL).
- **Verified only.** An email counts only if the provider says it's verified (CALL):
  - **Google:** the `email` claim, with `email_verified` true.
  - **GitHub:** the account's emails from GitHub's emails API (the `user:email` scope), keeping those marked verified. The public profile email isn't used, because it can be hidden or unverified.
- **A sign-in is allowed** when at least one verified email from the provider is on the list. That email is the one used for the account (§6).
- **Not on the list:** no account is created and nothing is stored. The browser goes back to `/login?error=not_allowed`.

## 6. Accounts

Today `users` holds `auth_provider` and `auth_subject` with UNIQUE (`auth_provider`, `auth_subject`). One account per email needs logins split from accounts (CALL):

```
users        (id, display_name, email, created_at)
             UNIQUE (email), stored in lower case
user_logins  (provider, subject, user_id → users.id, created_at)
             PRIMARY KEY (provider, subject)
```

- `provider` is `github`, `google` or `name`. `subject` is the provider's stable ID: GitHub's numeric user ID, Google's `sub`, or the case-folded name for `name`, as today.
- **Finding the account on a GitHub or Google sign-in** (CALL):
  1. a `user_logins` row for (`provider`, `subject`) → that user
  2. else a user whose `email` is the allowed email → link a new `user_logins` row to it
  3. else create the user with that email and link the login
  - One sign-in runs at a time, under a Postgres advisory lock, so two at once get the same account.
- **When a login's address changes** to another listed one, it keeps its account, and `users.email` changes with it. If another account already has that address, the login moves to that account (CALL).
- **`display_name`:** set at the first sign-in from the provider's name, falling back to the GitHub login or the email's local part, then trimmed to 40 characters (CALL).
- **Name-only accounts** keep `email` null and a `name` login. They exist only in local dev.
- **Migration:** one EF migration moves each existing `users` row's (`auth_provider`, `auth_subject`) into `user_logins` and drops the two columns. Nothing is deployed yet, so only local databases carry data.

`IAuthProvider` today takes a `LoginRequest` and returns a user, which fits a form but not a redirect. It becomes the name-only path only. GitHub and Google go through ASP.NET Core's external-login handlers and one shared step that applies §5 and the steps above (CALL; the shape is the builder's).

## 7. The sign-in flow

| Endpoint | Open to | What it does |
|---|---|---|
| `GET /api/auth/methods` | Anyone | `AuthMethods`: which methods this environment offers, so the login page shows the right buttons. Lists names only. |
| `GET /api/auth/login/{provider}?next=<path>` | Anyone | Starts sign-in with `github` or `google`. `next` must be a local path, like `web`'s `safeNext`. |
| `/api/auth/callback/github`, `/api/auth/callback/google` | Anyone | The providers' return addresses. They apply §5 and §6, set the `kubelab_auth` cookie and redirect to `next`, or to `/login?error=…` on refusal or failure. |
| `POST /api/auth/login` | Anyone, **Development only** | Name-only sign-in, unchanged. Not mapped outside Development. |
| `POST /api/auth/logout` | Signed in | Unchanged |
| `GET /api/auth/me` | Signed in | Unchanged: `User` or 401 |

- **Packages:** `Microsoft.AspNetCore.Authentication.Google` (Microsoft's) and `AspNet.Security.OAuth.GitHub` (aspnet-contrib, 10.x for .NET 10) (CALL).
- **The cookie** stays `kubelab_auth`: `HttpOnly`, `SameSite=Lax`, `Secure` outside dev, Data Protection keys in Postgres. It holds our user ID, display name and the allowed email, and nothing from the provider (no tokens) (CALL).
- **How long a sign-in lasts** (DECIDED by Filip): the cookie has a sliding expiry of 7 days, and stops working 14 days after the sign-in however much it's used. Then you sign in again. The cookie keeps the time of the sign-in in its own properties, because renewing it resets its issue date.
- **Errors** are `not_allowed` (signed in with the provider, email not on the list) and `failed` (the provider refused, the user cancelled, or the state check failed). The login page shows one line for each.
- **Behind a proxy:** the return address the provider gets is built from the request. Behind Traefik (or Caddy in dev), `api` must read `X-Forwarded-Proto` from the proxy only, or it builds an `http://` address that the provider rejects. `api` takes `X-Forwarded-Proto` and `X-Forwarded-For` only from its own machine and from the networks in `Proxy__TrustedNetworks` (CALL). It never reads `X-Forwarded-Host`, because Traefik and Caddy keep the real `Host`.
- **Rate limit:** 30 requests a minute per client address, using the forwarded address (CALL). The sign-in start and the callbacks count together, so that's about 15 sign-ins. The minute is a fixed window, and an IPv6 client counts by its /64 network. Over the limit, the answer is 429 with `Retry-After`. Nothing else in `api` has this limit.

## 8. Everything else is closed

- **Closed by default.** `api` sets an authorization fallback policy that needs a signed-in user, so any endpoint without its own rule is closed, including ones added later and the socket (CALL). Only the rows marked "Anyone" in §7 and `/healthz` opt out.
- **`/healthz`** stays open for Kubernetes' readiness probe, and Traefik still doesn't route it from outside (ADR 0005 routes only `/`, `/api` and `/ws`).
- **The list on every request.** The cookie's validation step checks the email in the cookie against the current list and signs the user out if it's gone, so removing someone takes effect at their next request, after the redeploy that changes the list. It reads only the cookie and the in-memory list, with no database query (CALL). Name-only cookies skip it, since they only exist in Development.
- **The socket** answers 401 before the WebSocket upgrade when there's no valid cookie, instead of accepting and then closing. The `Origin` check and the owner check stay, after it.
- **Changes come from the app's own address** (the same-origin rule, CALL). Any request except `GET`, `HEAD` and `OPTIONS` whose `Origin` isn't this host gets 403, before sign-in is checked, and so does a socket upgrade. `SameSite=Lax` already keeps the cookie off `POST` and `DELETE` requests from other sites, but browsers count everything under our domain as one site, so another site there would get through. A request with no `Origin` passes, because browsers always send one with a change from another site. So there are no CSRF tokens. There's no CORS policy either: the app and `api` share one address, and a policy would only let other sites in.
- **Startup checks.** Outside Development, `api` refuses to start if name-only sign-in is configured, if no OAuth provider is configured, or if the list is empty (CALL).

## 9. `web`

- **Login page:** "Continue with GitHub" and "Continue with Google" replace the name field when the environment offers them. Each is a link, a full page load, to `/api/auth/login/{provider}?next=…`, not a fetch. The name field shows only when `methods` includes `name`, so local dev looks as it does today (CALL).
- **Errors:** `?error=not_allowed` → "This account isn't on the list for this lab." `?error=failed` → "Sign-in didn't finish. Try again." (CALL; wording follows DESIGN.md).
- **Design first:** the [Kubernetes lab interface](https://claude.ai/artifact/LTqCYa9CfJUoBPra1nRER5) design's Sign in screen shows a name field. Filip adds the two provider buttons and the two error lines there first, then `DESIGN.md` and `assets/design/` are copied again, and `web` follows. White for actions, as everywhere.
- Nothing else in `web` changes: home, session and the 401 → `/login` redirect stay as they are.

## 10. Opening the app to the internet

ADR 0003 §2 ("no port is open to the internet") and ADR 0005 §4 ("only the Tailscale address serves the app") are revised by [ADR 0007](../adr/0007-public-app-with-provider-sign-in.md). The site opened on 2026-12-20, after the sign-in checks in the [Milestone 2 plan](milestone-2.md) §9 (infra#16).

- **Staging (Hetzner):** Traefik's 80 and 443 bind to the public address instead of the Tailscale one, and `ufw` allows both from anywhere. Port 80 only redirects to 443 (CALL). The k3s API, the kubelet, Postgres, RabbitMQ and Grafana stay closed, and SSH stays as it is.
- **The DNS record** points at the public address instead of the Tailscale one, and stays DNS-only, not proxied through Cloudflare (CALL, 2026-12-12). Certificates still come through DNS-01 (ADR 0005 §3), so nothing changes there. Proxying would hide the address and absorb floods, but the address is no secret (SSH already answers on it), hiding it would also mean limiting 443 to Cloudflare's ranges, and Cloudflare would end TLS and carry the socket. Not worth it for a handful of listed users.
- **Oracle** doesn't change. It serves no app traffic.
- **The course VM:** whether it can take inbound 443 isn't known until it arrives. If it can, it's set up like staging. If not, prod stays tailnet-only with the same GitHub and Google sign-in, which works there unchanged (§4).
- **Order:** the port opens only after `api`'s closed-by-default and the list are deployed and checked on staging (§2 anti-goals).
- **Risk 15 is replaced:** ARCHITECTURE §10's name-only risk becomes "the app is public, so anything before sign-in is exposed": the login page, `web`'s static files, the callbacks and `api`'s auth endpoints. Mitigated by closed-by-default, the rate limit and Dependabot.

## 11. Config and secrets

| Setting | Where |
|---|---|
| `Auth__Methods` (`name`, or `github,google`) | `infra`'s `stack/values.yaml`; `name` in local dev when it isn't set (CALL) |
| `Proxy__TrustedNetworks` | The Helm chart |
| `Auth__AllowedEmails` | Parameter Store, as a Secret |
| `Auth__GitHub__ClientId`, `Auth__GitHub__ClientSecret` | Parameter Store, as a Secret |
| `Auth__Google__ClientId`, `Auth__Google__ClientSecret` | Parameter Store, as a Secret |

- **One OAuth app per provider** (DECIDED by Filip, 2026-12-19): a GitHub OAuth App owned by the `kubernetes-learning-platform` org, and a Google OAuth client in a Google Cloud project of Filip's. Each returns to the deployed site and to `localhost:8080`. Google's consent screen asks only for `openid`, `email` and `profile`.
- **Testing the flow locally** is optional: the same apps, with their values in an uncommitted local env file. The default stays name-only.

## 12. Work split

A proposal; Filip assigns the issues.

| Piece | Repo | Who |
|---|---|---|
| `AuthMethods` message, and the `LoginRequest` comment updated | `contracts` | Filip |
| Accounts and logins, the migration, GitHub and Google, the list, closed-by-default, the socket's 401, forwarded headers, rate limit, startup checks | `api` | Angela (she built sign-in) |
| The Sign in screen with the provider buttons and errors | the design, then `docs` | Filip |
| The login page | `web` | Angela or Matea |
| OAuth apps, Parameter Store values, Helm values | Parameter Store, `infra` | Filip |
| Public Traefik binding, `ufw`, DNS record | `infra` | Filip, with the `k3s` role in Milestone 2 |
| ADR 0007; ARCHITECTURE §4.1 **Sign-in**, §10 risk 15, §11; FEATURES; DESIGN; the Milestone 2 plan | `docs` | Filip |

**Order:** `contracts` → `api` → `web`, with the design change before `web`. The `infra` exposure comes last, after staging runs the new sign-in on the tailnet.

## 13. Left to the builder

Settled in the code:

- **The hand-over** uses the external-login handlers' own events, with one shared step for both providers (`ExternalSignIn`).
- **The trusted proxies and the rate limit's numbers** are in §7.
- **`AuthMethods`** is a list of `AuthMethod` enum values.
- **GitHub's emails:** `api` calls GitHub's emails API itself, because the GitHub package takes the profile's address without checking that it's verified.
