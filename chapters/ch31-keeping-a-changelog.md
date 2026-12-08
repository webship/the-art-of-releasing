# Chapter 31: Keeping a Changelog

---

A release note is read once, on the day. A changelog is read for years, by someone who needs to know when a thing changed and why: a developer bisecting a regression, a site owner planning an upgrade across five versions, a maintainer asked whether a fix ever reached an older line. The release note answers "what is new". The changelog answers "what happened, in order".

Chapter 6, Writing the Release Notes, covers the note. Chapter 9, Post-Release and Back to DEV, shows the roll-forward commit. This chapter is about the file itself: who reads it, why every branch keeps its own, how the `[Unreleased]` section moves forward, how to draft it from git history without letting git history write it, and what the real CHANGELOG.md files of a large distribution show after years of use. It ends with a checklist.

---

## Two readers, two documents

The changelog and the release note look alike and serve different people. Keep a Changelog 1.1.0 defines the file plainly: "a curated, chronologically ordered list of notable changes for each version of a project".

| | Release note | Changelog |
|---|---|---|
| Reader | a person deciding whether to update | a person tracing a change over time |
| When read | on the release day | any day, often years later |
| Scope | one version | every version, newest first |
| Lives | release page (drupal.org node, GitHub release, blog) | a file in the repository, per branch |
| Tone | short, outcome first, install line | complete, one line per change, linked |

Big projects keep both, and say so. Kubernetes compiles `CHANGELOG/CHANGELOG-1.37.md`, and its GitHub release only links to it: "See the CHANGELOG for more details." PHP publishes an announcement page per minor version, with before-and-after code, and a separate ChangeLog generated from the `NEWS` file, one line per change, each ending with its author. Ruby on Rails keeps a CHANGELOG per gem and builds each GitHub release by concatenating them. Laravel mirrors its weekly GitHub releases in a `CHANGELOG.md` that carries an "[Unreleased]" compare link at the top.

My own practice has the same two layers. The release node or GitHub release is the note. CHANGELOG.md in the repository is the record, and every note of the distribution I have released since 2016 links to it under "Updated Change log file" (128 notes carry that line, Chapter 4, Thirteen Years of Release Notes). The patches packages make the split strict: the GitHub release is a bare list, and "that narrative belongs in the CHANGELOG and in the issue itself".

## One file per branch

A project with several maintained lines keeps one CHANGELOG.md on each release branch, and each file describes only its own branch. The rule fits in one line: one CHANGELOG.md per branch, and a file on branch X reflects only branch X.

The reason is practical. A fix released as 10.1.5 and 11.0.5 on the same day (Chapter 10, Ladders, Lines and Weekly Trains) is one change with two version numbers. A single file across branches has to interleave `11.0.5`, `10.1.5`, `11.0.4` and `10.1.4` by date, and a reader on 10.1.x must skip every other heading. A file per branch reads straight down. Symfony does the same at another scale, with one `CHANGELOG-X.Y.md` per minor version in the repository root.

Each file names its branch in its header, so a copy pasted elsewhere still says where it came from:

```markdown
# Changelog

All notable changes on the `11.4.x` branch of `acme/shopdemo-patches`,
newest first. The format follows Keep a Changelog 1.1.0 and the project
uses Semantic Versioning.

## [Unreleased]

## [11.4.1] - 2026-10-01

### Removed

- fix: Remove the core patch for #3465033 from core 11.4.9 on
  ([#14](https://example.com/acme/shopdemo-patches/pull/14))

[Unreleased]: https://example.com/acme/shopdemo-patches/compare/11.4.1...11.4.x
[11.4.1]: https://example.com/acme/shopdemo-patches/compare/11.4.0...11.4.1
```

The header is also where a branch file goes wrong first. When a new branch is cut from an old one, its CHANGELOG.md comes along with the old branch's name. As of December 2026, the `12.0.x` branch of webship/patches lists `12.0.17` down to its first 12.0 tags under a header that still reads "Changelog: webship/patches (`11.0.x`)". The entries are right; the title is a copy. When I cut a branch, the header changes in the same commit.

## `[Unreleased]` on top, and the roll-forward

Keep a Changelog asks to "Keep an `Unreleased` section at the top". It is the one section that changes every week, and its life has three steps.

**Every change adds its line.** The merge request that makes a change adds its entry under `[Unreleased]`, in the same commit. The `AGENTS.md` file I ship in version-style packages tells every AI agent in the repository the same thing: read CHANGELOG.md first, "add an `## [Unreleased]` entry on every change", keep the commit format, never bump or tag without approval. A person reads the same file. The entry is written while the author still remembers why.

**The release moves it.** In the release-prep merge request (Chapter 7, Pre-Release: The Gates Before the Tag), the `[Unreleased]` items move under `## [X.Y.Z] - YYYY-MM-DD`, an empty `[Unreleased]` stays on top, and the compare links at the bottom move with them. For a package whose release has no prep commit (a tag-only patches package on GitHub), the move is a small pull request after the tag, for example `docs: Add the 11.0.4 changelog entry` (webship/patches #91, merged 2026-11-22).

**What shipped is never changed.** A released section records what a version contained. Its wording may be made clearer, but a change is never moved into or out of a version after the tag, the way Semantic Versioning treats a broken release: never modify the released version.

The step that gets skipped is the second one, and only for packages that move it after the tag. As of December 2026 the `11.4.x` branch of webship/drupal-patches still holds, under `[Unreleased]`, the one change that shipped as 11.4.1 on 2026-10-01, and it has no `[11.4.1]` or `[11.4.0]` heading at all. The GitHub release exists; the record does not say so. A roll-forward that is "optional, via PR", as the release agents put it, is the first step to be forgotten. My rule since: the roll-forward pull request is opened in the same hour as the release, and the release is not reported done until it exists.

## Generating a draft from git history

Keep a Changelog is blunt about the shortcut: "Using commit log diffs as changelogs is a bad idea: they're full of noise." That is true of a log full of `wip` and `fix typo`. It is less true of a log where every subject is an issue title in the form `type: #issue Summary` (Chapter 16, Commit Messages), squashed one per merge request. Such a log is already a list of changes. It needs grouping, filtering and an editor, not a rewrite.

So I generate a **draft** and edit it. The method, which I also keep as an AI agent so a person and a robot run the same steps:

1. **Work in a fresh clone** with every tag fetched, never in someone's working copy.
2. **Find the release branches**, named `MAJOR.MINOR.x`.
3. **For each branch, find its tags**: those reachable from the branch that start with its `MAJOR.MINOR.` prefix, sorted as versions, with pre-releases before the release they lead to.
4. **For each pair of adjacent tags, list the commits between them**, merges left out. The newest tag to the branch head is `[Unreleased]`.
5. **Keep the subjects verbatim.** Do not reword a commit subject or strip its `#N` reference. The issue number is the link back to the reason.
6. **One pull request per branch**, titled like `docs: #<issue> Add CHANGELOG.md for the <branch> branch`, with the Checkpoints at the end.
7. **On a release, regenerate on the release branch** as part of the release change, so the new tag lands under its own heading.

I add two steps to the generation, because a draft is not a changelog. **Drop the release plumbing**: "Back to DEV", the release commit itself and changelog housekeeping are not changes (Chapter 6). And **group by kind**, so the draft arrives in Keep a Changelog sections instead of date order.

The script below does all of that. It needs only bash and git. Run it in a clone with every tag fetched:

```bash
#!/usr/bin/env bash
# changelog-draft.sh: draft a Keep a Changelog file for one release branch
# from its tags and commit subjects. Read it, edit it, then commit it.
#
#   changelog-draft.sh 1.4.x https://github.com/acme/shopdemo > CHANGELOG.md
#   changelog-draft.sh --raw 1.4.x       # verbatim subjects, no grouping
set -euo pipefail

raw=0
if [ "${1:-}" = "--raw" ]; then raw=1; shift; fi
branch="${1:?usage: changelog-draft.sh [--raw] <branch> [repo-url]}"
url="${2:-}"
ref="origin/$branch"
git rev-parse -q --verify "$ref" >/dev/null || ref="$branch"
prefix="${branch%x}"

# Version order: 1.4.0-beta2 < 1.4.0-beta10 < 1.4.0-rc1 < 1.4.0 < 1.4.1.
mapfile -t tags < <(git tag --merged "$ref" | grep -F "$prefix" \
  | grep -E "^v?${prefix//./\\.}[0-9]" | sed 's/-/~/' | sort -V | sed 's/~/-/')

# Release plumbing is not a change: drop it from every section.
plumbing='back to dev|^[a-z]+: #?[0-9]* ?release |changelog'

section() {  # print the heading a commit subject belongs under
  local s="$1" type="${1%%:*}" text="${1#*: }"
  text="${text#\#* }"                       # drop a leading "#123 "
  case "$s" in *SA-CORE*|*SA-CONTRIB*|*CVE-*|*GHSA-*) echo Security; return;; esac
  [ "$type" = "$s" ] && text="$s"           # no "type:" prefix
  case "$text" in
    Remove*|Delete*|Drop*) echo Removed; return;;
    Deprecate*) echo Deprecated; return;;
  esac
  case "$type" in
    feat) echo Added; return;; fix) echo Fixed; return;;
  esac
  case "$text" in
    Add*) echo Added ;; Fix*) echo Fixed ;; *) echo Changed ;;
  esac
}

entries() {  # $1 = git range, $2 = text when empty; print one version body
  local subs
  subs=$(git log "$1" --no-merges --format='%s' | grep -Eiv "$plumbing" || true)
  if [ -z "$subs" ]; then [ -n "${2:-}" ] && printf '%s\n\n' "$2"; return 0; fi
  if [ "$raw" -eq 1 ]; then printf '%s\n\n' "$subs" | sed 's/^./- &/'; return; fi
  local h
  for h in Added Changed Deprecated Removed Fixed Security; do
    local out=""
    while IFS= read -r s; do
      [ "$(section "$s")" = "$h" ] && out+="- $s"$'\n'
    done <<< "$subs"
    if [ -n "$out" ]; then printf '### %s\n\n%s\n' "$h" "$out"; fi
  done
  return 0
}

echo "# Changelog"
echo
echo "All notable changes on the \`$branch\` branch, newest first."
echo "The format follows Keep a Changelog 1.1.0; versions follow SemVer."
echo
n=${#tags[@]}
echo "## [Unreleased]"
echo
if [ "$n" -gt 0 ]; then entries "${tags[n-1]}..$ref"; fi
for ((i = n - 1; i >= 0; i--)); do
  cur="${tags[i]}"
  echo "## [$cur] - $(git log -1 --format=%as "$cur")"
  echo
  if [ "$i" -gt 0 ]; then entries "${tags[i-1]}..$cur" "- No change."
  else printf -- '- The first release on the `%s` branch.\n\n' "$branch"; fi
done

if [ -n "$url" ] && [ "$n" -gt 0 ]; then
  echo "[Unreleased]: $url/compare/${tags[n-1]}...$branch"
  for ((i = n - 1; i >= 1; i--)); do
    echo "[${tags[i]}]: $url/compare/${tags[i-1]}...${tags[i]}"
  done
  echo "[${tags[0]}]: $url/releases/tag/${tags[0]}"
fi
```

Run on a fresh clone of webship/drupal-patches on 2026-12-09, it prints the record the real file is missing:

```bash
git clone --filter=blob:none https://github.com/webship/drupal-patches.git
cd drupal-patches
bash changelog-draft.sh 11.4.x https://github.com/webship/drupal-patches
```

```markdown
## [Unreleased]

## [11.4.1] - 2026-10-01

### Removed

- fix: Remove the Drupal Core patch for #3465033 from Drupal 11.4.9 on

## [11.4.0] - 2026-07-26

- The first release on the `11.4.x` branch.

[Unreleased]: https://github.com/webship/drupal-patches/compare/11.4.1...11.4.x
[11.4.1]: https://github.com/webship/drupal-patches/compare/11.4.0...11.4.1
[11.4.0]: https://github.com/webship/drupal-patches/releases/tag/11.4.0
```

Compare it with the line the maintainer actually wrote for that change in the branch's file: "Remove the Drupal Core patch for #3465033 from Drupal 11.4.9 on: core #3507570, committed to 11.4.x after 11.4.8, rewrites `AddItemToToolbar` and handles the divider; the patch no longer applies. This release requires `drupal/core >=11.4.9 <11.5`, so sites on 11.4.8 and older keep 11.4.0 with the patch." The draft has the right version, date, section and subject. Only a person could add the second sentence, and the second sentence is the one a site owner on 11.4.8 needs. That is the division of labour: the script finds every change and puts it in the right place; the editor adds the consequence.

Three limits of a generated draft, so nobody trusts it too far:

- **The draft is only as good as the subjects.** A subject that says `Update composer.json` produces an entry that says nothing. The fix is upstream, in the issue title (Chapter 13, Notifications and the Issue Title).
- **Merge-commit repositories differ.** The script lists non-merge commits, which is right for squash merges. A project that merges with merge commits and keeps every work-in-progress commit needs `--first-parent` and the merge subjects instead.
- **Links need full URLs in a file.** GitHub turns `#14` into a link in an issue, a pull request or a release body, but not inside a Markdown file in the repository. So a bare `#N` belongs only where GitHub links it, never in a file such as `CHANGELOG.md`. The webship/patches file links every number in full: `[#3070343](https://www.drupal.org/i/3070343)`.

Other ecosystems solved the same problem with tools, and each makes a different choice about who writes the line:

| Tool or practice | Who writes the line | When | Used by |
|---|---|---|---|
| release-please | the commit subject | a standing Release PR | npm CLI |
| semantic-release | the commit subject | at release, fully automatic | many npm packages |
| Changesets | the PR author, in a small file | at PR time | Svelte, webpack, Astro |
| Fragment files (`blurb`, towncrier) | the PR author, one file per change | at PR time | CPython, Prettier |
| GitLab changelog trailers | a `Changelog:` trailer in the commit | at release, via API | GitLab projects |
| GitHub generated notes | the PR title | at release | Bootstrap, Jest |
| drupal-mrn | the commit subject and its credits | at release | Drupal contrib |
| `[Unreleased]` in the same MR | the MR author, in CHANGELOG.md | at merge | Laravel, Tailwind CSS, my packages |

The survey of tools and libraries behind Chapter 20 reached a conclusion that fits my experience: "Let contributors write their own release note at PR time." CPython's devguide gives the rule for that line: "Start with a verb in the imperative mood that says what kind of change it is", and "A good `NEWS` entry is one or two sentences long." A generator is the safety net that finds the change nobody wrote down.

## What a large distribution's changelogs show

Advice about changelogs is cheap. On 2026-12-09 I read every CHANGELOG file of the large Drupal distribution I have released since 2016: its profile, its project template, its modules, recipes, site templates and themes, and its two patches packages. That is 136 repositories and 683 branches, of which 388 are release branches. Every file was read on every release branch, measured by script, and checked against its git history. A spot check of ten files on the canonical GitLab matched the GitHub mirrors.

### Who keeps one

**94 of the 388 release branches carry a changelog; 294 do not.** By repository, 64 of 135 have one on at least one branch. The split follows the generations of the project, not the size of the package:

| Family | Changelog | Since |
|---|---|---|
| The distribution profile | on 11 of its 15 branches, house format | 2017-04-10 |
| Recipes and site templates (53 repositories) | on every release branch, Keep a Changelog | 2026-07-09 |
| The two patches packages | on every branch, one file per branch | 2026-07-02 |
| The project template | on 3 of 11 branches, two formats | 2026-07-12 |
| The classic modules and every theme | never, on any branch | none |

For the classic modules and the themes, the drupal.org release node is the only record. A one-bullet note ("task: #3641969 Use caret constraints with ^11.4 || ^12.0 to allow Drupal 11.5 and Drupal 12") is all the history a reader gets. For a one-line change that is enough. For the reader who needs the reason, it is not.

### Four formats in one family

The same product family writes four kinds of heading:

```text
# 11.0.4                                  the profile: bare version, no date
## [1.0.9] - 2026-11-26                   recipes: Keep a Changelog
## [11.0.66] - 2026-12-09                 patches: dated, one flat list
# 11.0.15                                 the template, on one branch
## [9.2.5] - 2026-11-23                   the same template, on another branch
```

The profile's own format is older than Keep a Changelog 1.0 (2017-06). It uses the five sections of my release notes ("Highlighted important changes since", "Added since", "Changed since", "Updates since", "Fixes since"), and in nine years it has never carried a date in a heading or an `[Unreleased]` section: the file was written in the release-prep commit, not as work landed. The recipes use Keep a Changelog 1.1.0 with ISO dates, `[Unreleased]` on top and complete compare links at the bottom. Nothing is wrong with any single format. Four of them mean a reader learns the file again for each package.

### What the files are good at

**The changelog is the fuller record.** Compared version by version with the release nodes, the recipe changelogs say more. One admin recipe's 1.0.7 release node has one bullet: stop granting the authenticated role admin permissions. Its changelog names the five permissions, why the editorial roles keep them, and the step an existing site must take: "Recipes cannot revoke permissions, so existing sites keep them until an admin runs `drush role:perm:remove authenticated '…'`." That sentence is the one a site owner needs, and it is only in the file.

**The project template's changelog is a bill of materials.** Each version opens with one sentence of what the tag locks: "Ships [the distribution] 11.0.4 on Drupal core 11.4.13, with the starter site template at 1.0.13." The component note is the atom, the distribution note rolls the atoms up, and the template's changelog says which atoms a tag ships.

**The record is long because the work is long.** The profile's 10.1.x file is 724 KB and 11,695 lines. It holds 2,979 short issue links and 575 contributor credits. 248 commits have touched it across all branches, all of them mine.

### Where they drift

The same reading found the gaps. I list them because every one of them is a rule in this chapter now.

- **The busy day skips the file.** On 2026-11-27 the distribution released 11.0.5, 10.1.5 and 9.2.4 on the same day, and its project template released three versions with them. None of the six has a changelog section. The 11.0.5 tag's own CHANGELOG.md ends at 11.0.4. The release notes are complete; the record stops a version short on every line.
- **A stale `[Unreleased]`.** An AI module's file stops at 2.0.15 while 2.0.16 and 2.0.17 are tagged, under an empty `[Unreleased]`. Another module's `[Unreleased]` still lists work that shipped in two later releases. The core patches package's files were generated once, on 2026-07-06, and never rolled forward: on all nine branches the newest tag has no section, and its commits sit under `[Unreleased]`.
- **Inherited history hides the line.** Each new branch of the profile was cut from the previous one, so the 10.1.x file runs back to 2016, and `# 10.1.0-alpha1` sits directly above `# 10.0.5`. A reader cannot tell where one line ends. The 11.0.x branch fixed it by starting a fresh file at 11.0.0-alpha1 (2026-04-29): 686 lines instead of 11,695.
- **Merge debris.** The 10.0.x file holds a whole block, from 9.0.3 down to 8.7.0, twice.
- **Small inconsistencies add up.** "Fixes since" in one version and "Fixed since" in the next; the issue number before the type on one branch and after it on another in the same week; `8.8.12` in the file for the release drupal.org calls `8.x-8.12`.
- **Bookkeeping crept in.** The recipe files list "Set the recipe version to `1.0.12`" and the README badge update. My release notes exclude that plumbing; the changelogs never adopted the rule.

### Generated, then written

The two patches packages tell the most useful story. Both files were generated from git history on 2026-07-02, one per branch, under a rule never to hand-edit a released section but to regenerate it. The modules patches package then broke the rule. Its maintainers rewrote each generated line into a paragraph: what broke, which patch, what a site on an older version should do. The file became far more useful, and a roll-forward commit after every release keeps it current (`docs: Roll CHANGELOG.md into the 11.0.65 and 11.0.66 releases`). Its header still says "Generated from git history", which is no longer true. The core patches package kept the rule and went stale.

The lesson I took is the method of the previous section: generate the draft, so nothing is missed, and let a person write the consequence before the release. After the release, the shipped facts stay; the wording may be improved, and the header must say how the file is made.

### The components' release notes

The changelogs are half of the record. The other half is the release notes of the components themselves, and there are many more of them. Between 2016 and 2026 I wrote 3,792 release nodes for 87 components of the distribution, about eighteen for every release of the distribution itself, and 1,075 of them in 2026 alone. Most are one bullet: between 63 and 80 per cent in every year.

Their history follows the distribution's notes with a lag of a few months. They began as commit lines with "from A to B" (2016), grew launch pages with screenshots for new components (2018), settled into a one-line update ledger with short issue links (2020 to 2024), gained a frame of badges, a documentation box and a local setup block (2025), and in 2026 became the house bullet, `type: #issue Summary` in the imperative, with the pipeline and the test report of the tagged commit. The change text stayed short; the frame around it grew.

Two findings matter for any project. Credits were in roughly one component note in three from 2017 to 2025, and in 5 of 1,075 in 2026, because the new bullet form had no place for a name; the distribution's own notes kept a `By:` line and the components did not. And in ten years only seven component notes named a security advisory, in four different spellings.

### Then and now

| Year | The changelog | The component release note |
|---|---|---|
| 2017 | Born with an update guide; five sections from July | Linked issue, "from A to B", first screenshots and credits |
| 2018 to 2020 | Linked issues, then credits, then short links | Launch notes for new components; short links standard by 2020 |
| 2021 to 2024 | A stability sentence; bold names, code versions | The one-line update ledger; a documentation box |
| 2025 | `By:` credits and commit types | Badges, a local setup block; the type arrives, past tense gives way to the imperative |
| 2026 | A fresh file per major; Keep a Changelog for recipes; generated per-branch files for the patches packages, then rewritten as prose | Test evidence of the tagged run; "No functional changes" said plainly; work-item links |

Across nine years the movement is the same in both columns: from a log of what was done to a record of what it means for the reader, from unlinked to linked, from no type to a commit type, and from the flagship alone to every package.

### How the two work together

The release note is the announcement and the proof of one release: the install command, the pipeline and the test report of that run, one line per issue with its link. The changelog is the history: every release in one file, the consequence of each change, the step an existing site must take. Since 2026 both start from the Release notes snippet of the Plan issue (Chapter 5). Where a release has one change, the two are the same sentence. Where it has more, the changelog is the fuller one. The distribution's roll-up copies the component release notes, word for word, so one issue reads the same in the component, the distribution and the template. The patches packages invert the weight on purpose: the GitHub release is a bare list, and the narrative lives in the changelog and the issue.

### What I would tell any project

1. Decide which file is the record and say so in both. The release note links its changelog section; the changelog links the release.
2. Write the entry in the change that makes it, under `[Unreleased]`, and roll it forward in the release commit.
3. Make the release fail without it: a CI check that the newest tag has a section, and that `[Unreleased]` is empty right after a tag.
4. Date every version heading, and name the version the way the package manager does.
5. Start a fresh file at each major, with a link to the previous major's file.
6. Keep one format across a product family; add your own sections inside Keep a Changelog, not beside it.
7. Write consequences, not commit subjects. Generate the draft, edit it for the reader, and say in the header how the file is made.
8. Put the upgrade step in both places: the changelog keeps it, the release note is read first.
9. Give security lines one fixed form: whose advisory, which identifier, what to run.
10. Keep the credits in the record; the changelog in the tag does not change.
11. Give every package a changelog, not only the flagship.
12. Do not leave one-off mirror releases that only say "see the other site".

## The entry itself

One line per change, in the same words as the issue title and the commit subject. The settled rule of this book (Chapter 16) is that one summary serves as the issue title, the commit subject and the release-note line; the changelog entry is the fourth use of it. In my files:

- **The form is `type: #issue Summary`**, imperative, no trailing period in the subject part. Kubernetes asks for the past tense; Webship writes the imperative because the entry is the commit subject. Choose one per project.
- **The section comes from the kind of change**: `feat` to Added, `fix` to Fixed, a removal to Removed, a version bump or a behaviour change to Changed. A distribution that moves many dependencies may keep a separate Updates section, as my release notes have since 2017 (Chapter 6).
- **Security changes go under Security** and name the advisory (`SA-CORE-...`, `CVE-...`, `GHSA-...`). Keep a Changelog: "If you do nothing else, list deprecations, removals, and any breaking changes in your changelog."
- **The consequence follows the subject** when a reader must act: "so sites on 11.4.8 and older keep 11.4.0 with the patch."
- **Plumbing stays out**: no Plan issue, no version bump, no Back to DEV, no changelog housekeeping.
- **Credit goes in the issue and the release note**, through the `By:` or `Co-authored-by:` trailers (Chapter 23, Credit Where It Is Due). Rails and PHP end each changelog line with its author; a project may do the same, and should do it for every line or none.
- **No `AI-Generated: Yes` line.** That disclosure belongs in commits and merge requests, never in a release note or a changelog entry.

## A checklist

Copy it into the release-prep merge request or the Plan issue:

```markdown
### Changelog

- [ ] CHANGELOG.md exists on this release branch and its header names the branch
- [ ] The header says Keep a Changelog 1.1.0 and Semantic Versioning (or CalVer)
- [ ] `## [Unreleased]` is on top; every change since the last tag has a line
- [ ] Draft regenerated from git (`changelog-draft.sh <branch>`); nothing missing
- [ ] Each line: `type: #issue Summary`, the issue linked with a full URL
- [ ] Lines grouped as Added / Changed / Deprecated / Removed / Fixed / Security
- [ ] Breaking changes, deprecations and removals stated, with what to do
- [ ] Security lines name the advisory (SA, CVE or GHSA)
- [ ] No release plumbing (Plan issue, version bump, Back to DEV)
- [ ] `[Unreleased]` moved to `## [X.Y.Z] - YYYY-MM-DD`; empty `[Unreleased]` kept
- [ ] Compare links at the bottom updated for the new version
- [ ] Released sections list exactly what each tag shipped
- [ ] Same-day releases on several lines: one section on every line
- [ ] Tag-only package: the roll-forward PR opened within the hour of the tag
- [ ] The release note links this file
```

## Chapter Summary

- The release note is for the person deciding to update; the changelog is the record for the person tracing a change years later. Keep both, as Kubernetes, PHP, Rails, Laravel and my own packages do.
- Each release branch keeps its own CHANGELOG.md, whose header names the branch. A header copied from an older branch is the first sign of drift.
- In a large distribution, 94 of 388 release branches carry a changelog. The files are the fuller record where they exist, and they drift exactly where a release day is busy: six same-day releases of 2026-11-27 have no section.
- `[Unreleased]` sits on top. Every merge request adds its line, the release moves the section under a dated version, and released sections are never rewritten. The roll-forward after a tag-only release is the step most often forgotten.
- A generated draft, grouped and stripped of release plumbing, finds every change and its version; a person adds the consequence. The script in this chapter does it with bash and git.
- One summary serves as the issue title, the commit subject, the release-note line and the changelog entry.

## Further reading

- Keep a Changelog 1.1.0: the format, `[Unreleased]` and the six sections. https://keepachangelog.com/en/1.1.0/
- Semantic Versioning 2.0.0: never modify a released version. https://semver.org/
- Conventional Commits 1.0.0: the subject format a changelog can group. https://www.conventionalcommits.org/en/v1.0.0/
- The format of the Git commit message (Drupal): commit types and `By:` trailers. https://www.drupal.org/node/3586390
- webship/patches: a changelog per branch, every number linked. https://github.com/webship/patches
- webship/drupal-patches: one branch per core minor. https://github.com/webship/drupal-patches
- Kubernetes: a changelog per minor version. https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.37.md
- PHP ChangeLog: generated from NEWS, one line per change. https://www.php.net/ChangeLog-8.php
- PHP NEWS: the source file of the ChangeLog. https://github.com/php/php-src/blob/master/NEWS
- CPython NEWS.d: one file per change, managed with blurb. https://github.com/python/cpython/tree/main/Misc/NEWS.d
- CPython pull request lifecycle: how to write a NEWS entry. https://devguide.python.org/getting-started/pull-request-lifecycle/
- Laravel CHANGELOG.md: weekly releases with an Unreleased link. https://github.com/laravel/framework/blob/13.x/CHANGELOG.md
- Rails 8.1.4.1: a release assembled from per-gem changelogs. https://github.com/rails/rails/releases/tag/v8.1.4.1
- Symfony 7.4.25: a release with a changelog since the previous patch. https://github.com/symfony/symfony/releases/tag/v7.4.25
- release-please: a standing Release PR. https://github.com/googleapis/release-please
- semantic-release: release notes from commits. https://semantic-release.gitbook.io/semantic-release
- Changesets: a changelog line per pull request. https://changesets.dev/guide/getting-started
- Prettier changelog_unreleased: a fragment template. https://github.com/prettier/prettier/blob/main/changelog_unreleased/TEMPLATE.md
- GitHub generated release notes: `.github/release.yml`. https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes
- GitLab changelogs: the `Changelog:` trailer. https://docs.gitlab.com/user/project/changelogs/
- drupal-mrn: release notes from Drupal commit credits. https://github.com/mglaman/drupal-mrn
