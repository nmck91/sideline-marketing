# sideline-marketing

The public site, `sideline.community`: the suite's home page, each app's privacy policy, the
support and account-deletion pages the stores link to, and flyers.

## What's published

**Everything in `site/` is public, and nothing else is.** Cloudflare Pages deploys `main` on every
push, with no build step, from `site/` (the project's build output directory). A file outside
`site/` (this one, `.github/`, `.claude/`) is never served. Until 12 December 2026 the whole
repository was served, `.claude/launch.json` included. See the handbook's
[learnings](https://github.com/sideline-club-management/sideline-handbook/blob/main/docs/learnings.md).

- **Never put anything in `site/` that isn't meant for the public**: no drafts, notes, or internal
  briefings. Committing a file there publishes it within a minute.
- **URLs are a contract.** The App Store and Play listings link to `/privacy/<app>`, `/support` and
  `/delete-account`. Moving or renaming a page breaks a store listing.
- **Security headers and the CSP** are in `site/_headers`.
- **Privacy pages follow** the handbook's
  [privacy-and-terms.md](https://github.com/sideline-club-management/sideline-handbook/blob/main/docs/privacy-and-terms.md):
  the page changes before the app does.

## How work runs

**Every piece of work goes research → plan → implement → review → learnings, each written down.**
It's the suite's rule:
[how work runs](https://github.com/sideline-club-management/sideline-handbook/blob/main/docs/how-work-runs.md).
The `spec-driven` skill walks it. Here, research and the plan go in the issue or PR. A page change
is checked on the PR's Cloudflare preview, on a phone, before merge. Learnings go in the handbook's
`docs/learnings.md`.

## Preview

`.claude/launch.json` serves `site/` on port 4300. Pull requests also get a Cloudflare preview URL
in their checks.
