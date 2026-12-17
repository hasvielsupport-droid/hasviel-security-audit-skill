![Hasviel Security Audit Skill](assets/banner.svg)

# Hasviel Security Audit Skill

An agent skill that audits a web app the way a careful reviewer would:
secrets, authentication and authorization, security headers, dependencies,
and configuration — then writes a severity-ranked report with evidence and
copy-ready fix prompts you can hand to any coding AI.

Built by [Hasviel Studio](https://hasvielstudio.site) for vibe coders who ship
with AI tools and need to know what is actually safe before launch — not just
what looks finished.

## What it does

- **Evidence-first findings.** Every issue cites the file, route, or header
  that was inspected. Anything not inspected is listed as "not checked",
  never silently passed.
- **The checks AI-generated apps usually miss:** secret keys in the browser
  bundle, ID-swap access to other users' records, UI-only "protection",
  reflective CORS with credentials, and `.env` reachable over HTTP.
- **Honest severity.** Critical / High / Medium / Low / Info, ranked by
  impact, with a plain-language "why it matters" for non-security readers.
- **Fix prompts, not just problems.** One self-contained prompt per serious
  finding, so the owner can paste it into any AI without re-explaining the app.
- **Secret-safe by rule.** The skill reports a leaked secret's type and
  location only, and tells the owner to rotate it. Values are never printed.

## Repository layout

| Path | Contents |
| --- | --- |
| [`SKILL.md`](SKILL.md) | The skill: when to use it, the 7-step audit workflow, severity scale, report format |
| [`references/secrets-checklist.md`](references/secrets-checklist.md) | Secrets in git, browser bundle, and live-site exposure |
| [`references/auth-checklist.md`](references/auth-checklist.md) | Route protection, ID-swap test, sessions, rate limits |
| [`references/headers-checklist.md`](references/headers-checklist.md) | HTTPS, CSP, CORS, cookies, and how to verify with `curl` |
| [`examples/sample-audit-report.md`](examples/sample-audit-report.md) | A complete report for a fictional app, showing the exact output shape |

## Install / use

This is a plain-Markdown skill. There is nothing to build and no dependency
to install.

**Agent skills folders (Claude Code and compatible tools):** copy this
repository into your skills directory, keeping the folder name:

```bash
git clone https://github.com/hasvielsupport-droid/hasviel-security-audit-skill.git
cp -r hasviel-security-audit-skill ~/.claude/skills/
```

Then ask your agent: *"Use the hasviel-security-audit skill to audit this
repo before launch."* The agent reads `SKILL.md` and pulls in the checklists
from `references/` as it works.

**Cursor / other AI editors:** add `SKILL.md` as a project rule or reference
file, and attach the relevant checklist from `references/` when you ask for
an audit.

**Any chat AI:** paste `SKILL.md` at the start of the conversation, then share
your repository structure or the files you want reviewed. Ask for the report
in the format the skill defines.

> Only audit code and sites you own or have written permission to test.

## Example

Input: *"Audit my Next.js + Supabase app before launch."*

Output (excerpt from the [fictional sample report](examples/sample-audit-report.md)):

> **[Critical] Database service key shipped to the browser** — Evidence:
> `NEXT_PUBLIC_SUPABASE_SERVICE_KEY` referenced in `components/TaskList.tsx`.
> Why it matters: anyone can extract this key and read or delete every
> user's tasks. Fix: rotate the key, remove the public variable, move the
> query server-side. Verify: zero matches for the variable name in the
> built bundle.

Each serious finding also comes with a paste-ready fix prompt, so the path
from "found it" to "fixed it" does not depend on explaining your app twice.

## Pair it with an automated scan

This skill is a manual, code-level review. For an automated scan of a live
site or repository, [Hasviel Studio](https://hasvielstudio.site) runs
**11 engines** across **19 areas** with **15 specialist prompts** covering
security, SEO, performance, and code quality. The Free plan includes
**2 scans lifetime** — enough to check a launch candidate and verify the fixes.

Neither replaces the other: a scanner cannot read your authorization logic,
and a checklist cannot watch your live headers drift. Use both.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Evidence-based checks and clearly
fictional examples are welcome; copied text and real secrets are not.

## License

[MIT](LICENSE) © 2026 Hasviel Studio. Use it, fork it, ship safer apps with it.
