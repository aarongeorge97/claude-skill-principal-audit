# Audit: fleet-ops-platform @ `3a1fb19`

An example of what the `principal-audit` skill produces, run on a real repository: [`aarongeorge97/fleet-ops-platform`](https://github.com/aarongeorge97/fleet-ops-platform) at commit [`3a1fb19`](https://github.com/aarongeorge97/fleet-ops-platform/tree/3a1fb19e72e55c71e3342056ce4bab14ef173e93), the commit that was public when this was written. It is my own code, and the audit found things I had told readers were fine. Every citation below is a permalink to that commit, so each claim can be checked.

**Method.** Read-only: I read `server/`, `database/` and the config files, and used `git grep` to count call sites. **Not done:** no dynamic testing, no `npm audit` / CVE scan, no load testing, and the schema was not exercised with a second database role. Anything that needs those is listed under Open Questions, not asserted.

---

## 1. Executive summary

| | |
|---|---|
| **Health grade** | **D** |
| **Why** | A multi-tenant API with no tenant isolation and almost no authorization |

**Top 3 risks**

1. **Any logged-in user can read and write every tenant's data.** 42 of 44 route handlers have no role check and none looks at the caller's tenant (F1).
2. **Row-level security exists in the schema but the API never uses it** (F2). It looks like a second line of defence and is not one.
3. **The real-time stream needs no login at all** (F3).

**Top 3 opportunities**

1. One request-scoped database helper that sets the RLS context makes F1 and F2 real defences in one change.
2. A shared `authorize(...roles)` middleware, applied per router, closes F1 and F4 together.
3. API tests that assert *cross-tenant access is denied* would have caught all of it, and keep it fixed.

**Business impact:** this cannot host two customers' data side by side. The code is a sound prototype; treat the isolation claims in its README as aspirations until M1 lands.

---

## 2. Repo map

Node 20+ / Express 4 API (`server/`), PostgreSQL schema with 12 migrations (`database/`), WebSocket event stream (`ws`), four integration clients. 8 route files, 44 handlers, ~70 SQL statements. Auth is JWT (`server/middleware/auth.js`). No tests at this commit.

---

## 3. Findings

### Critical

**F1. Broken access control: no tenant scoping, almost no role checks.**
- Every router applies `devAuth` ([`customers.js:12`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/routes/customers.js#L12), same line pattern in 6 other routers) and nothing else.
- `GET /api/customers` ([`customers.js:59-110`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/routes/customers.js#L59-L110)) narrows by `vendor_location_id` **only if the client sends one**. Omit it and every vendor's customers come back.
- `git grep -E "req\.user\.(vendor_id|fleet_id|vendor_location_id)" server/routes`: **0 matches**. The caller's tenant is never consulted.
- `requireRole` has exactly two call sites in the routes: [`auth.js:82`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/routes/auth.js#L82) and [`vendors.js:109`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/routes/vendors.js#L109). That is 2 of 44 handlers.
- **Impact:** a `DRIVER` token reads all customers, orders and routes, and can create orders ([`orders.js:171`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/routes/orders.js#L171)), change their status ([`orders.js:274`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/routes/orders.js#L274)) and edit routes ([`routes.js:270`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/routes/routes.js#L270)), across tenants.

### High

**F2. Row-level security is defined but never applied.**
- `queryWithRLS` ([`db.js:22-36`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/db.js#L22-L36)) has **zero callers** (`git grep queryWithRLS server`: only its definition). All route code uses plain `query()`, so the `app.current_*` settings the policies read are never set.
- Migration [`009:9-20`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/database/migrations/009_rls_policies.sql#L9-L20) uses `ENABLE ROW LEVEL SECURITY`, not `FORCE`, so the table owner bypasses every policy, and [`.env.example:5`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/.env.example#L5) connects as the default user, which is typically that owner.
- **Impact:** the README says roles are "enforced in the database with RLS". For this API that is **not true**. Defence in depth is absent.

**F3. The WebSocket stream has no authentication.**
- `new WebSocketServer({ server })` ([`index.js:196`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/index.js#L196)) has no `verifyClient` and the `connection` handler ([`index.js:212-228`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/index.js#L212-L228)) never checks a token. Everything passed to `broadcast` ([`index.js:202-209`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/index.js#L202-L209)) goes to every connected client.
- **Impact:** today the payloads are simulated; the moment real events replace them, anyone who can reach the port receives every tenant's events.

**F4. Integration endpoints are open to every logged-in user.**
- Five POSTs that import data and call paid third-party APIs, with no role gate: [`integrations.js:37`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/routes/integrations.js#L37), [`:102`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/routes/integrations.js#L102), [`:194`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/routes/integrations.js#L194), [`:226`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/routes/integrations.js#L226), [`:263`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/routes/integrations.js#L263).
- **Impact:** a low-privilege user can spend the operator's third-party quota and overwrite reference data.

### Medium

**F5. No brute-force protection, and a 10 MB body limit before authentication.** `git grep -i "rate-limit|express-rate|throttle"` finds nothing. `POST /api/auth/login` ([`auth.js:18`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/routes/auth.js#L18)) can be hammered, and `express.json({ limit: '10mb' })` ([`index.js:36`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/index.js#L36)) applies to unauthenticated routes too.

**F6. Internal error text is returned to clients.** The global handler sends `err.message` ([`index.js:187-190`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/index.js#L187-L190)); `/api/health` does the same on failure ([`index.js:154-158`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/index.js#L154-L158)). Database errors can carry host names and query fragments.

**F7. Unauthenticated operational endpoints.** `/api/health` returns the database name ([`index.js:149`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/index.js#L149)); `/api/dashboard` ([`index.js:163-184`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/index.js#L163-L184)) returns fleet-wide vehicle, driver, order and route counts with no login.

**F8. Permissive browser defaults.** CORS falls back to `*` ([`index.js:30`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/index.js#L30)) and the Content-Security-Policy is switched off ([`index.js:28`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/index.js#L28)). Tokens travel in headers, not cookies, which limits the CSRF angle, but the defaults should be closed.

**F9. A latent SQL-injection pattern in dead code.** `SET LOCAL app.current_user_id = '${user.id}'` and three siblings ([`db.js:26-29`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/db.js#L26-L29)) interpolate token claims into SQL. The values are signed by the server, so this is not exploitable today, and the function has no callers (F2). It becomes live the moment F2 is fixed, so fix it then: `SELECT set_config($1, $2, true)`.

**F10. No tests at this commit.** Auth, authorization, tenant isolation and the SQL are entirely unverified.

### Low

**F11.** `jwt.verify(token, JWT_SECRET)` does not pin `algorithms` ([`auth.js:29`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/middleware/auth.js#L29)); tokens last 24 h with no revocation ([`auth.js:63`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/middleware/auth.js#L63)).
**F12.** `morgan('dev')` ([`index.js:35`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/index.js#L35)) logs full request URLs, which can carry identifiers.

### What is done well

- Dynamic `ORDER BY` is whitelisted, with parameterised values: [`analytics.js:50-59`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/routes/analytics.js#L50-L59) and `:73`. I checked this one specifically because it looked like injection, and it is not.
- bcrypt at cost 12 ([`auth.js:105`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/routes/auth.js#L105)); one generic message for bad email or bad password ([`auth.js:50`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/routes/auth.js#L50)), so no user enumeration through the response text.
- Static files are served from `public/` only ([`index.js:44`](https://github.com/aarongeorge97/fleet-ops-platform/blob/3a1fb19e72e55c71e3342056ce4bab14ef173e93/server/index.js#L44)); no secrets in the repository.

---

## 4. Improvement strategy

Three themes explain nearly everything:

1. **Authorization is an afterthought.** There is no shared rule for "who may do this to whose data". *Target:* every route declares its roles, and every query is scoped to the caller's tenant. *Done when:* a test per route proves a different tenant's token gets 403/404.
2. **The database safety net is decorative.** *Target:* RLS is on for the API's connection (non-owner role, `FORCE`, context set per request). *Done when:* turning off a route's application-level filter still returns no cross-tenant rows.
3. **Unauthenticated surface area.** WebSocket, `/api/dashboard`, `/api/health` detail, error text. *Target:* anonymous callers get a bare liveness check and nothing else.

**What not to fix now:** CSP tuning (F8) until there is a real front end to test against; token revocation (F11) until a session model is chosen.

---

## 5. Task plan

| ID | Task | Effort | Risk | Depends on |
|----|------|--------|------|------------|
| **M0 Safety net** | | | | |
| M0.1 | API tests: for each route, a token from tenant B must not see or change tenant A's rows; a `DRIVER` must be refused on admin routes | L | low | none |
| **M1 Critical** | | | | |
| M1.1 ⚡ | `authorize(...roles)` on every router; gate the five integration POSTs to `FLEET_OWNER`/`SUPER_ADMIN` (F1, F4) | M | low | M0.1 |
| M1.2 | Request-scoped DB helper: `req.db(sql, params)` runs inside a transaction after `set_config` with the caller's claims (F1, F2, F9) | M | med: touches all ~70 queries | M0.1 |
| M1.3 | App role that is not the table owner; `FORCE ROW LEVEL SECURITY`; migration test that a non-owner session is actually filtered (F2) | M | med | M1.2 |
| M1.4 ⚡ | Authenticate WebSocket upgrades; scope broadcasts by tenant (F3) | M | low | M1.1 |
| **M2 High leverage** | | | | |
| M2.1 ⚡ | Login rate limiter; reduce the JSON limit to ~100 KB (F5) | S | low | none |
| M2.2 ⚡ | Generic error bodies, real detail to logs only; bare `/api/health`; auth on `/api/dashboard` (F6, F7) | S | low | none |
| M2.3 ⚡ | `CORS_ORIGIN` required in production (F8) | S | low | none |
| **M3 Polish** | | | | |
| M3.1 | Pin JWT `algorithms`; decide token lifetime and revocation (F11) | S | low | none |
| M3.2 | Structured logging without query strings (F12) | S | low | none |

⚡ = **quick win** (high impact, small effort, do first): M1.1, M1.4, M2.1, M2.2, M2.3.

---

## 6. Open questions

- Which database role will the API connect as in production? F2's severity depends on it.
- Is `DRIVER` meant to see only their own routes? The schema suggests yes; no code enforces it.
- Will the WebSocket carry real events soon? If so F3 moves up.
- Not assessed: dependency vulnerabilities (`npm audit`), behaviour under load, and the four integration clients' handling of third-party credentials.
