# Chapter 9: Post-Release and Back to DEV

It is Tuesday morning. Jane Doe tagged ShopDemo 2.4.0 last night, and the release page is up. A user finds the coupon bug in the tracker, still marked "open", and asks whether the fix is in 2.4.0. The branch still pins the versions the release used, so the next merge builds against old packages. The changelog still calls the shipped work "Unreleased".

The tag is not the end of a release. This chapter covers the half that people see later: closed issues with links, a branch ready for the next change, a changelog that moved, and an announcement. At its centre is the step every versioned release repeats: Back to DEV.

---

## The order after the tag

The post-release list has nine steps:

1. **Close every shipped issue**, with a "✅ Released" comment that links the release.
2. **Comment on every rolled-up issue** when the release is a distribution rollup.
3. **Back to DEV**: return the branch's pins and version to the development line.
4. **Sync the mirror**, branch and tags.
5. **Roll the CHANGELOG forward**: `[Unreleased]` becomes the released version and date.
6. **Update the project page** when the feature set changed.
7. **Announce** the release.
8. **Record** the release in the worklog, with anything held back on purpose.
9. **Clean up** the test and dev builds of the round, keeping the reports.

None of these changes the code that shipped. All of them change what the next person finds.

## Close the issues with a link

A shipped issue says so, in the issue, with a link to the release. A person who finds it a year later should not have to guess from dates whether the fix is in their version.

### On the drupal.org node queue

On drupal.org, each shipped issue gets three saves. First, the line tag and the release tag are added, the "Update Release Notes" mark flips from ❌ to ✅, and the status moves to Needs review. Second, the issue passes through the maintainers' review queue. Third, the "Release" line flips to ✅ with the release token linked, the status becomes Fixed, the issue is unassigned, and a comment is posted.

The Remaining tasks before and after (Chapter 15, Checkpoints, has the full list):

```text
Before:
❌ Update Release Notes
❌ Release

After:
✅ Update Release Notes
✅ Release <line>, <p>-<VER>        (the <p>-<VER> token links to the release node)
```

The comment is one line:

```html
✅ Released <a href="https://www.drupal.org/project/<p>/releases/<VER>"><p>-<VER></a>
```

The human lines stay as they are. "Reviewed by a human", "Code review by maintainers", "Full testing and approval", "Credit contributors" and "Review with the product owner" stay ❌ unless the maintainer says otherwise. An agent that closes issues does not tick them. A review claim above an unticked review box is false on its face.

The status walk is also step 9 of the issue method in Chapter 28.

### On GitLab work items

Projects that keep their issues as GitLab work items close them with two labels, a comment and a close:

```bash
API="https://git.drupalcode.org/api/v4/projects/project%2F<project>"
IID=<work item number>

curl -s --request PUT --header "Authorization: Bearer $TOKEN" \
  --data-urlencode "add_labels=<project>-<VER>,state::fixed" \
  --data-urlencode "state_event=close" \
  "$API/issues/$IID"

NODE="https://www.drupal.org/project/<project>/releases/<VER>"
curl -s --request POST --header "Authorization: Bearer $TOKEN" \
  --data-urlencode "body=✅ Released [<project>-<VER>]($NODE)" \
  "$API/issues/$IID/notes"
```

Then open the closed item in the browser and look: the Closed state, the two labels, the comment. Check every commented issue by eye.

### On GitHub

On GitHub, `Closes #<id>` in the pull request closes the issue at merge. What is left is the Release line of the Checkpoints, ticked with a link:

```markdown
- [x] Release: released in https://github.com/<owner>/<repo>/releases/tag/<tag>
```

## Rollups

A distribution ships many component releases at once. Its release closes its own Plan issue. Then every rolled-up component issue gets the same line, pointing at the rollup:

```markdown
✅ Released [<distribution>-<version>](<release node of the rollup>)
```

Check a rollup against the release pages and the CHANGELOG, not against labels. People and agents add labels in a hurry, and labels are incomplete. What shipped is what the release pages say shipped since the last rollup. Then tag each rolled-up issue `<distribution>-<version>`, so the next rollup can find it.

## Back to DEV

### Why the branch goes back

A distribution requires its sibling packages. During development, the branch follows the development line of each sibling, so a change merged in one is tested with the others the same day. A release does the opposite. It points at released versions that never change, so the tag installs the same way forever.

The answer is three commits and a tag:

1. On `X.Y.x`, the `composer.json` requires siblings at `X.Y.x-dev`.
2. The **release commit** changes each to `~X.Y.0` (and, where the package carries one, the `version:` field to the release).
3. The **tag** is written on the release commit. It keeps the pinned state forever.
4. The **Back to DEV** commit, minutes later, changes them back to `X.Y.x-dev`.

A large Drupal distribution's 10.1.5 release, on 2026-11-27, shows the rhythm. The release commit `task: #3642043 Release <Distribution> 10.1.5` landed at 07:21. The commit `chore: #3642043 Back to DEV.` landed at 07:27. The same Plan issue number carries both, so the history reads as one act.

When several lines are maintained at once, each release on each line needs its own return. In the book's commit standard (Chapter 16, Commit Messages) the subject is `task: #N Back to DEV`. Drupal core uses `task` where Conventional Commits uses `chore`.

### What the diff looks like

For a sample distribution, the Back to DEV diff is small:

```diff
     "drupal/core": "~11.4.0",
-    "shopdemo/shopdemo_base": "~2.4.0",
-    "shopdemo/shopdemo_shop": "~2.4.0",
+    "shopdemo/shopdemo_base": "2.4.x-dev",
+    "shopdemo/shopdemo_shop": "2.4.x-dev",
```

```diff
 core_version_requirement: ~11.4.0
-version: 2.4.0
+version: 2.4.x-dev
```

Keep the diff minimal. Never reindent, reorder or `composer normalize` in a release or Back to DEV commit. A reformatted file turns a ten-line change into a whole-file diff that nobody can review.

### Locks stay on the tag

A project template (the package people `composer create-project` from) ships a `composer.lock` on the tag, so a new project starts from a tested set of versions. The branch does not keep it. The Webship Project template's 11.0.0-rc1 shows both halves: the release commit added `composer.lock` and `patches.lock.json`, and the Back to DEV commit, 84 minutes later, removed them and returned the one pin:

```diff
         "drupal/core": "~11.4.0",
-        "webship/webship": "~11.0.0"
+        "webship/webship": "11.0.x-dev"
```

A site template on its first alpha can use stability flags instead of a dev branch name. The release asks for `~12.0@alpha`, and the Back to DEV asks for `~12.0@dev` again.

### Who merges it

Back to DEV goes through a merge request, on the same Plan issue or on a new `task: Back to DEV` issue, like any other change. The maintainer merges it. An agent opens it and stops.

### The same idea in other ecosystems

Drupal core's tags carried the idea for years. A release tag read "Drupal 10.1.8", and the next commit read "Back to dev.". Each ecosystem spells it its own way.

**Maven.** The Maven Release Plugin's `release:prepare` writes two commits: one that sets the release version and is tagged, and one that sets the next development version with the `-SNAPSHOT` suffix.

```text
[maven-release-plugin] prepare release shopdemo-1.4.0
[maven-release-plugin] prepare for next development iteration
```

```diff
-  <version>1.4.0</version>
+  <version>1.4.1-SNAPSHOT</version>
```

**npm.** Nobody installs from a branch by name, so the registry needs no development marker. Some projects still bump the branch to a pre-release, so a build from the branch cannot pass for the release:

```bash
npm version prepatch --preid dev --no-git-tag-version   # 1.4.0 becomes 1.4.1-dev.0
```

**Cargo and Python.** Cargo uses a SemVer pre-release (`version = "1.4.1-dev"`). Python's version scheme has a development release segment for exactly this (`version = "1.4.1.dev0"`).

Whatever the spelling, the test is the same. A build from the branch must never claim to be the release, and the tag must never change.

### Backports go the other way

Back to DEV returns a release branch to development. Backports carry fixes the other way, from development to a released line. Django does backports "exclusively by mergers", with the prefix `[A.B.x]` and the body line `Backport of <sha> from main.`:

```text
[1.3.x] Fixed #17028 -- Changed diveintopython.org -> diveintopython.net.

Backport of <sha> from main.
```

The Linux kernel's stable rules say what may travel that way: "It or an equivalent fix must already exist in Linux mainline (upstream)", "It must be obviously correct and tested", and "It cannot be bigger than 100 lines, with context." Both projects keep the origin of every backported line traceable.

## Sync the mirror

Many projects are canonical on one forge and mirrored on another. After the release and the Back to DEV merge, the mirror catches up, branch and tags:

```bash
git fetch canonical
git pull --ff-only canonical 2.4.x
git push mirror 2.4.x
git fetch canonical --tags
git push mirror --tags
```

`--ff-only` refuses to merge. If the mirror has a commit the canonical branch lacks, something went to the wrong place, and you need to know before the push.

## Roll the changelog forward

A Keep a Changelog file has an `[Unreleased]` section on top. After the release, its items move under the new version and its date, and a fresh `[Unreleased]` stays on top. On a package with protected branches this is a small pull request of its own, such as `docs: Add the 1.4.0 changelog entry`.

```diff
 ## [Unreleased]

+## [1.4.0] - 2026-12-09
+
 ### Fixed

 - Keep the cart total when a coupon is removed (#412).
```

Keep a Changelog's rules apply: "The latest version comes first." "The release date of each version is displayed." Dates are in ISO 8601 form. The compare links at the bottom move too:

```markdown
[Unreleased]: https://github.com/acme/shopdemo/compare/1.4.0...HEAD
[1.4.0]: https://github.com/acme/shopdemo/compare/1.3.2...1.4.0
```

Chapter 31 covers the changelog roll-forward in full.

## Check the project page

When a release changes what the project does, the project page changes with it. Read the old page first: an image or a badge is easy to drop by accident. A project page is edited rarely and read often, so a lost badge may go unnoticed for months.

## Announce it

The release page is the record. The announcement is for people. It can be a release page on the project's website, an entry in a "latest releases" list, a line in a release index, a mail or a blog post.

If the announcement goes on a website, follow the site's own deploy rules: a quiet window, a verified backup first, the cache warmed afterwards. An announcement that takes the site down is worse than a late one.

The world's announcements carry the same parts in different words. The Rust blog puts the upgrade command in the first screen (`rustup update stable`) and closes by thanking the people who made the release, with a link to a permanent thanks page. Greg Kroah-Hartman's stable kernel mails say who must act in one line: "All users of the 6.12 kernel series must upgrade." Debian's point-release announcement says what the release is not: "Please note that the point release does not constitute a new version of Debian 13 but only updates some of the packages included." Debian's release checklist keeps the post-release work on the list itself, with items such as "Ensure that updates to the release-notes appear on the website".

## Write it down, then clean up

Every release ends in the worklog: the release order, the versions, and anything held back on purpose, so the next person inherits the reason. A package left out of a train is a decision. Without the note it looks like an accident.

Then the builds go. Test and dev builds are disposable: remove them, keep the reports. Old test sites slow the next round and hide the one site that matters.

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

Appendix D holds the Back to DEV merge request and the closing comment as files.

## What to take away

- Close every shipped issue with a one-line "✅ Released" comment that links the release.
- An agent never ticks the human review lines.
- Check a rollup against the release pages and the CHANGELOG, not against labels.
- Back to DEV: the release commit pins, the tag keeps the pinned state, and the branch returns to dev minutes later.
- A build from the branch must never pass for the release, in any ecosystem.
- Sync the mirror with `--ff-only`, roll the changelog forward, announce, write down what was held, and clean up.

## Further reading

- Django: committing code, including backports. https://docs.djangoproject.com/en/dev/internals/contributing/committing-code/
- Linux kernel: stable kernel rules. https://www.kernel.org/doc/html/latest/process/stable-kernel-rules.html
- Debian: release checklist for trixie. https://wiki.debian.org/Teams/ReleaseTeam/ReleaseCheckList/TrixieCheckList
- Keep a Changelog 1.1.0. https://keepachangelog.com/en/1.1.0/
- Drupal: the format of the git commit message (commit types). https://www.drupal.org/node/3586390
