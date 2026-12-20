# Chapter 8: The Release: Tag, Package, Publish

---

The release itself is the shortest part of the work. The Plan issue is open, the notes are written and reviewed, the gates of Chapter 7 are green. What is left is an hour of small, ordered acts: confirm the exact commit, write the tag, push it to every remote, wait for the package to exist, write the release page, and publish to the registry. Each act is easy. Each one, done out of order or assumed instead of checked, can cost a release.

This chapter goes through that hour step by step, with the commands to run and the check after each. Beside them are the projects that made release day a written runbook: Rust's Thursday, curl's signed tag and reproducible tarballs, the Apache Software Foundation's signed source and `KEYS` file, LLVM's signed tags on Tuesdays, and the supply-chain tools (Sigstore, npm provenance, SLSA, OpenSSF Scorecard) that turn "it was released" into something a stranger can verify.

---

## The hour in seven steps

Every package goes through the same seven steps, whatever the forge or the registry, whether a person or an agent does the work:

1. **Green CI on the exact commit to be tagged.** Per-job status, not the badge.
2. **An annotated tag** on that commit, pushed to the canonical remote and to the mirror, and read back from both with `git ls-remote`.
3. **The tag pipeline green.** CI runs on the tag too.
4. **Packaging verified, not assumed.** The archive, the Composer metadata or the npm registry answers before anything depends on it.
5. **The release of record**: the drupal.org release node for Drupal projects, read back after saving.
6. **The GitHub release** where the repository is GitHub-first: title equal to the tag, "Latest" set on purpose.
7. **The registry publish**, one package at a time, after the lock file is committed.

Two rules sit above all seven. The maintainer says go before every release, one release at a time. And a pushed tag never moves: a re-release is a new tag.

## Green CI on the exact commit

"The pipeline is green" is the sentence that misleads most often. A pipeline badge is green when every job that is not allowed to fail has passed. In a Drupal project built on the shared GitLab CI templates, phpcs, phpstan and stylelint can be marked `allow_failure`, so the badge can be green while the code fails its own standards. The release checklist says it plainly: "an overall-green pipeline is not a green build".

So read the jobs, not the badge. On GitLab:

```bash
SHA=$(git rev-parse origin/1.4.x)
API="https://gitlab.example.com/api/v4/projects/42"

# The pipeline for this exact commit.
curl -s --header "Authorization: Bearer $GITLAB_TOKEN" "$API/pipelines?sha=$SHA" \
  | jq '.[0] | {id, status, ref}'

# Every job, with its allow_failure flag.
curl -s --header "Authorization: Bearer $GITLAB_TOKEN" "$API/pipelines/$PIPELINE_ID/jobs" \
  | jq -r '.[] | "\(.status)\t\(.allow_failure)\t\(.name)"'
```

On GitHub:

```bash
gh run list --repo acme/shopdemo --commit "$SHA" \
  --json databaseId,name,conclusion
gh run view "$RUN_ID" --repo acme/shopdemo --json jobs \
  --jq '.jobs[] | "\(.conclusion)\t\(.name)"'
```

Three more rules came from real incidents:

- **A re-run job proves nothing.** "Re-running one failed job proves nothing (stale dependency lock); trigger a genuinely new pipeline." A retried job reuses the earlier job's inputs. A new pipeline resolves the dependencies again, which is what a user will do.
- **Identify a merge-request pipeline by its id, never by its SHA.** A merge-request pipeline runs on a synthetic merge commit, so its SHA never equals the branch head; only the id names the one that was watched.
- **Gate on the commit, not the branch.** If anything merged after the pipeline that was read, read again.

A new pipeline is one command:

```bash
# GitLab: a fresh pipeline on the branch.
curl -s --request POST --header "Authorization: Bearer $GITLAB_TOKEN" \
  "$API/pipeline?ref=1.4.x" | jq '{id, status}'

# GitHub: a fresh run of the CI workflow.
gh workflow run ci.yml --repo acme/shopdemo --ref 1.4.x
```

Other projects share the instinct and give it a name. Kubernetes has a "Release Signal" role in its release team, whose only job is to say whether CI is green. Chromium's Commit Queue "runs a curated set of test suites across a curated set of platforms" and submits a change only when "there are no new regressions introduced". GCC writes the gate into release criteria per series: for primary platforms, the DejaGNU testsuite must show "no regressions" against the previous release. The common lesson: define green before release day, in writing, so nobody negotiates it in the moment.

## The annotated tag

A tag is the release's identity. Every later artefact points back to it: the package archive, the release page, the registry entry, the changelog link. Write an **annotated** tag, never a lightweight one. An annotated tag is a git object with its own author, date and message, so it records who released and when, separately from who wrote the commit.

```bash
git tag -a 1.4.0 "$SHA" -m "shopdemo 1.4.0"
git push origin 1.4.0
git push github 1.4.0

# Read it back from both remotes.
git ls-remote origin refs/tags/1.4.0
git ls-remote github refs/tags/1.4.0
```

`git ls-remote` asks the server, not the local copy. A push with no error can still have gone to the wrong remote, and a tag only on the mirror will not be packaged by the canonical host. The check costs two seconds.

A real one, from the Webship profile's 11.0.0-rc1. The release-prep commit set the released module versions at 17:47 UTC on 2026-07-25, and the tag was written on that commit six minutes later:

```text
tag 11.0.0-rc1
Tagger: <maintainer> <email>

webship 11.0.0-rc1

commit 3912e78bbcf0fb15879a29f3c886288a0dd8cac4
```

When there is no local clone, the forge's API writes the same tag. On GitLab:

```bash
curl -s --request POST --header "Authorization: Bearer $GITLAB_TOKEN" \
  "$API/repository/tags?tag_name=1.4.0&ref=$SHA&message=shopdemo%201.4.0"
```

On GitHub, the annotated tag is a tag object first, then a ref that points to it. This is how the webship/patches tags are written:

```bash
tagobj=$(gh api repos/acme/shopdemo/git/tags --method POST \
  -f tag="1.4.0" -f message="1.4.0" -f object="$SHA" -f type=commit \
  --jq .sha)
gh api repos/acme/shopdemo/git/refs --method POST \
  -f ref="refs/tags/1.4.0" -f sha="$tagobj"
```

### Tag names follow the registry

The tag name is not a matter of taste. Each registry reads it in its own way. Drupal projects and Composer packages at Webship use bare tags (`11.0.2`). webship/patches uses `11.0.N` and `12.0.N`, where only the last segment moves. webship/drupal-patches keeps one branch per Drupal core MAJOR.MINOR, with SemVer inside the minor (`11.4.0`, `11.4.1`). The npm packages (the Workspace, its plugins, the step packs) use a `v` prefix (`v1.0.68`). Go modules require the `v` prefix. LLVM writes `llvmorg-23.1.7`; curl writes `curl-8_24_0`. Whatever the scheme, write it down once and keep it.

### Tags never move

A pushed tag is a promise to everyone who has fetched it. "Re-release = a NEW tag, never `git tag -f`", and the reason is practical as well as moral: "Packagist rejects moved tags". Semantic Versioning says the same about a broken release: fix it, release a new version, and never modify the released version. If 1.4.0 is wrong, the answer is 1.4.1.

### The tag pipeline

CI runs on the tag as well as on branches and merge requests. A tag pipeline proves that the tagged tree, as the packager will see it, still passes. On GitLab this is one rule in the workflow block:

```yaml
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH
    - if: $CI_COMMIT_TAG
```

On GitHub Actions:

```yaml
on:
  push:
    branches: ['1.4.x']
    tags: ['*']
  pull_request:
    branches: ['1.4.x']
```

Poll the pipeline for the tag (`pipelines?ref=1.4.0`) until it reports `success`, and only then go on.

## Packaging: verified, not assumed

Between the tag and the user is a packager the maintainer does not control. The rule: ask the packager, do not trust the clock.

- **packages.drupal.org** can be up to an hour behind the tag. A recipe that requires a sibling released ten minutes ago may not resolve yet.
- **Packagist**: read the p2 metadata (`repo.packagist.org/p2/<vendor>/<package>.json`), not a CDN-cached page.
- **npm**: wait until `npm view <pkg>@<ver> version` answers before releasing anything that depends on it.
- **A missing answer is not proof of absence.** "A 404 from the Composer metadata endpoint proves nothing ... Ask the file server for the release archive."

The checks, side by side:

```bash
# Packagist (Composer): does the p2 metadata list the new version?
curl -s https://repo.packagist.org/p2/acme/shopdemo.json \
  | jq -r '.packages["acme/shopdemo"][].version' | grep -x '1.4.0'

# npm: does the registry answer for this exact version?
until npm view @acme/shopdemo@1.4.0 version >/dev/null 2>&1; do
  sleep 30
done

# PyPI: the JSON API for the release.
curl -s https://pypi.org/pypi/shopdemo/1.4.0/json | jq -r '.info.version'

# crates.io: the crate's latest version.
cargo search shopdemo --limit 1

# Go: ask the module proxy for the new tag.
GOPROXY=https://proxy.golang.org go list -m example.com/shopdemo@v1.4.0
```

The Workspace documents why the npm wait matters: "the registry takes a minute or two to serve a new version, and a dependent pushed before that fails its CI with `No matching version found`."

## The release of record: the drupal.org release node

For a Drupal project, the release of record is the release node on drupal.org, not the GitHub mirror. drupal.org has no write API for release nodes, so every one is made in the browser:

1. Open `/node/add/project-release/<project nid>`, choose the tag, press Next.
2. For a stable release without security advisory coverage, tick the box that confirms it.
3. Set the body (a Full HTML textarea) to the notes written in the Plan issue. Leave the short description empty.
4. Release type: left unchecked for a maintenance or compatibility update, "New features" only when the release adds one, and never "Security update". A dependency's advisory rides inside a routine release, with the SA link in the body (see Chapter 24, Security Releases).
5. Save. If drupal.org warns that the node was "changed by another user", it is the packaging daemon writing the archive hashes at the same moment; re-apply the body and save again.
6. **Read the node back.** "A redirect is not a saved node." Open `/project/<p>/releases/<VER>` and check the body, the links and the tag.

Watch this step in a real browser. A release node is public the moment it is saved, and people link to it for years.

A component release node at Webship is a single bullet per shipped work item. The webconfig 11.0.2 node, in full:

```html
<ul>
<li>chore: <a href="https://git.drupalcode.org/project/webconfig/-/work_items/3591752"
>#3591752</a> Update Web Config to support Drupal ~11.4.0</li>
</ul>
```

Only the number is a link, to the work item. The type and the title are the commit subject, word for word, which is the one-summary rule of Chapter 16 (Commit Messages) at work. "AI-Generated" never appears in a release note; it belongs in commits and merge requests only.

## The GitHub release

Where the repository is GitHub-first (webship/patches, webship/drupal-patches, the Workspace, webship-js, the step packs), the GitHub release is the release page. Three rules:

- **The title is the version and nothing else.** `1.0.68` for the tag `v1.0.68`, not "Version 1.0.68: Umami".
- **Create it with `--latest=false`, then set Latest explicitly.** GitHub picks "Latest" by its own sorting, and in webship/drupal-patches the `12.0.x` tags sort above `11.4.x` even when 11.4.x is the line most sites use. Setting it on purpose records the intent.
- **Pre-releases are marked as pre-releases.** The Webship project template mirror gets a GitHub pre-release for every alpha, beta and rc.

```bash
gh release create 1.4.0 --repo acme/shopdemo --title "1.4.0" \
  --notes-file notes.md --latest=false --verify-tag
gh release edit 1.4.0 --repo acme/shopdemo --latest

# A pre-release.
gh release create 1.5.0-rc1 --repo acme/shopdemo --title "1.5.0-rc1" \
  --notes-file notes.md --prerelease --verify-tag
```

`--verify-tag` refuses to create the tag on the fly, so a typo fails instead of tagging the wrong commit.

GitLab has the same object. With the API or `glab`:

```bash
curl -s --request POST --header "Authorization: Bearer $GITLAB_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{"tag_name":"1.4.0","name":"1.4.0","description":"See CHANGELOG.md"}' \
  "$API/releases"

glab release create 1.4.0 --name "1.4.0" --notes-file notes.md
```

The body follows the package type (Chapter 6, Writing the Release Notes). For the Workspace core it is a reader's summary, an upgrade section and Added / Changed / Fixed. The opening of v1.0.68, published 2026-12-06:

```markdown
## What changed since 1.0.67

- **Umami is listed.** Its step pack is in the Extra steps list and
  its Workspace plugin in the catalogue.

### Upgrading from 1.0.67

- Nothing to do.
```

For webship/patches the body is a list and nothing else: one bullet per merged pull request, starting with Add, Change or Remove. The narrative lives in CHANGELOG.md and the issue.

Together, the release node (or the CHANGELOG) and the GitHub release are the two layers jQuery, Bootstrap and VS Code also keep: a complete record for the reader who needs every line, and a short page for the person deciding whether to upgrade.

## npm: one package at a time, after the lock

The Workspace and its plugins are versioned together and published to npm in a fixed order: the types (`workspace-plugin-api`), the bases (`workspace-hosting`, `workspace-forge`, `workspace-container`), the providers and other plugins, and the core last. For each package:

1. Set `version` in `package.json`, and every `@webship.co/workspace-*` range, to the round's version.
2. Run `npm install` so that `package-lock.json` resolves the siblings already published in this round, and commit the two files together.
3. Push the branch with the `v<version>` tag, publish with `npm publish --access public`, and create the GitHub release.
4. Wait until `npm view @webship.co/workspace-<name>@<version> version` answers before the next package that depends on it.

The lesson behind step 2 is written into the Workspace's own release document: "The 1.0.0 round pushed every version commit before any package was published and left the regenerated lock files uncommitted, so the CI of every plugin was red from that commit until 1.0.2." CI runs `npm ci`, which refuses a lock file that disagrees with `package.json`. The fix was order, not cleverness.

```bash
for pkg in workspace-plugin-api workspace-hosting workspace-forge workspace; do
  (cd "$pkg" && npm install && git add package.json package-lock.json \
    && git commit -m "task: #<issue> Release $pkg 1.0.69" \
    && git tag -a v1.0.69 -m "v1.0.69" && git push origin 1.0.x v1.0.69 \
    && npm publish --access public)
  until npm view "@webship.co/$pkg@1.0.69" version >/dev/null 2>&1; do
    sleep 30
  done
done
```

The loop sketches the order. In practice, run one package at a time and read each result before the next.

### A new package name waits for review

The first publish of a new package name is different. In late 2026 npm held the first version of several new Webship step packs for review. `npm publish` printed the usual line, `+ @webship-js/<platform>-steps@2.0.0`, but the registry showed only a placeholder, `0.0.0-stage`, described as a "Temporary package placeholder for staged publishing". `dist-tags.latest` pointed at the placeholder, and `npm view @webship-js/<platform>-steps@2.0.0` answered 404 until the review passed. Then 2.0.0 appeared.

npm documents this as staged publishing: "npm publishes a placeholder version of the package with the version `0.0.0-stage`", and "the staged version and its contents are not publicly available until a maintainer approves". The approval needs two-factor authentication, and it is possible only after the malware scan is complete. A maintainer can also stage on purpose, with `npm stage publish` from CI and `npm stage approve` by hand.

Three rules came out of it:

1. **Publish once.** The version number is taken from the moment `npm publish` succeeds. Publishing again to "fix" the missing version only fails, and a new version number to work around it leaves a gap in the history for no reason.
2. **Check the registry later, not in a tight loop.** For a new name, the `until npm view` loop above can wait for hours. Look at `npm stage list` too: if a staged version waits for approval, approve it once, with 2FA. Read the registry document instead, and come back to it:

```bash
curl -s https://registry.npmjs.org/@webship-js%2F<platform>-steps \
  | jq '{latest: ."dist-tags".latest, versions: (.versions | keys)}'
```

3. **Hold what depends on it.** A Workspace plugin whose CI installs the new pack from npm stays red until the pack is visible. Its release waits; its notes already say which pack version it needs.

Other registries have their own first-time gates: a new crate name is claimed on its first `cargo publish`, a new PyPI project can be set up with a pending trusted publisher before it exists, and Maven Central asks the publisher to prove the namespace first. Treat the first release of a new name as a small project of its own, and give it time.

## Publishing in other ecosystems

The steps are the same everywhere: a clean tree, a tag, a build from that tag, a signed or attested upload, and a check that the registry answers. Only the commands change.

### Composer and Packagist (PHP)

Packagist reads tags from the repository; there is no upload. The publish is the tag push, and a webhook tells Packagist to look. The check is the p2 metadata shown above. A Drupal project is packaged by drupal.org instead, from the release node.

### PyPI (Python)

```bash
python -m build                 # sdist and wheel into dist/
twine check dist/*
twine upload dist/*             # with an API token
```

Trusted publishing replaces the long-lived token with the CI system's identity. The Pallets projects (Flask and its siblings) publish "using GitHub workflows and PyPI Trusted Publisher", and their team members need two-factor authentication. A minimal job:

```yaml
jobs:
  publish:
    runs-on: ubuntu-latest
    environment: pypi
    permissions:
      id-token: write
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: dist
          path: dist/
      - uses: pypa/gh-action-pypi-publish@release/v1
```

CPython itself moved its own signatures to Sigstore: the Python Software Foundation dropped GPG signing for 3.14 and later in favour of Sigstore (PEP 761). PEP 101 is the release manager's runbook.

### crates.io (Rust)

```bash
cargo publish --dry-run         # builds the .crate exactly as it will upload
cargo publish
```

A published crate version cannot be overwritten; `cargo yank` hides it from new resolutions but keeps it for existing lock files. That is the moved-tag rule, enforced by the registry.

### Maven Central (Java, Kotlin)

```bash
mvn -B release:prepare          # release version, tag, next SNAPSHOT
mvn -B release:perform          # build from the tag, sign, deploy
```

Artefacts on Maven Central are signed; Kotlin's releases there, for example, are PGP-signed with a published key. Spring Boot's release post closes the loop for its readers: "Spring Boot 4.2.0 has been released and is now available from Maven Central." Chapter 9 returns to `release:prepare`, because its second commit is a Back to DEV.

### Go modules

Go has no upload. A module version is a semantic version tag on the repository, and the module proxy fetches it on first request.

```bash
git tag -a v1.4.0 -m "shopdemo v1.4.0"
git push origin v1.4.0
GOPROXY=https://proxy.golang.org go list -m example.com/shopdemo@v1.4.0
```

From v2 on, the module path itself carries the major (`example.com/shopdemo/v2`). Go's own toolchain publishes on go.dev, not on GitHub: `gh release list -R golang/go` returns nothing, and the Release History page gives each minor release one sentence.

## How the world proves a release

A Webship release proves itself through order and read-backs. The projects below go further: someone who was not there can verify the release.

### Rust: the release day as a runbook

The Rust Forge writes release week down by the day. The Friday before, a pull request bumps `src/version`. On Monday the release team promotes the branches, prioritising "landing the stable promotion first (to maximize the pre-release testing period)". On Tuesday a Crater run tests the new beta against the ecosystem. Thursday is release day, which must "start and finish within the release day (in UTC)", and "As of September 2024 a release takes between 75 and 90 minutes to complete." Then the blog post is merged and the release announced. "Publishing releases require authentication, and only authorized members of the release team can invoke it."

The lesson is not the length of the day but that it is written. A runbook lets anyone on the team release, and lets everyone check that the release was done like the last one.

### curl: the signed tag and the reproducible tarball

curl releases every eight weeks on Wednesdays. Its `RELEASE-PROCEDURE.md` is short and public: edit `RELEASE-NOTES`, update `docs/THANKS`, write a GPG-signed annotated tag (`curl-8_24_0`), build the tarballs reproducibly (`dmaketgz`) and GPG-sign them, then mail curl-users, curl-announce and curl-library, with each security advisory also sent to oss-security. The last step reads "suitable beverage intake is encouraged for the festivities".

Reproducible builds give the signature its meaning. The definition is exact: "A build is reproducible if given the same source code, build environment and build instructions, any party can recreate bit-by-bit identical copies of all specified artifacts." A signature proves who released the archive; reproducibility proves the archive matches the source.

### The Apache Software Foundation: signed source and KEYS

At the ASF a release is "an 'act of the Foundation'". The policy is strict and short:

- "Every ASF release MUST contain one or more source packages." Binaries are a convenience.
- All packages "MUST be cryptographically signed with an ASCII-armored detached signature", with SHA-512 checksums. The public keys sit in the project's `KEYS` file (for example `downloads.apache.org/httpd/KEYS`).
- "For a release vote to pass, a minimum of three positive binding votes and more positive binding votes than negative binding votes MUST be cast. Releases may not be vetoed."
- "Before casting +1 binding votes, individuals are REQUIRED to download all signed source code packages onto their own hardware, verify ... validate all cryptographic signatures, compile as provided, and test the result on their own platform."
- "Release votes SHOULD remain open for at least 72 hours".

Verification decides, not a person's word. A voter who has not built the source on their own machine has no binding vote to give.

```bash
# What an ASF voter, or any user, runs.
gpg --import KEYS
gpg --verify httpd-2.4.71.tar.bz2.asc httpd-2.4.71.tar.bz2
sha512sum -c httpd-2.4.71.tar.bz2.sha512
```

### LLVM: signed tags on Tuesdays

LLVM releases on a published table: the branch is cut on the second Tuesday of January or July, rc1 three days later, rc2 at two weeks, rc3 at four, the final at about six, then bug-fix releases "every two weeks until X.1.5 or X.1.6". "Releases should be tagged on Tuesdays." The tags are signed (`git tag -sa llvmorg-X.Y.Z-rcN`).

```bash
git tag -s -a 1.4.0 -m "shopdemo 1.4.0" "$SHA"   # GPG
git tag -v 1.4.0                                  # verify

# Or sign with an SSH key, which git also supports.
git config gpg.format ssh
git config user.signingkey ~/.ssh/id_ed25519.pub
```

### Sigstore, npm provenance, SLSA and Scorecard

Keys are hard to keep. Sigstore removes the long-lived key: Cosign signs, Fulcio issues a short-lived certificate bound to an OIDC identity (the CI job's, for example), and Rekor records the signature in "an immutable, append-only ledger". CPython signs its releases this way (PEP 761).

npm builds on the same pieces. `npm publish --provenance` (npm 9.5.0 or later), run from GitHub Actions or GitLab CI, publishes a signed statement of which repository, commit and workflow built the package, logged publicly; under trusted publishing it is automatic.

```yaml
jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: '24'
          registry-url: 'https://registry.npmjs.org'
      - run: npm ci
      - run: npm publish --access public --provenance
```

SLSA names the levels: Build L1, "Package has provenance showing how it was built"; L2, "Hosted build platform"; L3, "Hardened builds". GitHub's artifact attestations produce Sigstore-signed provenance for any build artefact.

OpenSSF Scorecard turns all of this into a score. Its Signed-Releases check looks among the release assets for `*.asc`, `*.sig`, `*.minisig`, `*.sigstore`, `*.sigstore.json` and SLSA provenance `*.intoto.jsonl`. A signature on every checked release scores 8 of 10; provenance on every release scores 10 of 10. GitHub's automatic source archives are ignored, and the check does not verify the signatures, only that they exist.

### What changed in 2025 and 2026

The pieces above moved fast in 2025 and 2026. Most of the change points one way: no long-lived publish tokens, and a forge that refuses to move what was released.

**Trusted publishing became the normal path.** The CI job proves who it is with a short-lived OIDC token, and the registry gives it a publish token that lasts minutes, not months. The big registries have it, or plan it:

| Registry | Trusted publishing | Attestation or signing | SBOM |
|---|---|---|---|
| npm | GA on 2025-07-31 (GitHub Actions, GitLab CI/CD; CircleCI) | provenance by default under trusted publishing | none required |
| PyPI | since 2023; GitLab, Google Cloud and more | PEP 740 attestations, automatic with the PyPA publish action | PEP 770, files in `.dist-info/sboms/` |
| crates.io | July 2025 (GitHub); GitLab.com and "trusted publishing only" by January 2026 | none at the registry | in tools (cargo-cyclonedx) |
| RubyGems | GitHub Actions, with pending publishers | not stated | not stated |
| NuGet | GitHub Actions and GitLab CI/CD; the key is "valid for 1 hour" | package signing | not stated |
| Maven Central | not found | PGP still required | not required |
| Packagist | planned | transparency log since November 2025 | not required |
| Go modules | no uploads | the sum.golang.org checksum database | none |

With npm trusted publishing the job needs no `NPM_TOKEN` at all, and the `--provenance` flag in the workflow above becomes redundant: "When using trusted publishing, npm CLI publishes provenance attestations by default." It needs npm 11.5.1 or later.

**The token era ended on npm.** On 2025-12-09 npm "permanently revoked all existing npm classic tokens". After that date `npm login` gives a two-hour session. Granular tokens that bypass 2FA lost the right to manage the account in 2026, and are due to lose direct publish in early 2027; after that they can only stage a publish, which a maintainer approves with 2FA (see "A new package name waits for review" above).

**The forge enforces "tags never move".** GitHub's immutable releases became generally available on 2025-10-28: "Tags for new immutable releases are protected and can't be deleted or moved", the assets are locked, and each release gets a signed attestation. This is the rule of this chapter, written into the platform. Packagist's transparency log does the same job from the other side: a moved tag is now visible in a public record.

**SLSA grew a second track.** SLSA 1.2 keeps the Build levels quoted above and adds a Source track: L1 "Version controlled", L2 "History & Provenance", L3 "Continuous technical controls", L4 "Two-party review". A project where a second person reviews every merge request already has the habit Source L4 asks for.

**SBOMs ship where they mean something.** Kubernetes signs "all binary artifacts (tarballs, SPDX files, standalone binaries)" with keyless Cosign and publishes an SBOM for each release. CPython has published SPDX SBOMs since 3.12.2. curl publishes none for its source tarball, on purpose: "The "normal" curl release does not need an SBOM", because the tarball holds no third-party code. Both answers are honest. An SBOM matters for a binary or a container that bundles other people's code; for a plain source package, a dependency list in the repository says the same thing.

**OSPS Baseline maps the habits of this book.** Its release controls read like a release checklist: "a unique version identifier" (Level 2), "a descriptive log of functional and security modifications" (the release notes, Level 2), assets "signed or accounted for in a signed manifest" (Level 2), instructions to verify a release and a stated end of security updates (Level 3). A project that follows Part II meets most of Level 2.

**Release tools speak trusted publishing.** semantic-release's npm plugin recommends it and notes that "provenance attestations are automatically generated"; Changesets advises separate steps "to tighten publish permissions"; GoReleaser writes an SBOM per archive with Syft. The tools still differ where this book cares most. release-please, semantic-release and release-plz write the notes from commit subjects. Changesets keeps a sentence a person wrote for each change. Whatever the tool, keep one line at the top of each release that a person wrote for the reader (Chapter 6).

What to take from this for a release, in order:

1. Move every CI publish to trusted publishing, then delete the publish token from the CI secrets.
2. On npm, set each package to "Require two-factor authentication and disallow tokens".
3. Publish only from a tag, in a protected release environment, never from `pull_request_target` or `workflow_run`.
4. Turn on immutable releases for every repository that ships from GitHub.
5. Say in the README or SECURITY.md how a reader verifies a release, for example with `gh attestation verify` or `npm audit signatures`.

### The comparison

| Project | Tag | Signed artefacts | Release gate |
|---|---|---|---|
| Rust | per release | authorised team only | Crater on beta |
| curl | GPG-signed | GPG tarballs, reproducible | fixed 8-week windows |
| ASF projects | per project | detached sig, SHA-512, KEYS | 3 binding +1, 72 h |
| LLVM | signed, Tuesdays | per release | RCs, blocker milestone |
| CPython | per release | Sigstore (3.14+) | PEP 101 runbook |
| Webship | annotated | not yet | per-job green, read-back |

The table shows where the Webship releases stand. The tags are annotated and checked on every remote, the packages are verified at the registry, and every release page is read back. The tags in this chapter are not signed, and the npm packages are not yet published with provenance. Those are the next two steps, with the commands above.

## A release-day checklist you can copy

```markdown
## Release <package> <version>

- [ ] The maintainer said go for this package and this version.
- [ ] HEAD of <branch> is the reviewed release commit: <sha>.
- [ ] A new pipeline on <sha> is green, job by job (no allow_failure hiding a red job).
- [ ] Annotated tag <version> on <sha>, pushed to canonical and mirror.
- [ ] `git ls-remote` shows the tag on both remotes.
- [ ] The tag pipeline is green.
- [ ] The registry answers for <version> (p2 metadata / npm view / archive).
- [ ] The release page is saved and read back (title = tag, Latest set on purpose).
- [ ] Dependants released only after their dependency answered.
- [ ] Next: Chapter 9 (close the issues, Back to DEV, announce).
```

Chapter 30 turns this chapter into one method per kind of package: module, theme, recipe, library, distribution, patches package and project template.

## Chapter Summary

- The release is seven ordered steps: green CI on the exact commit, an annotated tag on every remote, a green tag pipeline, packaging verified, the release of record, the GitHub release, and the registry publish.
- Read the jobs, not the badge. Trigger a genuinely new pipeline; a re-run job proves nothing.
- Tags are annotated, read back with `git ls-remote`, and never moved. A wrong release gets a new version.
- Ask the packager, not the clock: Packagist p2 metadata, `npm view`, the release archive. A 404 from a metadata endpoint proves nothing.
- The drupal.org release node is made in the browser and read back; "a redirect is not a saved node".
- GitHub releases take the tag as title, are created with `--latest=false`, and get "Latest" set explicitly.
- npm packages go one at a time, types to core, each after its lock file is committed: the 1.0.0 lesson.
- From 2025 the registries moved to trusted publishing, npm revoked classic tokens, and GitHub's immutable releases enforce "tags never move". SBOMs belong where code from others is bundled.
- The first publish of a new npm name can wait for review under `0.0.0-stage`. Publish once, check the registry later, and hold what depends on it.
- Rust, curl, the ASF and LLVM show the next level: a written runbook, signed tags, signed and reproducible source, and public keys. Sigstore, npm provenance, SLSA and Scorecard make it verifiable by strangers.

## Further reading

- Rust Forge: the release process, day by day. https://forge.rust-lang.org/release/process.html
- curl: the release procedure. https://github.com/curl/curl/blob/master/docs/RELEASE-PROCEDURE.md
- curl: the changes page and release notes. https://curl.se/changes.html
- Apache Software Foundation: release policy. https://www.apache.org/legal/release-policy.html
- Apache Software Foundation: release signing. https://infra.apache.org/release-signing.html
- Apache HTTP Server: the KEYS file. https://downloads.apache.org/httpd/KEYS
- LLVM: how to release LLVM. https://llvm.org/docs/HowToReleaseLLVM.html
- GCC: release criteria for GCC 16. https://gcc.gnu.org/gcc-16/criteria.html
- Kubernetes: the release team and its roles. https://github.com/kubernetes/sig-release/blob/master/release-team/README.md
- Chromium: the Commit Queue. https://chromium.googlesource.com/chromium/src/+/main/docs/infra/cq.md
- Python: PEP 101, the release manager's runbook. https://peps.python.org/pep-0101/
- Pallets: releases and trusted publishing. https://palletsprojects.com/releases
- Sigstore: overview. https://docs.sigstore.dev/about/overview/
- npm: generating provenance statements. https://docs.npmjs.com/generating-provenance-statements
- SLSA specification (v1.2, Build and Source tracks). https://slsa.dev/spec/
- SLSA v1.2: source requirements. https://slsa.dev/spec/v1.2/source-requirements
- GitHub: artifact attestations. https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations
- OpenSSF Scorecard: checks, including Signed-Releases. https://github.com/ossf/scorecard/blob/main/docs/checks.md
- Reproducible Builds: the definition. https://reproducible-builds.org/docs/definition/
- Semantic Versioning 2.0.0. https://semver.org/
- Kotlin: security policy and signed releases. https://github.com/JetBrains/kotlin/blob/master/SECURITY.md
- Spring Boot 4.2.0 announcement. https://spring.io/blog/2026/11/19/spring-boot-4-2-0-available-now
- Go: release history. https://go.dev/doc/devel/release
- Webship Workspace v1.0.68 release. https://github.com/webship/workspace/releases/tag/v1.0.68
- Web Config 11.0.2 release node. https://www.drupal.org/project/webconfig/releases/11.0.2
- Webship patches releases. https://github.com/webship/patches/releases
- PyPI: creating a project through a pending trusted publisher. https://docs.pypi.org/trusted-publishers/creating-a-project-through-oidc/
- Maven Central: register a namespace. https://central.sonatype.org/register/namespace/
- npm: staged publishing. https://docs.npmjs.com/staged-publishing
- npm: trusted publishing. https://docs.npmjs.com/trusted-publishers
- GitHub changelog: npm classic tokens revoked (2025-12-09). https://blog.github.com/changelog/2025-12-09-npm-classic-tokens-revoked-session-based-auth-and-cli-token-management-now-available/
- PyPI: attestations. https://docs.pypi.org/attestations/
- crates.io development update, July 2025 (trusted publishing). https://blog.rust-lang.org/2025/07/11/crates-io-development-update-2025-07/
- crates.io development update, January 2026. https://blog.rust-lang.org/2026/01/21/crates-io-development-update
- RubyGems: trusted publishing. https://guides.rubygems.org/trusted-publishing/
- NuGet: trusted publishing. https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing
- GitHub changelog: immutable releases (2025-10-28). https://blog.github.com/changelog/2025-10-28-immutable-releases-are-now-generally-available/
- GitHub: attest build provenance. https://github.com/actions/attest-build-provenance
- Kubernetes: verify signed artifacts. https://kubernetes.io/docs/tasks/administer-cluster/verify-signed-artifacts/
- curl and SBOMs (2025-07-09). https://curl.se/mail/archive-2025-07/0008.html
- OSPS Baseline, version 2026-08-28. https://baseline.openssf.org/versions/2026-08-28-checklist.md
- semantic-release npm plugin. https://github.com/semantic-release/npm
- Changesets action. https://github.com/changesets/action
- GoReleaser: SBOMs. https://goreleaser.com/customization/sbom/
- Python: SBOMs for release artefacts. https://www.python.org/downloads/metadata/sbom/
- PEP 770: SBOMs in Python packages. https://peps.python.org/pep-0770/
