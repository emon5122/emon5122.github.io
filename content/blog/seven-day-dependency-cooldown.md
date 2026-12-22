---
title: 'Wait seven days before you update: a supply-chain cooldown'
date: '2026-12-22'
video: 'OYsPseJPcN4'
summary: 'A poisoned package version can be live for hours before anyone notices. A cooldown makes Renovate or Dependabot hold every new release for a week, so scanners and other users find the problem first.'
---

In September 2025 an attacker phished a maintainer's npm account and published malicious versions of popular packages, among them chalk and debug. The chalk maintainer reported that the bad versions were available for about two hours before a clean release replaced them ([chalk issue 656](https://github.com/chalk/chalk/issues/656)).

Two hours is not long. But a dependency bot with no delay configured can open its pull request as soon as a new version appears, and a pipeline that merges and builds automatically can pull a bad release inside that window.

## The idea: let somebody else go first

A dependency cooldown is a rule that says: do not propose a new version until it has existed for N days. A week of waiting gives security scanners, other users and the registry time to catch a bad release before it ever reaches you. You give up a week of freshness. In return you get a week of other people testing the release.

## Renovate

Renovate calls it `minimumReleaseAge`. It is one line:

```json
{
  "extends": ["config:recommended"],
  "minimumReleaseAge": "7 days"
}
```

Until the age has passed, Renovate adds a pending status check to the update branch, and replaces it with a passing check once enough time has gone by. Renovate waits for the set duration for each separate version, and the registry has to provide a release timestamp for the option to work. Renovate also ships `security:minimumReleaseAge` presets for some ecosystems, which use a shorter delay of three days.

## Dependabot

Dependabot calls it a `cooldown`:

```yaml
updates:
  - package-ecosystem: "npm"
    directory: "/"
    cooldown:
      default-days: 7
```

The cooldown applies to version updates only. Security updates are not held back by it. You can also set different delays for major, minor and patch updates with `semver-major-days`, `semver-minor-days` and `semver-patch-days`, and exclude packages you want immediately.

## What it does not do

A cooldown is not a scanner. It does not stop an attacker who is patient enough to wait a week, and it does not replace lockfiles, review of what you install, or minimal permissions in your build. It is a cheap extra layer.

## What I took away

Two lines of config, no new tool, and a build pipeline that no longer trusts a release on the day it ships. If your bot has no delay set today, this is the quickest supply-chain improvement I know.
