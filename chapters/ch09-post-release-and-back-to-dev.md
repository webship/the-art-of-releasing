# Chapter 9: Post-Release and Back to DEV

---

A release page is up, the registry answers, and it is tempting to call the work done. It is not. Every issue that shipped still says "open" or "needs review". The branch still requires the exact versions the release pinned, so the next merge would be built against yesterday's packages. The mirror is a commit behind. The changelog still calls the shipped work "Unreleased". Nobody outside the team knows the release exists.

Post-release is the half of the release that the reader sees later: the issue that says "✅ Released" with a link, the changelog that moved forward, the announcement, the branch that is ready for the next change. This chapter covers it in the order I do it, with the mechanic at its centre that I have repeated 171 times since 2017: Back to DEV.

---

## The order after the tag

My post-release list has nine steps:

1. **Close every shipped issue**, with a "✅ Released" comment that links the release.
2. **Comment on every rolled-up issue** when the release is a distribution rollup.
3. **Back to DEV**: return the branch's pins and version to the development line.
4. **Sync the mirror**, branch and tags.
5. **Roll the CHANGELOG forward**: `[Unreleased]` becomes the released version and date.
6. **Update the project page** when the feature set changed.
7. **Announce**: a release page, the "latest releases" list, the release index.
8. **Record** the release in the worklog and the task list, with anything deliberately held back.
9. **Clean up** the test and dev builds of the round, keeping the reports.

None of these changes the code that shipped. All of them change what the next person finds.

## Closing the issues

An issue that shipped should say so, in the issue, with a link to the release. A person who lands on it from a search a year later should not have to work out from dates whether the fix is in the version they run.

### On the drupal.org node queue

For a project whose issues live on drupal.org, each shipped change issue gets three saves:

1. **Tags.** The line tag and the release tag are added (for example `<line>, <p>-<VER>`), the "Update Release Notes" mark in the Remaining tasks flips from ❌ to ✅, and the status moves to Needs review.
2. **Review queue.** The issue passes through the maintainers' review queue.
3. **Fixed.** The "Release" line flips from ❌ to ✅ with the release token linked to the release node, the status becomes Fixed, the issue is unassigned, and a comment is posted.

The Remaining tasks before and after, in the issue summary (the full list is in Chapter 15, Checkpoints):

```text
Before:
❌ Update Release Notes
❌ Release

After:
✅ Update Release Notes
✅ Release <line>, <p>-<VER>        (the <p>-<VER> token links to the release node)
```

The comment is one line and nothing more:

```html
✅ Released <a href="https://www.drupal.org/project/<p>/releases/<VER>"><p>-<VER></a>
```

The form is older than the agents that post it now. In August 2022 a post of mine about a testing command ended with the same line for that module's release, "✅ Released behat_ui-4.0.2", and a link to the release node. Of all the forms in this book, it is the one that has not changed.

The human lines stay as they are. "Reviewed by a human", "Code review by maintainers", "Full testing and approval", "Credit contributors" and "Review with the product owner" are left ❌ unless the maintainer directs otherwise at release close. An agent that closes issues does not tick them; a review claim sitting above an unticked review checkbox "is false on its face".

The status walk is also step 9 of the issue method in Chapter 28.

### On GitLab work items

Webship's modules keep their issues as GitLab work items on git.drupalcode.org. The close cycle there is a label pair, a comment and a close:

```bash
API="https://git.drupalcode.org/api/v4/projects/project%2Fwebconfig"
IID=3591752

curl -s --request PUT --header "PRIVATE-TOKEN: $TOKEN" \
  "$API/issues/$IID?add_labels=webconfig-11.0.2,state::fixed&state_event=close"

NODE="https://www.drupal.org/project/webconfig/releases/11.0.2"
curl -s --request POST --header "PRIVATE-TOKEN: $TOKEN" \
  --data-urlencode "body=✅ Released [webconfig-11.0.2]($NODE)" \
  "$API/issues/$IID/notes"
```

The comment, as it reads on the work item:

```markdown
✅ Released [webconfig-11.0.2](https://www.drupal.org/project/webconfig/releases/11.0.2)
```

Then I open the closed item in the browser and take a screenshot for the owner: the Closed state, the two labels, the comment. "The user wants to eyeball every commented issue."

### On GitHub

On GitHub the pull request's `Closes #<id>` closes the issue at merge. What is left is the Release line of the Checkpoints, ticked with a link:

```markdown
- [x] Release: released in https://github.com/webship/patches/releases/tag/<tag>
```

## Rollups

A distribution or a profile ships many component releases at once. Its release closes its own Plan issue, and then every rolled-up component issue gets the same kind of line, pointing at the rollup:

```markdown
✅ Released [webship-11.0.0-rc1](<release node of webship 11.0.0-rc1>)
```

The completeness of a rollup is judged from the actual release-node lists and the CHANGELOG, "not from labels". Labels are applied by people and agents in a hurry; "labels are incomplete". The list of what shipped is the list of what the release pages say shipped since the last released rollup. Each rolled-up issue is then tagged `webship-<version>`, so the next rollup can find it.

## Back to DEV

### The mechanic

A distribution requires its own sibling packages. While work is in progress, the branch must follow the development line of each sibling, so that a change merged in one is tested with the others the same day. A release must do the opposite: point at released, immutable versions, so that the tag installs the same way forever.

The answer is three commits and a tag:

1. On `X.Y.x`, the `composer.json` requires siblings at `X.Y.x-dev`.
2. The **release commit** changes each to `~X.Y.0` (and, where the package carries one, the `version:` field to the release).
3. The **tag** is written on the release commit. It keeps the pinned state forever.
4. The **Back to DEV** commit, minutes later, changes them back to `X.Y.x-dev`.

"The tag keeps the pinned state and the locks, the branch returns to dev."

The distribution's 10.1.5 release, on 2026-11-27, shows the rhythm. The release commit `task: #3642043 Release <Distribution> 10.1.5` landed at 07:21. The commit `chore: #3642043 Back to DEV.` landed at 07:27. Each changed 22 lines in `composer.json`. The same Plan issue number carries both, so the history reads as one act.

### 171 times since 2017

The first Back to DEV commit in the distribution's history is `Issue #2902802: Back to DEV`, on 2017-08-20. By 2026 there are 171:

| Year | Back to DEV | Year | Back to DEV |
|---|---|---|---|
| 2017 | 8 | 2022 | 15 |
| 2018 | 35 | 2023 | 14 |
| 2019 | 16 | 2024 | 13 |
| 2020 | 16 | 2025 | 22 |
| 2021 | 13 | 2026 | 19 |

2018 is the year three lines were maintained at once; each of their releases needed its own return. The subject changed with the commit format (Chapter 16, Commit Messages), from `Issue #N: Back to DEV` to `chore: #N Back to DEV.`. In the book's standard the type is `task` (Drupal core's replacement for `chore`, which remains the common Conventional Commits alias): `task: #N Back to DEV`.

### A real diff: the Webship profile, 11.0.0-rc1

On 2026-07-25 the release-prep commit `task: #3582191 Prepare Webship 11.0.0-rc1` set the released module versions at 17:47 UTC. The tag `11.0.0-rc1` was written on that commit at 17:53 UTC. The Back to DEV commit followed at 18:46 UTC (the subject's dash is replaced with a comma here):

```text
5fc6778 task: #3582192 Back to DEV, set webship.info.yml version to 11.0.x-dev
        after 11.0.0-rc1

 composer.json    | 28 ++++++++++++++--------------
 webship.info.yml |  2 +-
 2 files changed, 15 insertions(+), 15 deletions(-)
```

The `composer.json` part, cut to its first lines:

```diff
     "drupal/core": "~11.4.0",
     "drush/drush": "~13",
-    "drupal/webpatches": "~11.0.0",
-    "drupal/webconfig": "~11.0.0",
-    "drupal/webdev": "~11.0.0",
-    "drupal/webadmin": "~11.0.0",
-    "drupal/websecurity": "~11.0.0",
+    "drupal/webpatches": "11.0.x-dev",
+    "drupal/webconfig": "11.0.x-dev",
+    "drupal/webdev": "11.0.x-dev",
+    "drupal/webadmin": "11.0.x-dev",
+    "drupal/websecurity": "11.0.x-dev",
```

And the profile's own version:

```diff
 core_version_requirement: ~11.4.0
-version: 11.0.0-rc1
+version: 11.0.x-dev
 package: Webship
```

The diff is minimal on purpose. The release agents carry the rule: "NEVER reindent, reorder, or `composer normalize`". A reformatted file turns a 14-line change into a whole-file diff that nobody can review.

### Project templates: the locks stay on the tag

A project template (the package people `composer create-project` from) ships a `composer.lock` on the tag, so that a new project starts from a tested set of versions. The branch must not keep it. The Webship Project template's 11.0.0-rc1 shows both halves. The release commit `fix: #3582193 Release Webship Project 11.0.0-rc1` added the lock files:

```text
 composer.lock     | 13629 ++++++++++++++++++++
 patches.lock.json |   353 ++
```

The Back to DEV commit, 84 minutes later, removed them and returned the one pin:

```text
9b28024 chore: #3582193 Back to DEV, return webship/webship to 11.0.x-dev
        after 11.0.0-rc1

 composer.json     |     2 +-
 composer.lock     | 13629 --------------------
 patches.lock.json |   353 --
```

```diff
         "drupal/core": "~11.4.0",
-        "webship/webship": "~11.0.0"
+        "webship/webship": "11.0.x-dev"
```

### A variant: stability flags

A site template on its first alpha used stability flags instead of a dev branch name. Its release asked for alphas (`task: #3623277 Use alpha releases of the Webship packages`), and its Back to DEV, on 2026-09-15, asked for dev again:

```diff
-        "drupal/webadmin": "~12.0@alpha",
-        "drupal/webconfig": "~12.0@alpha",
+        "drupal/webadmin": "~12.0@dev",
+        "drupal/webconfig": "~12.0@dev",
```

### Who merges it

The Back to DEV change goes through a merge request on the same Plan issue, or on a new `task: Back to DEV` issue, like any other change. The owner merges it. An agent opens it and stops.

### The same idea in other ecosystems

Drupal core's own tags carried the idea in their messages for years. Its release tags read "Drupal 10.1.8" and "Merged 10.1.8.", and the next commit read "Back to dev.". The pattern is older than any one project, and each ecosystem spells it its own way.

**Maven.** The Maven Release Plugin's `release:prepare` is a Back to DEV built into the tool. It writes two commits: one that sets the release version and is tagged, and one that sets the next development version with the `-SNAPSHOT` suffix.

```text
[maven-release-plugin] prepare release shopdemo-1.4.0
[maven-release-plugin] prepare for next development iteration
```

```diff
   <groupId>com.example</groupId>
   <artifactId>shopdemo</artifactId>
-  <version>1.4.0</version>
+  <version>1.4.1-SNAPSHOT</version>
```

**npm.** The registry needs no development marker, because nobody installs from a branch by name. Some projects still bump the branch to a pre-release after a release, so that a build from the branch cannot be mistaken for the release:

```bash
npm version prepatch --preid dev --no-git-tag-version   # 1.4.0 becomes 1.4.1-dev.0
```

```diff
 {
   "name": "@acme/shopdemo",
-  "version": "1.4.0",
+  "version": "1.4.1-dev.0",
```

The Workspace does not do this. Its `1.0.x` branch keeps the last released version (`1.0.68` on 2026-12-09) until the next release pull request, because its packages are installed only from npm, by version range.

**Cargo.** The same choice, with a SemVer pre-release on the branch:

```diff
 [package]
 name = "shopdemo"
-version = "1.4.0"
+version = "1.4.1-dev"
```

**Python.** Python's version scheme has a development release segment for exactly this:

```diff
 [project]
 name = "shopdemo"
-version = "1.4.0"
+version = "1.4.1.dev0"
```

Whatever the spelling, the test is the same: a build from the branch must never claim to be the release, and the tag must never change.

### Backports are the other direction

Back to DEV returns a release branch to development. Backports carry fixes the other way, from development to a released line. Django does backports "exclusively by mergers", with the prefix `[A.B.x]` and the body line `Backport of <sha> from main.`:

```text
[1.3.x] Fixed #17028 -- Changed diveintopython.org -> diveintopython.net.

Backport of <sha> from main.
```

The Linux kernel's stable rules say what may travel that way: "It or an equivalent fix must already exist in Linux mainline (upstream)", "It must be obviously correct and tested", and "It cannot be bigger than 100 lines, with context." Both projects make the origin of every backported line traceable, which is the same respect for the record that the Back to DEV commit shows.

## Mirror sync

Webship's Drupal projects are canonical on git.drupalcode.org and mirrored on github.com/webship. After the release and the Back to DEV merge, the mirror catches up, branch and tags:

```bash
git fetch drupal
git pull --ff-only drupal 11.0.x
git push github 11.0.x
git fetch drupal --tags
git push github --tags
```

`--ff-only` refuses to merge. If the mirror has a commit the canonical branch does not, something was pushed to the wrong place, and I want to know before I push.

## The CHANGELOG roll-forward

A Keep a Changelog file has an `[Unreleased]` section on top. After the release, its items move under the new version and its date, and a fresh `[Unreleased]` stays on top. For GitHub packages this is a small pull request of its own, for example `docs: Add the 11.0.4 changelog entry` (webship/patches #91, merged 2026-11-22).

```diff
 ## [Unreleased]

+## [1.4.0] - 2026-12-09
+
 ### Fixed

 - Keep the cart total when a coupon is removed (#412).
```

Keep a Changelog's rules apply: "The latest version comes first." "The release date of each version is displayed." Dates in ISO 8601 form. The compare links at the bottom move too:

```markdown
[Unreleased]: https://github.com/acme/shopdemo/compare/1.4.0...HEAD
[1.4.0]: https://github.com/acme/shopdemo/compare/1.3.2...1.4.0
```

## The project page

When a release changes what the project does, its project page changes with it. The rule is to read the old page first: "an image or a badge is easy to drop by accident". A project page is edited rarely and read often; a lost badge or screenshot may not be noticed for months.

## The announcement

The release page is the record. The announcement is for people. Webship releases of the Workspace and webship-js get three things on webship.co:

- **A release page** with a banner image (made by a script and checked by eye) and the release body in HTML.
- **An entry in the home page's "latest releases" list**, which shows the newest webship-js, Workspace and book releases.
- **A one-clause entry in the Workspace's release index** (`core/docs/releases.md`), for example: "1.0.28 (the core: a help guide for using plugins, Nextcloud in the catalogue, the packages the plugins share kept up to date, a note on a setting a plugin no longer has)".

The website has its own release rules, and the announcement obeys them: a night window, a verified backup first, no cache rebuild after a content deploy, and the cache warmed afterwards. An announcement that takes the site down for its readers is worse than a late one.

The world's announcements carry the same parts in different words. The Rust blog puts the upgrade command in the first screen (`rustup update stable`) and closes with "Many people came together to create Rust 1.100.1. We couldn't have done it without all of you.", linking a permanent thanks page. Greg Kroah-Hartman's stable kernel mails say who must act in one line: "All users of the 6.12 kernel series must upgrade." Debian's point-release announcement says what the release is not: "Please note that the point release does not constitute a new version of Debian 13 but only updates some of the packages included." Debian's public release checklist keeps the post-release work on the list itself, with items such as "Ensure that updates to the release-notes appear on the website" and "Notify the Mirror team of an upcoming Release". Fedora goes further back: an approved change gets its release-notes ticket at proposal time, so the announcement is not written from memory.

## The record and the cleanup

Every release ends in the worklog: the release order, the versions, and anything deliberately held. "Record the release order and anything deliberately held in the task list ... so a later session inherits the reason." A package left out of a train is a decision; without the note it looks like an accident.

Then the builds go. Test and dev builds of the round are disposable: remove them, keep the reports. A machine full of old test sites slows the next round and hides the one site that matters.

## The comparison

| Project | After the tag | The branch after | The announcement |
|---|---|---|---|
| Webship | ✅ Released comment per issue | Back to DEV commit | release page, home list, index |
| Drupal core | release node | "Back to dev." | blog post per minor |
| Maven projects | release:perform | next -SNAPSHOT | project's own |
| Django | security and release posts | backports `[A.B.x]` | weblog |
| Linux stable | mail per release | stable rules | "must upgrade" line |
| Debian | point-release notes | (packages) | announcement and checklist |
| Rust | thanks page | next train | blog with upgrade command |

## A post-release checklist you can copy

```markdown
## After <package> <version>

- [ ] Every shipped issue: release label, closed, "✅ Released [<p>-<VER>](<url>)".
- [ ] Checkpoints: Release line ticked and linked; human lines untouched.
- [ ] Rollup: every rolled-up issue commented and tagged <rollup>-<version>.
- [ ] Back to DEV MR opened: pins to x-dev, version to X.Y.x-dev, locks removed.
- [ ] Mirror synced: branch with --ff-only, then tags.
- [ ] CHANGELOG: [Unreleased] rolled into [<version>] - <YYYY-MM-DD>.
- [ ] Project page checked against its old version, updated if the features changed.
- [ ] Announcement shipped inside the website's deploy rules.
- [ ] Worklog: order, versions, anything held and why.
- [ ] Test and dev builds of the round removed; reports kept.
```

Chapter 31 covers the changelog roll-forward in full, and Appendix D holds the Back to DEV merge request and the closing comment as files.

## Chapter Summary

- Post-release is what the reader sees later: closed issues with links, a changelog that moved, a branch ready for the next change, and an announcement.
- Every shipped issue gets a one-line "✅ Released" comment linking the release, and its Release line flips to ✅. The human review lines are never ticked by an agent.
- Rollup completeness comes from release pages and the CHANGELOG, not from labels.
- Back to DEV is the core mechanic: the release commit pins, the tag freezes the pinned state and the locks, and the branch returns to dev minutes later. 171 times since 2017-08-20.
- Keep the diff minimal: no reindent, no reorder, no normalise.
- Maven's `-SNAPSHOT`, npm and Cargo pre-releases and Python's `.dev0` are the same idea in other ecosystems; Drupal core's tags said "Back to dev." for years.
- Sync the mirror with `--ff-only`, roll the CHANGELOG forward, check the project page against the old one, announce inside the site's rules, write down what was held, and clean up.

## Further reading

- Rajab Natshah, "Web Interactive Command to setup Behat UI for your Drupal project" (2022): the Released line. https://natshah.com/blog/web-interactive-command-setup-behat-ui-your-drupal-project
- Drupal: the format of the git commit message (commit types). https://www.drupal.org/node/3586390
- Drupal core on GitHub (mirror of the release tags and commits). https://github.com/drupal/drupal/commits/10.1.x
- Django: committing code, including backports. https://docs.djangoproject.com/en/dev/internals/contributing/committing-code/
- Linux kernel: stable kernel rules. https://www.kernel.org/doc/html/latest/process/stable-kernel-rules.html
- Linux 6.12.12 stable announcement (LWN copy). https://lwn.net/Articles/1007440
- Debian 13.8 point release announcement. https://www.debian.org/News/2026/20261121
- Debian: release checklist for trixie. https://wiki.debian.org/Teams/ReleaseTeam/ReleaseCheckList/TrixieCheckList
- Fedora: Changes policy. https://docs.fedoraproject.org/lt/operations/changes_policy/
- Rust 1.100.1 announcement. https://blog.rust-lang.org/2026/11/27/Rust-1.100.1/
- Rust: thanks pages. https://thanks.rust-lang.org/
- Keep a Changelog 1.1.0. https://keepachangelog.com/en/1.1.0/
- Semantic Versioning 2.0.0. https://semver.org/
- Web Config 11.0.2 release node. https://www.drupal.org/project/webconfig/releases/11.0.2
- Webship patches: CHANGELOG roll-forward pull request #91. https://github.com/webship/patches/pull/91
- Webship Project template repository. https://github.com/webship/webship-project
- Webship Workspace releases. https://github.com/webship/workspace/releases
