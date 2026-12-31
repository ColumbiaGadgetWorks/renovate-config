# Renovate presets for Columbia Gadget Works

[Renovate](https://docs.renovatebot.com/) keeps the dependencies in CGW's repos up to date by opening pull requests. These presets hold the shared rules, so a change here applies to every repo that uses them.

## Use in a repo

Add `renovate.json` to the repo root:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>ColumbiaGadgetWorks/renovate-config"]
}
```

For a repo whose pull-request tests really exercise the code, also extend `local>ColumbiaGadgetWorks/renovate-config:automerge`. Leave it off where the PR checks only build (no tests), so those updates wait for a person.

## What the presets do

`default.json`:

- Opens update PRs once a week, on Monday (Central time), at most 5 at a time. The window is the whole day because Renovate may look at a repo only once a day.
- Waits 3 days after a release before proposing it, so a broken or malicious release is usually pulled before it reaches us.
- Pins GitHub Actions to exact commits (with the version as a comment) and keeps them updated in one grouped PR. That PR merges itself once the repo's checks pass; a repo with no checks never merges automatically. Pinning does not wait 3 days, because the commit is the one already in use. The Python, Node or Hugo version the checks run on is not part of it.
- Once a week, one PR updates the indirect packages in lock files, so most security fixes for them arrive without manual work. It never merges itself, and the 3 day wait may not apply to it.
- Major updates wait until someone ticks them on the repo's Dependency Dashboard issue.
- Security fixes (from GitHub's alerts and the OSV database) are proposed right away, outside the weekly schedule.

`automerge.json`: also merges minor, patch and digest updates automatically once the checks pass, except minor updates of Docker images and of the Python, Node or Hugo version the checks run on.

## Setup

Renovate runs as the [Renovate GitHub App](https://github.com/apps/renovate), installed on the ColumbiaGadgetWorks organization by an org owner. Dependabot alerts stay on in each repo's Settings, Code security; Dependabot's own version-update and security-update PRs are turned off, so the two bots don't open competing PRs.
