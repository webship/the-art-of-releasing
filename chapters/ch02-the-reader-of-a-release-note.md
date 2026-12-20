# Chapter 2: The Reader of a Release Note

---

A release note is written once and read many times, by people the writer will never meet. Most read only the first lines. Each comes with one question: do I need to do something?

This chapter is about those readers. It names them and shows how large projects write for several at once, in layers. It sets out one rule that serves them all: write for the next action. It names the most common way notes fail, and shows how my own notes changed over thirteen years as I learned who was reading.

---

## Who reads a release note

The writer of a note usually pictures one reader: someone like themselves, who knows the code. That reader matters least. They can read the commits. The note is for everyone else.

| Reader | First question | What serves them |
|---|---|---|
| User | What is different for me? | the change in their words |
| Site owner | Must I update, and how soon? | urgency in one line |
| Administrator | What could break, and how do I roll out? | known issues, workarounds |
| Developer | Which API changed, and how do I migrate? | breaking changes, before and after |
| Packager | What moved underneath? | dependency and platform changes |
| Security team | Which advisory, which version fixes it? | IDs, severity, fixed versions |
| App-store user | Why should I install this? | a few plain sentences |

Projects that write well have a form for each of these readers.

### Users

Firefox writes for users in their own words: "Right-clicking on text on macOS now selects the word or link under the pointer, matching other macOS apps." Figma states the change and its limit in one sentence: "You can now attach MP4 videos up to 50 MB to chats in the Figma agent." Neither names a component, a ticket or a pull request.

### Site owners

A site owner needs to know whether to act today. Drupal's security release 11.4.14 says so in its second sentence: "Sites are urged to update immediately after reading the following security announcements and release notes". WordPress puts the same advice in bold in its security releases: "**Because this is a security release, it is recommended that you update your sites immediately.**"

### Administrators

An administrator rolls a release out to many machines and needs to know what might break. Every Windows update article has a Known issues block with Symptoms, Workaround and Next steps. The December 2026 article lists "Files synced through Autodesk Desktop Connector might become unreadable" beside its fixes. Apple's developer release notes give known issues with a **Workaround:** line. Android's platform notes add a sentence every tracker owner should copy: "These issues are already known, so there's no need to file additional reports."

### Developers

A developer needs the breaking changes and a path through them. PHP's release announcement shows each headline feature as code, "PHP 8.5 and older" beside "PHP 8.6". Python's "What's New" ends with "Porting to Python 3.15". Rust gives breaking changes a fixed heading, "Compatibility Notes". Drupal links each API or behaviour change to a change record, one page per change, written for developers.

### Packagers

A packager rebuilds the release for a distribution and cares what moved underneath. Terraform's 1.17.3 note says that and nothing more: "This patch release contains dependency bumps ([#39564]) and upgrades the version of Go used to build the Terraform binary to Go 1.26.11 ([#39540])." Debian's point-release announcement says what it is not: "Please note that the point release does not constitute a new version of Debian 13 but only updates some of the packages included."

### Security teams

A security team needs identifiers it can match against its inventory. Composer writes the class of the problem, the earlier CVE it bypasses and the new advisory in one line: "Security: Fixed arbitrary code execution when running Composer in a directory whose `composer.json` and vendor directory were prepared by an attacker, a bypass of the CVE-2024-24821 fix (GHSA-374h-4mh9-7rpm)". Apple's security content pages give each entry an **Impact** in user terms and a one-sentence **Description** of the fix, with no exploit detail. Chapter 24, Security Releases, is about this reader.

### App-store users

The app-store reader has the least space and the least patience. Apple allows 4,000 characters of "What's New" and asks developers to list "new features, content, or functionality in order of importance", adding: "If you added a feature or fixed a bug based on feedback, use What's New to let users know that you've listened to them." Google Play allows 500 characters per language and says: "Do not use release notes for promotional purposes or to solicit user actions."

### The next maintainer

One more reader is easy to forget: the person who opens the note a year later to find when and why something changed. Often that person is me. A note that links its issues and names its versions serves that reader for the life of the project.

## Three layers for three distances

No single page serves all those readers. The strongest projects write three layers, each for a different distance from the code: a highlight post for everyone, a reference note for the person upgrading, and the full log for the record.

| Project | Highlight post | Reference note | Full log |
|---|---|---|---|
| Drupal core | blog post per minor | release node | change records, commit list |
| PHP | announcement page | migration guide | ChangeLog from `NEWS` |
| Python | release announcement | "What's New" | `NEWS.d` changelog |
| Rust | blog post | Compatibility Notes | `RELEASES.md` |
| Go | blog post | go.dev/doc/go1.NN | Release History |
| WordPress | release announcement | Field Guide | dev notes |

Each layer has its own voice. Drupal's blog post for 11.4.0 opens: "The fourth feature release of Drupal 11 is another performance breakthrough." The release node for the same version has eleven headings, from "Important update information" to "Known issues" and "All changes since Drupal 11.4.0-rc2". The change list beneath it is one typed line per commit:

```text
task: #3606377 Update eslint and stylelint to latest minors
fix: #3387100 Missing config schema for core.base_field_override.*.*.*
  third_party_settings.content_translation
```

PHP's full log is generated from the `NEWS` file, which developers edit in the same commit as the fix. Each line ends with the name of the person who made it:

```text
?? ??? ????, PHP 8.7.0alpha1
- Core:
  . Fixed bug GH-9993 (Bad performance with hard-coded GC_THRESHOLD_* values).
    (Kamil Tekiela)
```

Python builds its log from one small file per change. The developer guide asks for a file named `<datetime>.gh-issue-<issue-number>.<nonce>.rst`, says that "A good `NEWS` entry is one or two sentences long", and asks the writer to "Start with a verb in the imperative mood". For "What's New", "it is sufficient to reuse the wording from the `NEWS` entry".

Rust's `RELEASES.md` is one linked line per pull request under fixed headings:

```markdown
Version 1.100.0 (2026-11-12)
==========================

Language
--------
- [Stabilize never type](https://github.com/rust-lang/rust/pull/155499)
```

The blog post for the same version tells the story the list cannot: "After 10 years and 5 failed stabilization attempts, **the never type is finally stable**!"

WordPress adds a layer before the release. During beta, the team publishes dev notes, each with "a description of the change, the decision that led to this change, and a description of how developers are supposed to work with that change". At RC1, a Field Guide gathers them.

## Two layers at the least

A small project needs two layers, not three: a complete record, and a short post for people. Keep a Changelog states the first principle plainly: "Changelogs are _for humans_, not machines." Its tagline warns against the shortcut: "Don't let your friends dump git logs into changelogs."

jQuery makes the second layer impossible to skip. Its release tool refuses to run without a blog post:

```javascript
if ( !blogURL || !blogURL.startsWith( "https://blog.jquery.com/" ) ) {
  throw new Error( "A valid BLOG_URL must be set in the environment" );
}
```

The post is a release gate, not a courtesy. Bootstrap pairs generated GitHub release notes with a blog post per release. VS Code publishes a monthly "Updates" page while its GitHub release is a single link. DDEV writes a GitHub release with installation commands and highlights, then a blog post that thanks people by name.

My own practice follows the same pattern. For the distribution, the drupal.org release node is the release of record, and GitHub is a mirror: of 41 GitHub releases on its mirror, 13 are empty or carry only GitHub's automatic "Full Changelog" link, and after 11.0.0-beta1 no GitHub release was cut at all. For webship-js and the Workspace core, the GitHub release is the record, and the webship.co release page, with its banner and the home page's "latest releases" list, is the post for people. Each Workspace release also gets a one-clause line in the project's own `releases.md`, for example "1.0.28 (the core: a help guide for using plugins, Nextcloud in the catalogue, ...)".

A thin GitHub release that only points elsewhere is a known complaint. TypeScript issue #65844, opened on 2026-12-08, says: "GitHub Releases doesn't contain what's new ... Just a link to npm". If readers look in a place, put the note there.

## Write for the next action

One rule serves every reader in the table. Drupal states it best, in its guide to writing core release notes. Each snippet should "explain what changed, who is affected, and what (if anything) the affected users need to do as a result."

That is three questions:

1. **What changed?** In the reader's words, not the code's.
2. **Who is affected?** So everyone else can stop reading.
3. **What do they need to do?** Including "nothing", said plainly.

Other projects reach the same rule by other routes. Kubernetes asks every pull request, "Does this PR introduce a user-facing change?", and requires a release-note block or `NONE`. Its guide says: "Write your release notes in the past tense", "Keep your release notes relevant to the end user", and include "action required" when an upgrade needs action. Its example reads like a finished note: "Fixed a bug that prevents dry-run from being honored for the pod/eviction sub-resource."

OpenJDK writes the note inside the bug tracker, as a sub-task of the fix, and makes the engineer who owns the issue responsible for it: "The release note should be generated before the fix is reviewed". The note "should describe changes that are important for a user to take into account when they are upgrading", and its one-sentence summary should "succinctly describe what has actually changed, not be the original bug title". The guide warns that "the release notes are often copied verbatim (including typos)", so the wording gets "rather picky review comments".

### From issue title to note line

The last OpenJDK rule is the one most often missed. An issue title describes a problem. A note line describes the result. Here is the pair from the Chapter 1 case study:

```text
Issue #363 (the problem):
  The text, element and wait assertions fail with a raw Playwright
  timeout: no word on what was looked for, no hint

Release note line in 2.0.11 (the result):
  #387 The text, element and wait assertions fail with what was looked
  for, what was found, the page and a hint, instead of a raw 45-second
  timeout (#363).
```

The note keeps the subject of the title, so a reader can trace it, and replaces the complaint with what now happens. It names the old behaviour once ("instead of a raw 45-second timeout"), so a reader who saw that error knows the line is for them.

The same discipline works in any tracker. An OpenJDK release-note sub-task might read:

```text
Summary: Release Note: The default for X is now Y
Labels:  release-note
Description:
  What changed, in two or three short paragraphs.
  Who is affected, and how to keep the old behaviour if needed.
```

A Kubernetes pull request carries its note in a fenced block of the description:

```text
release-note
Fixed a bug that prevents dry-run from being honored for the
pod/eviction sub-resource.
```

And a Keep a Changelog entry groups the same lines under fixed headings:

```markdown
## [2.4.1] - 2026-12-09

### Fixed

- Checkout no longer drops the coupon when the cart is updated (#412).

### Security

- Escape the product title in the order e-mail (GHSA-xxxx-xxxx-xxxx).
```

## The anti-pattern: "bug fixes and performance improvements"

The most common release note in the world says nothing. Michael Tsai's post about the "Bad Release Notes" site, whose tagline is "Bug fixes and performance improvements" and which is "Dedicated to shaming apps for their bad release notes", collects years of complaints: "Over 45 updates today and none of them indicate what changes were made".

The phrase fails for three reasons:

- **It is true of every release**, so it carries no information.
- **It hides security fixes** that users should hurry to install.
- **It wastes the one place** where users read about the product.

Whimsy fails the same way. Slack's desktop note for 4.53.304 reads: "We tuned up the engine and gave the interiors a thorough clean." Slack's security releases, though, switch to plain words: "This release includes security improvements. Updating is recommended." Copy that second sentence.

A release with nothing visible to users can still be described precisely. Terraform's note above is the model: two changes, named, with their pull requests. When a release only moves dependencies, say which and to what. A generic before and after:

```text
Before:  Bug fixes and performance improvements.
After:   Updated the payment library from 4.2.0 to 4.2.3 (security fix,
         GHSA-xxxx-xxxx-xxxx). Cart pages load in 0.8 s, down from 1.9 s,
         on a cart of 50 items (#123).
```
 The distribution's notes have done this for years with lines such as "Updated **OpenAPI for JSON:API** module from `3.0.2` to `3.0.4` and kept needed patches". For a distribution, dependency movement is most of the work, which is why its notes give "Updates" a section of its own (Chapter 4, Thirteen Years of Release Notes).

## Quantify

A number turns a claim into a fact the reader can check. Storybook writes: "Core: Cut the dev server's freeze after a file edit from 39 s to 2.2 s in large projects". Tailwind CSS gives the input that used to fail: "(e.g. with `NAPI_RS_FORCE_WASI=error` or in WebContainers)". Figma gives the limit: "up to 50 MB".

I try to write the same way. The webship-js 2.0.11 note says "425 of 425 are now exercised by a feature (275 before)." The Workspace 1.0.29 note gives a contrast ratio: "Their code box keeps the code colours: 12.7 to 1, where it was 1.14 to 1". The release of the first book, *Automated Functional Testing Recipes*, gives its page count and the result of the EPUB check: "The EPUB passes epubcheck with no errors or warnings."

Before and after is the most useful pair of numbers. "Faster" asks the reader to believe. "From 39 s to 2.2 s" lets them measure.

## Reader-first notes in my own practice

My notes did not start reader-first. They got there one reader at a time. Chapter 4 tells the full history. Here is the part about the reader.

In 2016 the notes of the distribution were the commit log: one line per commit, in drupal.org's `Issue #N by X: Summary` form. From 8.x-4.05, in July 2017, they had five sections: Highlighted important changes, Added, Changed, Updates and Fixes. From 2018 every note opened with how to install that exact version. In 2025 the bullets took commit types and the drupal.org "By:" credit form. In 2026 they began to answer the reader's first questions before anything else.

### Who is this release for?

The 9.2 line of the distribution exists for one purpose: to move old sites forward. Its notes say so first, under the heading "Who is this release for?":

```markdown
### Who is this release for?

The distribution 9.2.0 is for upgrading existing 9.1.x (Drupal ~10.6)
sites to Drupal ~11.4. It is not for starting new projects: start a new
project on the latest ~11.0.0.
```

Six notes carry that section. A reader starting a new project stops after the second sentence. That is the point.

### At a glance

The 9.2.0, 9.2.1 and 11.0.0 notes carry "At a glance": five or six plain sentences of consequence. One reads: "Every first-party dependency in the profile is pinned to a released version. No `x-dev` constraint remains." Another, from the 9.2 line, tells the reader what to plan: "Plan an upgrade and QA window, and regression-test the existing flows", followed by the flows to test.

### Upgrading from

Every Workspace and webship-js 2.x note has an "Upgrading from" section right after the summary. Often its whole text is "Nothing to do." When there is something to do, it says what. From Workspace 1.0.29:

```markdown
## What changed since 1.0.28

Recordings of a test run when you ask for them, a test report that lists
its failure screenshots again, row menus that no longer cut a warning
short, an assistant that keeps every key you type, no home path on any
page, Spring Boot in the catalogue, and Settings tabs that fold away on
a phone.

### Upgrading from 1.0.28

`.ddev/` did not change, so the updater restarts the app as usual.
```

The summary is one sentence of outcomes, written for a person, not a list of components. The Added, Changed and Fixed sections follow, each bullet with a bold lead clause and the issue and pull request numbers. The install line comes last.

### A behaviour change gets its own heading

When a release changes how an existing suite behaves, the person who maintains that suite must not miss it. webship-js 2.0.6 gave it a heading of its own, "Behaviour change for a11y gates", and said: "The impact gate is now cumulative: ... Suites that gated on serious alone get stricter". This is the same idea as Rust's "Compatibility Notes" and Kubernetes' "action required", applied to a test tool.

### Then short again

Reader-first does not mean long. In November 2026 the patch releases of the distribution (11.0.1 to 11.0.5, 10.1.3 to 10.1.5, 9.2.2 to 9.2.4) went back to a minimal form: a row of badges, the install block, and one to three bullets. When a release has one change, I drop the five-section skeleton. One example:

```text
fix: #3641667 The distribution cannot install on Drupal 11.5: core reads
the profile recipes key as a flat list; the browser installer keeps its
session token after the account step.
```

The rule is not "write more". The rule is "write what this reader needs, and stop".

## One note for each kind of package

Different packages have different readers, so at Webship each package type has its own written form. The forms live in my release checklists, so every release of a type looks the same.

| Package type | Main reader | Note form |
|---|---|---|
| Component module or theme | site builder | one bullet per work item, no heading |
| Site and project template | site owner | one plain sentence, then Added, Changed, Fixed |
| Patch package | developer | a bare list: Add, Change or Remove, upstream link, PR |
| Workspace core, webship-js | user and developer | outcomes, Upgrading from, Added, Changed, Fixed |
| Step pack, plugin | test writer | the same shape, shorter |
| Book | reader | one sentence, bullets, page count, epubcheck |

A module release node is a single typed bullet, such as `chore: #3591752 Update Web Config to support Drupal ~11.4.0`. Under this book's type list that line would begin with `task:`; `chore` is the common Conventional Commits alias for the same kind of change (see Chapter 16). A patch release on GitHub is a list and nothing else, such as "`fix: Remove the Drupal Core patch for #3465033 from Drupal 11.4.9 on (#14)`". The rule for patch releases is written down: "No `### Added` / `### Fixed` headings, no summary paragraphs, no 'why this matters' prose." The narrative belongs in the changelog and the issue.

One line never appears in any of these notes: `AI-Generated: Yes`. It belongs in commits and in merge or pull requests, where reviewers need it. A release note is for the reader of the release, and it describes the release, not how each change was written.

## Readers and the projects that serve them

The table sums up the chapter: each reader, what they need first, a project that serves them well, and where my own notes stand.

| Reader | Needs first | Good example | Webship practice |
|---|---|---|---|
| User | the change in plain words | Firefox, Figma | bold outcome sentences |
| Site owner | urgency and who it is for | Drupal 11.4.14 | "Who is this release for?" |
| Administrator | known issues, workaround | Windows KB | "Stability of 11.0.0" |
| Developer | breaking changes | Rust, Python | "Behaviour change for ..." |
| Packager | what moved underneath | Terraform, Debian | "Updates" with from/to |
| Security team | IDs and fixed versions | Composer, Apple | SA links in "Highlighted" |
| Next maintainer | links to issues | Python, Kubernetes | `type: #issue` on each line |

## Chapter Summary

- A release note has many readers: users, site owners, administrators, developers, packagers, security teams, app-store users and the next maintainer. Each arrives with the question "do I need to do something?".
- Large projects write three layers: a highlight post, a reference note for upgraders, and the full log (Drupal, PHP, Python, Rust, Go, WordPress).
- Small projects need at least two layers: a record and a short post. jQuery makes the post a release gate.
- Write for the next action: what changed, who is affected, and what they need to do (Drupal node/3306655). Rewrite the issue title into the result.
- "Bug fixes and performance improvements" is true of every release and therefore says nothing. Name the change, or name the dependencies that moved.
- Quantify: "from 39 s to 2.2 s", "425 of 425 (275 before)", "12.7 to 1, where it was 1.14 to 1".
- My own notes now open with the reader: "Who is this release for?", "At a glance", "Upgrading from", and they go back to one bullet when one bullet is enough.
- `AI-Generated: Yes` belongs in commits and pull requests, never in a release note.

## Further reading

- Drupal: writing release notes for core releases. https://www.drupal.org/node/3306655
- Drupal 11.4.0 release node. https://www.drupal.org/project/drupal/releases/11.4.0
- Drupal 11.4.14 security release node. https://www.drupal.org/project/drupal/releases/11.4.14
- Drupal 11.4.0 blog post. https://www.drupal.org/blog/drupal-11-4-0
- Drupal issue summary template. https://www.drupal.org/node/1155816
- PHP 8.6 release announcement. https://www.php.net/releases/8.6/en.php
- PHP ChangeLog. https://www.php.net/ChangeLog-8.php
- PHP NEWS file. https://github.com/php/php-src/blob/master/NEWS
- What's New in Python 3.15. https://docs.python.org/3/whatsnew/3.15.html
- Python developer guide: pull request lifecycle. https://devguide.python.org/getting-started/pull-request-lifecycle/
- Rust 1.100.0 announcement. https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/
- Rust RELEASES.md. https://github.com/rust-lang/rust/blob/main/RELEASES.md
- Go 1.27 release notes. https://go.dev/doc/go1.27
- Go 1.27 blog post. https://go.dev/blog/go1.27
- Go release history. https://go.dev/doc/devel/release
- WordPress release team and focus leads (dev notes, Field Guide). https://make.wordpress.org/core/handbook/about/how-the-release-cycle-works/wordpress-release-team-and-focus-leads/
- WordPress 7.1.3 security and maintenance release. https://wordpress.org/news/2026/10/wordpress-7-1-3-maintenance-and-security-release/
- Keep a Changelog 1.1.0. https://keepachangelog.com/en/1.1.0/
- jQuery release-it configuration. https://github.com/jquery/jquery/blob/main/.release-it.cjs
- jQuery 4.1.0 and 3.8.0 blog post. https://blog.jquery.com/2026/11/17/jquery-4-1-0-and-3-8-0-released-passing-the-torch/
- Bootstrap blog. https://blog.getbootstrap.com/
- VS Code updates. https://code.visualstudio.com/updates/v1_149
- DDEV release v1.25.6 blog post. https://ddev.com/blog/release-v1-25-6/
- TypeScript 6.0.2: a GitHub release that links elsewhere. https://github.com/microsoft/TypeScript/releases/tag/v6.0.2
- Kubernetes release notes guide. https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md
- OpenJDK Developers' Guide (release notes). https://openjdk.org/guide/
- Firefox release notes. https://www.firefox.com/en-US/firefox/releasenotes/
- Figma release notes. https://www.figma.com/release-notes/
- Windows KB5135566. https://support.microsoft.com/help/5135566
- Android 16 release notes. https://developer.android.com/about/versions/16/release-notes
- Apple security content of iOS 26.6. https://support.apple.com/en-us/128066
- Terraform 1.17.3 release. https://github.com/hashicorp/terraform/releases/tag/v1.17.3
- Debian 13.8 point release. https://www.debian.org/News/2026/20261121
- Composer 2.11.3 release. https://github.com/composer/composer/releases/tag/2.11.3
- Apple App Store product page guidance. https://developer.apple.com/app-store/product-page/
- Google Play release notes guidance. https://support.google.com/googleplay/android-developer/answer/9859348
- Bad release notes. https://mjtsai.com/blog/2019/03/12/bad-release-notes/
- Slack desktop release notes. https://slack.com/release-notes/windows
- Storybook 11.0.3 release. https://github.com/storybookjs/storybook/releases/tag/v11.0.3
- Tailwind CSS 4.3.5 release. https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.5
- webship-js 2.0.11 release. https://github.com/webship/webship-js/releases/tag/2.0.11
- webship-js 2.0.6 release. https://github.com/webship/webship-js/releases/tag/2.0.6
- Webship Workspace 1.0.29 release. https://github.com/webship/workspace/releases/tag/v1.0.29
- webship/drupal-patches 11.4.1 release. https://github.com/webship/drupal-patches/releases/tag/11.4.1
- Web Config 11.0.2 release node. https://www.drupal.org/project/webconfig/releases/11.0.2
