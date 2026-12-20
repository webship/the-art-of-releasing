# Chapter 5: The Plan Issue

---

It is release day. Jane Doe opens `git log`, copies forty commit subjects into the release form, and rewrites them from memory in an hour. She misses the one change that needs a database update. Nobody reviews the note, because the release is already out. On Monday she publishes a second note to correct the first.

A note written on release day is written by one person, in a hurry, from memory. The fix is to write it earlier, in a place where others can read it.

Open a Plan issue before the tag. Its title is `Plan: Release <Project> <version>`, and its body is the release note itself. By the time of the tag, the note has been read, corrected and agreed. The release node is a paste.

This chapter covers the simple Plan issue, the rollup form for a distribution, the completeness check, and the labels that tie each shipped issue to its release. It sets the Plan issue beside the ways other projects draft notes early, and ends with templates for GitHub and GitLab.

---

## Why a plan issue

A Plan issue gives the release a place where:

- the note is drafted while the changes are fresh;
- the maintainer can say "yes" or "not yet" before anything is published;
- the release-prep and Back to DEV merge requests have an issue to reference (Chapter 7);
- the shipped issues can be counted and labelled;
- the "✅ Released" comment has a home once the release is out.

The Plan issue is itself a change with a type. The release commit that closes it reads `task: #<plan> Release <Project> <version>`.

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

That is the whole body of a patch-release plan for a large Drupal distribution. The maintainer reads one line, and the line becomes the release node.

Three rules keep the simple form useful.

**One bullet per shipped issue, in the issue's own words.** The issue title, its commit subject and its bullet are one sentence (Chapter 13).

**No bookkeeping.** The Plan issue and the Back to DEV change are not bullets in the note. A reader does not need to know that a release was released.

**Facts, not requests.** The snippet says what the release does, not what someone hoped it would do:

```text
Before:  - Please fix the cart, it loses items sometimes
After:   - fix: #124 Keep the cart when a session token is renewed
```

## The rollup form

A distribution ships many packages at once. Its note rolls up the changes of every component since the previous distribution release, so its Plan issue carries more. A rollup body has four parts:

1. **The install snippet:** how to create a site on exactly this version.
2. **A documentation link.**
3. **The release notes, twice:** readable Markdown, and a copy-ready HTML block for a release form that takes HTML.
4. **The Checkpoints** (Chapter 15).

The notes follow the five-section skeleton of Chapter 4. Write the sorting rules down, so the same kind of change lands in the same section every time:

| Section | What goes there |
|---|---|
| Highlighted | The one change a reader must know, e.g. a suite-wide core update |
| Added | New features, recipes, tests and CI |
| Changed | Patches added or removed, content changes |
| Updates | Version and core bumps, dependency bumps |
| Fixes | Bug fixes |

Generate the HTML block from the Markdown by fixed rules: `###` becomes `<h3>`, each bullet becomes `<li>`, backticks become `<code>`, and the text is HTML-escaped. Keep the block in a fenced code block in the issue, so it is not rendered and can be copied as is.

```html
<h3>Highlighted important changes</h3>
<ul>
<li>Issue <a href="https://example.com/issues/3582190">#3582190</a>: Updated
<strong>Drupal Core</strong> to <code>~11.4.0</code> across the distribution</li>
</ul>
```

Keeping both forms costs a few minutes. It removes the last-minute conversion, where formatting errors enter a note.

### A project with no queue

Some projects have their issue queue turned off. A project template may send its issues to the profile's queue. Its Plan issue then lives in that queue, and the release merge request refers to it there. One plan, one release, one record, wherever the queue is.

## Check what really shipped

A rollup is only as good as its list. The question is simple: which closed issues have not yet shipped in a released rollup? The answer is harder, because the obvious source, the labels, is incomplete.

Judge what was released from the actual release notes and the CHANGELOG, not from labels. In one distribution's release candidate, two issues had already shipped in the beta with only their module labels. Had the labels been trusted, both would have appeared again as if they were new.

The check, step by step:

1. List every closed issue in the profile and its components since the previous rollup tag.
2. Collect the issue numbers from every released rollup: the release bodies and the CHANGELOG.
3. Remove the overlap.
4. Sort the rest into the five sections and write the bullets.
5. Label every issue that stays with `<distribution>-<version>`.
6. Enforce the label from the notes: parse every issue link out of the CHANGELOG and the Plan body, and label each one.

Step 6 is a small script. It catches the issue that was written into the note but never labelled:

```bash
#!/usr/bin/env bash
# List every work-item link in the notes, one "project iid" per line.
grep -ohE 'git\.drupalcode\.org/project/[a-z_]+/-/work_items/[0-9]+' \
  CHANGELOG.md plan-body.md \
  | sed -E 's#.*/project/([a-z_]+)/-/work_items/([0-9]+)#\1 \2#' \
  | sort -u
```

When the history uses typed commit subjects, the first step can start from git. Drupal's page on the commit format gives a one-line way to group the commits between two versions:

```bash
git log --pretty=format:%s 11.0.0-beta1..11.x | sort
```

The output is a draft, not the note. A commit list holds work readers do not need, and misses the sentence that explains why a change matters.

## Labels that tie issues to releases

Labels let a reader go from an issue to its release, and from a release to its issues. Each shipped issue carries:

- `<project>-<version>`, for the component release that shipped it;
- `<distribution>-<version>`, for the rollup that included it;
- `state::fixed`, on GitLab work items.

Then the close comment links the release: `✅ Released [shopdemo-2.4.0](<release URL>)`. The same comment goes on every rolled-up issue, so anyone following one issue learns that it shipped and where. Chapter 9 covers the close cycle.

## How other projects draft early

The Plan issue is one answer to a problem every large project has.

| Project | Where the note is drafted | Who drafts it | When |
|---|---|---|---|
| Drupal core | "Release notes snippet" in each issue | People working on the issue | Before commit |
| OpenJDK | A "Release Note:" sub-task | The engineer who owns the issue | Before review |
| Rust | An auto-filed relnotes tracking issue | Contributors and release team | During beta |
| Kubernetes | A release-note block in the PR | The PR author | Before merge |
| Python, Plone, CMake | A fragment file per change | The contributor | Before merge |

**Drupal** puts a "Release notes snippet" section in its issue summary template. A tag, *Needs release note*, is a work order: someone writes the snippet and removes the tag. A Plan issue then gathers the snippets of many issues into one body.

**OpenJDK** writes each note as a sub-task of the fix, owned by the engineer, before the fix is reviewed. The guide warns that notes "are often copied verbatim (including typos)", so the review is picky on purpose.

**Rust** labels notable pull requests `relnotes` and files a tracking issue for each. In the first weeks of beta, the release team sweeps for merged pull requests that missed the label. "The **source of truth** is the issue, not the local output of the tool." That sweep is Rust's completeness check. It exists for the same reason: people forget labels.

**Kubernetes** blocks a pull request from merging until it carries a release-note block or `NONE`.

**Python, Plone and CMake** keep one small file per change, written by the author in the same pull request. Python asks for one or two sentences. The maintainer gathers the fragments at release time.

Fragments and the Plan issue solve different halves. A fragment captures the sentence at the moment of the change. A Plan issue gathers the sentences, checks them against what was released, and gives the maintainer one place to approve the whole. A project can use both.

Every project in the table moves the note away from release day. None trusts a tool's output alone. Each keeps the sentence close to the person who made the change.

## Templates you can copy

Replace `ShopDemo`, `acme/shopdemo` and the numbers with your own. Chapter 27 collects these with the other templates.

### On GitHub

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

### On GitLab

Save as `.gitlab/issue_templates/plan-release.md`. GitLab lists it under "Choose a template". Quick actions at the end set the labels and the milestone.

```markdown
## Release notes snippet

- feat: #123 Add a CSV export to the order list
- fix: #124 Keep the cart when a session token is renewed

## Install

    composer create-project acme/shopdemo-project:X.Y.Z

## Release notes (copy-ready HTML)

    <h3>Added</h3>
    <ul><li>feat: <a href="https://example.com/issues/123">#123</a>
    Add a CSV export to the order list</li></ul>

## Checkpoints

(The fifteen-line list from the GitHub template above.)

/label ~"plan" ~"shopdemo-X.Y.Z"
/milestone %"X.Y.Z"
```

The two review lines, "Reviewed by a human" and "Code review by maintainers", are ticked only by the human who did the review. An AI agent that drafts a Plan issue leaves them unticked (Chapter 15).

### A label script

On GitHub, the `gh` CLI labels every issue number listed in the Plan body:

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

On GitLab, the issue update endpoint takes `add_labels`, and the same loop works with `curl` or `glab`. Chapter 30 shows which kinds of package need a Plan issue, and Appendix D holds it as a file.

## What to take away

- Open `Plan: Release <Project> <version>` before the tag, with the release note as its body.
- The simple form is a list of `type: #id Title` bullets; a rollup adds install, docs, HTML and Checkpoints.
- Judge what shipped from the released notes and the CHANGELOG, never from labels alone.
- Label each shipped issue with its release, and close it with a "✅ Released" comment that links there.
- Other projects draft early too: in the issue, a sub-task, the pull request or a fragment file.

## Further reading

- Drupal: the issue summary template, with its "Release notes snippet". https://www.drupal.org/node/1155816
- OpenJDK Developers' Guide: the "Release Notes" chapter. https://openjdk.org/guide/
- Rust Forge: how release notes are built from tracking issues. https://forge.rust-lang.org/release/release-notes.html
- Kubernetes: the contributor guide to release notes. https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md
- Python Developer's Guide: the pull request lifecycle and NEWS entries. https://devguide.python.org/getting-started/pull-request-lifecycle/
