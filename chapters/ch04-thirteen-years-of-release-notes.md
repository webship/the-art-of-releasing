# Chapter 4: Thirteen Years of Release Notes

---

My first release node on drupal.org is dated 2013-10-02. Since then I have authored about 5,262 of them. Each tells a reader what changed in one version of one project. Most are a single line. Some run to several screens, with an install block, five sections of changes, screenshots, update steps and links to the tests that ran.

This chapter opens Part II, The Method. It follows one small release from the first issue to the last comment. Then it gives the numbers behind thirteen years of notes, and the timeline of the note style from 2012 to 2026. The style grew from commit dumps into a fixed skeleton, took in testing, security, credits and install instructions, and became short again when short was enough. Each era has a verbatim example. Where a quoted example names the product, "the distribution" replaces it.

---

## Case study: one bullet for Web Config 11.0.2

Web Config is one of the fourteen `web*` component modules of Webship, a Drupal distribution. In July 2026 the whole Webship line moved to Drupal ~11.4.0. Web Config 11.0.2 was the first component released in that round. Its release note is one bullet. Every step behind that bullet left a record.

**1. The issue.** On 2026-07-23 at 00:27 UTC I opened work item #3591752 on the project's GitLab queue: "Update Web Config to support Drupal ~11.4.0". The body states the fact first: the module "declares `core_version_requirement: ~11.3.0` and requires `drupal/core: ~11.3.0`". The proposed resolution is two bumps, one in `webconfig.info.yml` and one in `composer.json`. API and data model changes are "None". The last section is the release-notes snippet: "Web Config now supports Drupal ~11.4.0."

**2. The commit.** The merge request carried one commit, `0c7f1e8`, made the same day:

```text
chore: #3591752 Update Web Config to support Drupal ~11.4.0
```

The book's standard type for this kind of change is `task` (see Chapter 16, Commit Messages), so under that standard the line reads `task: #3591752 Update Web Config to support Drupal ~11.4.0`. `chore` is the Conventional Commits type that Drupal's list replaces with `task`. The Webship history uses it for the ~11.4.0 updates.

**3. The plan.** Before any tag, the round was written down: the release set (fourteen modules and one theme, with two projects deliberately left out), the versions (three components to 11.0.1, the rest to 11.0.2), and the order (components first, then the profile rollup, then the project template). The profile's own Plan issue, "Plan: Release Webship 11.0.0-rc1", later rolled up 69 component issues, this one among them. Chapter 5, The Plan Issue, walks through that issue.

**4. The gate.** The pipeline on the exact `11.0.x` commit had to be green, read job by job, because a lint job can be allowed to fail while the pipeline badge stays green.

**5. The tag.** On 2026-07-25 at 12:09 UTC I created the annotated tag `11.0.2` with the message "Web Config 11.0.2", pushed it to the canonical repository and to the GitHub mirror, and checked both with `git ls-remote`.

**6. The release node.** The note on drupal.org is one HTML list item:

```html
<ul>
<li>chore: <a href="https://git.drupalcode.org/project/webconfig/-/work_items/3591752"
>#3591752</a> Update Web Config to support Drupal ~11.4.0</li>
</ul>
```

Only the number is a link. It points to the work item, never to a short link that resolves to another project. There is no short description and no heading. The box "This release will not be covered for security advisories" is ticked. The tag message also listed "Speed up the eslint/stylelint CI jobs". That change had no issue of its own, so it is not in the note.

**7. The close.** The work item received two labels, `webconfig-11.0.2` and `state::fixed`, then the comment `✅ Released [webconfig-11.0.2](https://www.drupal.org/project/webconfig/releases/11.0.2)`, and was closed at 12:21 UTC, twelve minutes after the tag. I opened the closed item in the browser and took a screenshot, so the product owner could see the labels, the comment and the state.

**8. The rollup.** The same evening, at 19:16 UTC, the profile's 11.0.0-rc1 release was published. The work item now carries a third label, `webship-11.0.0-rc1`, so a reader of either release can find it.

One bullet, eight steps. Every word of the note traces back to an issue, a commit and a tag.

## The numbers

The numbers below come from the drupal.org release nodes, the git history and the GitHub releases, read on 2026-12-09.

### Across drupal.org

The drupal.org API query for release nodes I authored runs to about 5,262 nodes, from 2013-10-02 to December 2026. The spread follows the work. The early nodes are the distribution and a few small modules. By 2021 they are media, layout and theme components. In 2026 they are site templates, recipes, an API module and its starter, and the Webship components.

A typical component release node is a single bullet. A distribution release node can be a long page.

### The distribution

The large Drupal distribution I have released since 2016 is the longest single record:

| Measure | Value |
|---|---|
| Release nodes, 2012 to 2026 | 231 |
| Of those, authored by me | 204 |
| My first release node | 8.x-4.0-alpha2, 2016-06-26 |
| Git tags | 304 |
| "Back to DEV" commits since 2017-08-20 | 171 |
| Notes with the five-section skeleton since | 8.x-4.05, 2017-07-09 |
| Notes linking the automated functional tests | 127 |
| Notes with images | 149 |
| Contributor-credit links in notes | 619 |

The other 27 nodes are the Drupal 7 era and nine nodes by another maintainer, among them the first stable of the 8.x-4 line (2017-03-21).

By stability, the 231 nodes are 152 stable, 31 alpha, 26 beta, 8 rc and 14 development-branch nodes. By year:

| Year | Releases | Year | Releases |
|---|---|---|---|
| 2012 | 5 | 2020 | 12 |
| 2013 | 4 | 2021 | 10 |
| 2014 | 7 | 2022 | 8 |
| 2015 | 8 | 2023 | 13 |
| 2016 | 37 | 2024 | 14 |
| 2017 | 19 | 2025 | 17 |
| 2018 | 32 | 2026 | 26 |
| 2019 | 19 | | |

The peaks have reasons. 2016 is the alpha and beta ladder of the 8.x-4 line. 2018 is three lines maintained at once. 2026 is the ladder of the 11.0 line plus three maintained lines, released up to three in one day.

The distribution also has 41 GitHub releases, 13 of them empty or only GitHub's automatic "Full Changelog" link. After 11.0.0-beta1 no GitHub release was cut at all. The drupal.org release node is the release of record. GitHub is a mirror.

### Webship on GitHub

On 2026-12-20 the Webship organisation on GitHub held 412 public repositories. 338 of them have releases, 1,893 GitHub releases in all.

| Repository | Releases | Range |
|---|---|---|
| workspace | 77 | v1.0.0-beta2 (2026-11-09) to v1.0.74 (2026-12-19) |
| webship-js | 71 | 1.0.0 (2022-05-21) to 2.0.21 (2026-12-12) |
| patches | 30 | to 12.0.21 (2026-12-19) |
| drupal-core-steps | 22 | v2.0.0-beta1 to v2.3.2 (2026-12-19) |

Since 2026-12-07 webship-js and the Workspace core release once a week. Step packs and plugins release when they are ready. More than a hundred platforms now have a webship-js step pack and a Webship Workspace plugin, and each is proved on a real install and tested in CI before it is released (see Chapter 12, The Platforms We Test).

## The timeline of the note style

The style did not arrive whole. Each era added something a reader needed, and a few removed what the reader did not need. The sections below follow the eras in order.

### Before me: 2012 to 2016

The Drupal 7 era notes were terse or empty, between 26 and 480 characters. A typical body was three dashes of text in one paragraph: "- Allow html elements to have IDs inside the CKEditor wysiwyg. - Update contrib modules. - Update contrib and patches." A reader learned that something changed, not what.

### Commit-log notes: 2016-06 to 2017-03

My first notes were the commit log, one line per commit, in drupal.org's commit form of the time, `Issue #N by X: Summary`:

```text
Issue #2752719 by KWANGSUNG CHOI: Have a build <distribution> make file
```

That is the first bullet of 8.x-4.0-alpha2 (2016-06-26), with the product name replaced. The notes of this era used bracketed project names (`[Entity Browser]`), a branch prefix (`[8.4.x]`), and "from A to B" for every version move. New automated tests were already release items: "Added the [ Feature: … ] Automated testing feature." Seventeen alphas and betas came out in eight months, then rc1, then the stable 8.x-4.0 on 2017-03-21.

A commit log is honest but noisy. It lists the work in the order it happened, not in the order a reader cares about. One line from that era, and how I would write it today:

```text
Before:  Issue #2752719 by KWANGSUNG CHOI: Have a build <distribution> make file
After:   feat: #2752719 Add a build make file for the distribution

         By: KWANGSUNG CHOI
```

The type tells the reader the kind of change, and the credit moves to a trailer (Chapter 16, Commit Messages).

### The five-section skeleton: since 2017-07

8.x-4.05 (2017-07-09) introduced the structure every major note of the distribution has kept for nine years:

```markdown
### Highlighted important changes since <previous>:
### Added since <previous>:
### Changed since <previous>:
### Updates since <previous>:
### Fixes since <previous>:
```

Its first heading read `### 8.4.05 Highlighted important changes since the last release:`. The counts over all 231 nodes show how steady the skeleton is:

| Heading | Notes |
|---|---|
| Added since | 113 |
| Highlighted important changes since | 109 |
| Updates since | 104 |
| Fixes since | 98 |
| Changed since | 97 |

"Updates" holds the version bumps of core and dependencies. "Changed" holds behaviour and configuration changes. "Added" holds features, tests and CI. Chapter 6, Writing the Release Notes, explains why "Updates" earns a section of its own.

From about 8.x-8.4 (2020), "since \<previous>" became a link to the previous release node, so a reader can walk the chain backwards.

### The footer that links the tests: since 2017-08

Two releases later, 8.x-4.06 (2017-08-09) added a fixed footer of four headings. It stayed until 2026:

| Footer heading | Links to | Notes |
|---|---|---|
| Updating A to B | UPDATE.md | 90 |
| Updated Change log file | CHANGELOG.md | 128 |
| Automated Functional Testing | tests/README.md | 127 |
| Gherkin features | tests/features README | 127 |

For eight years, every note linked the automated functional test suite and its Gherkin features. Testing is part of the release note, not a separate story.

The update instructions themselves were written in Gherkin. 8.x-4.05 ends with steps like these:

```gherkin
When we run drush "updb" or go to "/update.php"
Then we should see the steps of updates.
When we run drush "updb" or go to "/update.php" again
Then we will have the site update with the new <Distribution> 8.4.05 version
```

The CI run sat at the top of the note: a Travis CI build link in 8.x-4.05, a CircleCI badge from 8.x-5.0 to 10.0.0, and a GitLab pipeline badge from 11.0.

### Security inside Highlighted: 2017 to 2021

From 8.x-4.12 (2017-11-09), security advisories are named inside "Highlighted", with the advisory link. 21 notes carry such lines. One verbatim example:

```text
Updated [Custom Permissions] module from 8.1.0 to 8.1.1, as [Custom Permissions
module had a - Moderately critical - Access bypass - SA-CONTRIB-2017-083]
```

The project never cut a release node of the type "Security update". A dependency's advisory rides in a routine patch release, with the advisory linked in the body. My release checklist keeps the same rule today: never tick "Security update", list the advisory links in the body. Chapter 24, Security Releases, discusses this choice.

One note may stack two "Highlighted" blocks when it covers a skipped release: 8.x-4.12 lists the changes since 8.4.11 and since 8.4.10.

### Install-first, visual notes: 2018 to 2024

From 8.x-4.26 (2018-10) every note opens with how to install this exact version, with the Composer command:

```bash
composer create-project <vendor>/<distribution>-project:8.8.4 PROJECT_DIR_NAME \
  --no-dev --no-interaction
```

Below it sit "Install with Composer" and documentation links. Then a release banner (first for 8.x-8.4 in 2020), and screenshots or GIFs under the bullets they illustrate. 149 notes carry images.

In this era the bullets gained bold names and code versions, and a tail that keeps the patch bookkeeping honest:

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

### Inline credits: 2016 to today

Credit moved with the format. In 2016 and 2017 it was the commit form, `Issue #N by <name>:`. From 2018 to 2024 it was a link to the person's drupal.org page, for example:

```text
Issue [#3116225] by [yasmeensalah](https://www.drupal.org/u/yasmeensalah): Added and
render a [Section title] field for configured sections layouts
```

Since November 2025 it is `By: [name](https://www.drupal.org/u/<name>)` at the end of the bullet. The notes of the distribution hold 619 credit links to more than 50 people, and the team members appear in the count ahead of me. Chapter 23, Credit Where It Is Due, compares this with other projects.

### Commit-type bullets: since 2025-11

10.1.0-beta1 (2025-11-04) is the first note whose bullets carry commit types and the drupal.org "By:" credit form, in the order `[#N] type: Summary`. From 11.0.0-alpha3 the order is `type: [#N] Summary`, the form used today. The git history switched to typed subjects on 2025-11-19, in line with the format Drupal core adopted in November 2025.

This is the one rule that runs through Part III: the issue title, the commit subject and the release-note line are the same sentence with the same type.

### Reader-first notes: 2026

In 2026, for the 9.2 and 11.0 lines, the notes began with the reader instead of the change:

- **"Who is this release for?"** (six notes). From 9.2.0: "\<Distribution> 9.2.0 is for upgrading existing 9.1.x (Drupal ~10.6) sites to Drupal ~11.4. It is not for starting new projects, start a new project on the latest ~11.0.0."
- **"At a glance"**: five or six plain sentences of consequence. From 11.0.0: "Every first-party dependency in the profile is pinned to a released version. No x-dev constraint remains."
- **A stability statement** (11.0.0): an honest section explaining that the stable release still needs `minimum-stability: dev`, because four upstream packages have no stable release, each named with its newest release and the upstream issue asking for one.
- **A rollup of package notes**: one sub-heading per package in the release.
- **Set up locally** (12 notes): the DDEV commands, from `ddev config` to `ddev launch`.

### Minimal again: 2026-11

Then the patch releases of November 2026 (11.0.1 to 11.0.5, 10.1.3 to 10.1.5, 9.2.2 to 9.2.4) became short again: a row of badges (pipeline, demo, Figma, Storybook, docs, support), the install block, and one to three bullets:

```text
fix: #3641667 <Distribution> cannot install on Drupal 11.5: core reads the profile
recipes key as a flat list; the browser installer keeps its session token after the
account step.
```

The five sections are dropped when there are one or two changes. The CHANGELOG uses a single `### Changes since 11.0.3` list for them. A skeleton with four empty headings is noise, so the notes leave them out.

## The eras at a glance

| Era | Years | What it added | Example |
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

Webship releases many kinds of packages. Each kind has its own note form, written down in its release checklist so it does not drift. The forms differ on purpose, because the readers differ.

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

Thirteen years changed the surface of the notes more than their purpose. Five things have not moved:

1. **Every line traces to an issue.** From `Issue #N` in 2016 to `type: #N` in 2026.
2. **Dependency movement is named.** "From A to B" in 2016, `Updates since` from 2017, `task:` lines today.
3. **Testing is in the note.** New tests are release items, and the suite is linked or the testing round is described ("Found and fixed in a testing round that took every one of the 425 built-in steps through a feature, in Chromium, Firefox and WebKit, on Node 20, 22 and 24", webship-js 2.0.11).
4. **People are named.** By commit form, by link, by `By:`.
5. **The note says what the release is not.** No additions on this line, no update path yet, not for new projects, nothing to do.

## The glue

In September 2024 I wrote that, as AI agents take on more of the code, people will move to "testing, packaging, and deploying software", and that the role that holds it together is the release manager:

```text
the Release Manager is the glue that holds everything together, ensuring that
the sum of all the parts, whether created by humans or machines, comes
together in a successful, well-executed release.
```

I called it my dream job in the same post. Thirteen years of notes are the record of why. The notes changed form many times. Their purpose did not: to tell the people who depend on the work what changed, so they can trust the next release.

## Beside the world

Other projects reached fixed shapes too, some much earlier. The comparison shows where this practice sits among them. It does not rank them.

| Project | Fixed skeleton | Tests in the note | Credit in the note |
|---|---|---|---|
| Webship and the distribution | Five sections since 2017 | Suite linked in 127 notes | Name or `By:` per line |
| Rust | Compatibility Notes, Language, Library… | Crater runs on every beta | Thanks page per release |
| PostgreSQL | Migration first, then Changes | Not in the note | Author per item, Acknowledgments |
| curl | Counters, changes, bugfixes, credits | Not in the note | Every helper named |
| Kubernetes | By kind and SIG, "action required" | Release Signal role | Author and SIG per line |
| Drupal core | Important update information… | Not in the note | Blog counts, `By:` in commits |

Two things stand out. First, the projects with the longest-lived skeletons chose the section names early and then refused to rename them: Rust's "Compatibility Notes", PostgreSQL's "Migration to Version N", curl's counters block. Second, almost nobody links the test suite from the release note itself. Rust's Crater and Kubernetes' Release Signal role are strong gates, but the reader of the note does not see them. Linking the tests in the note was an early choice here, and it has held.

## Chapter Summary

- About 5,262 release nodes since 2013-10-02; 204 of the distribution's 231 nodes; 1,893 Webship GitHub releases across 338 repositories, as of 2026-12-20.
- A one-bullet component release still has an issue, a typed commit, a plan, a green gate, an annotated tag, a release node and a "✅ Released" comment, all traceable.
- The note style moved from commit dumps (2016) to the five-section skeleton (2017), a footer that links the tests (2017 to 2026), install-first visual notes (2018 to 2024), commit-type bullets (2025) and reader-first notes (2026), then short again when short was enough.
- "Updates" has been its own section since 2017, and security advisories ride inside it with their links.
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
