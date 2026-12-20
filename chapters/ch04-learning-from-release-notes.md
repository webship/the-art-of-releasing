# Chapter 4: Learning from Release Notes

---

A new maintainer inherits a project with ten years of releases. The oldest notes say "Update contrib modules." The middle ones list every commit. The newest open with a sentence on who should take the release. Nobody planned that path. Each change was a fix for a reader who had been missing something. Reading the old notes in order shows what a note needs faster than any style guide.

A release note style is never designed in one sitting. It grows one reader at a time. Each stage adds something a reader was missing, and a later stage often takes away something nobody read.

This chapter opens Part II, The Method. It follows the note style of one large Drupal distribution from terse lines to reader-first notes, stage by stage. Each stage has a dated example and the lesson it teaches. Where a quoted example names the product, "the distribution" replaces it.

---

## Even one bullet has a trail

Start with the smallest note there is. A Drupal module moves to a new core minor, and its release note is one line:

```html
<ul>
<li>task: <a href="https://git.drupalcode.org/project/example/-/work_items/1234"
>#1234</a> Update Example to support Drupal ~11.4.0</li>
</ul>
```

Behind that line sits a full trail. An issue states the fact and the fix. One typed commit carries the same words. A plan lists the release round. A green pipeline on the exact commit is the gate. An annotated tag goes to every remote. Then come the release node, a "Released" comment on the issue, and its close.

Only the number is a link, and it points to the work item. A change with no issue of its own stays out of the note. Every word of the note traces back to an issue, a commit and a tag. Chapters 5 to 9 walk the trail step by step.

## Choose the release of record

Before the style, the place. A note that lives in two places will drift in one of them. The distribution has release nodes on drupal.org and releases on a GitHub mirror. Many of the mirror's releases are empty, or carry only GitHub's automatic "Full Changelog" link.

Name one release of record per project, write the note there in full, and let every other place link to it.

## How the style grew

Each stage below added something a reader needed, and a few removed what the reader did not need. Each ends with what it teaches.

### Terse notes: 2012 to 2016

The Drupal 7 era notes were terse or empty. A typical body was one paragraph: "- Allow html elements to have IDs inside the CKEditor wysiwyg. - Update contrib modules. - Update contrib and patches." A reader learned that something changed, not what.

**Lesson:** "Update contrib modules" is true of almost every release. Name what moved, and to which version.

### Commit-log notes: 2016 to 2017

The next notes were the commit log, one line per commit, in drupal.org's commit form of the time:

```text
Issue #2752719 by KWANGSUNG CHOI: Have a build <distribution> make file
```

That is the first bullet of 8.x-4.0-alpha2 (2016-06-26). A commit log is honest but noisy. It lists the work in the order it happened, not in the order a reader cares about. The same line in the form this book recommends:

```text
feat: #2752719 Add a build make file for the distribution

By: KWANGSUNG CHOI
```

**Lesson:** a commit log is the raw material of a note, not the note. Keep the issue number and the credit; sort and reword the rest for the reader.

### Five fixed sections: from 2017

8.x-4.05 (2017-07-09) introduced the structure every major note of the distribution kept from then on:

```markdown
### Highlighted important changes since <previous>:
### Added since <previous>:
### Changed since <previous>:
### Updates since <previous>:
### Fixes since <previous>:
```

"Updates" holds the version bumps of core and dependencies. "Changed" holds behaviour and configuration changes. Later, "since \<previous>" became a link to the previous release, so a reader can walk the chain backwards.

**Lesson:** fixed headings let a reader skip to the part they need. Choose the names once and keep them. A reader learns a skeleton only if it does not move.

### The tests in the footer: 2017 to 2026

8.x-4.06 (2017-08-09) added a fixed footer that linked the update guide, the changelog, the automated functional test suite and its Gherkin features. The update instructions themselves were written in Gherkin:

```gherkin
When we run drush "updb" or go to "/update.php"
Then we should see the steps of updates.
When we run drush "updb" or go to "/update.php" again
Then we will have the site update with the new <Distribution> 8.4.05 version
```

The CI result sat at the top of the note, as a build badge.

**Lesson:** testing is part of the release note, not a separate story. A reader who can open the suite from the note can check the claim instead of trusting it.

### Security on top: 2017 to 2021

From 8.x-4.12 (2017-11-09), security advisories are named inside "Highlighted", with the advisory link:

```text
Updated [Custom Permissions] module from 8.1.0 to 8.1.1, as [Custom Permissions
module had a - Moderately critical - Access bypass - SA-CONTRIB-2017-083]
```

A dependency's advisory rides in a routine patch release, with the advisory linked in the body. Chapter 24 discusses this choice.

**Lesson:** put the advisory where the reader already looks, at the top, with its identifier and link. A security fix hidden in a list of bumps is a fix the reader may skip.

### Install first: 2018 to 2024

From 8.x-4.26 (2018-10) every note opens with how to install that exact version:

```bash
composer create-project <vendor>/<distribution>-project:8.8.4 PROJECT_DIR_NAME \
  --no-dev --no-interaction
```

Below it came a release banner and screenshots under the bullets they illustrate. The bullets gained bold names, code versions, and a tail that keeps the patch bookkeeping honest:

```text
Updated **OpenAPI for JSON:API** module from `3.0.2` to `3.0.4` and kept needed patches
```

A reader with local patches learns from one line whether to remove theirs. The notes of this stage also learned to say what a release is not: no additions on this line, only for testing, no update path yet, a platform at end of life.

**Lesson:** the first thing most readers do with a release is install it. Give them the exact command for this version, and show visible changes as pictures.

### Names on the line: from 2016

Credit moved with the format. First it was the commit form, `Issue #N by <name>:`. Then it was a link to the person's drupal.org page. From November 2025 it is `By: [name](https://www.drupal.org/u/<name>)` at the end of the bullet. Chapter 23 compares this with other projects.

**Lesson:** name people on the line of their change, in a form a tool can read. The format can change; the habit should not.

### A type on every line: from 2025

10.1.0-beta1 (2025-11-04) is the first note whose bullets carry commit types. The git history switched to typed subjects on 2025-11-19, in line with the format Drupal core adopted in November 2025.

**Lesson:** this is the one rule that runs through Part III. The issue title, the commit subject and the release-note line are the same sentence with the same type.

### The reader first: 2026

In 2026 the notes began with the reader instead of the change. A "Who is this release for?" section came first. Then "At a glance": five or six plain sentences of consequence, such as "Every first-party dependency in the profile is pinned to a released version." A stable release that still needed `minimum-stability: dev` explained why, package by package (Chapter 3).

**Lesson:** answer the reader's first question before listing a single change. A reader who should not take the release can stop after two sentences.

### Short again: 2026-11

Then the patch releases of November 2026 became short again: a row of badges, the install block, and one to three bullets.

```text
fix: #3641667 <Distribution> cannot install on Drupal 11.5: core reads the profile
recipes key as a flat list; the browser installer keeps its session token after the
account step.
```

**Lesson:** a skeleton with four empty headings is noise. Keep it for releases that fill it, and drop it when one bullet is the whole story.

## The stages at a glance

| Stage | Years | What it added | Example |
|---|---|---|---|
| Terse | 2012 to 2016 | Nothing fixed | "Update contrib modules." |
| Commit log | 2016 to 2017 | Every commit listed | `Issue #N by X: Summary` |
| Five sections | 2017 onward | Sorted by kind | `### Updates since` |
| Test footer | 2017 to 2026 | Tests linked in every note | Gherkin features link |
| Security on top | 2017 to 2021 | Advisory named in the bump | SA-CONTRIB-2017-083 |
| Install first | 2018 to 2024 | Command, banner, images | `create-project …:8.8.4` |
| Inline credit | 2016 onward | Names on the line | `By: [name](…)` |
| Commit types | 2025 onward | Type on every bullet | `fix: #N Summary` |
| Reader first | 2026 | Audience and consequence | "Who is this release for?" |
| Minimal | 2026-11 | Only what changed | one to three bullets |

Different package types need different note forms, because their readers differ. Chapter 2 sketches them and Chapter 6 shows each in full.

## What stayed the same

The stages changed the surface more than the purpose. Five things did not move:

1. **Every line traces to an issue.** From `Issue #N` to `type: #N`.
2. **Dependency movement is named.** "From A to B", then an "Updates" section, then `task:` lines.
3. **Testing is in the note.** New tests are release items, and the suite is linked.
4. **People are named.** By commit form, by link, by `By:`.
5. **The note says what the release is not.** No additions on this line, no update path yet, not for new projects, nothing to do.

Copy these five first. The headings, badges and banners can follow.

## The glue

The post "Release Managers in the Age of Smart Coding Agents" (2024) argues that, as AI agents take on more of the code, people move to "testing, packaging, and deploying software", and that the role that holds it together is the release manager:

```text
the Release Manager is the glue that holds everything together, ensuring that
the sum of all the parts, whether created by humans or machines, comes
together in a successful, well-executed release.
```

The notes in this chapter are that glue at work. They changed form many times. Their purpose did not: to tell the people who depend on the work what changed, so they can trust the next release.

## Other projects, other skeletons

Other projects reached fixed shapes too, some much earlier.

| Project | Fixed skeleton | Tests in the note | Credit in the note |
|---|---|---|---|
| Rust | Compatibility Notes, Language, Library… | Crater runs on every beta | Thanks page per release |
| PostgreSQL | Migration first, then Changes | Not in the note | Author per item, Acknowledgments |
| curl | Counters, changes, bugfixes, credits | Not in the note | Every helper named |
| Kubernetes | By kind and SIG, "action required" | Release Signal role | Author and SIG per line |
| Drupal core | Important update information… | Not in the note | `By:` in commits |

Two things stand out. The longest-lived skeletons chose their section names early and then refused to rename them: Rust's "Compatibility Notes", PostgreSQL's "Migration to Version N". And almost nobody links the test suite from the note itself. Rust's Crater and Kubernetes' Release Signal role are strong gates, but the reader of the note does not see them. Link the tests from the note, and the reader sees the gate too.

## What to take away

- Even a one-bullet note has a full trail behind it: issue, typed commit, plan, green gate, tag, release node, close.
- Name one release of record per project and write the full note there; mirrors link to it.
- Each stage of a growing style teaches one lesson: name what moved, sort for the reader, keep headings fixed, link the tests, put advisories on top, give the install command.
- Type every line, so the issue title, commit and note line are the same sentence.
- Answer the reader's first question first, and drop empty headings when one bullet is enough.
- Say what a release is not, as well as what it is.

## Further reading

- Drupal: the format of the Git commit message. https://www.drupal.org/node/3586390
- Rust: RELEASES.md, one linked line per change. https://github.com/rust-lang/rust/blob/main/RELEASES.md
- PostgreSQL 19 release notes: Migration first, authors per item. https://www.postgresql.org/docs/19/release-19.html
- curl: the changes page with counters and credits. https://curl.se/changes.html
- Kubernetes: the release-notes guide for contributors. https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md
