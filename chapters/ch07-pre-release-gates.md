# Chapter 7: Pre-Release: The Gates Before the Tag

---

A tag is cheap to create and impossible to take back. Packagist rejects a moved tag, and a site that installed the release keeps it. A second try is a new tag, never `git tag -f`. So most of the work of a release happens before the tag, at a series of gates. Each gate is a yes or no question. The tag waits until every answer is yes.

This chapter goes through the eleven gates of the release plan, in the order a change meets them, from an issue first to the maintainer's go. Beside them are the gates of Fedora, Debian, FreeBSD, GCC, SQLite, the Apache Software Foundation, OpenSSL and Ubuntu. The chapter ends with a pre-release checklist and CI configuration for GitHub Actions and GitLab CI.

---

## The gates in order

Each gate below gives its rule, its reason, and how it is checked.

| Gate | Rule | Checked by |
|---|---|---|
| 1 | Every change has an issue first | The merge request links it |
| 2 | Every change arrives as a merge request from a fork | Branch protection |
| 3 | The Checkpoints are honest | Named proof per ticked line |
| 4 | Green locally before pushing | `gitlab-ci-local`, local suites |
| 5 | Only a human maintainer merges | Agents never merge |
| 6 | A Plan issue holds the notes | Chapter 5 |
| 7 | The rollup list is complete | Released notes, not labels |
| 8 | A release-prep merge request pins the versions | Minimal diff, reviewed |
| 9 | Install and update work on a real site | Fresh installs, update rounds |
| 10 | A train goes in topological order | Roots first, project template last |
| 11 | The maintainer says go | One release at a time |

## Gate 1: an issue first

"No MR without an issue." Every change, however small, starts with an issue that states the fact: what is wrong or missing, for whom, and what the change will do. The issue gives the change its number, and the number travels into the commit subject, the merge request title and the release-note line (see Chapter 13, Notifications and the Issue Title).

The reason is traceability. A release note is a list of issues. A change with no issue cannot be listed properly. Left out, it is hidden. Listed with no link, it leaves the reader nowhere to go.

## Gate 2: a merge request from a fork

Every change arrives as a merge request or pull request from a fork: an issue fork on git.drupalcode.org, a GitHub fork or a feature branch. Nobody pushes to a release branch. On git.drupalcode.org, where regular forks are blocked, the issue fork is the only route, and for a project whose queue is turned off a same-project branch is the exception, with the issue filed on the parent project's queue.

The merge request description has a fixed order: a summary of what changes and why, the issue link, the notes with the tests and their numbers, the AI line, and the Checkpoints as the last section. Workspace pull request #1100 (December 2026) is a typical one. It puts `Closes #1095` first, then the summary, describes the change file by file, lists what stays unchanged, and gives its tests as counts:

```text
Locally: runtime-services.test.js 14/14 (2 fail without the change);
all runtime-*.test.js and dashboard-runtime.test.js 182/182;
cmd-smoke-test.sh 308/308.
```

"2 fail without the change" is the key part. The new test fails on the old code and passes on the new, so it proves the change and not only itself.

## Gate 3: honest Checkpoints

The Checkpoints run from "File an issue" to "Release": fifteen lines in a drupal.org issue summary, nineteen in a merge request, a pull request or a GitHub issue (see Chapter 15, Checkpoints). A line is ticked only when the thing is done, and only with named proof. The table uses the drupal.org names:

| Line | Proof before ticking |
|---|---|
| Testing to ensure no regression | A named green workflow run |
| Automated unit/functional testing coverage | Test counts, scenario and step counts |
| Accessibility and Readability | An axe run; phpcs, phpstan, eslint, stylelint, cspell results |
| Update Release Notes | The drafted snippet in the issue |

"Comment, then tick." "Never tick from intent." Two lines are never ticked by an AI agent: "Reviewed by a human" ("Reviewed by human" in the task-list form) and "Code review by maintainers". Pull request #1100 carries an older fourteen-line form of the list; its first five lines are ticked and the rest are not, including both review lines. A review claim above an unticked review box would be false, so the description makes none.

## Gate 4: green locally before pushing

A red pipeline after a push costs a CI run, a notification to everyone watching, and a second push. So run the gate locally first.

For projects on git.drupalcode.org, run the GitLab pipeline on a local machine with `gitlab-ci-local`, pinned to a version, with the variables that point the Drupal CI templates at their repository:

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

For GitHub projects, the same gate is the project's own suites. For the Workspace core that is the unit suite, the smoke test over every `cmd-*.sh` script, and the webship-js browser suite against a running dashboard:

```bash
node --test core/workspace-app/tests/unit/*.test.js
bash core/scripts/tests/cmd-smoke-test.sh
ddev test-dashboard browser
```

The rule has two halves: "Never ask for a merge on a red pipeline." And: "Never mask a failure. No `|| true` … no `allow_failure: true` to make a red job 'pass'." A gate that the person it gates can switch off is not a gate.

## Gate 5: a human maintainer merges

Agents never merge. They open the merge request ready for review, give its address, open it in the browser, and stop. The maintainer reads it, checks it in the browser, and merges. The rule is that the person who merges checks each pull request in the browser first.

This is the one gate that insists on a person. Everything before it can be automated, and much of it is. The merge decides that this change belongs in the product, and that decision has an owner.

## Gate 6: the Plan issue

Before the tag, the release has a Plan issue, `Plan: Release <Project> <version>`, whose body is the release-notes snippet (see Chapter 5, The Plan Issue). The release-prep merge request references it, and so will the Back to DEV merge request after the tag.

## Gate 7: the completeness check

For a rollup, every closed issue since the last released rollup is either in the note or deliberately left out, judged from the released notes and the CHANGELOG, not from labels, which are incomplete. Chapter 5 shows the check, and the two issues it removed from the Webship 11.0.0-rc1 rollup.

## Gate 8: the release-prep merge request

Packages that carry their own version, such as the distribution profile and the recipes, need a commit that turns the development branch into a release. It is a merge request of its own, made of small, separate commits:

1. **`composer.json`:** the version, and the sibling pins from `x-dev` to `~X.Y.0`.
2. **`README.md`:** the badges: pipeline status, the version shield, Automated Functional Testing.
3. **`CHANGELOG.md`:** the `[Unreleased]` section becomes the new version.
4. **`AGENTS.md`:** the instructions for AI agents working in the repository: read the CHANGELOG first, add an Unreleased entry per change, keep the commit format, never bump or tag without approval.

The pin change is a minimal diff: never reindent, reorder or normalize the file. The reviewer must be able to see that only the versions moved:

```diff
   "require": {
-    "acme/shopdemo_core": "1.2.x-dev",
-    "acme/shopdemo_theme": "1.2.x-dev",
+    "acme/shopdemo_core": "~1.2.0",
+    "acme/shopdemo_theme": "~1.2.0",
     "drupal/core": "~11.4.0"
   }
```

For the distribution's 10.1.5 (2026-11-27), the release commit `task: #3642043 Release <Distribution> 10.1.5` came at 07:21 and changed 22 lines of `composer.json`. The Back to DEV commit came at 07:27 and changed the same 22 lines back. The tag keeps the pinned state. The branch returns to development. Every release of a versioned package makes that pair of commits. Chapter 9, Post-Release and Back to DEV, covers the second half.

One detail shows how small gates catch real failures. A committed `version:` key in a Drupal `.info.yml` file makes the coding-standards job fail (`Drupal.InfoFiles.AutoAddedKeys`), because drupal.org packaging normally adds that key. Where the release needs the key committed, the same merge request adds a `phpcs.xml.dist` that lowers that one rule's severity, with a comment saying why. The lint gate stays on.

## Gate 9: install and update on a real site

A green unit suite does not prove a site can be installed. The last technical gate is a real install, in a real browser, from the packages as they will ship.

For the Webship distribution, build a fresh project with the workspace builder (a `cmd-*.sh` script over DDEV), run the Drupal installer in the browser, and check the result. Repeat rounds drop the database (`ddev drush sql-drop -y`) and run `/core/install.php` again. Site templates prove every change twice, on a plain Drupal base and on a Drupal CMS base.

This gate has caught what CI missed. The Webship project template once shipped `allow-plugins.symfony/runtime: false` in `composer.json`. CI was green. But no `autoload_runtime.php` was generated, so every request failed and the installer could not load. The fix was one boolean, and the release record says how it was proved: "Validated by 5/5 browser installs."

Update paths get their own gate. Each line of the distribution has an UPDATE.md, early notes wrote the update steps in Gherkin, and pre-releases say plainly when there is no update path yet. The 9.2 line exists only as an upgrade bridge, and its note tells the reader to "Plan an upgrade and QA window, and regression-test the existing flows".

The same idea applies outside Drupal:

- A webship-js step pack is proved from its tarball on a real project before it is published to npm (`--add-steps ../pack.tgz`), so the package that is tested is the package that ships.
- Ten testing rounds (2026-11-16 to 2026-11-18) preceded Workspace core 1.0.21.
- A Workspace plugin's CI runs lint and tests on Node.js 24 and 26, and a browser job runs the plugin's own webship-js features against a dashboard with the plugin installed from the checkout.
- The patch packages have a "Test patches" workflow that gates every tag: every patch file exists and applies. "A red branch usually means a patch no longer applies."

Chapter 11, Testing Every Part, describes these suites in full.

## Gate 10: topological order for trains

When a release covers packages that depend on each other, order matters. "Releasing out of order publishes packages that cannot be installed." A profile that requires `~1.2.0` of a recipe cannot be installed until that recipe's 1.2.0 exists on the package server.

The orders are written down:

- **Recipes and a distribution:** tag-only roots, then leaf recipes, then mid-tier recipes, then the starter, then the profile, then the project template.
- **The API line:** the module, then the site templates, then the installer profile, then the project template.
- **The Workspace:** types, then base packages, then providers and plugins, then the core last.

Between steps, the next package waits until the previous one is really available: the Packagist metadata answers with the new version, or `npm view <pkg>@<ver> version` answers. Chapter 8, The Release: Tag, Package, Publish, covers that check.

## Gate 11: the maintainer says go

The rule for agents that help with a release: confirm with the maintainer before each release, one release at a time, and never release without explicit approval. Every release, including a one-line component release, waits for the maintainer's go. A train of fifteen components is fifteen confirmations.

This gate looks slow, on purpose. It is the last moment to say "not today", and it costs a few seconds per release. No release ever surprises the person who answers for it.

## Beside the world

Large projects have their own gates, some much stricter. Each below adds something worth copying.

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

### Fedora: Go/No-Go against written criteria

"Before each public release Development, QA, and Release Engineering meet to determine if the release criteria are met for a particular release." Blockers are tracker bugs judged against written criteria, not opinion. And No-Go is a normal outcome. For Fedora 44 Final: "due to outstanding blocker bugs F44 Final was declared NO-GO in today's Go/No-GO meeting", with a new target of 28 April 2026.

### Debian: staged freezes and unblock bugs

Debian freezes in stages: a transition and toolchain freeze ("it's no longer appropriate to start new transitions"), a soft freeze ("only small, targeted fixes are appropriate"), a hard freeze, and a full freeze where "all packages can only migrate to testing after manual review by the release team". An exception is a bug report: the maintainer prepares a source debdiff and files an unblock bug against the `release.debian.org` meta-package. The exception path is written down and leaves a record.

### FreeBSD: approval in the commit

In FreeBSD's code slush, "bugs in the existing code base take priority over new features". In the freeze, "all commits to the branch require explicit approval from the FreeBSD Release Engineering Team", recorded in the commit as `Approved by: re (login)`. The audit trail sits in version control, next to the change it approved.

### GCC: release criteria by platform

GCC grades its platforms primary, secondary and tertiary. For primary platforms, "All regressions open in Bugzilla have been analyzed", and the DejaGNU test suite must show "no regressions" against the previous release. Secondary platforms must bootstrap and pass "a substantial majority of the tests". The release branch is cut only when "no P1 regressions are present on the trunk".

### SQLite: 100% branch coverage

SQLite tests to "100% branch test coverage in an as-deployed configuration", with 100% MC/DC from its TH3 harness. The test code is "590 times as much test code and test scripts" as the library, and "A soak test prior to release does about 248.5 million tests." The project also keeps a public release checklist. It is the clearest example of a gate defined by a number.

### The Apache Software Foundation: three binding votes

At the ASF, a release is "an 'act of the Foundation'". "For a release vote to pass, a minimum of three positive binding votes and more positive binding votes than negative binding votes MUST be cast. Releases may not be vetoed." Before voting +1, each voter must "download all signed source code packages onto their own hardware, verify… validate all cryptographic signatures, compile as provided, and test the result on their own platform." Votes "SHOULD remain open for at least 72 hours".

### OpenSSL: criteria on open issues

OpenSSL's release criteria include: "All open GitHub issues/PRs older than 2 weeks at the time of release need to be assessed for relevance". Alpha and beta pre-releases precede every major. The gate is not "no open issues", which no project reaches, but "no unassessed old issues", which every project can.

### Ubuntu: the SRU template

A Stable Release Update to Ubuntu needs a bug with four sections: **[ Impact ]**, **[ Test Plan ]** with "detailed instructions how to reproduce the bug", **[ Where problems could occur ]**, and **[ Other Info ]**. In "Where problems could occur", the risk must never be written as "None" or "Low". The author must think about "what the upload changes in the software" and say where it could break. A generic before and after:

```text
Before:  [ Where problems could occur ]
         Low risk.

After:   [ Where problems could occur ]
         The change touches session renewal. A site with a custom session
         handler could lose the cart on renewal. To check, renew a session
         with items in the cart and confirm the items stay.
```

### What to take from them

Three ideas stand out. Each fits a small project as well as a large one:

1. **Write the criteria down before the release.** Fedora, GCC and OpenSSL judge against a list, so the decision does not depend on who is in the room.
2. **Give exceptions a path that leaves a record.** Debian's unblock bugs and FreeBSD's `Approved by: re` make the exception visible later.
3. **Make the person who approves do the work of checking.** The ASF voter builds and tests before voting; the Ubuntu author names the risk; the Webship maintainer checks each pull request in the browser before merging.

## A pre-release checklist

This is the checklist, written generically. Chapter 27, Templates You Can Copy, has it with the other templates.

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

## CI that gates the tag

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
      - name: Shell syntax
        run: find . -name '*.sh' -not -path './node_modules/*' -exec bash -n {} \;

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
include:
  - project: $_GITLAB_TEMPLATES_REPO
    ref: $_GITLAB_TEMPLATES_REF
    file:
      - '/includes/include.drupalci.main.yml'
      - '/includes/include.drupalci.variables.yml'
      - '/includes/include.drupalci.workflows.yml'

workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
    - if: $CI_COMMIT_TAG

phpcs:
  allow_failure: false
phpstan:
  allow_failure: false
cspell:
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

Three lines in it do the gating. `allow_failure: false` on the lint jobs makes them real gates, so the pipeline badge cannot be green while a lint job is red. `if: $CI_COMMIT_TAG` runs the pipeline on the tag itself, so the tagged commit is tested as tagged. `parallel: 4` splits a long browser suite into shards, each under the runner's time limit, using `CI_NODE_INDEX` and `CI_NODE_TOTAL`.

On GitLab, the same question reads the jobs of a pipeline, not its badge. A pipeline is found by its id, never by a commit SHA alone, and a failed job is not re-run to "prove" it: "Re-running one failed job proves nothing (stale dependency lock); trigger a genuinely new pipeline."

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

The script prints each job and fails if any job, allowed to fail or not, is anything but a success. A job allowed to fail is still a job that failed. The person deciding on the tag should see it.

## Chapter Summary

- The tag waits for eleven gates: an issue first, a merge request from a fork, honest Checkpoints, green locally, a human merge, the Plan issue, the completeness check, the release-prep merge request, install and update on a real site, topological order, and the maintainer's go.
- Checkpoints are ticked only with named proof; "Reviewed by a human" and "Code review by maintainers" are never ticked by AI.
- The release-prep merge request pins versions in a minimal diff; the tag keeps the pinned state and the branch returns to development.
- A real install in a real browser catches what CI does not; "Validated by 5/5 browser installs" is the record of one such catch.
- Fedora, Debian, FreeBSD, GCC, SQLite, the ASF, OpenSSL and Ubuntu show written criteria, recorded exceptions and approvers who check for themselves.
- The checklist and the GitHub Actions and GitLab CI configuration above turn the gates into checks.

## Further reading

- Webship Workspace pull request #1100: a description with test counts and Checkpoints. https://github.com/webship/workspace/pull/1100
- Fedora: the Go/No-Go meeting. https://www.fedoraproject.org/wiki/Go_No_Go_Meeting
- Fedora: the blocker bug process. https://www.fedoraproject.org/wiki/QA:SOP_blocker_bug_process
- Fedora: the test-announce list with the F44 No-Go. https://lists.fedoraproject.org/archives/list/test-announce@lists.fedoraproject.org/latest
- Debian: the freeze policy and unblock requests. https://release.debian.org/testing/freeze_policy.html
- FreeBSD: the release engineering article. https://docs.freebsd.org/en/articles/freebsd-releng/
- GCC: the development plan and stages. https://gcc.gnu.org/develop.html
- GCC 16 release criteria. https://gcc.gnu.org/gcc-16/criteria.html
- SQLite: how SQLite is tested. https://sqlite.org/testing.html
- SQLite: the release checklist. https://sqlite.org/src/ext/checklist/index
- Apache Software Foundation: release policy. https://www.apache.org/legal/release-policy.html
- OpenSSL: release strategy. https://openssl-library.org/policies/releasestrat/
- Ubuntu: the SRU bug template. https://ubuntu.com/project/docs/SRU/reference/bug-template/
- Kubernetes: the release team and its roles. https://github.com/kubernetes/sig-release/blob/master/release-team/README.md
