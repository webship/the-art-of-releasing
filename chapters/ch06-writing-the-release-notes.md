# Chapter 6: Writing the Release Notes

---

A release note has one job: to let a reader decide what to do about this version, and then do it. Install it, update to it, wait for the next one, or read further. Everything in the note serves that decision, or it goes.

This chapter is the craft of the note itself. It starts with the five sections I have used since 2017, and why "Updates" is a section of its own. Then it gives the other forms: Added, Changed and Fixed for templates; the bare list for patch packages; the narrative with "Upgrading from" for the Workspace and webship-js; one bullet for a component. Then the parts around the list: the install block, "Who is this release for?", "At a glance", the footer that links the tests, the credits. Beside each part stands what other projects do: Keep a Changelog, Kubernetes, PostgreSQL, GCC, Redis, curl, Go and Terraform. The chapter ends with worked notes for a PHP package, a Python package, a Rust crate, an npm package, a Go module and a Java library.

---

## The reader decides

Drupal's guidance for core release notes puts the job in one sentence: each snippet should "explain what changed, who is affected, and what (if anything) the affected users need to do as a result." Keep a Changelog puts it in five words: "Changelogs are _for humans_, not machines."

Three readers come to a note, and each reads a different part:

| Reader | Reads | Needs |
|---|---|---|
| The person deciding whether to update | The top | Urgency, audience, what breaks |
| The person doing the update | "Upgrading from", the install block | Steps, or "Nothing to do." |
| The person tracing a change | The bullets | Issue number, type, who |

So the note is written top down: the decision first, the steps next, the record last. Chapter 2, The Reader of a Release Note, describes these readers at length.

## The five sections

Since 8.x-4.05 (2017-07-09), every major note of the distribution I release has the same five headings, each ending "since \<previous>":

```markdown
### Highlighted important changes since <previous>:
### Added since <previous>:
### Changed since <previous>:
### Updates since <previous>:
### Fixes since <previous>:
```

Each heading has a fixed meaning:

| Section | Holds | Typical commit type |
|---|---|---|
| Highlighted | The one to three changes every reader must see | any |
| Added | New features, new tests, new CI | `feat`, `test`, `ci` |
| Changed | Behaviour and configuration changes, patches added or removed | `refactor`, `perf`, `task` |
| Updates | Version bumps of core and dependencies | `task` |
| Fixes | Bug fixes | `fix` |

"Since \<previous>" is a link to the previous release node. A reader who skipped three releases walks back three links.

### Why "Updates" is its own section

In a distribution, dependency movement is most of the work. A typical patch release of a Drupal distribution moves core, a dozen contributed modules, some JavaScript libraries and the patches that sit on top of them. If those lines go under "Changed", they bury the two behaviour changes a site builder must know. If they go nowhere, the site builder cannot tell why a module's behaviour shifted after the update.

So every bump is a named line, in a fixed grammar:

```text
Updated **Password Policy** module from ~3.0 to ~4.0 and removed committed patches
Updated **OpenAPI for JSON:API** module from `3.0.2` to `3.0.4` and kept needed patches
```

The name is bold, the versions are code, and the "from A to B" makes the size of the move visible. The tail does the patch bookkeeping. "Removed committed patches" tells a reader with local copies of those patches to remove them. "Kept needed patches" tells them nothing upstream changed for their patches.

Security advisories ride in the same line. When a dependency had an advisory, the advisory is named in the bump and linked:

```text
Updated [Custom Permissions] module from 8.1.0 to 8.1.1, as [Custom Permissions
module had a - Moderately critical - Access bypass - SA-CONTRIB-2017-083]
```

And when the update matters to everyone, the line moves up into "Highlighted". 21 notes of the distribution carry advisory lines this way.

Other projects make the same split in their own words. Docker Desktop's release notes have a section called "Updates" beside "Bug fixes and enhancements". Cypress has "Dependency Updates". npm's generated notes have "Dependencies". Keep a Changelog has no such section, and projects that follow it put bumps under "Changed" or leave them out. Where dependencies are most of the work, a section of their own keeps the rest readable.

### When there are only two changes

The skeleton is a tool, not a rule. In November 2026 the patch releases of three lines had one to three changes each, and the notes dropped the headings:

```text
fix: #3641667 <Distribution> cannot install on Drupal 11.5: core reads the profile
recipes key as a flat list; the browser installer keeps its session token after the
account step.
```

Four empty headings around one line would tell the reader nothing they could not see from the line.

## The form for each kind of package

Webship releases several kinds of packages, and each has a note form written into its release agent. The forms differ because their readers differ.

### One bullet for a component

A Webship component module or theme is released when one or two of its issues are done. Its note on drupal.org is a list, one bullet per shipped issue, nothing else:

```text
<type>: #<iid> <exact issue title>
```

Only `#<iid>` is a link, to the work item. There is no heading, no short description and no Plan or Back to DEV line. Chapter 4 walks through one such release, Web Config 11.0.2.

The reader of a component note is usually a maintainer of a site that uses it, who arrived from the update report. One line with a type and an issue number is what they need: is it a fix, a feature or an update, and where do I read more.

### Added, Changed, Fixed for templates

Site templates and project templates have a reader who builds a new site from them. Their notes use one plain intro sentence, then only the sections that have entries:

```markdown
Cucumber Starter 1.0.1 keeps the recipe in step with the Cucumber module release round.

### Changed

- task: #101 Require the Cucumber modules at their 1.0.1 releases

### Fixed

- fix: #102 Set the front page after the default content is imported
```

The issue numbers above are placeholders. The intro sentence is the real one from Cucumber Starter 1.0.1. The bullets are `type: #id Summary`, written in the imperative, and the sections are the three of Keep a Changelog that these packages need.

### A bare list for patch packages

The Webship patch packages, `webship/patches` and `webship/drupal-patches`, are Composer metapackages of patches. Their reader is a build that just failed, or a maintainer who wants to know which patch moved. The note is the tag as title and a list as body. Each bullet starts with Add, Change or Remove, names the patch, links the upstream issue and ends with the pull request. The rule reads: "No `### Added` / `### Fixed` headings, no summary paragraphs, no 'why this matters' prose."

The whole body of `webship/drupal-patches` 11.4.1 (2026-10-01) is one line:

```text
- fix: Remove the Drupal Core patch for #3465033 from Drupal 11.4.9 on (#14)
```

A bullet from `webship/patches` 12.0.17 (2026-11-22) shows the same form with more to say:

```text
- Remove the AI Validations Drupal 12 patch (`RequirementSeverity`): ai_validations
  1.4.1 carries the change, and the file no longer applied, which stopped
  `composer create-project drupal/webship_project:12.0.x-dev` (#84)
```

The cause and the consequence are in the bullet. The narrative behind it lives in CHANGELOG.md and the issue.

### A narrative and "Upgrading from" for the Workspace and webship-js

The Workspace core and webship-js are products people run every day. Their notes have more parts, in a fixed order:

1. `## What changed since <prev>`: one paragraph or a few bold bullets, each one sentence of outcome for a person.
2. `### Upgrading from <prev>`: what to do. Often "Nothing to do."
3. `### Added`, `### Changed`, `### Fixed`: a bold lead clause, then the detail, with `(#issue, #PR)` pairs.
4. Optionally `### Behaviour change for …`.
5. The install line, last.

From the Workspace 1.0.29 note (2026-11-21), abridged:

```markdown
## What changed since 1.0.28

Recordings of a test run when you ask for them, a test report that lists its failure
screenshots again, row menus that no longer cut a warning short, …

### Upgrading from 1.0.28

`.ddev/` did not change, so the updater restarts the app as usual.

### Fixed

- **A fresh workspace's first commands are readable.** Their code box keeps the code
  colours: 12.7 to 1, where it was 1.14 to 1 (#683, #684).

Install or update: `npm install -g @webship.co/workspace@1.0.29`, then
`webship-workspace update ~/workspace`.
```

The "Upgrading from" section of webship-js 2.0.20 (2026-11-28) is two short lines: "Nothing to do. A scenario that failed on a strict match where only one field was visible now passes." Nothing to do is a real answer, and it is the one the reader hopes for. The note says it plainly instead of leaving the reader to infer it.

When a release does change behaviour, the note gives it a heading of its own. webship-js 2.0.6 has `### Behaviour change for a11y gates`: "The impact gate is now cumulative: … Suites that gated on serious alone get stricter".

## The parts around the list

### The install block

From 2018 the distribution's notes open with the command that installs exactly this version. Today it is the DDEV sequence:

```bash
ddev config --project-type=drupal11 --docroot=web --php-version=8.4
ddev start
ddev composer create-project "<vendor>/<distribution>_project:~11"
ddev launch
```

The Workspace and webship-js notes end with their install line instead. Either way, the reader does not leave the note to find the command. DDEV's own GitHub releases do the same with an "Installation" section of per-system commands, and PHPUnit's notes end with "Learn how to install or update PHPUnit 13.5 in the documentation."

### "Who is this release for?"

Some releases are not for everyone. 9.2.0 of the distribution was an upgrade bridge, and its note said so first:

```text
<Distribution> 9.2.0 is for upgrading existing 9.1.x (Drupal ~10.6) sites to
Drupal ~11.4. It is not for starting new projects, start a new project on the
latest ~11.0.0.
```

One sentence saves a reader from installing the wrong line.

### "At a glance"

"At a glance" is five or six plain sentences of consequence, before any list. From 11.0.0: "Every first-party dependency in the profile is pinned to a released version. No `x-dev` constraint remains." From the 9.2 line: "Plan an upgrade and QA window, and regression-test the existing flows, sign-in, content authoring, media, Layout Builder, blog, webforms, SEO."

### Honest stability statements

When a stable release still depends on unstable upstream packages, the note says so and names them. The 11.0.0 note has a section on why the release still needs `minimum-stability: dev`: four upstream packages, each with its newest release and the upstream issue that asks for a stable one. Pre-releases carry the warnings: "Only for testing!" and "No Update/Upgrade path at this time yet!".

### The footer that links the tests

From 2017 to 2026 the distribution's notes ended with four headings: how to update from the previous version, the updated CHANGELOG, the automated functional testing suite, and its Gherkin features. 127 notes link the tests. The reader who wants to know what was checked before the release can open the features and read them in plain language:

```markdown
### Updating <Distribution> 10.1.4 to 10.1.5
[UPDATE.md](…)

### Updated Change log file
[CHANGELOG.md](…)

### Automated Functional Testing
[tests/README.md](…)

### Gherkin features
[tests/features/README.md](…)
```

The Webship notes carry the same evidence in another form: a pipeline badge and an "Automated Functional Testing" badge at the top, or a sentence about the testing round in the body. Chapter 11, Testing Every Part, describes what those tests are.

### Credits

People are named in the line that holds their work. The form has moved with the commit format:

| Years | Credit form |
|---|---|
| 2016 to 2017 | `Issue #N by <name>: Summary` |
| 2018 to 2024 | `Issue [#N] by [name](https://www.drupal.org/u/<name>): Summary` |
| 2025 onward | `type: #N Summary By: [name](https://www.drupal.org/u/<name>)` |

The credit of record stays where the platform keeps it, the drupal.org contribution record for drupal.org projects. The note repeats it so a reader sees it. Chapter 23, Credit Where It Is Due, compares this with Rust, curl, PostgreSQL and others.

### Never "AI-Generated" in a note

I disclose AI help in the commit and in the merge request, with one line, `AI-Generated: Yes`. I never put that line in a release note. The note describes the release for its reader. The commit and the merge request record how the change was made, for the reviewer and for history. Putting process lines in the note adds a sentence that no reader acts on. The release agents state the rule in the same words: never an "AI-Generated" line in a release note.

### Written for the reader, not copied from the pull request

The pull request and the release note are written for two different people. The pull request is for the reviewer who decides whether to merge: it carries the proof, the tables of local runs, the questions, `Closes #N`, the AI disclosure and the Checkpoints. The release note is for the user who decides whether to upgrade. It is tempting, on a busy night, to paste the first into the second. A few of the newest Webship pack releases did exactly that, and Chapter 12 shows what came out: a note of sixty lines, with sentences addressed to a reviewer and process lines no user can act on.

The cure is a short edit, not a new text:

- Keep the one line of proof the user cares about: what was tested, on which versions, with what result.
- Link the pull request for anyone who wants the rest.
- Remove every line addressed to a reviewer, a bot or a tool: `Closes #N`, "from your review", the Checkpoints, the disclosure line.
- Turn each order into the record: the issue said "Fix", the note says it under "Fixed" (Chapter 13).
- End with how to install or upgrade.

## Beside the world

The parts above have counterparts in many projects. The table names the ones most worth copying, each with what it adds.

| Project | Part | What it adds |
|---|---|---|
| Keep a Changelog | Six fixed sections, Unreleased on top | A shared vocabulary |
| Kubernetes | Past tense, "action required" | The reader's action, flagged |
| PostgreSQL | "Migration to Version N" first | What breaks, before what is new |
| GCC | "Caveats" at the top | Incompatible changes first |
| Redis | "Update urgency:" line | Triage in one line |
| curl | Counters block and full credits | Scale and every helper named |
| Go | One sentence per minor release | A whole patch release in a line |
| Terraform | A precise "NOTES:" paragraph | Even "nothing to see" is exact |

### Keep a Changelog

Keep a Changelog 1.1.0 defines six section types, `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` and `Security`, and asks to "Keep an `Unreleased` section at the top", to date each version in ISO 8601, and to keep yanked versions listed with `[YANKED]`. It names the habit to avoid: "Using commit log diffs as changelogs is a bad idea: they're full of noise." And the one rule to keep if you keep no other: "If you do nothing else, list deprecations, removals, and any breaking changes in your changelog."

The five sections of this chapter map onto it closely: Added and Fixed are the same; Changed is the same; Updates is a split of Changed; Highlighted is the editor's pick across all of them.

### Kubernetes: past tense and "action required"

Kubernetes asks authors to "Write your release notes in the past tense" and to "Keep your release notes relevant to the end user". Upgrade steps carry "action required". The guide's example: "Fixed a bug that prevents dry-run from being honored for the pod/eviction sub-resource." Each line in the compiled CHANGELOG credits its pull request, author and SIG.

Past tense or imperative is a house choice. Webship bullets use the imperative of the commit subject, because the bullet is the commit subject. What matters is to choose one and keep it.

### PostgreSQL: Migration first

Each PostgreSQL major release's notes have an Overview, then "Migration to Version N" with all the incompatibilities, then the changes, then Acknowledgments. Every item ends with the authors in parentheses. Incompatible items carry a paragraph that tells the reader what to do. From PostgreSQL 19:

```text
Change JIT to be disabled by default (Jelte Fennema-Nio)
  Previously JIT was enabled by default, and activated based on optimizer costs,
  but this costing has been determined to be unreliable. This change requires
  sites that are doing many large analytical queries to manually enable JIT.
```

### GCC: Caveats

GCC's per-series changes page opens with "Caveats", the incompatible changes, before anything new. From GCC 16: "The so-called "json" format for -fdiagnostics-format= has been removed in this release. Users seeking machine-readable diagnostics from GCC should use SARIF." The removal and its replacement are in the same breath.

### Redis: Update urgency

Every Redis release note opens with an urgency level, such as LOW, MODERATE, HIGH, CRITICAL or SECURITY:

```text
Update urgency: `SECURITY`: There are security fixes in the release.
```

An operator with forty services can triage from that one line. It is the most compact form of "Who is this release for?".

### curl: counters and credits

curl's RELEASE-NOTES has a fixed shape: a counters block, the changes, the bugfixes, a full credits list under "This release would not have looked like this without help…", and numbered references. The counters for 8.24.0 include "Public curl releases: 277" and "Contributors: 3948". Every reporter and helper is named, bots included.

### Go: the Release History sentence

Go's Release History gives each minor release one sentence that separates security fixes from bug fixes and links the milestone:

```text
go1.27.5 (released 2026-12-08) includes security fixes to the encoding/json,
encoding/json/v2, mime, mime/multipart, and net/http packages, as well as bug fixes
to cgo, the go command, the compiler, …
```

It is the shortest complete note in this chapter: what kind, which areas, and where to read more.

### Terraform: a precise "nothing to see"

Terraform 1.17.3 had nothing a user would notice. Its note still says exactly what changed: "This patch release contains dependency bumps ([#39564]) and upgrades the version of Go used to build the Terraform binary to Go 1.26.11 ([#39540])." That is the opposite of "Bug fixes and performance improvements", the phrase a whole site exists to collect from app stores. A release with nothing to see still has something to say, and the precise sentence costs no more than the empty one.

## From commit type to section

When the commit subjects are typed, the sorting is mostly mechanical. This is the mapping I use, with the Keep a Changelog section beside it:

| Commit type | Webship section | Keep a Changelog |
|---|---|---|
| `feat` | Added | Added |
| `fix` | Fixes | Fixed |
| `task` (dependency bump) | Updates | Changed |
| `task` (other), `refactor`, `perf` | Changed | Changed |
| `test`, `ci` | Added, when a reader cares | hidden |
| `docs` | Added or Changed, when user-facing | hidden |
| `revert` | Changed | Removed or Changed |

The mapping drafts the note. A person finishes it: picks the Highlighted lines, rewrites a bullet that only makes sense to the author, and drops the lines no reader needs.

## Worked examples in several ecosystems

The examples below use generic names. Each follows the same rules: the decision first, the steps next, the record last; one sentence per bullet; issue numbers on every line; names where people helped.

### A PHP package on Packagist

```markdown
## 2.4.0 - 2026-12-09

ShopDemo 2.4.0 adds a CSV export to the order list. It is a safe update from 2.3.x.

### Upgrading from 2.3.2

Nothing to do. Run `composer update acme/shopdemo` and clear the cache.

### Added
- feat: #123 Add a CSV export to the order list. By: Jane Doe

### Updates
- task: #125 Update acme/payments from 2.3.1 to 2.4.0 and remove the committed patch

### Fixed
- fix: #124 Keep the cart when a session token is renewed. Reported by: John Doe

Install: `composer require acme/shopdemo:^2.4`
```

### A Python package on PyPI

Python projects often gather fragments with towncrier. The rendered note:

```markdown
## shopdemo 2.4.0 (2026-12-09)

Who is this release for: everyone on 2.3. Python 3.10 is no longer supported.

### Removed
- Drop support for Python 3.10, which reached end of life. (#130)

### Features
- Add `Order.to_csv()` to export an order list. Contributed by Jane Doe. (#123)

### Bugfixes
- Keep the cart when a session token is renewed. Reported by John Doe. (#124)

Install: `pip install --upgrade shopdemo==2.4.0`
```

### A Rust crate on crates.io

Rust crates follow the Rust habit of naming breaking changes under a fixed heading.

```markdown
## shopdemo 0.9.0 (2026-12-09)

### Compatibility notes
- `Cart::total()` now returns `Money` instead of `f64`. Replace `cart.total()`
  with `cart.total().as_f64()` where a float is still needed. (#140)

### Added
- `Order::to_csv()` behind the `csv` feature. (#123, thanks Jane Doe)

### Fixed
- A renewed session no longer empties the cart. (#124)

Update: `cargo update -p shopdemo`, then build with `--features csv` if you want it.
```

### An npm package

Changesets or release-please can draft it. The person finishes it.

```markdown
## @acme/shopdemo 2.4.0

### Upgrading from 2.3.2

Nothing to do. Node.js 24 or later, as before.

### Minor changes
- **CSV export:** `exportOrders({ format: "csv" })` writes the order list as CSV
  (#123, by @janedoe).

### Patch changes
- **Cart kept on token renewal:** the cart no longer empties when the session
  token is renewed (#124, reported by @johndoe).

Install: `npm install @acme/shopdemo@2.4.0`
```

### A Go module

Go modules have no central notes page, so the GitHub release carries the note. A patch release can follow Go's own one-sentence form.

```markdown
## v1.8.3

v1.8.3 includes a security fix to the `session` package and bug fixes to the
`cart` package. Update: `go get example.com/shopdemo@v1.8.3`.

### Security
- session: reject a renewed token whose signature does not match (#150,
  reported by Jane Doe). Update urgency: HIGH.

### Fixed
- cart: keep the items when a session token is renewed (#124)
```

### A Java library on Maven Central

```markdown
## ShopDemo 3.2.0 (2026-12-09)

ShopDemo 3.2.0 is for every 3.x user. It needs Java 21 or later.

### Caveats
- `OrderService.export(String)` is deprecated; use `export(ExportFormat)`.
  It will be removed in 4.0.0. (#160)

### Added
- CSV export with `ExportFormat.CSV` (#123). Jane Doe

### Fixed
- The cart is kept when a session token is renewed (#124). John Doe
```

```xml
<dependency>
  <groupId>com.example</groupId>
  <artifactId>shopdemo</artifactId>
  <version>3.2.0</version>
</dependency>
```

## A checklist for the note

Before I publish a note, I read it against these questions:

1. Can a reader decide from the first three lines whether to update?
2. If the release is not for everyone, does the note say who it is for?
3. Is there an "Upgrading from" answer, even if it is "Nothing to do."?
4. Is every breaking or behaviour change under a heading of its own, near the top?
5. Does every bullet carry a type and an issue number, in the words of the issue title?
6. Is every dependency bump a named "from A to B" line, with its advisory if it had one?
7. Is the install or update command in the note?
8. Are the people who helped named on their lines?
9. Are the tests linked, or the testing described?
10. Is there no bookkeeping line, no "bug fixes and performance improvements", and no "AI-Generated" line?

Chapter 31 covers the changelog that stands beside the note: who reads which, one file per branch, and a draft generated from git history.

## Chapter Summary

- A release note lets a reader decide and act: the decision first, the steps next, the record last.
- The five sections, Highlighted, Added, Changed, Updates and Fixes, have held since 2017. "Updates" is its own section because in a distribution dependency movement is most of the work, and each bump is a named "from A to B" line with its patch bookkeeping and advisory.
- Each package type has its own form: one bullet for components, Added/Changed/Fixed for templates, a bare verb-first list for patches, a narrative with "Upgrading from" for the Workspace and webship-js.
- The install block, "Who is this release for?", "At a glance", honest stability statements, the footer that links the tests, and inline credits are parts a reader uses.
- "AI-Generated: Yes" goes in commits and merge requests, never in a release note.
- Keep a Changelog, Kubernetes, PostgreSQL, GCC, Redis, curl, Go and Terraform each show one part done well; the worked examples above apply them in PHP, Python, Rust, npm, Go and Java.

## Further reading

- Keep a Changelog 1.1.0: the shared section vocabulary. https://keepachangelog.com/en/1.1.0/
- Semantic Versioning 2.0.0. https://semver.org/
- Drupal: writing release notes for core releases. https://www.drupal.org/node/3306655
- Kubernetes: the contributor guide to release notes. https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md
- PostgreSQL 19 release notes. https://www.postgresql.org/docs/19/release-19.html
- GCC 16 changes, with Caveats first. https://gcc.gnu.org/gcc-16/changes.html
- Redis releases, each with its update urgency. https://github.com/redis/redis/releases
- curl: the changes page. https://curl.se/changes.html
- Go: the Release History. https://go.dev/doc/devel/release
- Terraform 1.17.3: a precise note for a dependency release. https://github.com/hashicorp/terraform/releases/tag/v1.17.3
- Docker Desktop release notes: a section called Updates. https://docs.docker.com/desktop/release-notes/
- Cypress changelog: a Dependency Updates section. https://docs.cypress.io/app/references/changelog
- PHPUnit 13.5.2: Keep a Changelog sections with an install footer. https://github.com/sebastianbergmann/phpunit/releases/tag/13.5.2
- DDEV v1.25.6: an Installation section in the release. https://github.com/ddev/ddev/releases/tag/v1.25.6
- Webship Workspace 1.0.29. https://github.com/webship/workspace/releases/tag/v1.0.29
- webship-js 2.0.6: a "Behaviour change" section. https://github.com/webship/webship-js/releases/tag/2.0.6
- webship/patches 12.0.17. https://github.com/webship/patches/releases/tag/12.0.17
- webship/drupal-patches 11.4.1. https://github.com/webship/drupal-patches/releases/tag/11.4.1
- Bad release notes: the "bug fixes and performance improvements" anti-pattern. https://mjtsai.com/blog/2019/03/12/bad-release-notes
