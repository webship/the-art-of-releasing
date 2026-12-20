# Chapter 27: Templates You Can Copy

---

This chapter opens Part VII. It is for use, not for reading through. It walks one small release from its first commit to its published assets, then gives every template the book describes, each short and complete, each with one sentence on when to use it. Copy them, replace the sample names (ShopDemo, acme/shopdemo, Jane Doe, John Doe, editor1, example.com), and keep what fits. The reasons for each one are in the chapter named next to it.

---

## Case study: Automated Functional Testing Recipes 1.1.2

*Automated Functional Testing Recipes* is my book on webship-js, written in Markdown and published as PDF and EPUB from github.com/webship/automated-functional-testing-recipes. Four releases came out on 2026-12-08: 1.0.86 at 19:32 UTC, 1.1.0 at 19:55, 1.1.1 at 20:12 and 1.1.2 at 20:19. A book release makes a good case because every gate is visible: the text, the build, the page layout, the EPUB validator, and the release with its two assets.

### From commits to the release

The compare view from 1.1.1 to 1.1.2 shows four commits:

1. **The work.** "Proofread the chapters and check the steps against webship-js 2.0.x": 55 files, 907 lines added and 935 removed. The body lists what changed, and the trailers disclose the tool: `AI-Generated: Yes (written with Claude Code.)` and a `Co-Authored-By:` line.
2. **The merge** of the proofread into the `1.1.x` branch.
3. **A follow-up fix.** "Fix two stale API facts after the proofread", two files. The proofread found the last two errors, and they were fixed before the tag.
4. **The release commit.** "Release 1.1.2: proofread and step checks", with the body "Release 1.1.2 of the book: Markdown, PDF and EPUB." The complete Markdown file is committed with it, so the tag holds the text the assets were built from.

These subjects carry no type prefix. In the standard of Chapter 16, Commit Messages, they would read `docs: Proofread the chapters ...`, `fix: Correct two stale API facts ...` and `task: Release 1.1.2 ...`. The book repository has no issue queue, so there is no `#issue` either. I record the gap here; the next book round uses the prefixes.

### The build checks

The book has three gates before a tag, run in order:

1. **The text against the code.** Every webship-js step in the book was checked against the webship-js 2.0.x step definitions. Steps that do not exist were replaced; custom steps were marked as custom.
2. **The page layout.** The PDF is built, and every page start and end is checked twice: a geometric scan for widows and orphans, then by eye. 1.1.1 fixed 39 widows; 1.1.2 checked the pages "again after the text changes".
3. **The EPUB validator.** epubcheck must report no errors and no warnings.

### The release

The release is an annotated tag on `1.1.x` and a GitHub release with two assets uploaded at 20:18 UTC: the PDF (42,207,035 bytes) and the EPUB (12,536,338 bytes). The note opens with one summary sentence, lists what changed, and ends with the two numbers a book reader needs:

```markdown
A full proofread, with every webship-js step in the book checked against the
webship-js 2.0.x step definitions.

- Steps that do not exist in webship-js are replaced with real ones; custom steps
  are marked as custom.
- Stale facts are corrected (built-in step count, Node.js 24, CI provider configs).
- Typos and headings: Chapter 3 gets back its missing "3.6 Doc Strings" heading.

1404 pages. Page starts and ends were checked again after the text changes.
The EPUB passes epubcheck with no errors or warnings.
```

Three things carry over to any release. The note states evidence (page count, validator result), not adjectives. The line policy is written down: 1.1.0's note says "The 1.0.x branch keeps 1.0.86 as it was." And four releases in one evening were fine, because each had its own complete gate.

## Release notes in five shapes

Chapter 6, Writing the Release Notes, explains when each shape fits. Every shape here is a complete note.

### A component: one bullet

Use this for a small module or package whose release carries one change.

```markdown
- task: #1234567 Update ShopDemo Cart to support Drupal ~11.4.0
```

### A template or library: Added, Changed, Fixed

Use this for a recipe, template or library with a handful of changes of different kinds.

```markdown
ShopDemo Starter 1.0.1 keeps the recipe in step with the ShopDemo 2.0.7 release.

### Added

- feat: #1234570 Add a sample product with a variation to the default content

### Changed

- task: #1234571 Require acme/shopdemo ^2.0.7

### Fixed

- fix: #1234572 Keep the cart block visible for anonymous visitors
```

### A patch package: a bare list

Use this for a package of patches, where each line adds, changes or removes one patch.

```markdown
- Add the Cart patch for the empty notice ([#1234580](https://example.com/i/1)) (#41)
- Change the Checkout patch to the file re-rolled for Checkout 3.2.0 (#42)
- Remove the Tax patch: Tax 1.5.1 carries the fix (#43)
```

### A product: a narrative with "Upgrading from"

Use this for a tool or application that people install and update themselves.

```markdown
## What changed since 2.0.6

Checkout keeps the cart when a customer signs in, and the order summary is faster.

### Upgrading from 2.0.6

No configuration change. Run the updater as usual.

### Added

- **Order notes:** customers can add a note at checkout (#120, #121).

### Changed

- **Faster summary:** the order summary loads in one request, not four (#122, #123).

### Fixed

- **Cart on sign-in:** signing in during checkout keeps the cart (#124, #125).

Install or update: `npm install -g @acme/shopdemo@2.0.7`.
```

### A distribution: five sections, install block and tests footer

Use this for a distribution or a large product made of many packages.

````markdown
### Highlighted important changes since 3.0.4

- task: #1234590 Update Drupal core from 11.4.13 to 11.4.14 (SA-CORE-YYYY-NNN)

### Added

- feat: #1234591 Add the ShopDemo Wishlist module

### Changed

- task: #1234592 Change the default checkout flow to a single page

### Updates

- task: #1234593 Update ShopDemo Cart from 2.0.6 to 2.0.7

### Fixes

- fix: #1234594 Fix the missing product image on the teaser view mode

### Install

```bash
composer create-project acme/shopdemo-project:~3.0.0 PROJECT_DIR_NAME
```

- Updating ShopDemo 3.0.4 to 3.0.5
- Updated Change log file
- Automated Functional Testing: https://example.com/acme/shopdemo/actions/runs/1
- Gherkin features: https://example.com/acme/shopdemo/tree/3.0.5/tests/features
````

## The Plan issue

Use this to open a release, as Chapter 5, The Plan Issue, describes. It holds the snippet, the order and the Checkpoints in one place.

### On GitHub

```markdown
Title: Plan: Release ShopDemo 2.0.7

### Release notes snippet

- fix: #124 Keep the cart when a customer signs in during checkout
- feat: #120 Add order notes at checkout

### Order

1. acme/shopdemo-cart 2.0.7
2. acme/shopdemo 2.0.7
3. acme/shopdemo-project 2.0.7

### Held

- #126 Wishlist sharing: waits for the privacy review.

### Checkpoints

(the task-list Checkpoints from this chapter)
```

### On GitLab

The same body works in a GitLab issue. Add the quick actions at the end, so the issue is labelled and scheduled on creation:

```markdown
/label ~"type::release" ~"state::planned"
/milestone %"2.0.7"
/assign @editor1
```

## Pre-release checklist

Use this the day before the tag; Chapter 7, Pre-Release: The Gates Before the Tag, explains each line.

```markdown
- [ ] Every PR in the snippet is merged; nothing merged after the snippet is missing.
- [ ] Dependency ranges and lock files are regenerated and committed.
- [ ] The full pipeline is green on the exact commit to be tagged (per job, not badge).
- [ ] The pipeline is a new run, not a re-run of one failed job.
- [ ] Upgrade path tested from the previous release on a copy of real data.
- [ ] Fresh install tested from the documented command.
- [ ] CHANGELOG.md has the new version and date; [Unreleased] is empty.
- [ ] Release notes drafted, with the known issues and anything held.
- [ ] Support table updated if a line changes status.
- [ ] Advisories in dependencies named and linked in "Highlighted".
```

## Release-day runbook

Use this on the day, in order, as Chapter 8, The Release: Tag, Package, Publish, describes.

```bash
# 1. Confirm the branch head is the reviewed commit and its pipeline is green.
git fetch origin && git switch 2.0.x && git pull --ff-only
gh run list --branch 2.0.x --limit 1 --json conclusion,headSha

# 2. Annotated tag on that commit; never move a tag once pushed.
git tag -a 2.0.7 -m "Release ShopDemo 2.0.7"
git push origin 2.0.7

# 3. Wait for the tag pipeline, then create the release with the notes.
gh release create 2.0.7 --title 2.0.7 --notes-file notes-2.0.7.md --verify-tag

# 4. Verify packaging at the registry metadata, not at the web page.
curl -s https://repo.packagist.org/p2/acme/shopdemo.json | grep -c '"version":"2.0.7"'
```

For npm packages, publish one package at a time, and only after the one before it answers:

```bash
npm publish --access public
until npm view @acme/shopdemo-cart@2.0.7 version; do sleep 30; done
```

## Post-release checklist

Use this right after publishing, as Chapter 9, Post-Release and Back to DEV, describes.

```markdown
- [ ] Release page and registry show the new version; the archive downloads.
- [ ] Mirrors synced (branch and tags).
- [ ] Every issue in the snippet gets the Released comment and is closed.
- [ ] Labels: the version label and state::fixed on each issue.
- [ ] Back to DEV committed on the branch.
- [ ] CHANGELOG roll-forward PR opened if the changelog lives in a PR.
- [ ] Short post for people published (blog, list or chat), linking the notes.
- [ ] Held items and the release order recorded in the Plan issue.
```

The comment on each issue, one line with the link:

```markdown
✅ Released [shopdemo-2.0.7](https://www.example.com/acme/shopdemo/releases/2.0.7)
```

## The Back to DEV commit

Use this after each release of a branch that pins exact versions on its tag, to return the branch to development constraints.

```text
task: #1234600 Back to DEV

- Return the acme/* requirements from 2.0.7 to ~2.0.0.
- Remove composer.lock and patches.lock.json from the branch; the 2.0.7 tag keeps
  them.

By: editor1
```

Many repositories, mine among them, still carry this as `chore: #1234600 Back to DEV`. `chore` is the Conventional Commits word; on drupal.org, `task` replaces it.

## The Checkpoints

Use these at the end of every issue and every MR or PR; Chapter 15, Checkpoints, explains each line. They come in two forms. The drupal.org issue summary has fifteen lines, and lines 9 and 10 are never ticked by an AI agent. The task-list form for merge requests, pull requests and GitHub issues has nineteen lines, and lines 13 and 14 are never ticked by an AI agent.

### drupal.org form

Use this inside the "Remaining tasks" of a drupal.org issue summary, marking each line ✅ done, ❌ not yet, or ➖ not applicable.

```text
✅ File an issue
✅ Addition/Change/Update/Fix
✅ Testing to ensure no regression
✅ Automated unit/functional testing coverage
✅ Developer Documentation support
➖ User Guide Documentation support
➖ UX/UI designer responsibilities
➖ Accessibility and Readability
❌ Reviewed by a human
❌ Code review by maintainers
❌ Full testing and approval
❌ Credit contributors
❌ Review with the product owner
❌ Update Release Notes
❌ Release
```

### Task-list form

Use this as the last section of a merge request, a pull request or a GitHub issue body. A line that does not apply is struck through, because a task list has no ➖.

```markdown
### Checkpoints:
- [x] File an issue
- [x] Addition/Change/Update/Fix
- [x] Testing to ensure no regression
- [x] Automated unit testing coverage
- [ ] ~Automated functional testing coverage~
- [ ] UX/UI designer responsibilities
- [ ] Readability
- [ ] Accessibility
- [ ] Performance
- [ ] Security
- [x] Developer Documentation
- [ ] User Guide Documentation
- [ ] Reviewed by human
- [ ] Code review by maintainers
- [ ] Full testing and approval
- [ ] Credit contributors
- [ ] Review with the product owner
- [ ] Release notes snippet
- [ ] Release
```

## Issue forms and templates

Use these so every issue arrives in the same shape, as Chapter 14, The Issue Body and Its Templates, describes.

### GitHub issue form

Save it as `.github/ISSUE_TEMPLATE/fix.yml`; copy it for `feat`, `task` and `docs` with a different title prefix and label. The Webship repositories ship a simpler Markdown file instead, `.github/ISSUE_TEMPLATE/default.md`: the same three sections, then the task-list Checkpoints.

```yaml
name: Fix
description: Report something that does not work as documented.
title: "fix: "
labels: ["type::fix"]
body:
  - type: textarea
    id: problem
    attributes:
      label: Problem/Motivation
      description: What happens, and what should happen instead.
    validations:
      required: true
  - type: textarea
    id: steps
    attributes:
      label: Steps to reproduce
      value: |
        1.
        2.
        3.
    validations:
      required: true
  - type: textarea
    id: resolution
    attributes:
      label: Proposed resolution
  - type: input
    id: version
    attributes:
      label: Version
      placeholder: "2.0.6"
    validations:
      required: true
```

### GitLab issue template

Save it as `.gitlab/issue_templates/fix.md`; GitLab offers it in the description template list. The `fix` template is the only one with a Steps to reproduce block. The `update`, `addition` and `change` templates differ only in the second Checkpoint: "Update for used third party components", "Addition for a new supported feature" and "Change to current code or configurations".

````markdown
### Problem/Motivation

#### Steps to reproduce
```
  Given 
   When 
   Then 
```

### Proposed resolution


### Checkpoints
- [x] File an issue
- [ ] Fix bugs in code
- [ ] Testing to ensure no regression
- [ ] Automated unit testing coverage
- [ ] Automated functional testing coverage
- [ ] UX/UI designer responsibilities
- [ ] Readability
- [ ] Accessibility
- [ ] Performance
- [ ] Security
- [ ] Documentation
- [ ] Reviewed by human
- [ ] Code review by maintainers
- [ ] Full testing and approval
- [ ] Credit contributors
- [ ] Review with the product owner
- [ ] Release Notes
- [ ] Release


### API changes


### Data model changes


### Release notes snippet

/label ~"type::fix"
````

The last line is a GitLab quick action, my own addition: it labels the issue on creation.

Appendix D holds these, and the rest of the templates, as repository files.

## Commit messages by ecosystem

Use these as models for the one standard of Chapter 16, Commit Messages, `type: #issue Summary`, in your language. Where a project requires its own convention (the PHP `GH-` prefix, the Python `gh-` prefix, Go's package prefix, the kernel's subsystem prefix), that convention applies.

### PHP and Composer

```text
fix: #1234610 Keep the cart when a customer signs in during checkout

The session migration dropped the cart ID. Copy it before regenerating the session.

By: Jane Doe
Reported-by: John Doe <user@example.com>
```

### Python

```text
feat: #128 Add a --dry-run flag to the import command

Tested-by: editor1 <user@example.com>
```

### JavaScript and npm

```text
task: #131 Update @playwright/test from 1.57.0 to 1.58.0

Regenerate package-lock.json with npm install on Node.js 24.
```

### Java and Maven

```text
perf: #134 Cache the tax table per order instead of per line

Reviewed-by: John Doe <user@example.com>
```

### Go

```text
fix: #137 Return 404 for orders that belong to another customer

Fixes #137
```

### Rust and Cargo

```text
refactor: #140 Split the price module into money and rounding

No behaviour change; cargo test passes unchanged.
```

### C, C++ and CMake

```text
ci: #143 Build with -Werror on the release preset

Co-authored-by: Jane Doe <user@example.com>
```

### With AI assistance

`AI-Generated: Yes` goes in the commit and the MR or PR, never in the release note:

```text
test: #146 Add a functional test for order notes

By: editor1
AI-Generated: Yes
```

## CHANGELOG.md

Use this as the record of every release, in the Keep a Changelog format. Chapter 6 explains why the record and the post for people are two different things.

```markdown
# Changelog

All notable changes to this project are documented in this file.
The format follows Keep a Changelog 1.1.0, and the project uses Semantic Versioning.

## [Unreleased]

## [2.0.7] - 2026-12-16

### Added

- Order notes at checkout (#120).

### Fixed

- Signing in during checkout keeps the cart (#124).

### Security

- Update the payment client for GHSA-xxxx-xxxx-xxxx (#127).

## [2.0.6] - 2026-12-01

### Changed

- The order summary loads in one request (#122).

[Unreleased]: https://www.example.com/acme/shopdemo/compare/2.0.7...HEAD
[2.0.7]: https://www.example.com/acme/shopdemo/compare/2.0.6...2.0.7
[2.0.6]: https://www.example.com/acme/shopdemo/compare/2.0.5...2.0.6
```

## SECURITY.md

Use this in every repository that ships releases. The full version, with the advisory template, is in Chapter 24, Security Releases.

```markdown
# Security Policy

## Supported versions

| Line  | Status        | Security fixes until |
| ----- | ------------- | -------------------- |
| 2.0.x | Active        | 2027-12-31           |
| 1.0.x | Security only | 2026-12-31           |

## Reporting a vulnerability

Use "Report a vulnerability" on the Security tab, or email security@example.com.
Never open a public issue. We acknowledge within 3 working days, agree a
disclosure date, and credit the reporter in the advisory unless asked not to.
```

## RELEASES.md

Use this to publish your release process, in the shape the CNCF asks graduating projects for: release expectations, tagging, and artefacts.

```markdown
# Releases

## Release expectations

- A minor release every month, on the second Tuesday. Patch releases when needed.
- Security fixes ship in a patch release of every supported line on the same day.
- Supported lines and their end dates: see SECURITY.md.
- A release is never delayed for a feature; a late feature waits for the next one.

## Tagging

- Tags follow Semantic Versioning: 2.0.7, 2.1.0-rc1.
- Pre-release tags (alpha, beta, rc) are marked as pre-releases and never "Latest".
- Security releases say "This is a security release." in the first line.
- Tags are annotated and never moved. A fix is a new tag.

## Artefacts

- Source archive and the Composer package on Packagist.
- The npm package @acme/shopdemo.
- Release notes on the GitHub release; the record in CHANGELOG.md.

## Process

1. Plan issue: "Plan: Release ShopDemo <version>".
2. Pre-release checklist, then the tag on a green commit.
3. Release, post-release checklist, Back to DEV.
```

## A GitHub Actions release workflow

Use this so a tag produces a release only when the tests pass on the tagged commit.

```yaml
name: Release

on:
  push:
    tags: ["[0-9]+.[0-9]+.[0-9]+*"]

permissions:
  contents: write

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm test

  release:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - name: Check the tag is in CHANGELOG.md
        run: grep -q "^## \[${GITHUB_REF_NAME}\]" CHANGELOG.md
      - name: Create the release from the notes file
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          gh release create "$GITHUB_REF_NAME" --title "$GITHUB_REF_NAME" \
            --notes-file "notes/${GITHUB_REF_NAME}.md" --verify-tag
```

## A GitLab CI release job

Use this for the same gate on GitLab: the release job runs only for tags and only after the test stage passes.

```yaml
stages: [test, release]

test:
  stage: test
  image: node:24
  script:
    - npm ci
    - npm test

release:
  stage: release
  image: registry.gitlab.com/gitlab-org/cli:latest
  needs: [test]
  rules:
    - if: $CI_COMMIT_TAG =~ /^\d+\.\d+\.\d+/
  script:
    - grep -q "^## \[$CI_COMMIT_TAG\]" CHANGELOG.md
    - echo "Releasing $CI_COMMIT_TAG"
  release:
    tag_name: $CI_COMMIT_TAG
    name: $CI_COMMIT_TAG
    description: ./notes/$CI_COMMIT_TAG.md
```

## .github/release.yml

Use this when GitHub drafts the notes, so the draft comes grouped and without the noise.

```yaml
changelog:
  exclude:
    labels:
      - ignore-for-release
    authors:
      - dependabot
  categories:
    - title: Added
      labels: ["type::feat"]
    - title: Fixed
      labels: ["type::fix"]
    - title: Security
      labels: ["security"]
    - title: Changed
      labels: ["*"]
```

A generated draft is a starting point. Edit it into one of the five shapes before publishing.

## A commitlint config

Use this to enforce the one standard on every commit and every PR title, with `task` in place of `chore` and an issue reference required.

```js
// commitlint.config.mjs
export default {
  extends: ["@commitlint/config-conventional"],
  parserPreset: {
    parserOpts: {
      headerPattern: /^(\w+): (#\d+ .+)$/,
      headerCorrespondence: ["type", "subject"],
    },
  },
  rules: {
    "type-enum": [2, "always",
      ["fix", "feat", "ci", "docs", "perf", "refactor", "test", "task", "revert"]],
    "subject-case": [0],
    "header-max-length": [2, "always", 100],
    "body-max-line-length": [1, "always", 90],
  },
};
```

In a repository whose history uses the alias, add `"chore"` to the list; the release-note tooling treats it as `task`.

Chapters 28 to 31 set out the methods behind these templates. Appendix D holds them, with the release templates, as files.

## Chapter Summary

- A release, even of a book, is the same walk: commits with a clear subject, gates in order (text against code, page layout, validator), an annotated tag, and assets with a note that states evidence instead of adjectives.
- Release notes come in five shapes: one bullet, Added/Changed/Fixed, a bare patch list, a product narrative with "Upgrading from", and the five-section distribution note with its install block and tests footer.
- The Plan issue, the pre-release checklist, the release-day runbook and the post-release checklist turn a release into a repeatable procedure; the Back to DEV commit closes the loop.
- The Checkpoints have two forms: fifteen drupal.org lines marked ✅/❌/➖, with lines 9 and 10 for humans only, and nineteen task-list lines for merge requests, pull requests and GitHub issues, with lines 13 and 14 for humans only.
- Issue forms, commit examples in seven ecosystems, CHANGELOG.md, SECURITY.md and RELEASES.md make the standard visible in the repository itself.
- A release workflow that gates the tag on green tests, a `.github/release.yml` and a commitlint config let the tools enforce what the checklists ask.

## Further reading

- Automated Functional Testing Recipes 1.1.2: the release in the case study. https://github.com/webship/automated-functional-testing-recipes/releases/tag/1.1.2
- Webship Workspace v1.0.29: the product-narrative shape. https://github.com/webship/workspace/releases/tag/v1.0.29
- webship/patches 12.0.17: the bare-list shape. https://github.com/webship/patches/releases/tag/12.0.17
- Web Config 11.0.2: a one-bullet component release. https://www.drupal.org/project/webconfig/releases/11.0.2
- Keep a Changelog 1.1.0. https://keepachangelog.com/en/1.1.0/
- Semantic Versioning 2.0.0. https://semver.org/
- Conventional Commits 1.0.0. https://www.conventionalcommits.org/en/v1.0.0/
- Drupal's commit message format (November 2025). https://www.drupal.org/node/3586390
- commitlint. https://commitlint.js.org/
- GitHub: automatically generated release notes and release.yml. https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes
- GitHub: commits with multiple authors (Co-authored-by). https://docs.github.com/en/pull-requests/how-tos/commit-changes/creating-a-commit-with-multiple-authors
- GitHub: adding a security policy. https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/add-security-policy
- GitLab changelog trailers. https://docs.gitlab.com/user/project/changelogs/
- Git SubmittingPatches: trailers. https://git-scm.com/docs/SubmittingPatches
- CNCF graduation application: the RELEASES.md requirement. https://github.com/cncf/toc/blob/main/.github/ISSUE_TEMPLATE/template-graduation-application.md
- Envoy RELEASES.md. https://github.com/envoyproxy/envoy/blob/main/RELEASES.md
- Prometheus RELEASE.md. https://github.com/prometheus/prometheus/blob/main/RELEASE.md
- Kubernetes release notes in PRs. https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md
- PHP CONTRIBUTING: commit messages. https://github.com/php/php-src/blob/master/CONTRIBUTING.md
- Python devguide: pull request lifecycle. https://devguide.python.org/getting-started/pull-request-lifecycle/
- OpenJDK developers' guide: commit messages and Reviewed-by. https://openjdk.org/guide/
- Go: contribution guide and commit messages. https://go.dev/doc/contribute
- Rust forge: release notes. https://forge.rust-lang.org/release/release-notes.html
- Linux kernel: submitting patches. https://www.kernel.org/doc/html/latest/process/submitting-patches.html
- CMake maintainer guide. https://github.com/Kitware/CMake/blob/master/Help/dev/maint.rst
- curl release procedure. https://github.com/curl/curl/blob/master/docs/RELEASE-PROCEDURE.md
- systemd release steps. https://systemd.io/RELEASE/
- PEP 101: doing Python releases. https://peps.python.org/pep-0101/
- SQLite release checklist. https://sqlite.org/src/ext/checklist/index
- Debian release checklist. https://wiki.debian.org/Teams/ReleaseTeam/ReleaseCheckList/TrixieCheckList
- Standard for Public Code: version control. https://standard.publiccode.net/criteria/maintain-version-control.html
- The GDS Way: working with git. https://gds-way.digital.cabinet-office.gov.uk/standards/source-code/working-with-git.html
