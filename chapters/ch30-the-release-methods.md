# Chapter 30: The Release Methods

---

Chapters 5 to 9 walk the stages of one release: the Plan issue, the notes, the gates, the tag, the close. They describe what every release shares. This chapter is about what differs. A module, a theme, a recipe, a library, a distribution, a patches package and a project template are released by the same skeleton, but each kind has its own trap: where the version lives, what the registry reads, which pipeline proves it, whether the branch must come back to development afterwards.

I write each method down twice. Once as a runbook a person can follow, and once as an AI agent that follows the same runbook. The public agents live in github.com/webship/ai-agents, one file per package kind, and the steps below follow them. When a person and a robot read the same steps, the method stops living in one head.

---

## One skeleton, seven kinds

Every method in this chapter runs the same eleven steps. Only the details change:

1. **Ask before you start.** The owner says go for this package and this version. "Confirm with the user before each release. He releases one at a time."
2. **Release only what changed.** A package with no code change since its last tag gets no release. A CI-only change, such as a `.gitlab-ci.yml` tweak, does not need a release: say so and stop.
3. **Prepare the release commit**, only when the version lives in a file (see the next section).
4. **Green CI on the exact commit**, read job by job (Chapter 7, Pre-Release: The Gates Before the Tag).
5. **An annotated tag**, pushed to the canonical remote and to the mirror, read back from both (Chapter 8, The Release: Tag, Package, Publish).
6. **The tag's own pipeline green**, including the last reporting job.
7. **The registry answers** for the new version.
8. **The release page**: the drupal.org release node or the GitHub release.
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

## Tag-only or version in the file

The first question of every method is where the version lives. The answer decides whether the release needs commits of its own.

A **tag-only** package carries no version string in its tree. The registry reads the version from the tag. On drupal.org, the packager injects the version into the archive and classifies the release from the tag string: an alpha, beta or rc tag becomes a pre-release, a plain `X.Y.Z` becomes a supported release. The method is short: tag, release page, close cycle. There is no release commit and no Back to DEV. The rule my agents carry is blunt: "Do NOT add a `version` field".

A **version-in-file** package carries its version in `composer.json`, an `.info.yml`, a `package.json`, a `Cargo.toml` or a `pyproject.toml`. The tag and the file must agree, so the release needs a commit that sets the version and, in a family of packages, pins the siblings. After the tag, a second commit returns the branch to development.

Before any release I check which kind I have:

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

When a project carries the version in two files, both move. A Drupal installation profile, for example, has it in `composer.json` and in its `.info.yml`, and both are easy to miss: confirm each against the previous release tag's commit.

## Method: a module

A module is the smallest unit and the most frequent release. Since 2026-11-15, a module release in my practice has **no Plan issue**: I go straight from the merged change issues to the CI-gated tag, the release node and the close walk on those change issues. The notes come from the change issues themselves.

The runbook, for a tag-only module on drupal.org with a GitHub mirror:

```bash
P=webconfig; VER=11.0.2; BR=11.0.x
PREV=$(git describe --tags --abbrev=0 "drupal/$BR")
git log --format='%s' "$PREV..drupal/$BR"   # the change issues: the notes

SHA=$(git rev-parse "drupal/$BR")
# Gate: the pipeline on this exact commit, read per job (Chapter 7).
git tag -a "$VER" "$SHA" -m "$P $VER"
git push drupal "$VER" && git push github "$VER"
git ls-remote drupal "refs/tags/$VER"; git ls-remote github "refs/tags/$VER"
```

Then wait for the tag pipeline. I hold a stricter rule than the minimum and recommend it: the release is not done until that tag's pipeline reports success with every job finished green, including the last job that publishes the functional-test report, which can land long after the test jobs pass. If the tag's pipeline goes red, that tag does not become a release: fix it and cut the next one.

The release node is a list, one bullet per shipped issue, only the number linked. The public Webship agent's house example, from webconfig 11.0.2:

```html
<ul>
<li>chore:
<a href="https://git.drupalcode.org/project/webconfig/-/work_items/3591752">#3591752</a>
  Update Web Config to support Drupal ~11.4.0</li>
</ul>
```

Four rules sit around that list. The bullets are ordered by importance, not by date. They never list the release plumbing: the release notes list only the real change issues shipped in the release. The release type is "Bug fixes" for a pre-release and "New features" only when a feature ships, and never "Security update", because security releases are human-only. And a project without security advisory coverage must tick "This release will not be covered for security advisories" before pressing Next, or drupal.org refuses a stable release.

The close cycle depends on where the issues live. On GitLab work items the public agent does it through the API, in two calls per issue:

```bash
API=https://git.drupalcode.org/api/v4; proj="project%2F$P"
REL="https://www.drupal.org/project/$P/releases/$VER"
curl -s -X PUT -H "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  --data-urlencode "add_labels=$P-$VER,state::fixed" \
  --data-urlencode "state_event=close" "$API/projects/$proj/issues/$IID"
curl -s -X POST -H "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  --data-urlencode "body=✅ Released [$P-$VER]($REL)" \
  "$API/projects/$proj/issues/$IID/notes"
```

On the drupal.org node queue there is no write API, so the same cycle runs in the browser: the `<p>-<VER>` issue tag, the one-line comment, and the status walk through the maintainers' review to Fixed and Unassigned (Chapter 9 shows it in full). A version-style module adds a version-bump merge request before the tag and a Back to DEV merge request after it, both on the issue fork of the release's main change issue.

The last step is credit. The release is not done until every issue in it has a saved contribution record. The rule for who gets one is worth copying anywhere: credit follows participation that is visible on the public issue. Being on the team is not participation.

## Method: a theme

A theme is released like a module. The public Webship theme agent says so in its first lines: "Read that agent for the full runbook and reuse it: this file just records the theme specifics."

The specifics are in the gate and in the files:

- **The gate is front-end.** Libraries, Twig templates, ESLint, Stylelint, CSpell, and an optional Yarn build with Storybook or component previews. PHPStan rarely applies, because a theme has little PHP.
- **Do not assume a module's lint setup transfers.** "Some webship themes have package lint scripts that differ from the modules (e.g. no `--cache`)."
- **Build output stays out of the release commit.** Do not commit build artifacts unless the repository already tracks them.
- **A version-style theme carries its version in `<theme>.info.yml`**, and sometimes `composer.json`. Bump the version in every file that carries it, and return all of them in Back to DEV.

In a family, the theme is released before the recipe that requires it: a site template's theme is released first and the recipe pins it.

## Method: a recipe or site template

A Drupal recipe is a Composer package of type `drupal-recipe` that installs and configures a set of modules. A site template is a recipe that builds a whole site. Both exist as tag-only and as version-style packages, and the method differs with that choice.

The tag-only form is the Webship one. cucumber_starter carries "no `version:` field anywhere in the tree; packaging injects the version from the tag. There is no Back-to-DEV step." Its gate has one job that matters more than the rest: a `recipe` job that "installs Drupal from this recipe and asserts the Cucumber content came up". A recipe that passes lint and fails to install is not releasable.

The version-style form is the one I use for a large distribution's recipes. It adds a Plan issue whose body is only the release-notes snippet (Chapter 5, The Plan Issue), and a release-prep merge request made of four small commits:

1. `composer.json`: the version and every sibling pin from `x-dev` to `~X.Y.0`, as a minimal diff.
2. `README.md`: the version badge (with doubled dashes in a shields.io label, `1.0.0--beta1`) and the pipeline link.
3. `CHANGELOG.md`: the `[Unreleased]` items move under the new version (Chapter 31, Keeping a Changelog).
4. `AGENTS.md`: the instructions for any AI agent in the repository: read the changelog first, add an Unreleased entry per change, keep the commit format, never bump or tag without approval.

After the merge, one check proves the pins:

```bash
# A released composer.json keeps no development constraint.
if grep -nE '"[^"]+": *"[^"]*x-dev"' composer.json; then
  echo "x-dev constraint left in a release: stop"; exit 1
fi
```

Then three pipelines, not one. The merge request pipeline, the branch pipeline on the merged head, and the tag pipeline. They are different commits and sometimes different job sets. A merge request pipeline can read all green while path-filtered jobs sit `manual` and never run; the branch pipeline on the same content runs them all. A `manual` job is not failed, but it is not passed either. I gate the tag on the branch pipeline of the merged head.

Pre-release numbers need care in a recipe train. Each component's first not-yet-released pre-release: an alpha component goes to `beta1`, a component already at `beta2` goes to `beta3`, and the next free number is read from the server with a version-aware sort, because "`beta10` < `beta2` lexically".

Recipe notes follow the Added, Changed, Fixed form, with one plain sentence on top. The public agent's example:

```html
<p>Cucumber Starter 1.0.1 keeps the recipe in step with the Cucumber module
release round.</p>
<h3>Added</h3>
<ul>
<li>feat: <a href="https://www.drupal.org/i/3625407">#3625407</a> Import the core
view-mode entities the recipe depends on</li>
</ul>
```

One more rule earns a place here: release notes carry the known caveats. A known installer issue and its workaround belong in the notes. A caveat the maintainer already knows about is not a reason to delay a release, but hiding it from the notes means every installer hits it cold.

## Method: a library

A front-end library repackaged for Composer is the one kind whose version is not mine to choose. The method begins with that rule: **the version is the upstream version.**

- **Upstream released a new version:** tag that version verbatim.
- **Only the packaging changed:** add a fourth segment. `47.6.2` becomes `47.6.2.1`, then `47.6.2.2`. Consumers write `~47.6.2`, which admits the fourth-segment revisions and refuses the next minor.
- **Never invent a version upstream does not have.** A repackaged library at `2.0.0` when upstream is at 1.44 is a lie the consumer cannot detect.

The package itself has four rules, each learned from a failure:

| Rule | What went wrong without it |
|---|---|
| `"type": "drupal-library"` | `type: library` installs into `vendor/` and Drupal reports the library missing |
| `extra.installer-name` for nested paths | the root project had to add its own `installer-paths` line |
| no `require` of `drupal/core` | one such line can pull a whole framework into an install that only needed to place one file |
| `replace` when repackaging a public name | both packages install and one silently wins |

The licence is part of the release gate. Keep the upstream licence, exactly, and read it again before every upstream bump, because a licence change upstream is a release blocker, not a detail. A library that moves from an open licence to a commercial one at some version stops following upstream at the last open release.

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

The release itself is a GitHub tag with the version as its name, a GitHub release whose title is the tag only, and a Packagist entry. If it does not have the webhook, a human has to submit or update it. An agent that cannot verify the publish says so; it never claims one.

## Method: a patches package

A patches package is a Composer package that carries no code, only a list of patches for other packages. Webship keeps two: webship/patches for contributed modules and webship/drupal-patches for Drupal core. Their release agents are public and nearly identical.

The scheme:

- **One branch per target line.** webship/drupal-patches keeps one branch per Drupal core MAJOR.MINOR (`11.4.x`, `12.0.x`), with SemVer inside the minor (`11.4.0`, `11.4.1`). webship/patches uses `11.0.N` and `12.0.N`, where only the last segment moves.
- **The gate is the patches applying.** The `Test patches` workflow checks that the patch files exist and apply with composer-patches. "A red branch usually means a patch no longer applies."
- **The body is a list, and nothing else.** "No `### Added` / `### Fixed` headings, no summary paragraphs, no 'why this matters' prose." The narrative belongs in CHANGELOG.md and in the issue.

The release, entirely through the GitHub API:

```bash
R=acme/shopdemo-patches; B=11.4.x
CUR=$(git tag --merged "origin/$B" --sort=-v:refname | grep -E '^11\.4\.' | head -1)
NEXT="${CUR%.*}.$(( ${CUR##*.} + 1 ))"          # 11.4.1 -> 11.4.2
gh run list --repo "$R" --branch "$B" --limit 1  # the gate: Test patches green

sha=$(git rev-parse "origin/$B")
obj=$(gh api "repos/$R/git/tags" --method POST -f tag="$NEXT" \
  -f message="$NEXT" -f object="$sha" -f type=commit --jq .sha)
gh api "repos/$R/git/refs" --method POST -f ref="refs/tags/$NEXT" -f sha="$obj"

gh release create "$NEXT" --repo "$R" --title "$NEXT" \
  --notes-file notes.md --latest=false --verify-tag
gh release edit "$NEXT" --repo "$R" --latest     # Latest, set on purpose
```

The `--latest=false` then `--latest` pair is not ceremony. On webship/drupal-patches, `12.0.x` tags sort above `11.4.x` tags, "so GitHub's default would wrongly mark a `12.0.x` placeholder tag as Latest". Every release is created without the flag, and Latest is set on the current core line explicitly. In December 2026 the Latest release of webship/drupal-patches is 11.4.1 (2026-10-01), while 12.0.0 (published the same day) is not.

Packagist then has to answer. Both Webship packages publish through the GitHub webhook, and the check reads the p2 metadata, never the CDN page. A package without the webhook needs a manual update call that only the account owner can make; the agent asks the person to run it rather than holding the token.

Two rules I recommend to anyone with long-lived branches. A red end-of-life branch is released only with an explicit go, and the notes note the red status and the tracking issue. And housekeeping entries such as a changelog update are dropped from the list: the list may legitimately have zero patch-content bullets.

## Method: a project template

A project template is the package people run `composer create-project` on. It owns the root `composer.json`, the shipped DDEV configuration, the README's install steps and CI. The Webship templates (webship_project, website, webships_project, cucumber_project) are tag-only packages of type `project`, released by four public agents that differ in little more than their names.

What is special about a template:

- **Release it only when the template changed.** Never cut a release to move locks or to pick up new releases of its dependencies; `composer create-project` already resolves the current releases.
- **Some settings look wrong and are deliberate.** "`minimum-stability: dev` + `prefer-stable: true` stays: never 'fix' it as part of a release", because a dependency still has no stable release.
- **Packaging lags.** packages.drupal.org can be up to an hour behind the tag. "After tagging, confirm the new version is actually resolvable before telling the user the release is live."
- **The mirror gets a pre-release.** An rc, alpha or beta tag gets a GitHub release marked pre-release on the mirror.

Locks are the template's real decision, and I have used both answers. For the Webship project template's 11.0.0-rc1, the tag carried `composer.lock` and `patches.lock.json`, and Back to DEV removed them from the branch: "the tag keeps the pinned state and the locks, the branch returns to dev." For a large distribution's project template, since 2026-10-11 neither the branch nor the tag carries a lock: a site built from the template commits its own. The first gives a reproducible install of the tag. The second removes a whole round of lock regeneration from every release. Choose one and write it in the agent.

A template has a cousin that lags silently: a deployment template for a hosting platform, with its own committed locks. Nothing in the release touches it, and its constraints already allow the new versions, so only the lock goes stale. After each release in the family I compare its lock with the newest release of each package:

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

A distribution profile is released after everything it requires, and its release note gathers the notes of all of them. The Webship 11.0.0-rc1 rollup carried 69 issues. The method, as the public capstone agent writes it:

1. **The Plan issue**, `Plan: Release Webship <version>`, tagged with the release label. Its body holds the install snippet, the notes in Markdown and a copy-ready HTML block, and the Checkpoints.
2. **The completeness check.** Which closed issues belong? Those not already shipped in a *released* rollup, judged from the actual release-node issue lists (and the CHANGELOG sections), not just from the labels, which are incomplete. Chapter 5 shows a script for it.
3. **Label every rolled-up issue** with the rollup's release label, enforced by parsing every issue link out of the notes.
4. **The release-prep merge request**: the profile's component pins from `x-dev` to `~X.Y.0`, the version in `composer.json` and `.info.yml`, the README badges, the CHANGELOG section. Where a committed `version:` trips the coding standard (`Drupal.InfoFiles.AutoAddedKeys`), a `phpcs.xml.dist` lowers that one rule, with a comment.
5. **The owner merges.** Then the merged-commit pipeline, the tag, the tag pipeline, the release node.
6. **"✅ Released" on every rolled-up issue**, not only on the profile's own.
7. **Back to DEV**: the version and every pin return to `x-dev`.

Two checks belong in every rollup method, because both failures are silent.

**The mirror is what Composer resolves.** The distribution's Packagist package reads its GitHub mirror, not the canonical GitLab. Once, Back to DEV was merged on the canonical branch but never mirrored. The `-dev` branch went on silently resolving to the release tag's tree: every development consumer got the rc, and nobody noticed, because the build was green. After each Back to DEV, I read both remotes, and I push the mirror fast-forward only:

```bash
git ls-remote https://github.com/acme/shopdemo.git refs/heads/3.0.x refs/tags/3.0.0
git push --dry-run github "$SHA:refs/heads/3.0.x"   # two dots = fast-forward
git push github "$SHA:refs/heads/3.0.x"             # never --tags, never --force
```

A `+` or `...` in the dry-run output means you are about to rewrite history: stop. And `git ls-remote` is the authority, because a forge's REST API can serve the old commit for up to a minute after a push.

**Verify the artifact, never the version string.** A correct tag, a green pipeline, a published node and a correct tarball can still ship the wrong tree, when the package metadata points at an older commit. The proof is the `dist.reference` in a resolved lock and the file tree on disk: count the configuration files, the index files and anything a config action creates, and assert the counts.

## Method: an application that stamps its own version

Some applications update themselves from their own releases. The Webship Workspace dashboard is one: a machine runs a release, reads a version file to say which one, and links to its notes. Its release has one rule that every self-updating application needs: **stamp first, tag second.**

If the tag comes first and the stamp fails, the release exists while machines still report the one before it. The public `core/scripts/release.sh` writes the stamp, then tags, then publishes, so that "a machine can never be on a release while still reporting the one before it". It is also confirm-gated:

```bash
bash core/scripts/release.sh            # the plan and the gate; creates nothing
bash core/scripts/release.sh --confirm  # cut it
```

"A tag and a release page are public and permanent, and neither should be a side effect of asking what would happen." The gate runs the shell smoke test over every `cmd-*.sh` script and the dashboard's unit tests, and the report gives their numbers. Since 2026-12-07 the Workspace core and webship-js release once a week; the npm packages around them (packs and plugins) follow the method in Chapter 12, The Platforms We Test.

## A release train across PHP and Drupal versions

The hardest release is not one package but forty, moved together because the ground moved: a new default PHP, a new Drupal minor, a new Node.js LTS. The method below comes from moving a family of projects to a new default PHP version in November 2026. It applies unchanged to a Python version across Django packages or a Node.js version across npm packages.

**Scope first.** A default runtime moves only on the lines whose framework supports it. A new PHP version goes only to the lines whose Drupal core supports it, and never to a line whose core stops at the version before. Check both support tables before opening a single issue: PHP's supported versions page and Drupal core's release schedule.

**Every file that pins the runtime changes, in one merge request per branch:**

- `.ddev/config.yaml`;
- CI variables, package names and images (`php8.x-*`, `php:8.x-cli`);
- README commands that pass `--php-version`;
- documentation pages that name a PHP version.

A branch shared with an unsupported line keeps the old runtime. One issue per project, one merge request per branch, one tracking row per merge request.

**The order is the dependency order:**

```text
modules -> themes -> recipes -> site templates -> profile -> project template
        -> deployment template locks
```

Within a level, dependencies first: a theme before the recipe that pins it, a recipe before the recipes that require it. Tag-only packages (modules, themes) can run end to end in one batch; version-style packages stop at their release merge request for the owner, in a second batch.

**What gets a release.** The usual rule says a CI-only change needs none. For this round the owner decided otherwise: Release every supported branch that carries the PHP change since its last tag, even a CI-only one. A README-only change still gets none. The notes of each release name that branch's runtime change, linked to its issue (`task: #<n> Change default PHP version to PHP 8.5 for <Project> (<branch>)`); a CI-only release says so in one line.

**After each release**, a fixed list: the notes carry the change; every shipped issue is closed with its release label; contribution records saved; one line in the tracking record with the date and the release link; a Back to DEV merge request with every job green; the project page badges updated; and at the end of the round, every supported branch and tag mirrored, fast-forward only.

**Infrastructure is not code.** A train of forty pipelines meets every flaky dependency of the internet. The table from that round:

| Failure | Action |
|---|---|
| Package mirror 503 during `apt-get` | retry the job; if it repeats, add `Acquire::Retries "10"` |
| Database "server has gone away" on import | retry the job |
| Forge authentication error on dependency downloads | retry the job |
| A tool missing in a test job | retry the build job, not the test job |
| An external AI service down in AI tests | the fallback provider, merged before the MR it unblocks |
| A package manager cannot fetch its own tool | stop tagging until the build job installs it again |

**Merge order has traps.** Sibling merge requests edit the same CHANGELOG lines, so the second rebase fails after the first merge; rebase it by hand, keeping both entries. After each merge, check every remaining MR of that project: a green merge request that fell behind is not ready. And merge the enabling MR first: the CI fix before the merge request it unblocks, the fix merge requests before the release merge request that ships them.

Chapter 25, Long-Term Support and Release Trains, compares this to how Rust, Chrome and Firefox run trains on a calendar. A runtime train runs on an event instead of a date, but its discipline is the same: a fixed order, a fixed checklist after every stop, and nothing tagged on a red branch.

## The same steps, written as an agent

Each method above exists as a Markdown file with a short header. The header tells the AI tool when to use the agent and which tools it may touch; the body is the runbook. The skeleton of every release agent I keep:

```markdown
---
name: shopdemo-module-release
description: >
  Cut and manage a release of one ShopDemo module: green-CI-gated annotated
  tag, release page, close cycle. Invoke for "release <module>-<ver>".
tools: Bash, Read, Edit, WebFetch
---

## Hard rules
- Confirm with the owner before each release. Never merge. Never move a tag.
- Never a security release. Never tick a human review line.

## Discover the project first
## Release runbook
## Release-note format
## Close cycle
## Working style: verify before claiming done
```

The public Webship agents, one per method:

| Method | Agent in webship/ai-agents |
|---|---|
| Module | `webship-drupal-module-release` |
| Theme | `webship-drupal-theme-release` |
| Site template (tag-only recipe) | `cucumber_starter-1-0-x-release` |
| Project template | `webship_project-12-0-x-release` and three siblings |
| Distribution rollup | `webship-11-0-x-release` |
| A line of five packages in order | `webship-api-release` |
| Patches packages | `webship-patches-release`, `webship-drupal-patches-release` |

Four habits make an agent safe to run.

**The human gates are written as hard rules** that no relayed message can lift: the owner says go, the owner merges, security releases stay human, and the two review lines of the Checkpoints are never ticked (Chapter 15, Checkpoints). The one carve-out is narrow and named: the Back to DEV merge request may merge itself on a green pipeline, because its diff is mechanical. It does not widen.

**Only one release agent at a time.** A release agent tags, pushes to two remotes, publishes release nodes and walks issue statuses: two of them on one project can move a tag, double-publish a node, or race each other's Back-to-DEV, and the damage is public and hard to reverse.

**Rules carry their origin.** The public API-line agent does not say "check per-job status"; it says why: "Several drupalci jobs are `allow_failure: true` ... so a pipeline reports success while those jobs are red." The next person, or the next model, keeps a rule whose reason they can read.

**Evidence before "done".** "A redirect is not a saved node." "A mirror script's own summary is not proof." "Verify before claiming done (API pipeline status, tag in both remotes, release node renders, work item closed with labels + comment)." The agent's report gives the tag and its commit, the push confirmations, the release URL and the closed issues, each as a full link.

Other projects encode their release method in tools rather than prose. release-please keeps a standing Release PR "kept up-to-date as additional work is merged"; merging it tags and releases. semantic-release reads the commits since the last tag, computes the bump and publishes. Changesets lets each pull request declare its own bump in a small file. Each is a release method written for a machine. An agent file is the same idea for the steps that no tool covers: the browser-only release form, the status walk, the judgement about a red end-of-life branch, and the question to the owner.

## Chapter Summary

- Every method runs one skeleton: owner's go, only what changed, green CI on the exact commit, annotated tag on both remotes, tag pipeline, registry check, release page, close cycle, Back to DEV where needed, mirror sync and credit.
- The first question is where the version lives. Tag-only packages need no release commit and no Back to DEV; version-in-file packages need both.
- A module has no Plan issue; its notes are one bullet per change issue. A theme adds front-end gates. A recipe adds a Plan issue, a four-commit release-prep merge request and an install-from-recipe CI job.
- A library mirrors the upstream version and adds a fourth segment for packaging-only revisions. A patches package releases a bare list, sets Latest on purpose and verifies Packagist through p2 metadata.
- A project template is released only when the template changed, and its lock policy is a written decision. A distribution rollup checks completeness from real release notes, verifies the mirror Composer reads, and verifies the artifact, not the version string.
- A runtime train (PHP, Python, Node.js) moves in dependency order with a fixed checklist after each release and a table of infrastructure failures that are retried, not fixed.
- Each method is also an AI agent in github.com/webship/ai-agents, so a person and a robot follow the same steps and the same human gates.

## Further reading

- Webship AI agents: the public release agents used in this chapter. https://github.com/webship/ai-agents
- Webship module release agent: the tag-only module runbook. https://github.com/webship/ai-agents/blob/main/.claude/agents/webship-drupal-module-release.md
- Webship distribution release agent: the rollup, Back to DEV and template runbook. https://github.com/webship/ai-agents/blob/main/.claude/agents/webship-11-0-x-release.md
- Webship API line release agent: release order and evidence rules. https://github.com/webship/ai-agents/blob/main/.claude/agents/webship-api-release.md
- webconfig 11.0.2: a one-bullet module release node. https://www.drupal.org/project/webconfig/releases/11.0.2
- Webship 11.0.0-rc1: a distribution rollup release node. https://www.drupal.org/project/webship/releases/11.0.0-rc1
- Webship rc1 Plan issue: 69 rolled-up issues. https://git.drupalcode.org/project/webship/-/work_items/3582191
- cucumber_starter: a tag-only site template. https://www.drupal.org/project/cucumber_starter
- webship/patches: a patches package with one branch per line. https://github.com/webship/patches
- webship/drupal-patches: Drupal core patches, one branch per core minor. https://github.com/webship/drupal-patches
- webship/drupal-patches 11.4.1: a list-only release body. https://github.com/webship/drupal-patches/releases/tag/11.4.1
- Webship Workspace: the confirm-gated release script in core/scripts. https://github.com/webship/workspace
- The format of the Git commit message (Drupal): commit types and trailers. https://www.drupal.org/node/3586390
- PHP supported versions: which PHP is supported when. https://www.php.net/supported-versions.php
- Drupal core release schedule: which core supports what. https://www.drupal.org/about/core/policies/core-release-cycles/schedule
- Semantic Versioning 2.0.0: never modify a released version. https://semver.org/
- release-please: a standing Release PR. https://github.com/googleapis/release-please
- semantic-release: a release computed from commits. https://semantic-release.gitbook.io/semantic-release
- Changesets: a bump declared per pull request. https://changesets.dev/guide/getting-started
