# Secrets & Exposure Checklist

For each item record: pass / fail / not checked, plus the evidence location.
Never copy a secret value into your notes — type and location only.

## Repository

- [ ] No `.env`, key files (`*.pem`, `*.key`), or credential JSON committed —
      check git history, not only the current tree.
- [ ] `.gitignore` covers `.env*` (except `.env.example` with fake values),
      key files, and local config.
- [ ] No hard-coded API keys, passwords, or connection strings in source,
      tests, fixtures, or comments.
- [ ] CI logs and build artifacts do not print environment variables.

## Browser bundle

- [ ] Only publishable/public keys reach the frontend. Secret keys, service
      role keys, and database URLs stay server-side.
- [ ] Framework public-env prefixes (for example `NEXT_PUBLIC_`, `VITE_`) are
      used only for values that are safe for anyone to read.
- [ ] Source maps are disabled in production, or access is restricted.

## Live site

- [ ] `/.env`, `/.git/config`, backup files (`*.sql`, `*.zip`, `*.bak`), and
      admin/debug paths return 403 or 404 to anonymous visitors.
- [ ] Error responses show a generic message — no stack traces, SQL, or
      internal paths.
- [ ] Directory listing is off on static hosting.

## If a secret was exposed

1. Rotate/revoke it first — deleting the file does not un-leak it.
2. Check provider logs for use you do not recognise.
3. Purge it from git history, then re-issue a fresh secret into the host's
   environment settings (typed by the owner, never pasted into chat or code).
