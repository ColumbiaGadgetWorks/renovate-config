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

For a repo whose pull-request tests really exercise the code, and where merging to `main` does not publish anything live (no website deploy, no image or firmware that devices pick up), also extend `local>ColumbiaGadgetWorks/renovate-config:automerge`.

## What the presets do

`default.json`:

- Opens update PRs once a week, Monday before 6am Central, at most 5 at a time.
- Waits 3 days after a release before proposing it, so a broken or malicious release is usually pulled before it reaches us.
- Pins GitHub Actions to exact commits (with the version as a comment) and keeps them updated in one grouped PR. That PR merges itself once the repo's checks pass; a repo with no checks never merges automatically.
- Major updates wait until someone ticks them on the repo's Dependency Dashboard issue.
- Security fixes (from GitHub's alerts and the OSV database) are proposed right away, outside the weekly schedule.

`automerge.json`: also merges minor, patch and digest updates automatically once the checks pass.

## Setup

Renovate runs as the [Renovate GitHub App](https://github.com/apps/renovate), installed on the ColumbiaGadgetWorks organization by an org owner. Dependabot alerts stay on in each repo's Settings, Code security; Dependabot's own version-update and security-update PRs are turned off, so the two bots don't open competing PRs.
