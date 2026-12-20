# Chapter 8: The Release: Tag, Package, Publish

---

Jane Doe tags ShopDemo 1.4.0 and pushes it. The push prints no error. She publishes the plugin that depends on it, and its CI fails at once: `No matching version found`. The tag had gone to the mirror, not to the canonical host, and the registry had never seen it. Nothing was broken in the code. Two small checks were missing: read the tag back, and ask the registry before going on.

The release itself is the shortest part of the work. The Plan issue is open, the notes are reviewed, the gates of Chapter 7 are green. What is left is an hour of small, ordered acts. Each act is easy. Each one, done out of order or assumed instead of checked, can cost a release.

This chapter goes through that hour step by step, with the commands to run and the check after each. It then shows how large projects let a stranger verify a release: signed tags, reproducible source, trusted publishing and provenance.

---

## The hour in seven steps

Every package goes through the same seven steps, whatever the forge or the registry, whether a person or an agent does the work:

1. **Green CI on the exact commit to be tagged.** Per-job status, not the badge.
2. **An annotated tag** on that commit, pushed to every remote and read back from each.
3. **The tag pipeline green.** CI runs on the tag too.
4. **Packaging verified, not assumed.** The registry answers before anything depends on it.
5. **The release of record**, such as a drupal.org release node, read back after saving.
6. **The forge release**, on GitHub or GitLab: title equal to the tag, "Latest" set on purpose.
7. **The registry publish**, one package at a time, after the lock file is committed.

Two rules sit above all seven. The maintainer says go before every release, one release at a time. And a pushed tag never moves: a re-release is a new tag.

## Green CI on the exact commit

"The pipeline is green" is the sentence that misleads most often. A badge is green when every job that is not allowed to fail has passed. If the lint jobs are marked `allow_failure`, the badge can be green while the code fails its own standards. An overall-green pipeline is not a green build.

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

Three more rules come from real incidents.

**A re-run job proves nothing.** A retried job reuses the earlier job's inputs, such as a stale dependency lock. A new pipeline resolves the dependencies again, which is what a user will do.

**Name a merge-request pipeline by its id, never by its SHA.** It runs on a synthetic merge commit, so its SHA never equals the branch head.

**Gate on the commit, not the branch.** If anything merged after the pipeline you read, read again.

A new pipeline is one command:

```bash
# GitLab: a fresh pipeline on the branch.
curl -s --request POST --header "Authorization: Bearer $GITLAB_TOKEN" \
  "$API/pipeline?ref=1.4.x" | jq '{id, status}'

# GitHub: a fresh run of the CI workflow.
gh workflow run ci.yml --repo acme/shopdemo --ref 1.4.x
```

Large projects give the same instinct a name. Kubernetes has a "Release Signal" role whose only job is to say whether CI is green. GCC writes "no regressions" into its release criteria. Define green before release day, in writing, so nobody negotiates it in the moment.

## Write an annotated tag

A tag is the release's identity. Every later artefact points back to it. Write an **annotated** tag, never a lightweight one. An annotated tag records who released and when, separately from who wrote the commit.

```bash
git tag -a 1.4.0 "$SHA" -m "shopdemo 1.4.0"
git push origin 1.4.0
git push mirror 1.4.0

# Read it back from both remotes.
git ls-remote origin refs/tags/1.4.0
git ls-remote mirror refs/tags/1.4.0
```

`git ls-remote` asks the server, not the local copy. A push with no error can still have gone to the wrong remote, as in the opening scene. The check costs two seconds.

When there is no local clone, the forge's API writes the same tag. On GitLab:

```bash
curl -s --request POST --header "Authorization: Bearer $GITLAB_TOKEN" \
  "$API/repository/tags?tag_name=1.4.0&ref=$SHA&message=shopdemo%201.4.0"
```

On GitHub, the annotated tag is a tag object first, then a ref that points to it:

```bash
tagobj=$(gh api repos/acme/shopdemo/git/tags --method POST \
  -f tag="1.4.0" -f message="1.4.0" -f object="$SHA" -f type=commit \
  --jq .sha)
gh api repos/acme/shopdemo/git/refs --method POST \
  -f ref="refs/tags/1.4.0" -f sha="$tagobj"
```

### Follow the registry's tag names

The tag name is not a matter of taste. Each registry reads it in its own way. Drupal projects use bare tags (`11.0.2`). Go modules require a `v` prefix (`v1.4.0`). LLVM writes `llvmorg-23.1.7`; curl writes `curl-8_24_0`. Chapter 1 covers the choice. Write it down once and keep it.

### Never move a tag

A pushed tag is a promise to everyone who has fetched it. A re-release is a new tag, never `git tag -f`. Packagist rejects moved tags, and SemVer says a released version is never modified. If 1.4.0 is wrong, the answer is 1.4.1.

### Run CI on the tag

A tag pipeline proves that the tagged tree, as the packager will see it, still passes. On GitLab this is one rule in the workflow block:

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

Poll the pipeline for the tag until it reports `success`, and only then go on.

## Ask the registry, not the clock

Between the tag and the user is a packager the maintainer does not control. Ask it; do not trust the clock.

packages.drupal.org can be up to an hour behind the tag. For Packagist, read the p2 metadata, not a cached page. For npm, wait until `npm view` answers for the exact version. And a missing answer is not proof of absence: a 404 from a metadata endpoint can mean "not yet". Ask the file server for the release archive.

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

The npm wait matters because the registry takes a minute or two to serve a new version. A dependent pushed before that fails its CI with `No matching version found`.

## The release of record

For a Drupal project, the release of record is the release node on drupal.org, not a GitHub mirror. drupal.org has no write API for release nodes, so every one is made in the browser:

1. Open `/node/add/project-release/<project nid>`, choose the tag, press Next.
2. For a stable release without security advisory coverage, tick the box that confirms it.
3. Set the body to the notes from the Plan issue. Leave the short description empty.
4. Choose the release type. A dependency's advisory rides inside a routine release, with the advisory link in the body (Chapter 24).
5. Save. If drupal.org warns that the node was "changed by another user", the packaging daemon wrote the archive hashes at the same moment; re-apply the body and save again.
6. **Read the node back.** A redirect is not a saved node. Open the release page and check the body, the links and the tag.

Watch this step in a real browser. A release node is public the moment it is saved, and people link to it for years.

## The forge release

Where the repository is GitHub-first, the GitHub release is the release page. Three rules apply.

**The title is the version and nothing else.** `1.4.0`, not "Version 1.4.0: Spring".

**Create it with `--latest=false`, then set Latest explicitly.** GitHub picks "Latest" by its own sorting. A newer major can sort above the line most users are on. Setting it on purpose records the intent.

**Mark pre-releases as pre-releases.**

```bash
gh release create 1.4.0 --repo acme/shopdemo --title "1.4.0" \
  --notes-file notes.md --latest=false --verify-tag
gh release edit 1.4.0 --repo acme/shopdemo --latest

# A pre-release.
gh release create 1.5.0-rc1 --repo acme/shopdemo --title "1.5.0-rc1" \
  --notes-file notes.md --prerelease --verify-tag
```

`--verify-tag` refuses to create the tag on the fly, so a typo fails instead of tagging the wrong commit.

GitLab has the same object:

```bash
glab release create 1.4.0 --name "1.4.0" --notes-file notes.md
```

The body follows the package type (Chapter 6).

## Publish one package at a time

A set of npm packages versioned together goes out in a fixed order: shared types, then base packages, then plugins, then the core last. For each package:

1. Set `version` in `package.json`, and every sibling range, to the round's version.
2. Run `npm install` so that `package-lock.json` resolves the siblings already published, and commit the two files together.
3. Push the branch and the tag, publish, and create the forge release.
4. Wait until `npm view` answers before publishing the next package that depends on it.

Step 2 is a lesson from a real round. One plugin family pushed every version commit before any package was published, and left the regenerated lock files uncommitted. CI runs `npm ci`, which refuses a lock file that disagrees with `package.json`, so every plugin's CI was red until a later release. The fix was order, not cleverness.

```bash
for pkg in shopdemo-types shopdemo-base shopdemo-cli; do
  (cd "$pkg" && npm install && git add package.json package-lock.json \
    && git commit -m "task: #<issue> Release $pkg 1.4.0" \
    && git tag -a v1.4.0 -m "v1.4.0" && git push origin 1.4.x v1.4.0 \
    && npm publish --access public)
  until npm view "@acme/$pkg@1.4.0" version >/dev/null 2>&1; do
    sleep 30
  done
done
```

The loop sketches the order. In practice, run one package at a time and read each result before the next.

### A new package name may wait for review

The first publish of a new package name can be different. npm may hold it for review under a placeholder version, `0.0.0-stage`, described as a "Temporary package placeholder for staged publishing". `npm publish` prints the usual success line, but `npm view` for the real version answers 404 until the review passes. npm documents that "the staged version and its contents are not publicly available until a maintainer approves", and approval needs two-factor authentication.

Three rules follow.

1. **Publish once.** The version number is taken the moment `npm publish` succeeds. Publishing again only fails, and a new number to work around it leaves a gap in the history.
2. **Check later, not in a tight loop.** Look at `npm stage list`; if a version waits for approval, approve it once. Then read the registry document and come back to it:

```bash
curl -s https://registry.npmjs.org/@acme%2Fshopdemo \
  | jq '{latest: ."dist-tags".latest, versions: (.versions | keys)}'
```

3. **Hold what depends on it.** A package whose CI installs the new one stays red until it is visible. Its release waits.

Other registries have their own first-time gates. A new PyPI project can be set up with a pending trusted publisher before it exists. Maven Central asks the publisher to prove the namespace first. Treat the first release of a new name as a small project of its own, and give it time.

## Publishing in other ecosystems

The steps are the same everywhere: a clean tree, a tag, a build from that tag, a signed or attested upload, and a check that the registry answers. Only the commands change.

**Composer and Packagist (PHP).** Packagist reads tags from the repository; there is no upload. The publish is the tag push, and a webhook tells Packagist to look. A Drupal project is packaged by drupal.org instead, from the release node.

**PyPI (Python).**

```bash
python -m build                 # sdist and wheel into dist/
twine check dist/*
twine upload dist/*             # or trusted publishing from CI
```

**crates.io (Rust).**

```bash
cargo publish --dry-run         # builds the .crate exactly as it will upload
cargo publish
```

A published crate version cannot be overwritten. `cargo yank` hides it from new resolutions but keeps it for existing lock files. That is the moved-tag rule, enforced by the registry.

**Maven Central (Java, Kotlin).**

```bash
mvn -B release:prepare          # release version, tag, next SNAPSHOT
mvn -B release:perform          # build from the tag, sign, deploy
```

Artefacts on Maven Central are signed. Chapter 9 returns to `release:prepare`, because its second commit is a Back to DEV.

**Go modules.** Go has no upload. A module version is a semantic version tag, and the module proxy fetches it on first request. From v2 on, the module path itself carries the major (`example.com/shopdemo/v2`).

## Let a stranger verify the release

Order and read-backs prove a release to its maintainer. The projects below go further: someone who was not there can verify the release.

### Write the day down

The Rust Forge writes release week down by the day, from the version bump on Friday to release day on Thursday, which must "start and finish within the release day (in UTC)". Only authorised members of the release team can publish. The lesson is not the length of the day but that it is written. A runbook lets anyone on the team release, and lets everyone check that the release was done like the last one.

### Sign the tag and the tarball

curl's `RELEASE-PROCEDURE.md` is short and public: edit the release notes, update the thanks, write a GPG-signed annotated tag, build the tarballs reproducibly and sign them, then mail the lists.

Reproducible builds give the signature its meaning: "A build is reproducible if given the same source code, build environment and build instructions, any party can recreate bit-by-bit identical copies of all specified artifacts." A signature proves who released the archive. Reproducibility proves the archive matches the source.

Signing a tag is one flag. Git also accepts an SSH key:

```bash
git tag -s -a 1.4.0 -m "shopdemo 1.4.0" "$SHA"   # GPG
git tag -v 1.4.0                                  # verify

# Or sign with an SSH key.
git config gpg.format ssh
git config user.signingkey ~/.ssh/id_ed25519.pub
```

### Publish the keys

At the Apache Software Foundation, every release contains a source package, and all packages carry a detached signature and SHA-512 checksums. The public keys sit in the project's `KEYS` file. A voter must build and test the source before voting (Chapter 7). Any user can run the same check:

```bash
gpg --import KEYS
gpg --verify httpd-2.4.71.tar.bz2.asc httpd-2.4.71.tar.bz2
sha512sum -c httpd-2.4.71.tar.bz2.sha512
```

### Sign without long-lived keys

Keys are hard to keep. Sigstore removes the long-lived key: it issues a short-lived certificate bound to an identity, such as the CI job's, and records the signature in a public, append-only log. CPython signs its releases this way (PEP 761).

npm builds on the same pieces. `npm publish --provenance`, run from GitHub Actions or GitLab CI, publishes a signed statement of which repository, commit and workflow built the package:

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

SLSA names the levels of this assurance. Build L1 is "Package has provenance showing how it was built"; L2 adds a hosted build platform; L3, hardened builds. SLSA 1.2 adds a Source track that ends at L4, "Two-party review". A project where a second person reviews every merge request already has that habit.

OpenSSF Scorecard checks the release assets for signatures and provenance files. It checks that they exist, not that they verify.

### Trusted publishing became the normal path

In 2025 and 2026 most changes pointed one way: no long-lived publish tokens, and a forge that refuses to move what was released.

With trusted publishing, the CI job proves who it is with a short-lived OIDC token, and the registry gives it a publish token that lasts minutes. npm made it generally available on 2025-07-31. PyPI, crates.io, RubyGems and NuGet offer it too. Under npm trusted publishing, the job needs no `NPM_TOKEN`, and provenance is published by default.

On 2025-12-09 npm permanently revoked all classic tokens. On 2025-10-28 GitHub made immutable releases generally available: "Tags for new immutable releases are protected and can't be deleted or moved". The rule of this chapter is now written into the platform.

SBOMs ship where they mean something. Kubernetes publishes one for each release. curl publishes none for its source tarball, on purpose, because the tarball holds no third-party code. Both answers are honest. An SBOM matters for a binary or a container that bundles other people's code.

What to do, in order:

1. Move every CI publish to trusted publishing, then delete the publish token from the CI secrets.
2. On npm, set each package to require two-factor authentication and disallow tokens.
3. Publish only from a tag, in a protected release environment.
4. Turn on immutable releases for every repository that ships from GitHub.
5. Say in the README or SECURITY.md how a reader verifies a release, for example with `gh attestation verify` or `npm audit signatures`.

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

Chapter 30 turns this chapter into one method per kind of package.

## What to take away

- Release in seven ordered steps, and check each one before the next.
- Read the jobs, not the badge; trigger a new pipeline rather than re-running one job.
- Write annotated tags, read them back from every remote, and never move them.
- Ask the registry, not the clock, before releasing anything that depends on the package.
- Publish one package at a time, with its lock file committed, and publish a new name only once.
- Move to trusted publishing and immutable releases, so a stranger can verify what was released.

## Further reading

- Rust Forge: the release process, day by day. https://forge.rust-lang.org/release/process.html
- curl: the release procedure. https://github.com/curl/curl/blob/master/docs/RELEASE-PROCEDURE.md
- Apache Software Foundation: release signing. https://infra.apache.org/release-signing.html
- npm: trusted publishing. https://docs.npmjs.com/trusted-publishers
- SLSA specification (v1.2, Build and Source tracks). https://slsa.dev/spec/
- Reproducible Builds: the definition. https://reproducible-builds.org/docs/definition/
