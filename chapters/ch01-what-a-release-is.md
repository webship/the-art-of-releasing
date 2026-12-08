# Chapter 1: What a Release Is

---

A release is the moment a piece of work stops being mine and becomes somebody else's. Before the tag, a change can still be reworded, reverted or held back. After the tag, people install it, build on it and decide whether to trust the next one. Everything in this book follows from that moment.

This chapter defines the word. It walks one real release from the first issue to the published package, separates a release from a deployment and from a change, names the parts every release has, compares the ways projects number their versions, and sets out two rules I hold to on every line I maintain: the release ladder, and the immutable tag.

---

## Case study: webship-js 2.0.11, one afternoon from round to release

webship-js is the Webship test tool that runs Gherkin features in a real browser with Playwright and Cucumber-js. Version 2.0.10 was published on 2026-11-13. On 2026-11-16 we ran a testing round with one goal: take every built-in step through a feature, in Chromium, Firefox and WebKit, on Node 20, 22 and 24. This is how that round became a release on the same afternoon. All times are UTC and come from the public repository.

**1. Each finding became an issue.** Two issues prepared the ground: the issue and pull request templates (#336, opened at 12:01) and the CI workflow (#338, 13:16). The first finding of the round followed at 13:29 (#340, "Step examples name steps that do not exist, and nothing checks the examples"). The titles state the fact, not the request. #363 reads: "The text, element and wait assertions fail with a raw Playwright timeout: no word on what was looked for, no hint".

**2. Each issue got its own pull request.** #387 fixed #363. Its description gives the proof in numbers: 27 scenarios that must fail, each checked for the message it must fail with, and the whole suite passing locally in Chromium, "487 scenarios, 2444 steps, 9 min 13 s". The commit carries `AI-Generated: Yes` and a `Co-Authored-By` trailer. The Checkpoints list ends the description, and the two review lines stay unticked, because no human had reviewed it yet. The pull request was merged at 15:36.

**3. The release issue carried the notes.** At 16:38 I opened #392, "Release Webship-js 2.0.11". Its body was the release note itself: "28 pull requests merged since 2.0.10", one line per change, each with the pull request and the issue it closed. The notes existed, and could be read and corrected, before any tag existed.

**4. The release pull request changed one line.** #393 says: "Version 2.0.11 in `package.json`. Nothing else changes. After the merge and a green run on `2.0.x`: the tag `2.0.11`, `npm publish` and the GitHub release." It was merged at 16:52.

**5. The gate was the run on the exact commit.** The GitHub Actions run on the merge commit started at 16:52:11 and finished green at 17:05:02.

**6. Tag, release, package, in that order.** The annotated tag `2.0.11`, with the message "Webship-js 2.0.11", was written at 17:05:08 on that merge commit. The GitHub release, titled with the tag only, followed at 17:05:13. npm recorded `webship-js@2.0.11` at 17:07:51.

**7. The note told the reader what the round found.** It opens: "Found and fixed in a testing round that took every one of the 425 built-in steps through a feature, in Chromium, Firefox and WebKit, on Node 20, 22 and 24." It then lists fifteen fixes and three changes, among them "Feature coverage for every built-in step: 425 of 425 are now exercised by a feature (275 before)." It ends with the install line.

**8. The next release came from the next round.** 2.0.12 was published at 03:50 the following morning, from a second round that read the book *Automated Functional Testing Recipes* against the tool: 57 pull requests.

From the first finding to the package on npm took about three hours and forty minutes; from the first issue of the release, about five hours. From the release issue to npm took under thirty minutes, because by then there was nothing left to decide.

One honest note. Under the title rule this book recommends (see Chapter 16, Commit Messages), the release issue would read `task: #392 Release webship-js 2.0.11`. The rule settled later; the record keeps the old title.

## A release is a promise

The case study shows the mechanics. Underneath them is a promise with four parts:

- **This exact thing.** The version names one set of files, and it will always name the same set.
- **Works as described.** The notes say what changed, and the evidence says it was tested.
- **For these people.** The notes say who should take it and who should wait.
- **For this long.** The support statement says when the promise ends.

Each later chapter strengthens one of those parts. The version and the tag make the first part true (this chapter). The release notes and the tests make the second part believable (Chapters 6 and 11). The reader-first note makes the third part explicit (Chapter 2). The calendar and the support window make the fourth part dependable (Chapter 3).

The promise is the reason a release differs from a merge. A merge tells the team that the branch moved. A release tells everyone else that they may now rely on it.

## Release, deployment and change

Three words are often used as if they meant the same thing. They do not, and keeping them apart makes every later decision easier.

**Release.** ITIL 4, the IT service management framework, defines the purpose of its release management practice as "to make new and changed services and features available for use". It treats deployment management as a separate practice, and AXELOS, its publisher, argues that release management is "different to change enablement".

**Deployment.** Deployment moves components into an environment. A server can run new code that no user can reach yet.

**Change.** Change enablement, in ITIL 4, exists to maximise the number of successful changes by assessing risk, authorising changes and managing a change schedule.

| Word | Question it answers | Example |
|---|---|---|
| Change | May we do this, and at what risk? | Ubuntu's SRU template, "Where problems could occur" |
| Deployment | Is it running there? | AWS one-box, then waves by region |
| Release | Can people use it now? | `npm install webship-js@2.0.11` |

Google's site reliability engineering (SRE) book shows why the split matters. Its release engineering chapter rests on four principles: a self-service model, high velocity, hermetic builds, and the enforcement of policies and procedures. Its chapter on reliable launches describes flag frameworks that "roll out many changes in parallel, each to a few servers, users, entities, or datacenters" and can "independently revert each such change immediately". With a feature flag, code can be deployed without being released. Martin Fowler's article on feature toggles adds the cost: "Savvy teams view their Feature Toggles as inventory which comes with a carrying cost."

The split also explains a common failure. Spotify told a user on its community forum that "we really don't post or share release notes anymore since features are rolled out and changed/improved often." Continuous deployment and staged flags make one note per version harder to write. They do not remove the reader's need to know what changed. The honest answer is to describe the rollout, not to stop writing.

Mobile stores show the opposite limit. Apple's phased release goes from 1% to 100% over seven days and can be paused. Google Play's staged rollout can be halted, but "no additional users will receive the app version", and nobody is rolled back. A store release cannot be taken back from the people who already have it. That makes the release, not the deployment, the point of no return.

For the projects I maintain, the three are close together. A Composer package, an npm package or a Drupal project has no servers of mine to deploy to. The release is the tag, the package and the note, and the deployment happens on each user's site, at a time they choose. That is why the note and the support statement carry so much weight: they are the only part of the release I can still talk to the user through.

## The parts of a release

Every release I have studied for this book, from a Linux kernel to an app-store update, has the same six parts. Some projects make a part thin. None leaves one out without the reader noticing.

| Part | What it answers | Examples |
|---|---|---|
| Version | Which one? | `2.0.11`, `11.0.5`, `2026-11-18.endive` |
| Tag | Which exact source? | annotated `2.0.11`, signed `curl-8_24_0` |
| Artefacts | What do I install? | npm package, tarball with checksums |
| Notes | What changed, for whom? | release node, `RELEASES.md`, KB article |
| Support statement | Until when? | "security support until June 2027" |
| Announcement | Who hears about it? | blog post, mailing list, release page |

### Version

The version is the name of the promise. It must be unique, it must sort, and it should tell the reader something about the size of the change. The next section compares the schemes.

### Tag

The tag ties the version to one commit. An annotated tag also records who tagged it and when, as the webship-js 2.0.11 tag does. curl goes one step further: its release procedure writes "a GPG-signed annotated tag (`curl-8_24_0`)".

### Artefacts

The artefacts are what people install. A drupal.org release node offers downloads with MD5, SHA-1 and SHA-256 checksums. Ruby's release post lists tarball sizes and SHA1, SHA256 and SHA512 checksums. curl builds its tarballs reproducibly and signs them. The Apache Software Foundation counts a release vote only after each voter has downloaded the source, verified the signatures, built it and tested it. For an npm package, the artefact is the tarball the registry serves, and npm can attach provenance (`npm publish --provenance`).

### Notes

The notes say what changed and what to do about it. Chapter 2 is about their reader, and Chapter 6 about writing them.

### Support statement

The support statement says how long the promise lasts. Drupal prints it on the release itself: "Drupal 11.4.x will receive security support until June 2027." OpenJDK update notes give a date after which the version should not be used: "It is not recommended that this version (27.0.1.1) be used after the next critical patch update scheduled for 2027-01-19." Chapter 3 is about this part.

### Announcement

The announcement carries the release to people who do not watch the repository. Rust publishes a blog post signed by "The Rust Release Team". The Python 3.15.0 announcement on Discourse is signed by its release team by name. Linus Torvalds announces each kernel in a mail to the kernel list. For Webship, the GitHub release is the note, and the webship.co release page and the home page's "latest releases" list are the announcement.

## Version schemes

A version number is a small message. Each scheme decides what that message says.

### Semantic Versioning

Semantic Versioning 2.0.0 (SemVer) uses `MAJOR.MINOR.PATCH`: incompatible API changes, backward-compatible functionality, backward-compatible fixes. "Major version zero (0.y.z) is for initial development. Anything MAY change at any time." Pre-releases add "a hyphen and a series of dot separated identifiers", such as `1.0.0-alpha.1`, and rank below the release.

Conventional Commits maps commit types onto it: `fix` to a patch release, `feat` to a minor, and any `BREAKING CHANGE` to a major. Drupal's commit format says the same of its types: the type helps maintainers "decide whether a release is a patch, minor, or major version".

Most package managers read SemVer constraints. The same intent, "any 2.0 release from 2.0.11 on", looks like this in four ecosystems:

```json
{
  "devDependencies": {
    "webship-js": "~2.0.11"
  }
}
```

```toml
# Cargo.toml (Rust): "~" allows patch releases only
[dependencies]
example-crate = "~2.0.11"
```

```text
# requirements.txt (Python): compatible release
example-package ~= 2.0.11
```

```json
{
  "require": {
    "acme/shopdemo": "~2.0.11"
  }
}
```

Real projects add their own nuance. React promises that "if your app has no warnings on the latest release, it will be compatible with the next major release." Vue documents that TypeScript definition changes may land in minor releases.

### Calendar Versioning

Calendar Versioning (CalVer) puts the date in the number. calver.org lists Ubuntu (`YY.0M.MICRO`), pip (`YY.MINOR.MICRO`), JetBrains (`YYYY.MINOR.MICRO`), Home Assistant (`YYYY.M.MICRO`) and yt-dlp (`YYYY.0M.0D`). It fits large, fast-moving projects and support schedules, and it "doesn't communicate breaking changes, so it should be paired with a changelog and a deprecation policy." MySQL moved to calendar versions in 2026, according to its own release model page (as of December 2026). Apple's platform versions became year-based in 2025, from iOS 26 to iOS 27.

### Drupal's switch to semantic versions

Drupal contrib projects show what changing scheme costs. Legacy releases were numbered `8.x-1.x`, the core major first. drupal.org's release naming conventions treat `8.x-1.0` as effectively `1.0.0`, so the two schemes share one version space, and a project switching to semantic versions must bump its major: after `8.x-3.5`, the next stable is `4.0.0`. drupal.org's Composer endpoint rewrites the legacy numbers to semantic ones for Composer.

The distribution I have released since 2016 lived through this. Its versions follow the Drupal majors: `7.x-1` to `7.x-3`, then `8.x-4` to `8.x-8`, then semantic `9.0`, `9.1`, `9.2`, `10.0`, `10.1` and `11.0`. Before the switch, the `8.x-4` line used two-digit patch numbers, from `8.4.01` to `8.4.28`. A two-digit patch number sorts correctly in a table and reads oddly everywhere else; the switch ended that.

### Declared exceptions

Two well-known projects say plainly that they do not follow SemVer, and saying so is itself a service to the reader.

WordPress: "WordPress version numbers have three parts, and the first two define a major release ... 4.0 is no bigger than 3.9 or 4.1."

TypeScript, in issue #14116: "TypeScript never claimed to follow semantic versioning ... TypeScript, however, promises no breaking changes after a stable release". A team member added: "If we followed semver rules exactly, literally every single release would be a major version bump." The advice that follows is to pin `major.minor`.

### Dated API versions

Some products version an interface rather than a package. Stripe pins each account to an API version, which a request can override with the `Stripe-Version` header. "Starting with the 2024-09-30.acacia release, Stripe follows a new API release process where we release new API versions monthly with no breaking changes. Twice a year, we issue a new major release (for example, Basil) that starts with an API version containing breaking changes." On 2026-12-09 the current version was `2026-11-18.endive`: a date plus an alphabetical botanical name. GitHub's REST API uses date-named versions in the `X-GitHub-Api-Version` header, and "API versions are supported for 24 months after a newer API version is released." Shopify releases "a new API version every three months", named by date (for example `2026-04`), each supported for at least 12 months.

### Choosing

| Scheme | Says | Fits | Examples |
|---|---|---|---|
| SemVer | how big the change is | libraries, tools, packages | React, Drupal core, webship-js |
| CalVer | when it was made | distributions, apps, IDEs | Ubuntu, JetBrains, pip |
| Declared custom | its own rule, written down | languages, platforms | WordPress, TypeScript |
| Dated API | which contract you call | hosted APIs | Stripe, GitHub, Shopify |

Whatever the scheme, write it down. A project that says "we follow SemVer" or "we do not" has already answered the reader's first question.

### The tag prefix

The tag prefix is a small decision that should still be written down. At Webship, Drupal projects use bare tags (`11.0.2`). webship/patches uses `11.0.N`, where only the last segment increments, and webship/drupal-patches keeps one branch per Drupal core `MAJOR.MINOR` with semantic versions inside it (`11.4.0`, `11.4.1`). The npm packages of the Workspace, its plugins and the step packs use a `v` prefix (`v1.0.68`). webship-js itself is tagged without one (`2.0.11`). Each convention follows the registry that reads it.

## The release ladder

A release ladder is the set of steps a version climbs before it is called stable. The names are nearly universal; the rungs differ.

| Rung | Promise | Who may use it |
|---|---|---|
| `-dev` | the branch exists and moves | contributors |
| alpha | features are arriving; anything may change | early testers |
| beta | features are frozen; fixes only | testers, packagers |
| rc | we intend to ship exactly this | everyone willing to check |
| stable | supported as stated | everyone |

Projects write their rungs down.

- **Drupal core.** For a minor release, alpha, beta and RC each last about two weeks, with alpha1 about six weeks before the release. For a major, beta lasts two months and RC one month.
- **PHP.** Three alphas, then three betas with the feature freeze at beta 1, then at least four RCs: "There MUST NOT be any API and ABI changes in subsequent RCs." "The GA release MUST be released from the last Release Candidate tag (RC4 or later)."
- **Python.** Seven months of alphas, four betas with a feature freeze at beta 1, then two months of release candidates (PEP 602).
- **FreeBSD.** A slush, then a freeze. The first build after the freeze is `BETA1`, and the `releng/` branch is created when the first `RC` is ready.
- **Apple.** Developer and public betas, then a release candidate. "Apple beta software, also referred to as a preview, seed, or release candidate, is for developers".
- **TypeScript.** Beta (`x.y.0`), RC (`x.y.1`), stable (`x.y.2`). "We strive not to make breaking changes after the Beta release."

### The ladder in my own practice

Every new major of the distribution opens with a `-dev` release node on the day its branch starts: `9.0.x-dev` on 2020-06-04, `10.0.x-dev` on 2022-05-05, `11.0.x-dev` on 2026-01-11. The ladder above it has been as long as the work needed:

| Line | Alphas | Betas | RCs | Stable |
|---|---|---|---|---|
| `8.x-4` | 13 | 17 | 1 | 8.x-4.0 (2017-03-21) |
| `10.0` | 2 | 2 | 3 | 10.0.0 |
| `11.0` | 3 | 2 | 1 | 11.0.0 (2026-09-08) |

The ladder can also be short when the work is already proven. Webship Workspace went from 1.0.0-alpha1 through beta1, beta2 and rc1 to 1.0.0 on one day, 2026-11-09, and then to 1.0.N releases. Even on one day, each rung was a real, published version that could be installed and tested before the next one.

### Each rung carries its own warning

A pre-release must say what it is not. The first alpha of the distribution's 10.0 line opened with two lines I would write again today:

```markdown
### Only for testing!. Do not use in production or live sites yet!.

### No Update/Upgrade path at this time yet!. An update path will be
managed when the stable 10.0.0 goes out!.
```

Drupal's security policy draws the same line from the other side: alpha, beta and RC releases are not covered by security advisories. A reader who installs a pre-release should know they are on their own, and the note is where they learn it. Chapter 3 returns to these honest stability statements.

### Sort pre-releases by number, not by text

One small trap deserves a rule. The release agents for recipes carry it: "Each component's first not-yet-released pre-release ... do NOT string-sort, `beta10` < `beta2` lexically." A list sorted as text puts `beta10` before `beta2`. SemVer avoids this with dot-separated numeric identifiers (`1.0.0-beta.10`), and tools that compare versions properly do the rest. A script that picks "the latest tag" with a plain `sort` will one day pick the wrong one:

```bash
# Wrong: text order puts 11.0.0-beta10 before 11.0.0-beta2
git tag --list '11.0.0-beta*' | sort | tail -n 1

# Right: version order
git tag --list '11.0.0-beta*' --sort=version:refname | tail -n 1
```

## Tags are immutable

The last rule of this chapter is short. **A released tag never moves.** In the words of the release agents I use: "Re-release = a NEW tag, never `git tag -f`", because "Packagist rejects moved tags".

The rule is older than any registry. SemVer says that when a breaking change ships by mistake in a minor release, the fix is a new release that restores compatibility, and the released version is never modified. Keep a Changelog keeps a bad version in the record and marks it: `## [0.0.5] - 2014-12-13 [YANKED]`. A moved tag breaks both promises at once. Two people who installed "2.0.11" now hold different code, and the note describes only one of them.

The working practice has five steps:

1. Tag only the commit that the green run tested, never a later one.
2. Write an annotated tag, so the tag records who made it and when.
3. Push it to every remote and read it back from each one.
4. If the release is wrong, publish the next version with the fix, and say in its note what was wrong with the last one.
5. If a registry allows it, mark the bad version (yanked, deprecated), but never replace it.

In commands, for a project hosted on two remotes:

```bash
VER=2.0.11
SHA=$(git rev-parse origin/2.0.x)     # the commit the green run tested

git tag -a "$VER" "$SHA" -m "Webship-js $VER"
git push origin "$VER"
git push github "$VER"

# Read the tag back from both remotes; the two lines must match.
git ls-remote origin "refs/tags/$VER^{}"
git ls-remote github "refs/tags/$VER^{}"
```

For the distribution, the verification goes on after the tag. packages.drupal.org can be up to an hour behind it. For Packagist, I read the p2 metadata (`repo.packagist.org/p2/<pkg>.json`) rather than the CDN. For npm, I wait until `npm view <pkg>@<ver> version` answers before releasing anything that depends on it. A release is published when the registry serves it, not when I pushed it.

## Webship among the big projects

The table places the practice described in this chapter beside four projects with long records. Each row comes from the sources in Further reading.

| Project | Scheme | Ladder | Tag | Release of record |
|---|---|---|---|---|
| Rust | 1.N, 6-week trains | nightly, beta | per version | blog + `RELEASES.md` |
| Linux | mainline, stable, LTS | weekly -rc | tagged by Linus | release mail |
| PostgreSQL | `MAJOR.MINOR` | beta, RC | per version | release notes page |
| curl | `X.Y.Z` | 8-week windows | signed `curl-8_24_0` | `RELEASE-NOTES` |
| Webship | SemVer, bare or `v` | dev, alpha, beta, rc | annotated | node or GitHub release |

The scale is very different. The forms are not. Each project names one version, ties it to one tagged commit, publishes notes in a fixed place, and climbs some kind of ladder first. That common shape is what this book calls the art of releasing.

## Chapter Summary

- A release makes something available for use and promises four things: this exact thing, working as described, for these people, for this long.
- Release, deployment and change are different. ITIL 4 separates release management from deployment management and change enablement; feature flags let code deploy without being released.
- Every release has six parts: version, tag, artefacts, notes, support statement and announcement.
- SemVer says how big a change is; CalVer says when it was made; dated API versions say which contract you call. Projects that do not follow SemVer, such as WordPress and TypeScript, say so, and that helps.
- The ladder runs `-dev`, alpha, beta, rc, stable. Each rung says what it is not, and pre-releases are sorted by version, never by text.
- A released tag never moves. A wrong release is fixed by the next version, and the bad one stays in the record.
- The case study, webship-js 2.0.11, went from the first finding to npm in about three hours and forty minutes, with the notes written in the release issue before the tag.

## Further reading

- webship-js 2.0.11: the release walked in the case study. https://github.com/webship/webship-js/releases/tag/2.0.11
- ITIL 4 release management: the practice and its purpose. https://www.oreilly.com/library/view/itil-4-create/9781787783393/xhtml/Chap10.html
- AXELOS: release management is different to change enablement. https://axelos.com/resource-hub/blog/release-management-its-different-to-change-enablement
- AWS: change enablement in ITIL 4. https://docs.aws.amazon.com/wellarchitected/latest/change-enablement-in-the-cloud/change-enablement-in-itil4.html
- Google SRE book: release engineering. https://sre.google/sre-book/release-engineering/
- Google SRE book: reliable product launches. https://sre.google/sre-book/reliable-product-launches/
- Martin Fowler: feature toggles. https://martinfowler.com/articles/feature-toggles.html
- Spotify community thread on release notes. https://community.spotify.com/forum/en/discussion/comment/3001451#Comment_3001451
- Apple: phased release of a version update. https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases
- Google Play: staged rollouts. https://support.google.com/googleplay/android-developer/answer/6346149
- Semantic Versioning 2.0.0. https://semver.org/
- Calendar Versioning. https://calver.org/
- Conventional Commits 1.0.0. https://www.conventionalcommits.org/en/v1.0.0/
- Drupal: the format of the Git commit message. https://www.drupal.org/node/3586390
- Drupal: release naming conventions. https://www.drupal.org/node/1015226
- Drupal: release process overview. https://www.drupal.org/about/core/policies/core-release-cycles/release-process-overview
- Drupal 11.4.0 release node. https://www.drupal.org/project/drupal/releases/11.4.0
- Drupal security advisory policy. https://www.drupal.org/security-advisory-policy
- React versioning policy. https://react.dev/community/versioning-policy
- Vue release policy. https://vuejs.org/about/releases
- WordPress version numbering. https://make.wordpress.org/core/handbook/about/release-cycle/version-numbering/
- TypeScript issue #14116 on semantic versioning. https://github.com/microsoft/TypeScript/issues/14116
- TypeScript release process. https://github.com/microsoft/TypeScript/wiki/TypeScript's-Release-Process
- Stripe API versioning. https://docs.stripe.com/api/versioning
- GitHub REST API versions. https://docs.github.com/en/rest/about-the-rest-api/api-versions
- Shopify API versioning. https://shopify.dev/docs/api/usage/versioning
- MySQL release model. https://dev.mysql.com/doc/refman/26.10/en/mysql-releases.html
- PHP release process. https://github.com/php/policies/blob/main/release-process.rst
- PEP 602: Python's annual release cycle. https://peps.python.org/pep-0602/
- FreeBSD release engineering. https://docs.freebsd.org/en/articles/freebsd-releng/
- Apple beta software. https://developer.apple.com/support/beta-software/
- Keep a Changelog 1.1.0. https://keepachangelog.com/en/1.1.0/
- curl release procedure. https://github.com/curl/curl/blob/master/docs/RELEASE-PROCEDURE.md
- Apache Software Foundation release policy. https://www.apache.org/legal/release-policy.html
- npm provenance statements. https://docs.npmjs.com/generating-provenance-statements
- Ruby 4.0.0 release post. https://www.ruby-lang.org/en/news/2025/12/25/ruby-4-0-0-released/
- Python 3.15.0 announcement. https://discuss.python.org/t/python-3-15-0-final-is-here/109415
- Rust 1.100.0 announcement. https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/
- Rust RELEASES.md. https://github.com/rust-lang/rust/blob/main/RELEASES.md
- Linux 6.18 release mail. https://lkml.iu.edu/2511.3/03963.html
- Linux kernel development process. https://www.kernel.org/doc/html/latest/process/2.Process.html
- PostgreSQL versioning policy. https://www.postgresql.org/support/versioning/
- curl changes. https://curl.se/changes.html
- OpenJDK Developers' Guide. https://openjdk.org/guide/
