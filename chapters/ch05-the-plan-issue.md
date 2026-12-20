# Chapter 5: The Plan Issue

---

I open a Plan issue before I tag. Its title is `Plan: Release <Project> <version>`, and its body is the release note itself, written as a release-notes snippet. By the time I tag, the note has been read, corrected and agreed. The release node is a paste.

This chapter covers the simple Plan issue for a single project, the rollup form for a distribution, the completeness check that decides what belongs in a rollup, and the labels that tie each shipped issue to its release. Then it sets the Plan issue beside the ways other projects draft their notes before release day: Drupal's release-notes snippet, OpenJDK's release-note sub-tasks, Rust's tracking issues, TypeScript's Iteration Plan issues, Kubernetes' pull-request blocks, and the news fragments of Python, Plone, CMake and Meson. It ends with Plan issue templates for GitHub and GitLab.

---

## Why a plan issue

A note written on release day is written by one person, in a hurry, from memory or from `git log`. It misses things. Nobody reviews it, because the release is already out.

A Plan issue moves the note before the tag. It gives the release a place where:

- the note is drafted while the changes are fresh;
- the owner can read it and say "yes" or "not yet" before anything is published;
- the release-prep merge request and the Back to DEV merge request have an issue to reference, because every merge request has one (see Chapter 7, Pre-Release: The Gates Before the Tag);
- the shipped issues can be counted and labelled;
- the "✅ Released" comment has a home when the release is out.

The Plan issue is itself a change with a type: the release commit that closes it reads `task: #<plan> Release <Project> <version>`.

## The simple form

For a single project, the Plan issue is short. On drupal.org it has these fields:

| Field | Value |
|---|---|
| Title | `Plan: Release <Project> <version>` |
| Category | Plan |
| Component | Code |
| Version | the branch's dev version, `<branch>-dev` |
| Tags | `<project>-<line>`, `<project>-<version>` |

The body is only a release-notes snippet: one heading and the bullets, each in the same form as the commit subjects.

```markdown
### Release notes snippet

- fix: #3641667 <Distribution> cannot install on Drupal 11.5: core reads the
  profile recipes key as a flat list
```

That is the whole body of "Plan: Release \<Distribution> 11.0.5", a patch release of November 2026. The owner reads one line, and the line becomes the release node.

Three rules keep the simple form useful:

1. **One bullet per shipped issue, in the issue's own words.** The title of each issue, its commit subject and its bullet are one sentence (see Chapter 13, Notifications and the Issue Title).
2. **No bookkeeping.** Since 2026-07-09 the Plan issue and Back to DEV are not bullets in the note. A reader does not need to know that a release was released.
3. **Facts, not requests.** "Titles and bodies state the fact, not the request." The snippet says what the release does, not what someone hoped it would do. A generic before and after:

```text
Before:  - Please fix the cart, it loses items sometimes
After:   - fix: #124 Keep the cart when a session token is renewed
```

## The rollup form

A distribution ships many packages at once. Its note rolls up the changes of every component since the previous distribution release, so its Plan issue carries more.

The rollup for the Webship profile, "Plan: Release Webship 11.0.0-rc1" (work item #3582191, July 2026), rolled up 69 issues from the profile and its fourteen components. Its body had four parts:

1. **The install snippet:** how to create a site on exactly this version.
2. **A documentation link.**
3. **The release notes, twice:** readable Markdown, and a copy-ready HTML block for the drupal.org release node, which takes HTML.
4. **The Checkpoints**, from "File an issue" to "Release" (see Chapter 15, Checkpoints).

The notes follow the five-section skeleton of Chapter 4, adapted to work items. The published note for 11.0.0-rc1 begins like this, with the long dash of the original replaced by a comma:

```markdown
### Highlighted important changes
* Issue [#3582190](https://git.drupalcode.org/project/webship/-/work_items/3582190):
  Updated **Drupal Core** to `~11.4.0` across the whole **Webship** distribution,
  the profile and all 14 `web*` component modules

### Added:
* Issue [#3574957](https://git.drupalcode.org/project/webadmin/-/work_items/3574957):
  Converted **Web Admin** to ship a `webadmin/default` recipe
```

The sorting rules are written down, so the same kind of change lands in the same section every time:

| Section | What goes there |
|---|---|
| Highlighted | The one change a reader must know, e.g. the suite-wide core update |
| Added | Recipe conversions, tests and CI, new features |
| Changed | Patches added or removed, logo and content changes |
| Updates | Version and core bumps, dependency bumps |
| Fixes | Bug fixes |

The HTML block is generated from the Markdown by fixed rules: `###` becomes `<h3>`, each bullet becomes `<li>Issue <a href="…">#N</a>: …</li>`, backticks become `<code>`, and the text is HTML-escaped. The block sits in the issue in a fenced code block, so it is not rendered and can be copied as is.

```html
<h3>Highlighted important changes</h3>
<ul>
<li>Issue <a href="https://git.drupalcode.org/project/webship/-/work_items/3582190"
>#3582190</a>: Updated <strong>Drupal Core</strong> to <code>~11.4.0</code> across
the whole <strong>Webship</strong> distribution</li>
</ul>
```

Keeping both forms in the issue costs a few minutes. It removes the last-minute conversion, where formatting errors enter a note.

### A plan for a project with no queue

Some projects have their issue queue turned off. The Webship project template is one: its `composer.json` sends issues to the profile's queue. Its Plan issue, "Plan: Release Webship Project 11.0.0-rc1" (#3582193), therefore lives in the profile's queue, and the release merge request refers to it there. The same Plan issue later carried the template's Back to DEV merge request. One plan, one release, one record, wherever the queue is.

## The completeness check

A rollup is only as good as its list. The question is simple: which closed issues have not yet shipped in a released rollup? The answer is harder, because the obvious source, the labels, is incomplete.

My rule: judge what was released from the actual release nodes and the CHANGELOG, not from labels. It came from this case. For the 11.0.0-rc1 rollup, the candidates were checked against three released lists: the CHANGELOG of alpha1, the issue list on the beta1 release node, and the rc1 plan itself. Two issues, a Web Dev change (#3530755) and a Web Admin change (#3531992), had shipped in beta1 with only their module labels and a beta label. Had the labels been trusted, both would have appeared again in rc1 as if they were new. They were removed.

The check, step by step:

1. List every closed or fixed issue in the profile and its components since the previous rollup tag.
2. Collect the issue numbers from every released rollup: the release node bodies and the CHANGELOG sections.
3. Remove the overlap.
4. Sort the rest into the five sections and write the bullets.
5. Label every issue that stays with `webship-<version>`, including the profile's own update issue and the Plan issue.
6. Enforce the label from the notes: parse every work-item link out of the CHANGELOG and the Plan body, and add the label to each.

Step 6 is a small script, and it catches the issue that was written into the note but never labelled:

```bash
#!/usr/bin/env bash
# List every work-item link in the notes, one "project iid" per line.
grep -ohE 'git\.drupalcode\.org/project/[a-z_]+/-/work_items/[0-9]+' \
  CHANGELOG.md plan-body.md \
  | sed -E 's#.*/project/([a-z_]+)/-/work_items/([0-9]+)#\1 \2#' \
  | sort -u
```

For projects whose history uses typed commit subjects, the first step can start from git. Drupal's own page on the commit format gives "the most basic option", a UNIX one-liner that groups the commits between two versions by type and orders them by issue number:

```bash
git log --pretty=format:%s 11.0.0-beta1..11.x | sort
```

The output is a draft, not the note. A commit list holds work readers do not need, and misses the sentence that explains why a change matters.

## Tags that tie issues to releases

Labels do one job here: they let a reader go from an issue to its release, and from a release to its issues. Each shipped issue carries:

- `<project>-<version>`, for the component release that shipped it, e.g. `webconfig-11.0.2`;
- `<distribution>-<version>`, for the rollup that included it, e.g. `webship-11.0.0-rc1`;
- `state::fixed`, on GitLab work items.

Then the close comment links the release node: `✅ Released [webship-11.0.0-rc1](<release node URL>)`. The same comment goes on every rolled-up component issue, so anyone following one issue learns that it shipped and where. Chapter 9, Post-Release and Back to DEV, covers the close cycle in full.

## Beside the world: notes drafted before release day

The Plan issue is one answer to a problem every large project has. The table sets it beside the others.

| Project | Where the note is drafted | Who drafts it | When |
|---|---|---|---|
| Webship | Plan issue body | The release owner | Before the tag |
| Drupal core | "Release notes snippet" in each issue | People working on the issue | Before commit |
| OpenJDK | A "Release Note:" sub-task in JBS | The engineer who owns the issue | Before review |
| Rust | An auto-filed relnotes tracking issue | Contributors and release team | During beta |
| TypeScript | Iteration Plan issue (schedule) | The team | Start of cycle |
| Kubernetes | A release-note block in the PR | The PR author | Before merge |
| Python | A NEWS fragment in the PR | The PR author | Before merge |
| Plone | A towncrier fragment in `news/` | The contributor | Before merge |
| CMake, Meson | A fragment file per change | The contributor | Before merge |

### Drupal: the snippet in every issue

Drupal's issue summary template has a "Release notes snippet" section, and the guidance says "Major and critical issues should have a snippet that can be pulled into the release notes." A tag, *Needs release note*, is a work order: a contributor writes the snippet in the issue summary and removes the tag. The core page on writing release notes asks each snippet to "explain what changed, who is affected, and what (if anything) the affected users need to do as a result."

The Webship issue template keeps the same section. The Web Config issue in Chapter 4 ends with "Release notes snippet: Web Config now supports Drupal ~11.4.0." The Plan issue then gathers the snippets of many issues into one body.

### OpenJDK: a sub-task per release note

OpenJDK writes its notes inside the bug tracker. "Writing the release note is the responsibility of the engineer who owns the issue. The release note should be generated before the fix is reviewed". The note is a sub-task of the main issue, its summary "a one sentence synopsis" prefixed "Release Note:", with the `release-note` label, and it is resolved as Delivered. The guide warns that "the release notes are often copied verbatim (including typos)", so the review is picky on purpose.

### Rust: a tracking issue per notable pull request

Rust labels notable pull requests `relnotes`. Each gets an auto-filed tracking issue, "Tracking issue for release notes of #xxxx: $original pr title", where contributors and the team draft the text for RELEASES.md and the blog post. In the first three weeks of beta, the release team sweeps for merged pull requests that missed the label. "The **source of truth** is the issue, not the local output of the tool."

That sweep is Rust's completeness check. It exists for the same reason the Webship check does: labels are put on by people, and people forget.

### TypeScript: the Iteration Plan

TypeScript opens an Iteration Plan issue for each release, for example "TypeScript 7.1 Iteration Plan" (#63703), with a dated table: 7.1 Beta on 2026-10-06, RC on 2026-12-01, Stable still to be dated, as of December 2026. The Iteration Plan is a schedule and a scope list, not the note. The note is the "Announcing TypeScript" blog post. It shows the other half of a Plan issue's job: it makes the release visible as a planned event before it happens.

### Kubernetes: a block in every pull request

Every Kubernetes pull request must answer "Does this PR introduce a user-facing change?" with a release-note block or `NONE`. Otherwise a bot adds `do-not-merge/release-note-label-needed`, and the change cannot merge. The guide asks authors to "Write your release notes in the past tense" and to include "action required" for upgrade steps. The release team compiles the blocks into the CHANGELOG and a searchable site.

### Python, Plone, CMake and Meson: fragments

Python keeps one small file per change in `Misc/NEWS.d/next/<section>/`, named `<datetime>.gh-issue-<issue-number>.<nonce>.rst`. "A good `NEWS` entry is one or two sentences long." Plone uses towncrier: "All non trivial changes must be accompanied by an entry in the `news` directory", named after the issue, such as `42.bugfix` or `42.feature`. CMake asks every merge request that adds a feature or changes behaviour to add `Help/release/dev/<topic>.rst`, and the maintainer consolidates the fragments at release time. Meson does the same with `docs/markdown/snippets/`.

Fragments and the Plan issue solve different halves. A fragment captures the sentence at the moment of the change, by its author. A Plan issue gathers the sentences, checks them against what was really released, and gives the owner one place to approve the whole. A project can use both: fragments in the merge requests, and a Plan issue that collects them.

### What they share

Every project in the table moves the note away from release day. None trusts a tool's output alone: Rust says the issue is the source of truth, Drupal and Webship check the released lists, Kubernetes blocks the merge. Each keeps the sentence close to the person who made the change.

## Templates you can copy

The templates below are generic. Replace `ShopDemo`, `acme/shopdemo` and the numbers with your own. Chapter 27, Templates You Can Copy, collects them with the others.

### A Plan issue template on GitHub

Save as `.github/ISSUE_TEMPLATE/plan-release.md`. GitHub offers it in the "New issue" chooser.

```markdown
---
name: Plan a release
about: Draft and approve the release notes before the tag
title: "Plan: Release ShopDemo X.Y.Z"
labels: ["plan", "release"]
---

### Release notes snippet

- feat: #123 Add a CSV export to the order list
- fix: #124 Keep the cart when a session token is renewed
- task: #125 Update acme/payments from 2.3.1 to 2.4.0

### Upgrading from X.Y.(Z-1)

Nothing to do.

### Install

`composer require acme/shopdemo:X.Y.Z`

### Completeness check

- [ ] Every issue closed since the last release tag is listed or excluded
- [ ] No issue already shipped in an earlier release is listed again
- [ ] Every listed issue carries the `shopdemo-X.Y.Z` label

### Checkpoints

- [x] File an issue about this project
- [ ] Addition/Change/Update/Fix to this project
- [ ] Testing to ensure no regression
- [ ] Automated unit/functional testing coverage
- [ ] Developer Documentation support on feature change/addition
- [ ] User Guide Documentation support on feature change/addition
- [ ] UX/UI designer responsibilities
- [ ] Accessibility and Readability
- [ ] Reviewed by a human
- [ ] Code review by maintainers
- [ ] Full testing and approval
- [ ] Credit contributors
- [ ] Review with the product owner
- [ ] Update Release Notes
- [ ] Release
```

### A Plan issue template on GitLab

Save as `.gitlab/issue_templates/plan-release.md`. GitLab lists it under "Choose a template". Quick actions at the end set the labels and the milestone when the issue is created.

```markdown
## Release notes snippet

- feat: #123 Add a CSV export to the order list
- fix: #124 Keep the cart when a session token is renewed
- task: #125 Update acme/payments from 2.3.1 to 2.4.0

## Install

    ddev composer create-project acme/shopdemo-project:X.Y.Z

## Documentation

https://example.com/docs/shopdemo

## Release notes (copy-ready HTML)

    <h3>Added</h3>
    <ul><li>feat: <a href="https://example.com/issues/123">#123</a>
    Add a CSV export to the order list</li></ul>

## Checkpoints

- [x] File an issue about this project
- [ ] Addition/Change/Update/Fix to this project
- [ ] Testing to ensure no regression
- [ ] Automated unit/functional testing coverage
- [ ] Developer Documentation support on feature change/addition
- [ ] User Guide Documentation support on feature change/addition
- [ ] UX/UI designer responsibilities
- [ ] Accessibility and Readability
- [ ] Reviewed by a human
- [ ] Code review by maintainers
- [ ] Full testing and approval
- [ ] Credit contributors
- [ ] Review with the product owner
- [ ] Update Release Notes
- [ ] Release

/label ~"plan" ~"shopdemo-X.Y.Z"
/milestone %"X.Y.Z"
```

Both templates carry the book's fifteen-line Checkpoints list (Chapter 15). The Webship `.gitlab` issue templates and the list the agents append to merge and pull requests are longer; Chapter 15 maps them. The two review lines, "Reviewed by a human" and "Code review by maintainers", are ticked only by the human who did the review. An AI agent that drafts a Plan issue leaves them unticked.

### A label script for the completeness check

On GitHub, the same check can be run with the `gh` CLI. This script labels every issue number listed in the Plan body:

```bash
#!/usr/bin/env bash
# Usage: label-plan.sh <plan-issue-number> <label>
set -euo pipefail
plan="$1"; label="$2"
gh issue view "$plan" --json body --jq .body \
  | grep -oE '#[0-9]+' | tr -d '#' | sort -un \
  | while read -r n; do
      gh issue edit "$n" --add-label "$label"
    done
```

On GitLab, the issue update endpoint takes `add_labels`, and the same loop works with `curl` or `glab`.

Chapter 30 shows which kinds of package need a Plan issue and which go straight from the change issues to the tag, and Appendix D holds the Plan issue as a file.

## Chapter Summary

- I open `Plan: Release <Project> <version>` before the tag; its body is the release-notes snippet, so the note is written and agreed before the release exists.
- The simple form is a snippet of `type: #id Title` bullets. The rollup form adds the install snippet, a docs link, the notes in Markdown and copy-ready HTML, and the Checkpoints.
- Completeness is judged from the released notes and the CHANGELOG, not from labels; the 11.0.0-rc1 rollup removed two issues that labels would have repeated.
- Labels `<project>-<version>` and `<distribution>-<version>` and the "✅ Released" comment tie each issue to its release, in both directions.
- Drupal, OpenJDK, Rust, Kubernetes, Python, Plone, CMake and Meson all draft notes before release day, in the issue, a sub-task, a tracking issue, the pull request or a fragment file.
- Plan issue templates for GitHub and GitLab are above, and in Chapter 27.

## Further reading

- Drupal: the issue summary template, with its "Release notes snippet". https://www.drupal.org/node/1155816
- Drupal: writing release notes for core releases. https://www.drupal.org/node/3306655
- Drupal: the commit format and the release-notes one-liner. https://www.drupal.org/node/3586390
- OpenJDK Developers' Guide: the "Release Notes" chapter. https://openjdk.org/guide/
- Rust Forge: how release notes are built from tracking issues. https://forge.rust-lang.org/release/release-notes.html
- TypeScript 7.1 Iteration Plan, issue #63703. https://github.com/microsoft/TypeScript/issues/63703
- Kubernetes: the contributor guide to release notes. https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md
- Python Developer's Guide: the pull request lifecycle and NEWS entries. https://devguide.python.org/getting-started/pull-request-lifecycle/
- Plone: CHANGES.md built from towncrier fragments. https://github.com/plone/Products.CMFPlone/blob/master/CHANGES.md
- CMake: release notes consolidated from fragments. https://cmake.org/cmake/help/latest/release/index.html
- Meson: the release procedure and its snippets. https://mesonbuild.com/Release-procedure.html
- Webship 11.0.0-rc1 on the GitHub mirror: the rollup note. https://github.com/webship/webship/releases/tag/11.0.0-rc1
