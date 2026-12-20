# Chapter 4: Learning from Release Notes

---

A release note style is never designed in one sitting. It grows one reader at a time. Each stage adds something a reader was missing, and a later stage often takes something away that nobody read. Following that growth in real notes is the fastest way to learn what a note needs.

This chapter opens Part II, The Method. It follows one small release from the first issue to the last comment. Then it follows the note style of one large Drupal distribution from terse lines to reader-first notes, stage by stage. Each stage has a dated, verbatim example and the lesson it teaches. Where a quoted example names the product, "the distribution" replaces it.

---

## Case study: one bullet for Web Config 11.0.2

Web Config is one of the `web*` component modules of Webship, a Drupal distribution. In July 2026 the whole Webship line moved to Drupal ~11.4.0. Web Config 11.0.2 was the first component released in that round. Its release note is one bullet. Every step behind that bullet left a record.

**1. The issue.** On 2026-07-23 at 00:27 UTC the maintainer opened work item #3591752 on the project's GitLab queue: "Update Web Config to support Drupal ~11.4.0". The body states the fact first: the module "declares `core_version_requirement: ~11.3.0` and requires `drupal/core: ~11.3.0`". The proposed resolution is two bumps, one in `webconfig.info.yml` and one in `composer.json`. API and data model changes are "None". The last section is the release-notes snippet: "Web Config now supports Drupal ~11.4.0."

**2. The commit.** The merge request carried one commit, `0c7f1e8`, made the same day:

```text
chore: #3591752 Update Web Config to support Drupal ~11.4.0
```

The book's standard type for this kind of change is `task` (see Chapter 16, Commit Messages), so under that standard the line reads `task: #3591752 Update Web Config to support Drupal ~11.4.0`. `chore` is the Conventional Commits type that Drupal's list replaces with `task`. The Webship history uses it for the ~11.4.0 updates.

**3. The plan.** Before any tag, the round was written down: the release set (fourteen modules and one theme, with two projects deliberately left out), the versions (three components to 11.0.1, the rest to 11.0.2), and the order (components first, then the profile rollup, then the project template). The profile's own Plan issue, "Plan: Release Webship 11.0.0-rc1", later rolled up 69 component issues, this one among them. Chapter 5, The Plan Issue, walks through that issue.

**4. The gate.** The pipeline on the exact `11.0.x` commit had to be green, read job by job, because a lint job can be allowed to fail while the pipeline badge stays green.

**5. The tag.** On 2026-07-25 at 12:09 UTC the annotated tag `11.0.2` was created with the message "Web Config 11.0.2", pushed to the canonical repository and to the GitHub mirror, and checked on both with `git ls-remote`.

**6. The release node.** The note on drupal.org is one HTML list item:

```html
<ul>
<li>chore: <a href="https://git.drupalcode.org/project/webconfig/-/work_items/3591752"
>#3591752</a> Update Web Config to support Drupal ~11.4.0</li>
</ul>
```

Only the number is a link. It points to the work item, never to a short link that resolves to another project. There is no short description and no heading. The box "This release will not be covered for security advisories" is ticked. The tag message also listed "Speed up the eslint/stylelint CI jobs". That change had no issue of its own, so it is not in the note.

**7. The close.** The work item received two labels, `webconfig-11.0.2` and `state::fixed`, then the comment `✅ Released [webconfig-11.0.2](https://www.drupal.org/project/webconfig/releases/11.0.2)`, and was closed at 12:21 UTC, twelve minutes after the tag. A screenshot of the closed item showed the reviewer the labels, the comment and the state.

**8. The rollup.** The same evening, at 19:16 UTC, the profile's 11.0.0-rc1 release was published. The work item now carries a third label, `webship-11.0.0-rc1`, so a reader of either release can find it.

One bullet, eight steps. Every word of the note traces back to an issue, a commit and a tag.

## Choose the release of record

Before the style, the place. A note that lives in two places will drift in one of them. The distribution has release nodes on drupal.org and releases on a GitHub mirror. On the mirror, many GitHub releases are empty or carry only GitHub's automatic "Full Changelog" link. The drupal.org release node is the release of record. GitHub is a mirror.

The lesson: name one release of record per project, write the note there in full, and let every other place link to it. For webship-js and the Workspace core, the record is the GitHub release; for a drupal.org project, it is the release node.

## How the note style evolved

The style did not arrive whole. Each stage added something a reader needed, and a few removed what the reader did not need. The sections below follow the stages in order. Each ends with what it teaches.

### Terse notes: 2012 to 2016

The Drupal 7 era notes were terse or empty, a few words to a few lines. A typical body was three dashes of text in one paragraph: "- Allow html elements to have IDs inside the CKEditor wysiwyg. - Update contrib modules. - Update contrib and patches." A reader learned that something changed, not what.

**Lesson:** "Update contrib modules" is true of almost every release. Name what moved, and to which version.

### Commit-log notes: 2016-06 to 2017-03

The next notes were the commit log, one line per commit, in drupal.org's commit form of the time, `Issue #N by X: Summary`:

```text
Issue #2752719 by KWANGSUNG CHOI: Have a build <distribution> make file
```

That is the first bullet of 8.x-4.0-alpha2 (2016-06-26), with the product name replaced. The notes of this stage used bracketed project names (`[Entity Browser]`), a branch prefix (`[8.4.x]`), and "from A to B" for every version move. New automated tests were already release items: "Added the [ Feature: … ] Automated testing feature." A long ladder of alphas and betas led to rc1 and the stable 8.x-4.0 on 2017-03-21.

A commit log is honest but noisy. It lists the work in the order it happened, not in the order a reader cares about. One line from that stage, written in the form this book recommends:

```text
Before:  Issue #2752719 by KWANGSUNG CHOI: Have a build <distribution> make file
After:   feat: #2752719 Add a build make file for the distribution

         By: KWANGSUNG CHOI
```

The type tells the reader the kind of change, and the credit moves to a trailer (Chapter 16, Commit Messages).

**Lesson:** a commit log is the raw material of a note, not the note. Keep the issue number and the credit; sort and reword the rest for the reader.

### The five-section skeleton: from 2017-07

8.x-4.05 (2017-07-09) introduced the structure every major note of the distribution kept from then on:

```markdown
### Highlighted important changes since <previous>:
### Added since <previous>:
### Changed since <previous>:
### Updates since <previous>:
### Fixes since <previous>:
```

Its first heading read `### 8.4.05 Highlighted important changes since the last release:`. The five headings stayed in the same order and with the same names, note after note.

"Updates" holds the version bumps of core and dependencies. "Changed" holds behaviour and configuration changes. "Added" holds features, tests and CI. Chapter 6, Writing the Release Notes, explains why "Updates" earns a section of its own.

From about 8.x-8.4 (2020), "since \<previous>" became a link to the previous release node, so a reader can walk the chain backwards.

**Lesson:** fixed headings let a reader skip to the part they need. Choose the names once and keep them; a reader learns a skeleton only if it does not move.

### The footer that links the tests: 2017-08 to 2026

Two releases later, 8.x-4.06 (2017-08-09) added a fixed footer of four headings. It stayed until 2026:

| Footer heading | Links to |
|---|---|
| Updating A to B | UPDATE.md |
| Updated Change log file | CHANGELOG.md |
| Automated Functional Testing | tests/README.md |
| Gherkin features | tests/features README |

From 2017 to 2026, the notes linked the automated functional test suite and its Gherkin features. The update instructions themselves were written in Gherkin. 8.x-4.05 ends with steps like these:

```gherkin
When we run drush "updb" or go to "/update.php"
Then we should see the steps of updates.
When we run drush "updb" or go to "/update.php" again
Then we will have the site update with the new <Distribution> 8.4.05 version
```

The CI run sat at the top of the note: a Travis CI build link in 8.x-4.05, a CircleCI badge from 8.x-5.0 to 10.0.0, and a GitLab pipeline badge from 11.0.

**Lesson:** testing is part of the release note, not a separate story. A reader who can open the suite from the note can check the claim instead of trusting it.

### Security inside Highlighted: 2017 to 2021

From 8.x-4.12 (2017-11-09), security advisories are named inside "Highlighted", with the advisory link. One verbatim example:

```text
Updated [Custom Permissions] module from 8.1.0 to 8.1.1, as [Custom Permissions
module had a - Moderately critical - Access bypass - SA-CONTRIB-2017-083]
```

The project never cut a release node of the type "Security update". A dependency's advisory rides in a routine patch release, with the advisory linked in the body. The release checklist keeps the same rule: never tick "Security update", list the advisory links in the body. Chapter 24, Security Releases, discusses this choice.

One note may stack two "Highlighted" blocks when it covers a skipped release: 8.x-4.12 lists the changes since 8.4.11 and since 8.4.10.

**Lesson:** put the advisory where the reader already looks, at the top, with its identifier and link. A security fix hidden in a list of bumps is a fix the reader may skip.

### Install-first, visual notes: 2018 to 2024

From 8.x-4.26 (2018-10) every note opens with how to install this exact version, with the Composer command:

```bash
composer create-project <vendor>/<distribution>-project:8.8.4 PROJECT_DIR_NAME \
  --no-dev --no-interaction
```

Below it sit "Install with Composer" and documentation links. Then a release banner (first for 8.x-8.4 in 2020), and screenshots or GIFs under the bullets they illustrate.

In this stage the bullets gained bold names and code versions, and a tail that keeps the patch bookkeeping honest:

```text
Updated **OpenAPI for JSON:API** module from `3.0.2` to `3.0.4` and kept needed patches
```

"And removed committed patches" and "and kept needed patches" became fixed phrases. A reader with local patches learns from one line whether to remove theirs.

The notes also learned to say what a release is not:

- Line policy (9.0.10): "No additions in this release, All new features will go into the **\<Distribution> 10.0.x** branch".
- Pre-release warning (10.0.0-alpha1): "### Only for testing!. Do not use in production or live sites yet!."
- Update path (10.0.0-alpha1): "### No Update/Upgrade path at this time yet!. An update path will be managed when the stable \<Distribution> 10.0.0 goes out!."
- End of life: "Drupal 9 is end of life - PSA-2023-11-01".

The 10.0.0 note added the wider ecosystem: a live demo, Storybook, a Figma design system, the docs roadmap and the release cycle. From 9.0.0 (2021) the links to drupal.org issues used the short `/i/N` form.

**Lesson:** the first thing most readers do with a release is install it. Give them the exact command for this version, and show visible changes as pictures.

### Inline credits: from 2016

Credit moved with the format. In 2016 and 2017 it was the commit form, `Issue #N by <name>:`. From 2018 to 2024 it was a link to the person's drupal.org page, for example:

```text
Issue [#3116225] by [yasmeensalah](https://www.drupal.org/u/yasmeensalah): Added and
render a [Section title] field for configured sections layouts
```

From November 2025 it is `By: [name](https://www.drupal.org/u/<name>)` at the end of the bullet. The people credited most often in the notes are team members, not the release manager. Chapter 23, Credit Where It Is Due, compares this with other projects.

**Lesson:** name people on the line of their change, in a form a tool can read. The format can change; the habit should not.

### Commit-type bullets: from 2025-11

10.1.0-beta1 (2025-11-04) is the first note whose bullets carry commit types and the drupal.org "By:" credit form, in the order `[#N] type: Summary`. From 11.0.0-alpha3 the order is `type: [#N] Summary`. The git history switched to typed subjects on 2025-11-19, in line with the format Drupal core adopted in November 2025.

**Lesson:** this is the one rule that runs through Part III. The issue title, the commit subject and the release-note line are the same sentence with the same type.

### Reader-first notes: 2026

In 2026, for the 9.2 and 11.0 lines, the notes began with the reader instead of the change:

- **"Who is this release for?"** From 9.2.0: "\<Distribution> 9.2.0 is for upgrading existing 9.1.x (Drupal ~10.6) sites to Drupal ~11.4. It is not for starting new projects, start a new project on the latest ~11.0.0."
- **"At a glance"**: five or six plain sentences of consequence. From 11.0.0: "Every first-party dependency in the profile is pinned to a released version. No x-dev constraint remains."
- **A stability statement** (11.0.0): an honest section explaining that the stable release still needs `minimum-stability: dev`, because four upstream packages have no stable release, each named with its newest release and the upstream issue asking for one.
- **A rollup of package notes**: one sub-heading per package in the release.
- **Set up locally**: the DDEV commands, from `ddev config` to `ddev launch`.

**Lesson:** answer the reader's first question before listing a single change. A reader who should not take the release can stop after two sentences.

### Minimal again: 2026-11

Then the patch releases of November 2026 (11.0.1 to 11.0.5, 10.1.3 to 10.1.5, 9.2.2 to 9.2.4) became short again: a row of badges (pipeline, demo, Figma, Storybook, docs, support), the install block, and one to three bullets:

```text
fix: #3641667 <Distribution> cannot install on Drupal 11.5: core reads the profile
recipes key as a flat list; the browser installer keeps its session token after the
account step.
```

The five sections are dropped when there are one or two changes. The CHANGELOG uses a single `### Changes since 11.0.3` list for them.

**Lesson:** a skeleton with four empty headings is noise. Keep the skeleton for releases that fill it, and drop it when one bullet is the whole story.

## The stages at a glance

| Stage | Years | What it added | Example |
|---|---|---|---|
| Terse | 2012 to 2016 | Nothing fixed | "Update contrib modules." |
| Commit log | 2016 to 2017 | Every commit listed | `Issue #N by X: Summary` |
| Five sections | 2017 onward | Sorted by kind | `### Updates since` |
| Test footer | 2017 to 2026 | Tests linked in every note | Gherkin features link |
| Security inside | 2017 to 2021 | Advisory named in the bump | SA-CONTRIB-2017-083 |
| Install first | 2018 to 2024 | Command, banner, images | `create-project …:8.8.4` |
| Inline credit | 2016 onward | Names on the line | `By: [name](…)` |
| Commit types | 2025 onward | Type on every bullet | `fix: #N Summary` |
| Reader first | 2026 | Audience and consequence | "Who is this release for?" |
| Minimal | 2026-11 | Only what changed | one to three bullets |

## One documented form per package type

Webship releases many kinds of packages, including a steps pack and a Workspace plugin for many platforms, each proved on a real install and tested in CI before it is released (see Chapter 12, Releasing for Many Platforms). Each kind has its own note form, written down in its release checklist so it does not drift. The forms differ on purpose, because the readers differ.

| Package type | Note form | Example |
|---|---|---|
| Component module or theme | One bullet per issue, no heading | Web Config 11.0.2 |
| Distribution profile rollup | Five sections, issue links | Webship 11.0.0-rc1 |
| Site and project templates | Intro sentence, Added/Changed/Fixed | Cucumber Starter 1.0.1 |
| Patch packages | A bare list, verb first | patches 12.0.17 |
| Workspace core, webship-js | Narrative, then "Upgrading from" | Workspace 1.0.29 |
| Step packs and plugins | Same shape, shorter | one bold bullet |
| The book | One sentence, bullets, page count | 1.1.2 |

Each form has a short rule behind it:

- **Components:** `<type>: #<iid> <exact title>`, the number linked to the work item. Nothing else.
- **Profile rollup:** the five-section skeleton adapted to work items. Each bullet is `Issue [#<iid>](<work item URL>):` with a polished description, bold names and code versions. The Plan issue keeps the Markdown and a copy-ready HTML block, so the release node is a paste.
- **Templates:** one plain sentence first, for example "Cucumber Starter 1.0.1 keeps the recipe in step with the Cucumber module release round." Then only the sections that have entries, with imperative bullets.
- **Patches:** the title is the tag. The body is a list and nothing else, each bullet starting with Add, Change or Remove, naming the patch, linking the upstream issue and ending with the pull request. The rule reads: "No `### Added` / `### Fixed` headings, no summary paragraphs, no 'why this matters' prose." The narrative belongs in CHANGELOG.md and the issue.
- **Workspace and webship-js:** `## What changed since <prev>` in bold one-sentence outcomes, then `### Upgrading from <prev>` (often "Nothing to do."), then Added, Changed and Fixed with a bold lead clause and `(#issue, #PR)` pairs, then the install line. Each release also gets a banner, a page on webship.co and a one-clause entry in the Workspace's own release list.
- **Step packs and plugins:** often a single bold bullet, such as "**Node.js 24 or later:** CI runs on Node.js 24, and `engines.node` asks for 24 or later."
- **The book:** one summary sentence, bullets, the page count and the epubcheck result.

Chapter 6 shows each form in full, with verbatim notes.

## What stayed the same

The stages changed the surface of the notes more than their purpose. Five things did not move:

1. **Every line traces to an issue.** From `Issue #N` in 2016 to `type: #N` in 2026.
2. **Dependency movement is named.** "From A to B" in 2016, `Updates since` from 2017, `task:` lines from 2025.
3. **Testing is in the note.** New tests are release items, and the suite is linked or the testing round is described ("Found and fixed in a testing round that took every one of the 425 built-in steps through a feature, in Chromium, Firefox and WebKit, on Node 20, 22 and 24", webship-js 2.0.11).
4. **People are named.** By commit form, by link, by `By:`.
5. **The note says what the release is not.** No additions on this line, no update path yet, not for new projects, nothing to do.

These five are the part of the method to copy first. The headings, badges and banners can follow later.

## The glue

The post "Release Managers in the Age of Smart Coding Agents" (2024) argues that, as AI agents take on more of the code, people move to "testing, packaging, and deploying software", and that the role that holds it together is the release manager:

```text
the Release Manager is the glue that holds everything together, ensuring that
the sum of all the parts, whether created by humans or machines, comes
together in a successful, well-executed release.
```

The notes in this chapter are that glue at work. They changed form many times. Their purpose did not: to tell the people who depend on the work what changed, so they can trust the next release.

## Beside the world

Other projects reached fixed shapes too, some much earlier. The comparison shows where this practice sits among them. It does not rank them.

| Project | Fixed skeleton | Tests in the note | Credit in the note |
|---|---|---|---|
| Webship and the distribution | Five sections from 2017 | Suite linked, 2017 to 2026 | Name or `By:` per line |
| Rust | Compatibility Notes, Language, Library… | Crater runs on every beta | Thanks page per release |
| PostgreSQL | Migration first, then Changes | Not in the note | Author per item, Acknowledgments |
| curl | Counters, changes, bugfixes, credits | Not in the note | Every helper named |
| Kubernetes | By kind and SIG, "action required" | Release Signal role | Author and SIG per line |
| Drupal core | Important update information… | Not in the note | Blog counts, `By:` in commits |

Two things stand out. First, the projects with the longest-lived skeletons chose the section names early and then refused to rename them: Rust's "Compatibility Notes", PostgreSQL's "Migration to Version N", curl's counters block. Second, almost nobody links the test suite from the release note itself. Rust's Crater and Kubernetes' Release Signal role are strong gates, but the reader of the note does not see them. Link the tests from the note, and the reader sees the gate too.

## Chapter Summary

- A one-bullet component release still has an issue, a typed commit, a plan, a green gate, an annotated tag, a release node and a "✅ Released" comment, all traceable.
- Name one release of record per project and write the full note there; mirrors link to it.
- The note style moved from terse lines (2012) and commit dumps (2016) to the five-section skeleton (2017), a footer that links the tests (2017 to 2026), install-first visual notes (2018 to 2024), commit-type bullets (2025) and reader-first notes (2026), then short again when short was enough.
- Each stage teaches one lesson: name what moved, sort for the reader, keep the headings fixed, link the tests, put advisories on top, give the install command, credit on the line, type every line, answer the reader first, and drop empty headings.
- Each Webship package type has its own documented note form: one bullet, five sections, Added/Changed/Fixed, a bare list, or a narrative with "Upgrading from".
- Notes are for people, so they say what a release is not as well as what it is.

## Further reading

- Rajab Natshah, "Release Managers in the Age of Smart Coding Agents" (2024). https://natshah.com/blog/release-managers-age-smart-coding-agents
- Web Config 11.0.2: the release node of the case study. https://www.drupal.org/project/webconfig/releases/11.0.2
- Webship Workspace 1.0.29: a narrative note with "Upgrading from". https://github.com/webship/workspace/releases/tag/v1.0.29
- webship-js 2.0.11: a note that reports the testing round. https://github.com/webship/webship-js/releases/tag/2.0.11
- webship/patches 12.0.17: the bare-list form for patches. https://github.com/webship/patches/releases/tag/12.0.17
- Drupal: the format of the Git commit message. https://www.drupal.org/node/3586390
- Rust: RELEASES.md, one linked line per change. https://github.com/rust-lang/rust/blob/main/RELEASES.md
- PostgreSQL 19 release notes: Migration first, authors per item. https://www.postgresql.org/docs/19/release-19.html
- curl: the changes page with counters and credits. https://curl.se/changes.html
- Kubernetes: the release-notes guide for contributors. https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md
