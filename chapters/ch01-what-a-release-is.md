# Chapter 1: What a Release Is

---

On Tuesday morning the ShopDemo branch is green. Jane Doe could still reword a commit, revert a change or hold a fix back for a week. At noon she tags 2.4.0 and publishes the package. By evening, sites have installed it, and a plugin author has started to build on the new hook. Nothing about the code changed at noon. What changed is who depends on it.

A release is that moment: a piece of work stops belonging to its maintainer and becomes somebody else's. The rest of this book follows from it.

This chapter defines the word. It separates a release from a deployment and from a change, names the parts of a release, and compares version schemes. It ends with two rules for every release line: the release ladder and the immutable tag.

---

## One release, start to finish

A short real example shows the shape. The webship-js 2.0.11 release began as a testing round on 2026-11-16. Each finding became an issue, and each issue got its own pull request. A release issue (#392) carried the full note before any tag existed. A release pull request (#393) changed one line, the version in `package.json`. The CI run on the merge commit went green at 17:05:02. The annotated tag followed six seconds later on that commit, then the GitHub release, then the npm package.

From the release issue to the package took under thirty minutes. By then nothing was left to decide. The later chapters take each of these steps in turn.

## A release is a promise

Behind the mechanics is a promise in four parts:

- **This exact thing.** The version names one set of files, and it will always name the same set.
- **Works as described.** The notes say what changed, and the evidence says it was tested.
- **For these people.** The notes say who should take it and who should wait.
- **For this long.** The support statement says when the promise ends.

The version and the tag make the first part true (this chapter). The notes and the tests make the second part believable (Chapters 6 and 11). The reader-first note makes the third part explicit (Chapter 2). The calendar and the support window make the fourth part dependable (Chapter 3).

The promise is what makes a release different from a merge. A merge tells the team the branch moved. A release tells everyone else they may now rely on it.

## Release, deployment and change

People often use these three words as if they meant the same thing. Keeping them apart makes later decisions easier.

A **change** is something the team may do, at some risk. ITIL 4, the IT service management framework, gives it its own practice, change enablement, which assesses risk and authorises changes.

A **deployment** moves components into an environment. A server can run new code that no user can reach yet.

A **release** makes new and changed features available for use. ITIL 4 treats release management as a practice of its own, separate from both.

| Word | Question it answers | Example |
|---|---|---|
| Change | May we do this, and at what risk? | Ubuntu's SRU template, "Where problems could occur" |
| Deployment | Is it running there? | AWS one-box, then waves by region |
| Release | Can people use it now? | `npm install example-tool@2.0.11` |

Feature flags show why the split matters. Google's site reliability engineering (SRE) book describes flag frameworks that roll out many changes in parallel and can revert each one independently. With a flag, code can be deployed without being released. Martin Fowler adds the cost: "Savvy teams view their Feature Toggles as inventory which comes with a carrying cost."

Continuous rollout also makes one note per version harder to write. Some products stop writing notes for that reason. The reader still needs to know what changed. The better answer is to describe the rollout, not to stop writing.

Mobile stores show the opposite limit. Apple's phased release and Google Play's staged rollout can both be paused. Neither takes the app back from people who already have it. The release, not the deployment, is the point of no return.

For a package, the three come close together. A Composer, npm or PyPI package has no servers of the maintainer's to deploy to. The deployment happens on each user's machine, at a time they choose. So the note and the support statement carry the weight. They are the only part of the release through which the maintainer still speaks to the user.

## The parts of a release

Every release, from a Linux kernel to an app-store update, has the same six parts. Some projects make a part thin. None leaves one out without the reader noticing.

| Part | What it answers | Examples |
|---|---|---|
| Version | Which one? | `2.0.11`, `11.0.5`, `2026-11-18.endive` |
| Tag | Which exact source? | annotated `2.0.11`, signed `curl-8_24_0` |
| Artefacts | What do I install? | npm package, tarball with checksums |
| Notes | What changed, for whom? | release node, `RELEASES.md`, KB article |
| Support statement | Until when? | "security support until June 2027" |
| Announcement | Who hears about it? | blog post, mailing list, release page |

The **version** is the name of the promise. It must be unique, it must sort, and it should say something about the size of the change.

The **tag** ties the version to one commit. An annotated tag also records who tagged it and when. curl goes a step further and signs its tags.

The **artefacts** are what people install. A drupal.org release offers downloads with checksums. curl builds its tarballs reproducibly and signs them. The Apache Software Foundation counts a release vote only after each voter has downloaded, verified, built and tested the source. npm can attach provenance to a package (`npm publish --provenance`).

The **notes** say what changed and what to do about it. Chapter 2 is about their reader, and Chapter 6 about writing them.

The **support statement** says how long the promise lasts. Drupal prints it on the release itself: "Drupal 11.4.x will receive security support until June 2027." Chapter 3 is about this part.

The **announcement** carries the release to people who do not watch the repository. Rust publishes a blog post signed by its release team. Linus Torvalds announces each kernel in a mail to the kernel list.

## Version schemes

A version number is a small message. Each scheme decides what that message says.

### Semantic Versioning

Semantic Versioning 2.0.0 (SemVer) uses `MAJOR.MINOR.PATCH`: incompatible API changes, backward-compatible features, backward-compatible fixes. "Major version zero (0.y.z) is for initial development. Anything MAY change at any time." A pre-release adds a hyphen and dot-separated identifiers, such as `1.0.0-alpha.1`, and ranks below the release.

Conventional Commits maps commit types onto it: `fix` to a patch, `feat` to a minor, and any `BREAKING CHANGE` to a major. Chapter 16 covers commit messages.

Most package managers read SemVer constraints. The same intent, "any 2.0 release from 2.0.11 on", looks like this in three ecosystems:

```json
{ "require": { "acme/shopdemo": "~2.0.11" } }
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

Real projects add their own nuance. React promises that "if your app has no warnings on the latest release, it will be compatible with the next major release." Vue documents that TypeScript definition changes may land in minor releases.

### Calendar Versioning

Calendar Versioning (CalVer) puts the date in the number. Ubuntu uses `YY.0M`, JetBrains `YYYY.MINOR`, Home Assistant `YYYY.M.MICRO`. It fits large, fast-moving projects and support schedules. It does not say whether a change breaks anything, so it needs a changelog and a deprecation policy beside it.

### Changing scheme has a cost

Drupal contrib projects show what a switch costs. Legacy releases were numbered `8.x-1.x`, with the core major first. drupal.org treats `8.x-1.0` as `1.0.0`, so the two schemes share one version space. A project that moves to semantic versions must bump its major: after `8.x-3.5`, the next stable is `4.0.0`. A large Drupal distribution made this move, and it also ended an older habit of two-digit patch numbers (`8.4.01`), which sort correctly in a table and read oddly everywhere else.

### Declared exceptions

Some well-known projects say plainly that they do not follow SemVer. Saying so helps the reader.

WordPress: "WordPress version numbers have three parts, and the first two define a major release ... 4.0 is no bigger than 3.9 or 4.1."

TypeScript, in issue #14116: "TypeScript never claimed to follow semantic versioning". A team member added: "If we followed semver rules exactly, literally every single release would be a major version bump." The advice that follows is to pin `major.minor`.

### Dated API versions

Some products version an interface rather than a package. Stripe pins each account to an API version, which a request can override with a header. A name such as `2026-11-18.endive` is a date plus a botanical name. GitHub's REST API uses date-named versions in the `X-GitHub-Api-Version` header, supported for 24 months after a newer one is released. Shopify releases a new API version every three months, each supported for at least 12 months.

### Choosing

| Scheme | Says | Fits | Examples |
|---|---|---|---|
| SemVer | how big the change is | libraries, tools, packages | React, Drupal core, Cargo crates |
| CalVer | when it was made | distributions, apps, IDEs | Ubuntu, JetBrains, pip |
| Declared custom | its own rule, written down | languages, platforms | WordPress, TypeScript |
| Dated API | which contract you call | hosted APIs | Stripe, GitHub, Shopify |

Whatever the scheme, write it down. A project that says "we follow SemVer" or "we do not" has already answered the reader's first question.

### The tag prefix

Whether a tag reads `2.0.11` or `v2.0.11` is a small decision. Write it down anyway, and follow the registry that reads it. Drupal projects use bare tags. Many npm and Go projects use a `v` prefix, and Go modules require it. Mixing the two in one project makes every script that looks for "the latest tag" harder to write.

## The release ladder

A release ladder is the set of steps a version climbs before it is called stable. The names are nearly universal. The rungs differ.

| Rung | Promise | Who may use it |
|---|---|---|
| `-dev` | the branch exists and moves | contributors |
| alpha | features are arriving; anything may change | early testers |
| beta | features are frozen; fixes only | testers, packagers |
| rc | we intend to ship exactly this | everyone willing to check |
| stable | supported as stated | everyone |

Projects write their rungs down. Drupal core gives each of alpha, beta and RC about two weeks before a minor release. PHP says of its release candidates: "There MUST NOT be any API and ABI changes in subsequent RCs." Python freezes features at beta 1 (PEP 602). TypeScript says: "We strive not to make breaking changes after the Beta release."

The ladder is as long as the work needs. A new major of a large distribution may climb through several alphas and betas over months. A tool whose work is already proven may go from alpha to stable in one day. Even then, each rung should be a published version that people can install and test before the next.

### Each rung says what it is not

A pre-release must say what it is not. Keep the warning short and plain. One distribution's first alpha of a new major opened like this:

```markdown
### Only for testing!. Do not use in production or live sites yet!.

### No Update/Upgrade path at this time yet!. An update path will be
managed when the stable 10.0.0 goes out!.
```

The message was right. The words can be tighter:

```markdown
### For testing only. Do not use on a live site.

### There is no update path from this release. It starts with 10.0.0.
```

Drupal's security policy draws the same line from the other side: alpha, beta and RC releases are not covered by security advisories. Chapter 3 returns to these stability statements.

### Sort pre-releases by version, not by text

Never sort pre-release tags as text. Text order puts `beta10` before `beta2`. A script that picks "the latest tag" with a plain `sort` will one day pick the wrong one:

```bash
# Wrong: text order puts 11.0.0-beta10 before 11.0.0-beta2
git tag --list '11.0.0-beta*' | sort | tail -n 1

# Right: version order
git tag --list '11.0.0-beta*' --sort=version:refname | tail -n 1
```

## Tag only once

**A released tag never moves.** If a release is wrong, the fix is a new release.

The rule is older than any registry. SemVer says a released version is never modified. Keep a Changelog keeps a bad version in the record and marks it: `## [0.0.5] - 2014-12-13 [YANKED]`. A moved tag breaks both promises. Two people who installed "2.0.11" now hold different code, and the note describes only one of them. Packagist also rejects moved tags.

The working practice has five steps:

1. Tag only the commit that the green run tested, never a later one.
2. Write an annotated tag, so it records who made it and when.
3. Push it to every remote and read it back from each one.
4. If the release is wrong, publish the next version with the fix, and say in its note what was wrong with the last one.
5. If a registry allows it, mark the bad version (yanked, deprecated), but never replace it.

In commands, for a project hosted on two remotes:

```bash
VER=2.4.0
SHA=$(git rev-parse origin/2.4.x)     # the commit the green run tested

git tag -a "$VER" "$SHA" -m "ShopDemo $VER"
git push origin "$VER"
git push mirror "$VER"

# Read the tag back from both remotes; the two lines must match.
git ls-remote origin "refs/tags/$VER^{}"
git ls-remote mirror "refs/tags/$VER^{}"
```

Verification goes on after the tag. A registry can lag behind it. For Packagist, read the p2 metadata (`repo.packagist.org/p2/<pkg>.json`) rather than the CDN. For npm, wait until `npm view <pkg>@<ver> version` answers before releasing anything that depends on it. A release is published when the registry serves it, not when the tag was pushed.

## The same shape everywhere

Projects with long records differ in scale, not in form.

| Project | Scheme | Ladder | Tag | Release of record |
|---|---|---|---|---|
| Rust | 1.N, 6-week trains | nightly, beta | per version | blog + `RELEASES.md` |
| Linux | mainline, stable, LTS | weekly -rc | tagged by Linus | release mail |
| PostgreSQL | `MAJOR.MINOR` | beta, RC | per version | release notes page |
| curl | `X.Y.Z` | 8-week windows | signed `curl-8_24_0` | `RELEASE-NOTES` |

Each one names one version, ties it to one tagged commit, publishes notes in a fixed place, and climbs a ladder first. This book calls that common shape the art of releasing.

## What to take away

- A release promises four things: this exact thing, working as described, for these people, for this long.
- Release, deployment and change are different; a feature flag lets code deploy without being released.
- Every release has six parts: version, tag, artefacts, notes, support statement and announcement.
- Pick a version scheme and write it down, even when the rule is "we do not follow SemVer".
- Each rung of the ladder says what it is not, and pre-releases sort by version, never by text.
- A released tag never moves; a wrong release is fixed by the next version.

## Further reading

- Semantic Versioning 2.0.0. https://semver.org/
- Calendar Versioning. https://calver.org/
- Google SRE book: release engineering. https://sre.google/sre-book/release-engineering/
- Martin Fowler: feature toggles. https://martinfowler.com/articles/feature-toggles.html
- Keep a Changelog 1.1.0. https://keepachangelog.com/en/1.1.0/
- curl release procedure. https://github.com/curl/curl/blob/master/docs/RELEASE-PROCEDURE.md
