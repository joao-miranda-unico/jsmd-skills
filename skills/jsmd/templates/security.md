# Security pass

The checklist `review` runs at level 5, and at level 4 when Criticality is high for a security reason. Generic:
project commands, roles, and paths belong in the repo's own rules or an extension, not here.

## How to run it

1. Triage first: mark every row of the table below that the diff touches. Each mark names sections to read in
   full. Every other section gets a quick read, or `N/A: <reason>`. A section skipped without a reason was not
   reviewed.
2. Read past the diff. For each new or changed route, handler, job, or consumer, open where it is registered
   (router, middleware, scheduler), who calls it, what it calls, and the whole file. For each removed line, name
   the control it held.
3. For each new input, ask who can send it: anonymous, an ordinary signed-in user, a user of another owner or
   tenant, a low role, an internal operator, a compromised service, third-party content (file, mail, page, queue
   message, API response). One sentence on how each would abuse it.
4. A finding needs `path:line@sha`, a concrete attack (who, with what input, gets what), a severity, and a fix.
   Try to refute it first: the control may live in global middleware, a database constraint, a gateway, or a test
   that proves otherwise. Without a concrete attack it is a note, not a finding.
5. Scanner output is a lead, not a verdict. Quote its summary; drop a false positive with the reason.
6. A diff too large for an honest pass goes back with a request to split it. A sampled pass says so.

## What slips most

The usual miss is code that is absent, not code that is wrong.
- Object check missing: the route requires login, but the query does not filter by owner.
- A new route without the auth middleware, registered in a file the diff does not show.
- One query, cache key, job, or search index without the tenant filter, among many that have it.
- An empty filter that means "all": an empty id list, a null tenant, a zero limit.
- A control removed inside a refactor, because `-` lines read as noise.
- A race on a balance, quota, approval, or single-use token.
- Mass assignment (`update(body)`), and a response that serializes the whole entity.
- A secret or personal data in a test, fixture, log, or an intermediate commit of the branch.
- CI workflows and Dockerfiles reviewed as "just config".
- Queues, webhooks, and third-party responses trusted as internal.
- Soft-deleted records coming back in a new query, list, or export.
- A weakened test or loosened CI gate: the PR is green because the check shrank.
- An LLM with a side-effect tool, model output used unvalidated, retrieval that skips permission checks.

## Triage

| The diff touches | Read in full |
|---|---|
| Login, tokens, sessions, password or MFA flows | Authentication; Sessions and browser |
| A route, handler, resolver, or RPC, new or changed | Authorization; Input; APIs |
| Data of more than one owner or tenant | Authorization; Tenancy; Data exposure |
| HTML, templates, or client-side rendering | Output; Front end |
| Uploads, downloads, or file paths | Files |
| Outbound HTTP, URLs from input, webhooks out | Outbound requests |
| Config, env vars, flags, secrets | Secrets; Config and deploy |
| Queries, migrations, schema | Input; Database |
| Jobs, queues, webhooks in | Jobs and webhooks |
| Money, quotas, approvals, state machines | Business logic |
| Logs, metrics, audit trail | Logs and audit |
| Dependencies, lockfiles, CI, images, IaC | Supply chain; Pipeline and infra |
| Prompts, model calls, agent tools | LLM and agents |
| Removed checks or tests | Removed controls |

## Sections

- **Authentication**: every new entry point requires it or is public on purpose; tokens are verified (signature,
  expiry, audience), not only decoded; reset and MFA flows cannot be skipped or replayed.
- **Authorization**: each read and write checks the object's owner or role on the server; role changes need a
  higher role; an admin path is not hidden only by the UI.
- **Tenancy**: every query, cache key, file path, search index, and job carries the tenant; a missing or null
  tenant fails closed.
- **Input**: queries are parameterized; no input reaches a shell, `eval`, template, deserializer, or regex
  without bounds; types and sizes are validated at the edge.
- **Output**: escaping matches the context (HTML, attribute, URL, JS); no raw HTML from input; content types set.
- **Files**: names and paths from input are not trusted (no `..`, no absolute paths); type and size are checked
  on the content; downloads check permission per file.
- **Outbound requests**: URLs from input are allow-listed; internal and metadata addresses are blocked after
  redirects and DNS resolution; timeouts are set.
- **Secrets**: none in code, tests, logs, or history; read from the environment or a secret store; rotated if one
  leaked in any commit of the branch.
- **Sessions and browser**: cookies `Secure`, `HttpOnly`, `SameSite`; CSRF protection on state changes; CORS does
  not reflect any origin with credentials; security headers kept.
- **APIs**: pagination and limits on lists; GraphQL depth and cost limited; fields returned are chosen, not the
  whole entity; versioned contracts not broken silently.
- **Data exposure**: personal data minimized, masked in logs and errors, and deleted or exported as the
  applicable privacy law requires; responses carry only what the caller may see.
- **Logs and audit**: sensitive actions leave an audit record with who, what, and when; no secrets or personal
  data in logs; failures are visible to monitoring.
- **Errors**: failure denies by default; no stack traces or internals to the client; retries cannot double a
  side effect (shared rule 5).
- **Business logic**: limits and states enforced on the server; concurrent requests cannot overspend, skip a
  step, or reuse a single-use token (locks, constraints, idempotency keys).
- **Jobs and webhooks**: incoming webhooks verify signatures and replay windows; queue messages are validated
  like user input; jobs run with the least privilege and the right tenant.
- **Database**: migrations do not drop constraints or permissions by accident; new columns with personal data are
  covered by the masking and deletion rules; soft-delete filters applied.
- **Config and deploy**: secure defaults; a new flag fails closed; debug and admin endpoints off in production.
- **Front end**: no secrets in the bundle; tokens not in local storage when a cookie fits; third-party scripts
  pinned.
- **LLM and agents**: model output is validated before it drives a tool or a query; tools with side effects need
  confirmation; retrieval checks the caller's permission; prompts from content are treated as data.
- **Supply chain**: new dependencies are maintained and needed; versions pinned; lockfile changes match the
  manifest; no install scripts from unknown packages.
- **Pipeline and infra**: workflows triggered by forks do not get secrets; actions pinned by sha; images from
  trusted bases, not root; IaC does not open ports or buckets to the public.
- **Removed controls**: each removed check, test, or gate has a stated reason and a replacement.
- **Availability**: rate limits on expensive or public endpoints; bounded loops, payloads, and regexes.
- **Crypto**: standard libraries and current algorithms; no home-made crypto; random values from a secure source.

## Severity

| Level | When | Merge |
|---|---|---|
| Critical | Anyone, or any signed-in user, can exploit it: another user's or tenant's data, auth bypass, code execution, an exposed secret | blocks |
| High | A realistic precondition (a low role, the same tenant, one action by the victim): privilege escalation, cheap denial of service, lost audit trail | blocks |
| Medium | Defense in depth is missing but another control mitigates it; limited leaks such as enumeration or stack traces | fix in the PR, or a ticket with an owner |
| Low | Hardening | note |
