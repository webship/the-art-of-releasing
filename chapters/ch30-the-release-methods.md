# Chapter 30: The Release Methods

Jane Doe maintains three packages: a module, a front-end library repackaged for Composer, and a project template. She releases them all the same way: bump the version in `composer.json`, tag, publish. The module's registry ignores the bump and reads the tag. The library now claims a version its upstream never had. And the template gets a release nobody needed, because nothing in the template itself had changed.

Chapters 5 to 9 walk the stages of one release: the Plan issue, the notes, the gates, the tag, the close. That is what every release shares. This chapter is about what differs. A module, a theme, a recipe, a library, a distribution, a patches package and a project template share one skeleton, but each kind has its own trap: where the version lives, what the registry reads, which pipeline proves it, and whether the branch must return to development afterwards. The examples are Drupal and Composer packages, but the same questions apply to an npm package, a Python wheel or a Rust crate. The methods come from the Webship projects, which publish each one as a release agent in github.com/webship/ai-agents.

---

## One skeleton, seven kinds

Every method here runs the same eleven steps. Only the details change:

1. **Ask before you start.** The maintainer says go for this package and this version. Release packages one at a time.
2. **Release only what changed.** A package with no code change since its last tag gets no release. A CI-only change usually needs none either: say so and stop.
3. **Prepare the release commit**, only when the version lives in a file (see the next section).
4. **Green CI on the exact commit**, read job by job (Chapter 7, Pre-Release: The Gates Before the Tag).
5. **An annotated tag**, pushed to the canonical remote and to the mirror, read back from both (Chapter 8, The Release: Tag, Package, Publish).
6. **The tag's own pipeline green**, including the last reporting job.
7. **The registry answers** for the new version.
8. **The release page** on the registry or the forge.
9. **The close cycle** on every shipped issue: release label, "✅ Released" comment, status walk.
10. **Back to DEV**, again only when the version lives in a file (Chapter 9, Post-Release and Back to DEV).
11. **Mirror sync and credit**: branches and tags fast-forwarded to the mirror, contributors credited on the issues.

The seven kinds, side by side:

| Kind | Version lives in | Plan issue | Back to DEV | Registry |
|---|---|---|---|---|
| Module | the tag (usually) | no | only if versioned | drupal.org |
| Theme | the tag or `.info.yml` | no | only if versioned | drupal.org |
| Recipe, site template | the tag or `composer.json` | yes | only if versioned | drupal.org |
| Library | the tag | no | no | Packagist |
| Distribution profile | `composer.json`, `.info.yml` | yes | yes | drupal.org, Packagist |
| Patches package | the tag | no | no | Packagist |
| Project template | the tag or `composer.json` | yes | only if versioned | drupal.org |

The notes take a different shape for each kind, as Chapter 6, Writing the Release Notes, explains: one bullet per issue for a component, Added, Changed and Fixed for a template, a bare list for a patches package, five sections for a distribution.

## First question: where does the version live?

Every method starts here, because the answer decides whether the release needs commits of its own.

A **tag-only** package carries no version string in its tree. The registry reads the version from the tag. Packagist works this way, and so does the drupal.org packager, which injects the version into the archive and treats an alpha, beta or rc tag as a pre-release. The method is short: tag, release page, close cycle. There is no release commit and no Back to DEV, and nobody adds a `version` field.

A **version-in-file** package carries its version in `composer.json`, an `.info.yml`, a `package.json`, a `Cargo.toml` or a `pyproject.toml`. npm, crates.io and PyPI all read it from the file. The tag and the file must agree, so the release needs a commit that sets the version and, in a family of packages, pins the siblings. After the tag, a second commit returns the branch to development.

Before any release, check which kind it is:

```bash
#!/usr/bin/env bash
# release-kind.sh: tag-only or version in the file?
set -euo pipefail
found=0
for f in composer.json package.json Cargo.toml pyproject.toml *.info.yml; do
  [ -f "$f" ] || continue
  if grep -Eq '^[[:space:]]*"?version"?[[:space:]]*[:=]' "$f"; then
    echo "version-in-file: $f: $(grep -Em1 '"?version"?[[:space:]]*[:=]' "$f")"
    found=1
  fi
done
[ "$found" -eq 0 ] && echo "tag-only: the registry reads the version from the tag"
```

When a project carries the version in two files, both move. A Drupal installation profile has it in `composer.json` and in its `.info.yml`, and either is easy to miss.

## Method: a module

A module is the smallest unit and the most frequent release. It has **no Plan issue**: it goes straight from the merged change issues to the CI-gated tag, the release page and the close cycle. The notes come from the change issues themselves.

The runbook, for a tag-only module with a GitHub mirror:

```bash
P=shopdemo_cart; VER=2.0.7; BR=2.0.x
PREV=$(git describe --tags --abbrev=0 "origin/$BR")
git log --format='%s' "$PREV..origin/$BR"   # the change issues: the notes

SHA=$(git rev-parse "origin/$BR")
# Gate: the pipeline on this exact commit, read per job (Chapter 7).
git tag -a "$VER" "$SHA" -m "$P $VER"
git push origin "$VER" && git push github "$VER"
git ls-remote origin "refs/tags/$VER"; git ls-remote github "refs/tags/$VER"
```

Then wait for the tag pipeline. The release is not done until every job of that pipeline is green, including the last one, which may publish a test report long after the tests. If the tag's pipeline goes red, that tag does not become a release: fix it and cut the next one.

The release page is a list, one bullet per shipped issue, ordered by importance:

```html
<ul>
<li>task:
<a href="https://www.drupal.org/i/1234567">#1234567</a>
  Update ShopDemo Cart to support Drupal ~11.4.0</li>
</ul>
```

The list carries only the real change issues, never the release plumbing (no Plan or Back to DEV line). Leave "Security update" unticked unless a person is running a security release. On drupal.org, a project without security advisory coverage must tick "This release will not be covered for security advisories", or a stable release is refused.

The close cycle depends on where the issues live. On GitLab work items it is two API calls per issue:

```bash
API=https://gitlab.example.com/api/v4; proj="acme%2F$P"
REL="https://www.example.com/acme/$P/releases/$VER"
curl -s -X PUT -H "Authorization: Bearer $GITLAB_TOKEN" \
  --data-urlencode "add_labels=$P-$VER,state::fixed" \
  --data-urlencode "state_event=close" "$API/projects/$proj/issues/$IID"
curl -s -X POST -H "Authorization: Bearer $GITLAB_TOKEN" \
  --data-urlencode "body=✅ Released [$P-$VER]($REL)" \
  "$API/projects/$proj/issues/$IID/notes"
```

On the drupal.org node queue the same cycle runs in the browser (Chapter 9 shows it). A version-style module adds a version-bump merge request before the tag and a Back to DEV merge request after it.

The last step is credit. Credit follows participation visible on the public issue. Being on the team is not participation.

## Method: a theme

A theme is released like a module. The differences are in the gate and in the files.

The gate is front-end: libraries, templates, ESLint, Stylelint, CSpell, and sometimes a build with Storybook or component previews. Do not assume a module's lint setup transfers; theme scripts often differ.

Build output stays out of the release commit, unless the repository already tracks it. A version-style theme carries its version in `<theme>.info.yml`, and sometimes `composer.json`. Bump every file that carries it, and return all of them in Back to DEV.

In a family, release the theme before the recipe that requires it, so the recipe can pin it.

## Method: a recipe or site template

A Drupal recipe is a Composer package of type `drupal-recipe` that installs and configures a set of modules. A site template is a recipe that builds a whole site. Both exist as tag-only and as version-style packages.

Whatever the form, one CI job matters more than the rest: a job that installs the site from the recipe and asserts that the expected content came up. A recipe that passes lint and fails to install is not releasable.

The version-style form adds a Plan issue whose body is the release-notes snippet (Chapter 5, The Plan Issue), and a release-prep merge request made of four small commits:

1. `composer.json`: the version and every sibling pin from `x-dev` to `~X.Y.0`, as a minimal diff.
2. `README.md`: the version badge and the pipeline link.
3. `CHANGELOG.md`: the `[Unreleased]` items move under the new version (Chapter 31, Keeping a Changelog).
4. `AGENTS.md`: the instructions for any AI agent in the repository (read the changelog first, keep the commit format, never bump or tag without approval).

After the merge, one check proves the pins:

```bash
# A released composer.json keeps no development constraint.
if grep -nE '"[^"]+": *"[^"]*x-dev"' composer.json; then
  echo "x-dev constraint left in a release: stop"; exit 1
fi
```

Then gate on three pipelines, not one: the merge request pipeline, the branch pipeline on the merged head, and the tag pipeline. They run on different commits and sometimes different jobs. A merge request pipeline can read all green while path-filtered jobs sit `manual` and never run. A `manual` job is not failed, but it is not passed either. Gate the tag on the branch pipeline of the merged head.

In a train of pre-releases, each component takes its own next free number: a component at `beta2` goes to `beta3`. Read the next number from the server with a version-aware sort, because as plain text `beta10` sorts before `beta2`.

Recipe notes follow the Added, Changed, Fixed form, with one plain sentence on top, and they carry the known caveats. A known installer issue is no reason to delay a release, but leave it out of the notes and every installer hits it unwarned.

## Method: a library

A front-end library repackaged for a package manager is the one kind whose version the maintainer does not choose. **The version is the upstream version.**

When upstream releases a new version, tag that version verbatim. When only the packaging changed, add a fourth segment: `47.6.2` becomes `47.6.2.1`, then `47.6.2.2`. Consumers write `~47.6.2`, which admits the packaging revisions and refuses the next minor. Never invent a version upstream does not have: a repackaged library at `2.0.0` when upstream is at 1.44 is a lie the consumer cannot detect.

For Composer, the package itself has four rules, each learned from a failure:

| Rule | What went wrong without it |
|---|---|
| `"type": "drupal-library"` | `type: library` installs into `vendor/` and Drupal reports the library missing |
| `extra.installer-name` for nested paths | the root project had to add its own `installer-paths` line |
| no `require` of `drupal/core` | one such line can pull a whole framework into an install that only needed one file |
| `replace` when repackaging a public name | both packages install and one silently wins |

The licence is part of the gate. Keep the upstream licence exactly, and read it again before every upstream bump. If upstream moves to a licence the project cannot ship, stop following upstream at the last compatible release.

A green tag proves nothing about whether the library can be found. The proof runs in a real project:

```bash
ddev composer require acme/shopdemo-slider:5.9.3.1
ls -d web/libraries/shopdemo-slider

# Every file the consuming module declares exists on disk.
grep -rhoE "/libraries/[A-Za-z0-9._/-]+\.(js|css)" \
  web/modules/contrib/shopdemo/*.libraries.yml | sort -u \
  | while read -r f; do
      [ -f "web$f" ] && echo "OK   $f" || echo "MISS $f"
    done
```

Without a registry webhook, a person must submit or update the package. A tool that cannot verify the publish says so; it never claims one.

## Method: a patches package

A patches package is a Composer package that carries no code, only a list of patches for other packages, usually one branch per target line.

Keep one branch per line, for example one per Drupal core minor (`11.4.x`, `12.0.x`), with SemVer inside it (`11.4.0`, `11.4.1`). The gate is the patches applying: a workflow checks that every patch file exists and applies, and a red branch usually means a patch no longer applies. The release body is a list and nothing else: no headings, no summary paragraph. The narrative belongs in CHANGELOG.md and in the issue.

The release, entirely through the GitHub API:

```bash
R=acme/shopdemo-patches; B=11.4.x
CUR=$(git tag --merged "origin/$B" --sort=-v:refname | grep -E '^11\.4\.' | head -1)
NEXT="${CUR%.*}.$(( ${CUR##*.} + 1 ))"          # 11.4.1 -> 11.4.2
gh run list --repo "$R" --branch "$B" --limit 1  # the gate: the patches apply

sha=$(git rev-parse "origin/$B")
obj=$(gh api "repos/$R/git/tags" --method POST -f tag="$NEXT" \
  -f message="$NEXT" -f object="$sha" -f type=commit --jq .sha)
gh api "repos/$R/git/refs" --method POST -f ref="refs/tags/$NEXT" -f sha="$obj"

gh release create "$NEXT" --repo "$R" --title "$NEXT" \
  --notes-file notes.md --latest=false --verify-tag
gh release edit "$NEXT" --repo "$R" --latest     # Latest, set on purpose
```

The `--latest=false` then `--latest` pair has a reason. Tags of a newer line, even a placeholder, sort above the current line, so the forge's default would mark the wrong release as Latest. Create every release without the flag, and set Latest on the current line explicitly.

Then check the registry through its metadata (on Packagist, the p2 file), never the web page. A red end-of-life branch is released only with an explicit go, and its notes state the red status and the tracking issue.

## Method: a project template

A project template is the package people run `composer create-project` (or `npm create`, or `cargo generate`) on. It owns the root manifest, the shipped local-environment configuration, the README's install steps and CI.

Release it only when the template changed. Never cut a release to move locks or pick up new dependency releases; `create-project` already resolves the current releases.

Some settings look wrong and are deliberate. `minimum-stability: dev` with `prefer-stable: true` may stay because a dependency has no stable release yet; do not "fix" it as part of a release.

Packaging lags. A registry can be up to an hour behind the tag, so confirm the new version is resolvable before telling anyone the release is live. On the mirror, an rc, alpha or beta tag gets a release marked pre-release.

Locks are the template's real decision, and both answers are in use. In one, the tag carries `composer.lock`, and Back to DEV removes it from the branch: the tag keeps a reproducible install. In the other, neither branch nor tag carries a lock, and each site commits its own: every release skips a round of lock regeneration. Choose one and write it down.

A template has a cousin that falls behind quietly: a deployment template for a hosting platform, with its own committed lock. No release touches it, so only the lock goes stale. After each release in the family, compare its lock with the newest release of each package:

```python
import json, urllib.request

lock = json.load(open("composer.lock"))
have = {p["name"]: p["version"] for p in lock["packages"]}
for name, line in [("drupal/core", "11.4."), ("acme/shopdemo", "3.0.")]:
    url = f"https://repo.packagist.org/p2/{name}.json"
    tags = [v["version"] for v in json.load(urllib.request.urlopen(url))
            ["packages"][name]]
    newest = next((t for t in tags if t.startswith(line)), None)
    flag = "" if have.get(name) == newest else "  <- behind"
    print(f"{name:20} lock {have.get(name)}  newest {newest}{flag}")
```

## Method: a distribution rollup

A distribution is released after everything it requires, and its release note gathers the notes of all of them.

1. **The Plan issue**, `Plan: Release ShopDemo <version>`, with the install snippet, the docs link, the notes and the Checkpoints.
2. **The completeness check.** Which closed issues belong? Those not already shipped in a released rollup, judged from the actual release notes, not just from labels, which are incomplete. Chapter 5 shows a script for it.
3. **Label every rolled-up issue** with the rollup's release label, checked by parsing every issue link out of the notes.
4. **The release-prep merge request**: component pins from `x-dev` to `~X.Y.0`, the README badges, the CHANGELOG section, and a committed version where the maintainer wants one.
5. **The maintainer merges.** Then the merged-commit pipeline, the tag, the tag pipeline, the release page.
6. **"✅ Released" on every rolled-up issue**, not only on the distribution's own.
7. **Back to DEV**: the version and every pin return to `x-dev`.

Two checks belong in every rollup, because both failures are silent.

**The mirror is what the registry resolves.** If the registry reads a GitHub mirror, a Back to DEV merged on the canonical branch but never mirrored leaves the `-dev` branch resolving to the release tag's tree. Every development consumer gets the release, the build stays green, and nobody notices. After each Back to DEV, read both remotes and push the mirror fast-forward only:

```bash
git ls-remote https://github.com/acme/shopdemo.git refs/heads/3.0.x refs/tags/3.0.0
git push --dry-run github "$SHA:refs/heads/3.0.x"   # two dots = fast-forward
git push github "$SHA:refs/heads/3.0.x"             # never --tags, never --force
```

A `+` or `...` in the dry-run output means you are about to rewrite history: stop. Trust `git ls-remote`, because a forge's REST API can serve the old commit for up to a minute after a push.

**Verify the artifact, not the version string.** A correct tag, a green pipeline and a published page can still ship the wrong tree, when the package metadata points at an older commit. The proof is the resolved commit in a fresh lock and the file tree on disk: count the files that must be there and assert the counts.

## Method: an application that stamps its own version

Some applications update themselves from their own releases: a machine runs a release, reads a version file to say which one, and links to its notes. Every such application needs one rule: **stamp first, tag second.**

If the tag comes first and the stamp fails, the release exists while machines still report the one before it. A release script writes the stamp, then tags, then publishes. Make it confirm-gated too, so that asking what would happen creates nothing:

```bash
bash scripts/release.sh            # the plan and the gate; creates nothing
bash scripts/release.sh --confirm  # cut it
```

A tag and a release page are public and permanent, and neither should be the side effect of a dry run.

## A release train across runtime versions

The hardest release is forty packages moved together because the ground moved: a new default PHP, a new Drupal minor, a new Node.js LTS. The method below comes from moving a family of Drupal projects to a new default PHP version. It applies unchanged to a Python version across Django packages or a Node.js version across npm packages.

**Scope first.** A default runtime moves only on the lines whose framework supports it. Check both support tables before opening any issue: the runtime's supported versions and the framework's release schedule.

**Change every file that pins the runtime, in one merge request per branch:** the local-environment config, CI variables and images (`php:8.x-cli`), README commands that pass a version, and documentation pages that name one. A branch shared with an unsupported line keeps the old runtime.

**Follow the dependency order:**

```text
modules -> themes -> recipes -> site templates -> profile -> project template
        -> deployment template locks
```

Within a level, dependencies first: a theme before the recipe that pins it. Tag-only packages can run end to end in one batch; version-style packages stop at their release merge request for the maintainer, in a second batch.

**Decide what gets a release, and write it down.** The usual rule says a CI-only change needs none. A runtime round may decide otherwise: release every supported branch that carries the change, so users see the new default in a release note. Each note names that branch's change and links its issue.

**After each release, run a fixed list:** the notes carry the change; every shipped issue is closed with its label; credit is saved; one line goes in the tracking record; Back to DEV is green; at the end, every branch and tag is mirrored, fast-forward only.

**Infrastructure is not code.** A train of forty pipelines meets every unreliable service on the internet:

| Failure | Action |
|---|---|
| Package mirror 503 during `apt-get` | retry the job; if it repeats, add `Acquire::Retries "10"` |
| Database "server has gone away" on import | retry the job |
| Forge authentication error on dependency downloads | retry the job |
| A tool missing in a test job | retry the build job, not the test job |
| An external service down in its tests | the fallback provider, merged before the MR it unblocks |
| A package manager cannot fetch its own tool | stop tagging until the build job installs it again |

**Merge order has traps.** Sibling merge requests edit the same CHANGELOG lines, so the second rebase fails after the first merge; rebase it by hand, keeping both entries. After each merge, check the remaining merge requests of that project: a green merge request that fell behind is not ready. Merge the enabling change first: the CI fix before the merge request it unblocks.

Chapter 25 compares this with trains that run on a calendar. A runtime train runs on an event instead of a date, with the same discipline: a fixed order, a fixed checklist after every stop, and nothing tagged on a red branch.

## Writing a method as an agent

Each method above can also be a Markdown file with a short header. The header tells the AI tool when to use the agent and which tools it may touch; the body is the runbook:

```markdown
---
name: shopdemo-module-release
description: >
  Cut and manage a release of one ShopDemo module: green-CI-gated annotated
  tag, release page, close cycle. Invoke for "release <module>-<ver>".
tools: Bash, Read, Edit, WebFetch
---

## Hard rules
- Confirm with the maintainer before each release. Never merge. Never move a tag.
- Never a security release. Never tick a human review line.

## Discover the project first
## Release runbook
## Release-note format
## Close cycle
## Working style: verify before claiming done
```

Four habits make an agent safe to run.

**Write the human gates as hard rules** that no relayed message can lift: the maintainer says go, the maintainer merges, security releases stay human, and the two review lines of the Checkpoints are never ticked (Chapter 15). Even a Back to DEV merge request, whose diff is mechanical, is left for the maintainer to merge.

**Run one release agent at a time.** A release agent tags, pushes to two remotes, publishes pages and walks issue statuses. Two on one project can move a tag or publish a page twice, and the damage is public.

**Give each rule its reason.** Do not write "check per-job status"; write why: some jobs are `allow_failure: true`, so a pipeline reports success while they are red. The next person, or the next model, keeps a rule whose reason they can read.

**Ask for evidence before "done".** The agent's report gives the tag and its commit, the push confirmations, the release URL and the closed issues, each as a full link.

Other projects write their release method into tools. release-please keeps a standing Release PR "kept up-to-date as additional work is merged"; merging it tags and releases. semantic-release reads the commits since the last tag, computes the bump and publishes. Changesets lets each pull request declare its own bump. An agent file is the same idea for the steps no tool covers: a browser-only release form, a status walk, the judgement about a red branch, and the question to the maintainer.

## What to take away

- Every kind of package runs the same skeleton; only the details differ.
- First find where the version lives: tag-only packages need no release commit and no Back to DEV.
- A repackaged library carries the upstream version, plus a fourth segment for packaging-only changes.
- Release a project template only when the template itself changed, and write down its lock policy.
- In a rollup, check the mirror the registry reads and verify the artifact, not the version string.
- A runtime train moves in dependency order, with a fixed checklist after every release.

## Further reading

- Webship AI agents: release methods written as agents. https://github.com/webship/ai-agents
- Semantic Versioning 2.0.0. https://semver.org/
- release-please: a standing Release PR. https://github.com/googleapis/release-please
- semantic-release: a release computed from commits. https://semantic-release.gitbook.io/semantic-release
- Changesets: a bump declared per pull request. https://changesets.dev/guide/getting-started
