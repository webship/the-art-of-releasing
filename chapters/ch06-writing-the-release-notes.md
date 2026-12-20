# Chapter 6: Writing the Release Notes

---

A site owner opens the ShopDemo 2.4.0 note on her phone between two meetings. She has two minutes. She needs to know whether to update tonight, whether anything will break, and what to type. The first screen shows a heading, "Changes", and thirty bullets in commit order. She closes the tab and decides to wait. The release was safe and the update was one command, but the note never said so.

A release note has one job: to let a reader decide what to do about this version, and then do it. Every line serves that decision, or it goes.

This chapter starts with the five-section note, and why "Updates" has a section of its own. Then it gives the form for each kind of package, and the parts around the list. It ends with worked notes in PHP, Python, Rust, npm, Go and Java.

---

## Decision first, record last

Drupal's guidance for core release notes puts the job in one sentence: each snippet should "explain what changed, who is affected, and what (if anything) the affected users need to do as a result."

Three readers come to a note, and each reads a different part:

| Reader | Reads | Needs |
|---|---|---|
| The person deciding whether to update | The top | Urgency, audience, what breaks |
| The person doing the update | "Upgrading from", the install block | Steps, or "Nothing to do." |
| The person tracing a change | The bullets | Issue number, type, who |

So write the note top down: the decision first, the steps next, the record last. Chapter 2 describes these readers in full.

## The five sections

A large Drupal distribution has used the same five headings in every major note for years, each ending "since \<previous>":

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

Make "since \<previous>" a link to the previous release. A reader who skipped three releases walks back three links.

### Why "Updates" gets its own section

In a distribution, dependency movement is most of the work. A typical patch release moves core, a dozen modules, some JavaScript libraries and the patches on top of them. Under "Changed", those lines bury the two behaviour changes a site builder must know. Left out, they leave the site builder unable to tell why a module behaves differently.

So make every bump a named line, in a fixed grammar:

```text
Updated **Password Policy** module from ~3.0 to ~4.0 and removed committed patches
Updated **OpenAPI for JSON:API** module from `3.0.2` to `3.0.4` and kept needed patches
```

The name is bold, the versions are code, and "from A to B" shows the size of the move. The tail does the patch bookkeeping. "Removed committed patches" tells a reader with local copies to remove them. "Kept needed patches" tells them nothing changed for their patches.

When a dependency had a security advisory, the bump names and links it. When the update matters to everyone, the line moves up into "Highlighted".

Other projects make the same split. Docker Desktop's notes have a section called "Updates". Cypress has "Dependency Updates". Where dependencies are most of the work, a section of their own keeps the rest readable.

### When there are only two changes

The skeleton is a tool, not a rule. A patch release with one change needs one line, not four empty headings around it:

```text
fix: #3641667 <Distribution> cannot install on Drupal 11.5: core reads the profile
recipes key as a flat list; the browser installer keeps its session token after the
account step.
```

## A form for each kind of package

Different packages have different readers. Give each kind its own note form, and write it into its release checklist.

### One bullet for a small module

A small module or theme is often released when one or two of its issues are done. Its note is a list, one bullet per shipped issue, nothing else:

```text
<type>: #<iid> <exact issue title>
```

Link only the issue number. The reader usually arrived from an update report. One line with a type and an issue number tells them what kind of change it is, and where to read more.

### Added, Changed, Fixed for templates

A site template or project template has a reader who builds a new site from it. Open with one plain sentence, then only the sections that have entries:

```markdown
ShopDemo Starter 1.0.1 keeps the recipe in step with the ShopDemo 2.4 release.

### Changed

- task: #101 Require the ShopDemo modules at their 2.4.0 releases

### Fixed

- fix: #102 Set the front page after the default content is imported
```

### A bare list for patch packages

A Composer package of patches has a reader whose build just failed, or who wants to know which patch moved. The note is the tag as title and a list as body. Each bullet starts with Add, Change or Remove, names the patch, links the upstream issue and ends with the pull request. No headings, no summary, no "why this matters". The whole body of webship/drupal-patches 11.4.1 is one line:

```text
- fix: Remove the Drupal Core patch for #3465033 from Drupal 11.4.9 on (#14)
```

The narrative behind it lives in the changelog and the issue.

### A narrative for tools people run every day

A tool or application people use daily needs more parts, in a fixed order:

1. `## What changed since <prev>`: one paragraph or a few bold bullets, each one sentence of outcome.
2. `### Upgrading from <prev>`: what to do. Often "Nothing to do."
3. `### Added`, `### Changed`, `### Fixed`: a bold lead clause, then the detail, with `(#issue, #PR)` pairs.
4. Optionally, `### Behaviour change for …`.
5. The install line, last.

```markdown
## What changed since 2.3.2

A CSV export on the order list, and a cart that survives a renewed session.

### Upgrading from 2.3.2

Nothing to do.

### Fixed

- **The cart survives a renewed session.** Items stay in the cart when the
  session token is renewed (#124, #131).

Install or update: `npm install -g @acme/shopdemo-cli@2.4.0`
```

"Nothing to do" is a real answer, and the one the reader hopes for. Say it plainly instead of leaving the reader to guess. When a release does change behaviour, give it a heading of its own.

## The parts around the list

### The install block

Open or close the note with the command that installs exactly this version. The reader should not have to leave the note to find it:

```bash
composer create-project "acme/shopdemo-project:2.4.0" my-shop
```

DDEV's GitHub releases have an "Installation" section of per-system commands. PHPUnit's notes end with a link to the install and update guide.

### Who it is for, and at a glance

Some releases are not for everyone. A line that exists only to upgrade old sites should say so first (Chapter 2). One sentence saves a reader from installing the wrong line.

"At a glance" is five or six plain sentences of consequence, before any list. For example: "Plan an upgrade and QA window, and regression-test the existing flows, sign-in, content authoring, media, Layout Builder, blog, webforms, SEO."

### Honest stability statements

When a stable release still depends on unstable upstream packages, the note names them (Chapter 3). Pre-releases carry their warnings.

### Link the tests

A note can link the update guide, the changelog and the automated test suite in a short footer:

```markdown
### Updating ShopDemo 2.3.2 to 2.4.0
[UPDATE.md](…)

### Automated Functional Testing
[tests/README.md](…)
```

A reader who wants to know what was checked can open the features and read them. A pipeline badge at the top, or a sentence about the testing in the body, does the same job. Chapter 11 describes those tests.

### Credits

Name people in the line that holds their work:

```text
fix: #124 Keep the cart when a session token is renewed By: [Jane Doe](https://www.drupal.org/u/<name>)
```

The credit of record stays where the platform keeps it. The note repeats it so a reader sees it. Chapter 23 compares the forms projects use.

### Never "AI-Generated" in a note

Disclose AI help in the commit and the merge request, with one line: `AI-Generated: Yes`. Never put that line in a release note. The note describes the release for its reader. The commit and the merge request record how the change was made, for the reviewer.

### Not copied from the pull request

The pull request and the release note are written for two different people. The pull request is for the reviewer who decides whether to merge: it carries the proof, the local runs, `Closes #N`, the AI disclosure and the Checkpoints. The note is for the user who decides whether to upgrade.

On a busy night it is tempting to paste the first into the second. The cure is a short edit, not a new text:

- Keep the one line of proof the user cares about.
- Link the pull request for anyone who wants the rest.
- Remove every line addressed to a reviewer, a bot or a tool.
- Turn each order into the record: the issue said "Fix", the note says it under "Fixed" (Chapter 13).
- End with how to install or upgrade.

```markdown
Before:
  Closes #124. As discussed in your review, the token check moved into
  the session service. Local runs: 212 scenarios green on Chromium.
  AI-Generated: Yes
  - [x] Testing to ensure no regression

After:
  ### Fixed
  - fix: #124 Keep the cart when a session token is renewed. Tested on
    Chromium, Firefox and WebKit (#131).

  Install: `composer require acme/shopdemo:^2.4`
```

## What other projects do well

The parts above have counterparts in many projects. These are the ones most worth copying.

| Project | Part | What it adds |
|---|---|---|
| Keep a Changelog | Six fixed sections, Unreleased on top | A shared vocabulary |
| Kubernetes | Past tense, "action required" | The reader's action, flagged |
| PostgreSQL | "Migration to Version N" first | What breaks, before what is new |
| GCC | "Caveats" at the top | Incompatible changes first |
| Redis | "Update urgency:" line | Triage in one line |
| Go | One sentence per minor release | A whole patch release in a line |
| Terraform | A precise "NOTES:" paragraph | Even "nothing to see" is exact |

**Keep a Changelog** 1.1.0 defines six section types: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` and `Security`. It asks for an `Unreleased` section at the top, ISO dates, and yanked versions kept with `[YANKED]`. Its one rule to keep if you keep no other: "If you do nothing else, list deprecations, removals, and any breaking changes in your changelog." The five sections of this chapter map onto it closely; "Updates" is a split of Changed.

**Kubernetes** asks for the past tense and an "action required" marker for upgrade steps. Past tense or imperative is a house choice. Choose one and keep it.

**PostgreSQL** puts "Migration to Version N", with every incompatibility, before the changes. Each incompatible item tells the reader what to do:

```text
Change JIT to be disabled by default (Jelte Fennema-Nio)
  Previously JIT was enabled by default, and activated based on optimizer costs,
  but this costing has been determined to be unreliable. This change requires
  sites that are doing many large analytical queries to manually enable JIT.
```

**GCC** opens each series with "Caveats". From GCC 16: "The so-called "json" format for -fdiagnostics-format= has been removed in this release. Users seeking machine-readable diagnostics from GCC should use SARIF." The removal and its replacement come in the same breath.

**Redis** opens every note with an urgency level:

```text
Update urgency: `SECURITY`: There are security fixes in the release.
```

An operator with many services can triage from that one line.

**Go** gives each minor release one sentence that separates security fixes from bug fixes:

```text
go1.27.5 (released 2026-12-08) includes security fixes to the encoding/json,
encoding/json/v2, mime, mime/multipart, and net/http packages, as well as bug fixes
to cgo, the go command, the compiler, …
```

**Terraform** 1.17.3 had nothing a user would notice. Its note still says exactly what changed: dependency bumps and a new Go version for the build, each with its pull request. A release with nothing to see still has something to say, and the precise sentence costs no more than the empty one.

## From commit type to section

When commit subjects are typed, the sorting is mostly mechanical:

| Commit type | Five-section note | Keep a Changelog |
|---|---|---|
| `feat` | Added | Added |
| `fix` | Fixes | Fixed |
| `task` (dependency bump) | Updates | Changed |
| `task` (other), `refactor`, `perf` | Changed | Changed |
| `test`, `ci` | Added, when a reader cares | hidden |
| `docs` | Added or Changed, when user-facing | hidden |
| `revert` | Changed | Removed or Changed |

The mapping drafts the note. A person finishes it: picks the Highlighted lines, rewrites any bullet that only its author understands, and drops the lines no reader needs.

## Worked examples in six ecosystems

Each example follows the same rules: the decision first, the steps next, the record last; one sentence per bullet; issue numbers on every line; names where people helped.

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

Changesets or release-please can draft it. A person finishes it.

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

## Read it once more

Before publishing a note, read it against these questions:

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

Chapter 31 covers the changelog that stands beside the note.

## What to take away

- Write the decision first, the steps next, and the record last.
- Keep five fixed sections, and give dependency bumps their own "Updates" section with "from A to B" lines.
- Give each kind of package its own note form, and drop empty headings when one bullet is enough.
- Put the install command, "Upgrading from" and links to the tests in the note itself.
- Edit a pull request into a note; never paste it, and never add an "AI-Generated" line.

## Further reading

- Keep a Changelog 1.1.0: the shared section vocabulary. https://keepachangelog.com/en/1.1.0/
- Drupal: writing release notes for core releases. https://www.drupal.org/node/3306655
- PostgreSQL 19 release notes. https://www.postgresql.org/docs/19/release-19.html
- GCC 16 changes, with Caveats first. https://gcc.gnu.org/gcc-16/changes.html
- Go: the Release History. https://go.dev/doc/devel/release
- Redis releases, each with its update urgency. https://github.com/redis/redis/releases
