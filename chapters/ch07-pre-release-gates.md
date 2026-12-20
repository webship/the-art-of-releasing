# Chapter 7: Pre-Release: The Gates Before the Tag

---

The ShopDemo project template passed CI on every job. Jane Doe tagged it, and within the hour the first user reported a blank page on install. A Composer setting had turned off a plugin that generates one runtime file. No test installed the template from scratch, so nobody had seen it fail. The fix was one line. The tag could not be taken back, so the fix became the next release.

A tag is cheap to create and impossible to take back. Packagist rejects a moved tag, and a site that installed the release keeps it. A second try is a new tag. So most of the work of a release happens before the tag, at a series of gates. Each gate is a yes or no question. The tag waits until every answer is yes.

This chapter goes through eleven gates, in the order a change meets them, from an issue first to the maintainer's go. Beside them are the gates of large projects. The chapter ends with a checklist and CI configuration for GitHub Actions and GitLab CI.

---

## The gates in order

| Gate | Rule | Checked by |
|---|---|---|
| 1 | Every change has an issue first | The merge request links it |
| 2 | Every change arrives as a merge request from a fork | Branch protection |
| 3 | The Checkpoints are honest | Named proof per ticked line |
| 4 | Green locally before pushing | Local pipeline, local suites |
| 5 | Only a human maintainer merges | Agents never merge |
| 6 | A Plan issue holds the notes | Chapter 5 |
| 7 | The rollup list is complete | Released notes, not labels |
| 8 | A release-prep merge request pins the versions | Minimal diff, reviewed |
| 9 | Install and update work on a real site | Fresh installs, update rounds |
| 10 | A train goes in dependency order | Roots first, project template last |
| 11 | The maintainer says go | One release at a time |

## Gate 1: an issue first

No merge request without an issue. Every change, however small, starts with an issue that states the fact: what is wrong or missing, for whom, and what the change will do. The issue number travels into the commit subject, the merge request title and the release-note line (Chapter 13).

The reason is traceability. A release note is a list of issues. A change with no issue is either hidden from the note or listed with no link, which leaves the reader nowhere to go.

## Gate 2: a merge request from a fork

Every change arrives as a merge request or pull request from a fork or a feature branch. Nobody pushes to a release branch.

The description has a fixed order: a summary of what changes and why, the issue link, the notes with the tests and their numbers, the AI line, and the Checkpoints last. The test line is the part reviewers read most:

```text
Locally: session.test.js 14/14 (2 fail without the change);
all cart tests 182/182.
```

"2 fail without the change" is the key part. The new test fails on the old code and passes on the new, so it proves the change and not only itself.

## Gate 3: honest Checkpoints

The Checkpoints run from "File an issue" to "Release" (Chapter 15). Tick a line only when the thing is done, and only with named proof:

| Line | Proof before ticking |
|---|---|
| Testing to ensure no regression | A named green workflow run |
| Automated unit/functional testing coverage | Test counts, scenario and step counts |
| Accessibility and Readability | An axe run; lint and spelling results |
| Update Release Notes | The drafted snippet in the issue |

Comment, then tick. Never tick from intent. Two lines are never ticked by an AI agent: "Reviewed by a human" and "Code review by maintainers". A review claim above an unticked review box would be false, so the description makes none.

## Gate 4: green locally before pushing

A red pipeline after a push costs a CI run, a notification to everyone watching, and a second push. So run the gate locally first.

For GitLab projects, `gitlab-ci-local` runs the pipeline on a local machine. Pin its version. For Drupal projects, set the variables that point the Drupal CI templates at their repository:

```yaml
# .gitlab-ci-local-variables.yml
_GITLAB_TEMPLATES_REPO: project/gitlab_templates
_GITLAB_TEMPLATES_REF: default-ref
```

```bash
npx gitlab-ci-local@4.73.0 --list        # show the jobs
npx gitlab-ci-local@4.73.0 phpcs phpstan # run two jobs
npx gitlab-ci-local@4.73.0               # run the whole pipeline
```

For GitHub projects, the same gate is the project's own suites: unit tests, a smoke test over the scripts, and the browser suite against a running app.

The rule has two halves. Never ask for a merge on a red pipeline. And never mask a failure: no `|| true`, no `allow_failure: true` to make a red job "pass". A gate that the person it gates can switch off is not a gate.

## Gate 5: a human maintainer merges

Agents never merge. They open the merge request ready for review, give its address, and stop. The maintainer reads it, checks it in the browser, and merges.

This is the one gate that insists on a person. Everything before it can be automated, and much of it is. The merge decides that this change belongs in the product, and that decision has an owner.

## Gate 6: the Plan issue

Before the tag, the release has a Plan issue whose body is the release-notes snippet (Chapter 5). The release-prep merge request references it, and so will the Back to DEV merge request after the tag.

## Gate 7: the completeness check

For a rollup, every closed issue since the last released rollup is either in the note or deliberately left out. Judge it from the released notes and the CHANGELOG, not from labels, which are incomplete. Chapter 5 shows the check.

## Gate 8: the release-prep merge request

Packages that carry their own version, such as a distribution profile or a recipe, need a commit that turns the development branch into a release. Give it its own merge request, made of small, separate commits:

1. **`composer.json`:** the version, and the sibling pins from `x-dev` to `~X.Y.0`.
2. **`README.md`:** the badges.
3. **`CHANGELOG.md`:** the `[Unreleased]` section becomes the new version.
4. **`AGENTS.md`**, if the project has one: the instructions for AI agents in the repository.

Keep the pin change a minimal diff: never reindent, reorder or normalise the file. The reviewer must see that only the versions moved:

```diff
   "require": {
-    "acme/shopdemo_core": "1.2.x-dev",
-    "acme/shopdemo_theme": "1.2.x-dev",
+    "acme/shopdemo_core": "~1.2.0",
+    "acme/shopdemo_theme": "~1.2.0",
     "drupal/core": "~11.4.0"
   }
```

The tag keeps the pinned state. Minutes later, a Back to DEV commit changes the same lines back, and the branch returns to development. Chapter 9 covers that second half.

Small gates catch real failures here too. A committed `version:` key in a Drupal `.info.yml` file makes the coding-standards job fail, because drupal.org packaging normally adds that key. Where the release needs the key committed, the same merge request lowers that one rule's severity in `phpcs.xml.dist`, with a comment saying why. The lint gate stays on.

## Gate 9: install and update on a real site

A green unit suite does not prove a site can be installed. The last technical gate is a real install, in a real browser, from the packages as they will ship.

Build a fresh project, run the installer in the browser, and check the result. For repeat rounds, drop the database and run the installer again. A site template should prove every change on each base it supports.

This is the gate that would have caught the opening scene. A project template once shipped with `allow-plugins` set to `false` for `symfony/runtime`. CI was green, but the runtime file was never generated, so every request failed. The fix was one boolean, proved by five browser installs out of five. Install from scratch before the tag.

Update paths get their own gate. Keep an update guide per line, test the update from the previous release, and say plainly in a pre-release when there is no update path yet.

The same idea applies outside Drupal. Test an npm package from its tarball (`npm pack`, then install the `.tgz` into a real project), so the package that is tested is the package that ships. Test a patch package by applying every patch: a red branch usually means a patch no longer applies. Chapter 11 describes these suites.

## Gate 10: dependency order for trains

When a release covers packages that depend on each other, order matters. Releasing out of order publishes packages that cannot be installed. A profile that requires `~1.2.0` of a recipe cannot be installed until that recipe's 1.2.0 is on the package server.

Write the order down. For a distribution: the packages with no dependencies first, then the ones that need them, then the profile, then the project template last. For a plugin system: shared types, then base packages, then plugins, then the core.

Between steps, wait until the previous package is really available: the Packagist metadata answers with the new version, or `npm view <pkg>@<ver> version` answers. Chapter 8 covers that check.

## Gate 11: the maintainer says go

An agent that helps with a release confirms with the maintainer before each release, one release at a time, and never releases without explicit approval. A train of fifteen components is fifteen confirmations.

This gate looks slow, on purpose. It is the last moment to say "not today", and it costs a few seconds per release. No release surprises the person who answers for it.

## How large projects gate

Large projects have their own gates, some much stricter.

| Project | Gate | What it adds |
|---|---|---|
| Fedora | Go/No-Go meeting against written release criteria | A No-Go is normal and announced |
| Debian | Staged freezes, unblock bugs with a debdiff | Exceptions leave a record |
| FreeBSD | `Approved by: re` in each commit during the freeze | Approval inside version control |
| GCC | Release criteria per platform class | No P1 regressions, no new test failures |
| SQLite | 100% branch coverage, a release checklist | A measurable test gate |
| Apache (ASF) | Three binding +1 votes after verifying | Each voter builds and tests |
| OpenSSL | Release criteria on open issues | Old issues assessed before release |
| Ubuntu | SRU bug template | A risk paragraph that cannot say "None" |

**Fedora** meets before each release to decide whether the written criteria are met. Blockers are judged against the criteria, not opinion. A No-Go is a normal outcome, announced with a new date.

**Debian** freezes in stages, and an exception is a bug report with a source debdiff, filed against the release team. The exception path is written down and leaves a record.

**FreeBSD** requires explicit approval for every commit during the freeze, recorded in the commit as `Approved by: re (login)`. The audit trail sits next to the change it approved.

**GCC** grades its platforms. For primary platforms, every open regression has been analysed and the test suite shows no regressions against the previous release.

**SQLite** tests to "100% branch test coverage in an as-deployed configuration" and keeps a public release checklist. It is the clearest example of a gate defined by a number.

**The Apache Software Foundation** needs three binding +1 votes. Before voting, each voter must download the signed source, verify the signatures, compile it and test it on their own platform.

**OpenSSL** assesses every open issue older than two weeks before a release. The gate is not "no open issues", which no project reaches, but "no unassessed old issues", which every project can.

**Ubuntu**'s Stable Release Update template has a "Where problems could occur" section, and the risk may never be written as "None" or "Low":

```text
Before:  [ Where problems could occur ]
         Low risk.

After:   [ Where problems could occur ]
         The change touches session renewal. A site with a custom session
         handler could lose the cart on renewal. To check, renew a session
         with items in the cart and confirm the items stay.
```

Three ideas stand out, and each fits a small project as well as a large one:

1. **Write the criteria down before the release**, so the decision does not depend on who is in the room.
2. **Give exceptions a path that leaves a record.**
3. **Make the person who approves do the checking.** The ASF voter builds and tests; the Ubuntu author names the risk; the maintainer checks each pull request in the browser before merging.

## A pre-release checklist

Chapter 27 has this checklist with the other templates.

```markdown
## Pre-release checklist: ShopDemo X.Y.Z

### Changes
- [ ] Every change since the last tag has an issue and a merged MR/PR
- [ ] Every MR/PR came from a fork or feature branch, never a push
- [ ] Every Checkpoint ticked has its proof in a comment
- [ ] "Reviewed by a human" and "Code review by maintainers" set by humans only

### Plan
- [ ] Plan issue "Plan: Release ShopDemo X.Y.Z" holds the release-notes snippet
- [ ] Rollup list checked against released notes and CHANGELOG, not labels
- [ ] Every shipped issue labelled shopdemo-X.Y.Z

### Release prep
- [ ] Version and sibling pins moved x-dev -> ~X.Y.0 in a minimal diff
- [ ] README badges and CHANGELOG updated; lock files committed if shipped
- [ ] Release-prep MR merged by the maintainer

### Proof
- [ ] Pipeline green on the exact commit, read job by job
- [ ] Fresh install in a real browser passes
- [ ] Update from the previous release passes
- [ ] Where problems could occur: written, and not "None"

### Order and approval
- [ ] Dependencies of this package are already released and resolvable
- [ ] The maintainer said go for this release
```

## Make CI gate the tag

The configuration below makes the gates mechanical where it can. The jobs that matter cannot fail quietly, the pipeline also runs on tags, and the tag pipeline must be green before anything is published.

### GitHub Actions

```yaml
# .github/workflows/ci.yml
name: ci
on:
  pull_request:
  push:
    branches: ["1.0.x"]
    tags: ["*"]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node: [24, 26]
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: ${{ matrix.node }}
      - run: npm ci
      - run: npm run lint
      - run: npm test

  browser:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 24
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npm run test:browser
```

At release time the question is narrower: is the exact commit to be tagged green, job by job? A short script answers it on GitHub:

```bash
#!/usr/bin/env bash
# Usage: green-sha.sh <owner/repo> <sha>
# Fails unless every check run on the commit concluded "success" or "skipped".
set -euo pipefail
repo="$1"; sha="$2"
gh api "repos/$repo/commits/$sha/check-runs" --paginate \
  --jq '.check_runs[] | "\(.name)\t\(.status)\t\(.conclusion)"' \
  | tee /dev/stderr \
  | awk -F'\t' '$2 != "completed" || ($3 != "success" && $3 != "skipped") {bad=1}
               END {exit bad}'
```

### GitLab CI

```yaml
# .gitlab-ci.yml (excerpt)
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
    - if: $CI_COMMIT_TAG

phpcs:
  allow_failure: false
phpstan:
  allow_failure: false

functional:
  stage: test
  parallel: 4
  script:
    - ./scripts/install-site.sh
    - npx cucumber-js --shard "$CI_NODE_INDEX/$CI_NODE_TOTAL"
  rules:
    - if: $CI_COMMIT_TAG
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
```

Three lines do the gating. `allow_failure: false` on the lint jobs makes them real gates, so the badge cannot be green while a lint job is red. `if: $CI_COMMIT_TAG` runs the pipeline on the tag itself. `parallel: 4` splits a long browser suite into shards, each under the runner's time limit.

On GitLab, read the jobs of a pipeline, not its badge. Find the pipeline by its id. Do not re-run one failed job to "prove" it, because a stale dependency lock can make the re-run pass; trigger a new pipeline instead.

```bash
#!/usr/bin/env bash
# Usage: green-pipeline.sh <project-path> <pipeline-id>
set -euo pipefail
api="https://gitlab.example.com/api/v4"
proj="$(printf %s "$1" | sed 's#/#%2F#g')"
curl -sf --header "Authorization: Bearer $(cat ~/.config/gitlab-token)" \
  "$api/projects/$proj/pipelines/$2/jobs?per_page=100" \
  | jq -r '.[] | "\(.name)\t\(.status)\t\(.allow_failure)"' \
  | tee /dev/stderr \
  | awk -F'\t' '$2 != "success" && $2 != "skipped" && $2 != "manual" {bad=1}
               END {exit bad}'
```

The script fails if any job, allowed to fail or not, is anything but a success. A job allowed to fail is still a job that failed, and the person deciding on the tag should see it.

## What to take away

- The tag waits until every gate answers yes, from an issue first to the maintainer's go.
- Tick a Checkpoint only with named proof; the review lines are for humans only.
- Pin versions for the release in a minimal diff, and return the branch to development after the tag.
- Install from scratch in a real browser before the tag; CI alone does not prove an install.
- Release dependent packages in order, and wait until each one is really available.
- Write the criteria down, give exceptions a recorded path, and make the approver do the checking.

## Further reading

- Fedora: the Go/No-Go meeting. https://www.fedoraproject.org/wiki/Go_No_Go_Meeting
- Debian: the freeze policy and unblock requests. https://release.debian.org/testing/freeze_policy.html
- FreeBSD: the release engineering article. https://docs.freebsd.org/en/articles/freebsd-releng/
- SQLite: how SQLite is tested. https://sqlite.org/testing.html
- Apache Software Foundation: release policy. https://www.apache.org/legal/release-policy.html
- Ubuntu: the SRU bug template. https://ubuntu.com/project/docs/SRU/reference/bug-template/
