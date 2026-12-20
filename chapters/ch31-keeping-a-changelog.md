# Chapter 31: Keeping a Changelog

A site owner runs ShopDemo 2.1 and wants to move to 2.6. Before she starts, she wants to know which of the five releases in between changed the checkout, and whether any of them asks for a manual step. The release pages are scattered across two years, and each one talks only about its own day. The repository has no CHANGELOG.md. She spends an afternoon reading commit logs.

A release note is read once, on the day. A changelog is read for years, by someone who needs to know when something changed and why: a developer bisecting a regression, a site owner planning an upgrade across five versions, a maintainer asked whether a fix reached an older line. The release note answers "what is new". The changelog answers "what happened, in order".

Chapter 6 covers the note, and Chapter 9 shows the roll-forward commit. This chapter is about the file itself: who reads it, why every branch keeps its own, how the `[Unreleased]` section moves forward, how to draft it from git history without letting git history write it, and where changelogs drift. It ends with a checklist.

---

## Two readers, two documents

The changelog and the release note look alike but serve different people. Keep a Changelog 1.1.0 defines the file plainly: "a curated, chronologically ordered list of notable changes for each version of a project".

| | Release note | Changelog |
|---|---|---|
| Reader | a person deciding whether to update | a person tracing a change over time |
| When read | on the release day | any day, often years later |
| Scope | one version | every version, newest first |
| Lives | release page (registry, forge release, blog) | a file in the repository, per branch |
| Tone | short, outcome first, install line | complete, one line per change, linked |

Big projects keep both. Kubernetes compiles a `CHANGELOG/CHANGELOG-1.37.md`, and its GitHub release only links to it. PHP publishes an announcement page per minor version, and a separate ChangeLog generated from its `NEWS` file. Ruby on Rails keeps a CHANGELOG per gem and builds each GitHub release from them. Laravel mirrors its weekly releases in a `CHANGELOG.md` with an "[Unreleased]" compare link on top.

Some packages make the split strict. A patches package can publish a bare list as its release body and keep the narrative, the why, in the changelog and the issue.

## One file per branch

A project with several maintained lines keeps one CHANGELOG.md per release branch, and a file on branch X describes only branch X.

The reason is practical. A fix released as 10.1.5 and 11.0.5 on the same day is one change with two version numbers. A single file across branches has to interleave `11.0.5`, `10.1.5`, `11.0.4` and `10.1.4` by date, and a reader on 10.1.x must skip every other heading. A file per branch reads straight down. Symfony does the same with one `CHANGELOG-X.Y.md` per minor version.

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

The header is also where a branch file first goes wrong. A new branch cut from an old one brings the old branch's CHANGELOG.md, title and all, so the new branch's entries sit under the old branch's name. When a branch is cut, change the header in the same commit.

## `[Unreleased]` on top, and the roll-forward

Keep a Changelog asks you to "Keep an `Unreleased` section at the top". It is the one section that changes every week. Its life has three steps.

**Every change adds its line.** The merge request that makes a change adds its entry under `[Unreleased]`, in the same commit. An `AGENTS.md` file in the repository can tell every AI agent the same thing: read CHANGELOG.md first, add an `[Unreleased]` entry on every change. The entry is written while the author still remembers why.

**The release moves it.** In the release-prep merge request (Chapter 7), the `[Unreleased]` items move under `## [X.Y.Z] - YYYY-MM-DD`, an empty `[Unreleased]` stays on top, and the compare links at the bottom move with them. For a tag-only package with no prep commit, the move is a small pull request after the tag, such as `docs: Add the 11.0.4 changelog entry`.

**What shipped is never changed.** A released section records what a version contained. Its wording may become clearer, but no change moves into or out of a version after the tag.

The step that gets skipped is the roll-forward after a tag-only release. The release exists on the forge, while the file still lists its changes under `[Unreleased]`. A roll-forward that is "optional" is the first step forgotten. The rule: open the roll-forward pull request within the hour of the release, and count the release as unfinished until it exists.

## Drafting from git history

Keep a Changelog is plain about the shortcut: "Using commit log diffs as changelogs is a bad idea: they're full of noise." That is true of a log full of `wip` and `fix typo`. It is less true of a log where every subject is an issue title in the form `type: #issue Summary` (Chapter 16), squashed one per merge request. Such a log is already a list of changes. It needs grouping, filtering and an editor, not a rewrite.

So generate a **draft** and edit it:

1. **Work in a fresh clone** with every tag fetched, never in someone's working copy.
2. **Find the release branches**, named `MAJOR.MINOR.x`.
3. **For each branch, find its tags**: those reachable from the branch that start with its `MAJOR.MINOR.` prefix, sorted as versions, with pre-releases before the release they lead to.
4. **For each pair of adjacent tags, list the commits between them**, merges left out. The newest tag to the branch head is `[Unreleased]`.
5. **Keep the subjects verbatim.** Do not reword a subject or strip its `#N` reference. The issue number is the link back to the reason.
6. **Drop the release plumbing**: "Back to DEV", the release commit itself and changelog housekeeping are not changes (Chapter 6).
7. **Group by kind**, so the draft arrives in Keep a Changelog sections instead of date order.
8. **On a release, regenerate on the release branch** as part of the release change, so the new tag lands under its own heading.

The script below does all of that with bash and git. Run it in a clone with every tag fetched:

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

On a patches package's `11.4.x` branch, it prints:

```markdown
## [Unreleased]

## [11.4.1] - 2026-10-01

### Removed

- fix: Remove the core patch for #3465033 from core 11.4.9 on

## [11.4.0] - 2026-07-26

- The first release on the `11.4.x` branch.

[Unreleased]: https://example.com/acme/shopdemo-patches/compare/11.4.1...11.4.x
[11.4.1]: https://example.com/acme/shopdemo-patches/compare/11.4.0...11.4.1
[11.4.0]: https://example.com/acme/shopdemo-patches/releases/tag/11.4.0
```

The draft has the right version, date, section and subject. What it cannot write is the consequence. The maintainer adds it by hand: "This release requires `drupal/core >=11.4.9 <11.5`, so sites on 11.4.8 and older keep 11.4.0 with the patch." That second sentence is the one a site owner on 11.4.8 needs. The script finds every change and puts it in place; the editor adds what it means.

A generated draft has three limits.

**It is only as good as the subjects.** A subject that says `Update composer.json` produces an entry that says nothing. The fix is upstream, in the issue title (Chapter 13).

**Merge-commit repositories differ.** The script lists non-merge commits, which is right for squash merges. A project that keeps every work-in-progress commit needs `--first-parent` and the merge subjects instead.

**A file needs full URLs.** GitHub turns `#14` into a link in an issue or a release body, but not inside a Markdown file in the repository. In `CHANGELOG.md`, link every number in full: `[#3070343](https://www.drupal.org/i/3070343)`.

### Tools that write the line

Other ecosystems solved the same problem with tools. Each makes a different choice about who writes the line:

| Tool or practice | Who writes the line | When | Used by |
|---|---|---|---|
| release-please | the commit subject | a standing Release PR | npm CLI |
| semantic-release | the commit subject | at release, fully automatic | many npm packages |
| Changesets | the PR author, in a small file | at PR time | Svelte, webpack, Astro |
| Fragment files (`blurb`, towncrier) | the PR author, one file per change | at PR time | CPython, Prettier |
| GitLab changelog trailers | a `Changelog:` trailer in the commit | at release, via API | GitLab projects |
| GitHub generated notes | the PR title | at release | Bootstrap, Jest |
| drupal-mrn | the commit subject and its credits | at release | Drupal contrib |
| `[Unreleased]` in the same MR | the MR author, in CHANGELOG.md | at merge | Laravel, Tailwind CSS |

CPython's devguide gives the rule for that line: "Start with a verb in the imperative mood that says what kind of change it is", and "A good `NEWS` entry is one or two sentences long." A generator is the safety net that finds the change nobody wrote down.

## Where changelogs drift

A reading of every CHANGELOG file across one large Drupal distribution, on every release branch, found the same gaps that appear in many projects. Each is now a rule.

**Many packages keep none.** Modules and themes often rely on their release page alone. A one-bullet note is enough for a one-line change, but not for a reader who needs the reason.

**The busy day skips the file.** When several lines release on the same day, the release notes are complete and the changelogs stop a version short on every line.

**`[Unreleased]` goes stale.** A file stops two releases short under an empty `[Unreleased]`, or lists work that shipped long ago. A file generated once and never rolled forward is the worst case.

**Inherited history hides the line.** A branch cut from the previous one carries its whole history, so `10.1.0-alpha1` sits directly above `10.0.5` and a reader cannot tell where one line ends. Starting a fresh file at each major fixes it.

**Formats multiply.** One product family may use a bare version heading in one package, Keep a Changelog in another, and a dated flat list in a third. No single format is wrong; with several, a reader learns the file again for each package.

**Bookkeeping creeps in.** "Set the version to 1.0.12" and badge updates appear as entries. They are release plumbing.

The same reading found what changelogs do well. They are the fuller record. One recipe's release page had one bullet: stop granting the authenticated role admin permissions. Its changelog named the permissions, why editorial roles keep them, and the step an existing site must take: "Recipes cannot revoke permissions, so existing sites keep them until an admin runs `drush role:perm:remove authenticated '…'`." A site owner needs that sentence, and it was only in the file.

A project template's changelog can also serve as a bill of materials. Each version opens with one sentence of what the tag locks: which distribution version, on which core, with which site template.

### Generated, then written

One patches package had its changelog generated from git history, under a rule never to hand-edit a released section. Its maintainers broke the rule. They rewrote each generated line into a short paragraph: what broke, which patch, what a site on an older version should do. The file became much more useful, and a roll-forward after every release kept it current. Its sibling package kept the rule and went stale.

The lesson is the method of the previous section: generate the draft so nothing is missed, and let a person write the consequence before the release. After the release the shipped facts stay, the wording may improve, and the header says how the file is made.

## Advice for any project

1. Decide which file is the record and say so in both. The release note links its changelog section; the changelog links the release.
2. Write the entry in the change that makes it, under `[Unreleased]`, and roll it forward in the release commit.
3. Make the release fail without it: a CI check that the newest tag has a section, and that `[Unreleased]` is empty right after a tag.
4. Date every version heading, and name the version the way the package manager does.
5. Start a fresh file at each major, with a link to the previous major's file.
6. Keep one format across a product family; add your own sections inside Keep a Changelog, not beside it.
7. Write consequences, not commit subjects. Generate the draft, edit it for the reader, and say in the header how the file is made.
8. Put the upgrade step in both places: the changelog keeps it, the release note is read first.
9. Give security lines one fixed form: whose advisory, which identifier, what to run.
10. Give every package a changelog, not only the flagship.

## The entry itself

One line per change, in the words of the issue title and the commit subject. One summary serves as the issue title, the commit subject and the release-note line (Chapter 16); the changelog entry is its fourth use.

The form is `type: #issue Summary`, in the imperative. Kubernetes asks for the past tense instead; choose one per project.

The section comes from the kind of change: `feat` to Added, `fix` to Fixed, a removal to Removed, a version bump or a behaviour change to Changed. A distribution that moves many dependencies may keep a separate Updates section (Chapter 6).

Security changes go under Security and name the advisory (`SA-CORE-...`, `CVE-...`, `GHSA-...`). Keep a Changelog: "If you do nothing else, list deprecations, removals, and any breaking changes in your changelog."

When a reader must act, the consequence follows the subject: "so sites on 11.4.8 and older keep 11.4.0 with the patch."

Leave out the plumbing (Plan issue, version bump, Back to DEV, changelog housekeeping) and the `AI-Generated: Yes` line, which belongs in commits and merge requests only. Credit goes in the issue and the release note (Chapter 23). Rails and PHP end each changelog line with its author; a project may do the same, for every line or none.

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

## What to take away

- The release note serves the person deciding to update; the changelog serves the person tracing a change years later.
- Keep one CHANGELOG.md per release branch, with the branch named in its header.
- Every change adds its line under `[Unreleased]`, and the release moves the section under a dated version.
- The roll-forward after a tag-only release is the step most often forgotten; open it within the hour.
- Generate the draft from typed commit subjects, then let a person add the consequence.

## Further reading

- Keep a Changelog 1.1.0: the format, `[Unreleased]` and the six sections. https://keepachangelog.com/en/1.1.0/
- Conventional Commits 1.0.0: the subject format a changelog can group. https://www.conventionalcommits.org/en/v1.0.0/
- CPython pull request lifecycle: how to write a NEWS entry. https://devguide.python.org/getting-started/pull-request-lifecycle/
- Laravel CHANGELOG.md: weekly releases with an Unreleased link. https://github.com/laravel/framework/blob/13.x/CHANGELOG.md
- Changesets: a changelog line per pull request. https://changesets.dev/guide/getting-started
