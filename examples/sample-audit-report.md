# Sample audit report (fictional example)

> **Fictional example.** "TaskNest" is an invented app. Every finding, file
> path, and date below is made up to show the report format. It is not a
> review of any real product.

# Security audit — TaskNest — 2026-01-15

Scope: web repo (Next.js + Supabase), live homepage headers.
Not checked: payment provider console, DNS, mobile app.

## Summary

1 Critical, 1 High, 1 Medium, 1 Low. Fix the exposed service key first —
until it is rotated, every other control can be bypassed.

## Findings

### [Critical] Database service key shipped to the browser

- Evidence: `NEXT_PUBLIC_SUPABASE_SERVICE_KEY` referenced in
  `components/TaskList.tsx` (value not reproduced here).
- Why it matters: anyone can extract this key from the page source and read
  or delete every user's tasks, ignoring row-level security.
- Fix: rotate the key in the provider dashboard, remove the public variable,
  and move the query to a server route using a server-only environment variable.
- Verify: search the built bundle for the variable name — zero results — and
  confirm the old key is rejected by the provider.

### [High] Any signed-in user can edit another user's task

- Evidence: `PATCH /api/tasks/:id` checks login but never compares the task
  owner with the caller. Reproduced with two test accounts (fictional test).
- Why it matters: changing one ID in the request edits someone else's data.
- Fix: add an ownership condition to the update query and enable row-level
  security as a second layer.
- Verify: repeat the ID-swap request with the second account; expect 403/404
  and no change to the record.

### [Medium] No rate limit on password reset

- Evidence: 20 reset requests for one address in a minute all returned 200.
- Why it matters: inbox flooding and account probing.
- Fix: limit reset requests per email and per IP; always return the same
  generic response.
- Verify: the 6th request within an hour is throttled with the same message.

### [Low] Missing referrer policy

- Evidence: live homepage response has no `Referrer-Policy` header.
- Why it matters: full URLs can leak to third-party sites via outbound links.
- Fix: add `Referrer-Policy: strict-origin-when-cross-origin` at the edge.
- Verify: `curl -sI` shows the header on HTML and API responses.

## Fix prompt (for the Critical finding)

```text
Fix one security issue in my app. Do not change unrelated code.

Context: Next.js app with Supabase. A service key is currently read from a
NEXT_PUBLIC_ variable inside components/TaskList.tsx.
Issue: the key is exposed to every visitor and bypasses row-level security.
Required change: remove the public variable, move the task query into a
server route, and read the key from a server-only environment variable.
I will rotate the key myself in the provider dashboard — do not ask me for it.
Constraints: keep existing routes and UI; never hard-code secrets.
After the change: list files changed, and tell me exactly how to verify
the fix (what to search in the bundle, what response to expect).
```

## Not checked

Payment console settings, DNS records, backup restore, and the mobile app
were outside this review. Their absence here is not a pass.
