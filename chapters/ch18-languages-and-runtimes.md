# Chapter 18: Languages and Runtimes

---

Part IV leaves my own practice and looks at how the rest of the world releases. It is a survey of patterns, not an encyclopedia. For each ecosystem I ask the same five questions: how it releases (cadence, version scheme, pre-releases, support, freezes, who signs off), where its release notes live and which headings they keep, how it credits people, how its commits and issues are written, and where its security fixes are announced.

Languages and runtimes come first because they carry the heaviest promises. A language release reaches every program written in it. The projects in this chapter have had decades to learn what that weight demands, and most of what I do on a smaller scale has a clearer, older form somewhere among them. All facts were read from the projects' own pages on 2026-12-09; anything tied to a 2026 date is marked as such, because it may have changed by the time you read it.

---

## Case study: a weekly train beside a six-week train

The same parts appear in every release, whatever its size. To show that, here is one webship-js release set beside one Rust release, step by step. Since 2026-12-07 webship-js and the Workspace core release once a week; 2.0.20 came just before that rule, and its shape is the shape the weekly train keeps.

| Step | webship-js 2.0.20 | Rust 1.100.0 |
|---|---|---|
| The change | Issue #667 opened 2026-11-27 23:38 UTC | Features land on nightly behind flags |
| The fix | PR #668, merged 00:12 UTC | Stabilised PR labelled `relnotes` |
| The plan | Issue #669 "Release Webship-js 2.0.20" | Release week opens on the Friday |
| Version bump | PR #670, `package.json` only | Friday PR bumps `src/version` |
| Soak | CI: unit suite and the pack check | Six weeks on the beta channel |
| Notes source | Issue and PR numbers, written by hand | Tracking issues, `relnotes` tool |
| Publish | GitHub release 00:57 UTC, then npm | Thursday, 75 to 90 minutes |
| Credit | Issue and PR numbers in each line | Thanks page, 447 names |

I opened issue #667 because a step failed on a real page: a form kept closed dialogs in its markup, each with a copy of the same field under the same label, and `I fill in "Friendly Name" with "Shop"` refused to act. The pull request, #668, was titled `Issue #667: Fill the one visible field when a label names several, as on a page with hidden dialogs`. Its body stated the rule in three cases (one visible, two or more visible, none visible), listed every step it touched and every step it left alone.

Then came the plan issue, #669. Its Problem/Motivation said what had merged since 2.0.19 and not been released. Its "Steps to reproduce" was one line: `npm view webship-js version` answers 2.0.19. The release pull request, #670, changed `package.json` and nothing else. Its body ended with the fifteen Checkpoints; the two review lines stayed unticked, because they belong to a human (see Chapter 15, Checkpoints). The `AI-Generated: Yes` line sat in the pull request, not in the release note.

The GitHub release went out 79 minutes after the first issue was opened. Its body has the four parts every Workspace and webship-js note keeps: "What changed since 2.0.19" in bold one-sentence outcomes, "Upgrading from 2.0.19" (here: "Nothing to do."), then "Changed" and "Added" with `(#667, #668)` pairs on each line.

Rust 1.100.0 shipped on 2026-11-12. Its notes were drafted over weeks in auto-filed tracking issues, one per labelled pull request, then generated into `RELEASES.md` and reviewed. On release day, the release itself takes the release team 75 to 90 minutes, and only authorised members can run it. The blog post closes with a link to a page that names all 447 contributors.

The scale differs by orders of magnitude. The parts do not: a change tied to an issue, a plan, a version bump that does nothing else, a gate, notes with a fixed shape, a publish step, and credit. By 2026-12-08, 28 more pull requests had merged into `2.0.x` since 2.0.20, each loading one more step pack into the pack check; they wait for the first weekly train, as Rust's stabilisations wait for theirs.

## What to look for in each ecosystem

Each section below answers the five questions in the same order:

1. **Release method:** cadence, version scheme, pre-releases, support and long-term support (LTS), freezes, and who signs off.
2. **Release-note standard:** where the notes live, their fixed headings, and one short verbatim example.
3. **Credit:** how contributors are named.
4. **Commit and issue conventions:** the subject format and how issues are referenced.
5. **Security channel:** where reports go and where advisories appear.

A freeze is a date after which a class of change (features, strings, API) may no longer merge into the release. A train is a release model where the date is fixed and the scope is not: what is ready rides, what is not waits for the next one.

## PHP

**Method.** PHP releases a new minor every year, in late November. The process is a policy document, `release-process.rst`, in the php/policies repository. The cycle "starts the first Tuesday of July of each year, and nominally runs for 20 weeks": three alphas, three betas (beta 1 is feature freeze), at least four release candidates, then general availability (GA). "There MUST NOT be any API and ABI changes in subsequent RCs." Each branch is "fully supported for two years from its initial stable release", then gets two more years of security fixes. As of December 2026, PHP 8.6 was released on 19 November 2026 and is supported until 31 December 2030.

Each version has "two hands-on release managers and one hands-off release manager", and the hands-off one "MUST be a veteran release manager". Volunteers are elected by Single Transferable Vote. New features need an RFC with at least 14 days of discussion and a vote of at least 14 days that needs a two-thirds majority.

**Notes.** PHP writes three layers. The announcement page for each minor shows each headline feature as code: a "PHP 8.5 and older" block next to a "PHP 8.6" block. Below that sits the ChangeLog, generated from the `NEWS` file that developers edit in the same commit as the fix:

```text
### Version 8.6.0
**19 Nov 2026**
*   Core:
    *   Fixed unmapping of an unrelated range when the aligned chunk
        mmap fails (Marti2203).
```

User-facing changes go in `UPGRADING`, API and ABI breaks in `UPGRADING.INTERNALS`.

**Credit.** The name in parentheses at the end of each `NEWS` line. Co-authors may be credited with a `Co-authored-by` tag.

**Commits.** A subject of at most 79 characters that makes sense without the diff, and the bug ID: `Fixed GH-14009: Fix prototype for trait method.`

**Security.** "Each security flaw must have a CVE id before the final release." Advisories are GitHub Security Advisories on php-src, cross-linked from the ChangeLog.

## Python

**Method.** PEP 602 sets the rhythm: "feature versions are released predictably every twelve months, in October every year." Each version spends about 17 months in development, ending with four betas (feature freeze at beta 1) and two months of release candidates. Support is five years: two of bugfix releases "approximately every other month", then three of source-only security fixes. Every release has its own schedule PEP and one named release manager. As of December 2026, 3.15 (PEP 790) was released on 9 October 2026, and 3.16 (PEP 826) is scheduled for 6 October 2027.

**Notes.** "What's New in Python 3.15" is an edited essay with a named editor. It opens with the release highlights and ends with "Porting to Python 3.15", the upgrade guide. Every entry credits and links:

```text
Changed the suggest_on_error parameter of argparse.ArgumentParser
to default to True. This enables suggestions for mistyped arguments
by default. (Contributed by Jakob Schluse in gh-140450.)
```

The changelog is assembled from one file per change in `Misc/NEWS.d/next/<section>/`, managed with the `blurb` tool. "A good NEWS entry is one or two sentences long." It starts "with a verb in the imperative mood", and may end "Patch by Jane Doe."

**Credit.** "(Contributed by ... in gh-NNNNN.)" on What's New entries, "Patch by" in `NEWS`, `Co-authored-by` trailers, and `Misc/ACKS`, the oldest thank-you file in this survey. Its header promises to "thank everybody who contributed in any way, with code, hints, bug reports, ideas, moral support, endorsement, or even complaints". The release announcement is signed by the release team in person.

**Commits.** Pull request titles carry `gh-NNNNN:`. The repository accepts only squashes, so the commit is the title plus the PR number: `gh-163101: Reject NaN deadlines in asyncio.timeout (#163113)`.

**Security.** Private reports to the Python Security Response Team; advisories to the security-announce list and an OSV advisory database. Security fixes have their own `Security/` section in `NEWS`.

## Java and OpenJDK

**Method.** In 2017 Mark Reinhold proposed a feature release every six months: "fast enough to minimize the pain of waiting for the next train, yet slow enough that we can still deliver each release at a high level of quality." The rule that makes it work: "If a feature misses the current train then that's unfortunate but it's not the end of the world, since the next train will already be waiting."

JEP 3 defines the process. The main line "is always open for new work". Every June and December it is forked into a stabilisation repository that passes through Rampdown Phase One, Rampdown Phase Two and the Release-Candidate phase. "The overall feature set is frozen at RDP 1." Each phase narrows the bugs that may be fixed by priority. JDK 27 reached GA on 2026-09-15. LTS is a vendor promise layered on top: Oracle names 8, 11, 17, 21 and 25 as LTS, with Java 29 planned for September 2027.

**Notes.** Release notes are written inside the bug tracker (JBS) as a sub-task of the issue. "Writing the release note is the responsibility of the engineer who owns the issue. The release note should be generated before the fix is reviewed". The Summary is "a one sentence synopsis" that should "succinctly describe what has actually changed, not be the original bug title". Notes are reviewed for grammar because "the release notes are often copied verbatim (including typos)". An update release even names a date after which it should not be used: "It is not recommended that this version (27.0.1.1) be used after the next critical patch update scheduled for 2027-01-19."

**Credit and commits.** The subject is the bug ID and the bug's exact title; trailers name reviewers for good:

```text
8338697: Data race on java.util.Formatter.DFS

Reviewed-by: naoto, liach
```

Backouts reuse the form: `8280996: [BACKOUT] Make the JDK mine`. Roles are public in the OpenJDK Census.

**Security.** The OpenJDK Vulnerability Group publishes advisories aligned with Oracle's quarterly Critical Patch Updates.

## Rust

**Method.** "Rust development operates on a train schedule." Nightly builds come from the main branch; every six weeks the beta branch forks; "Six weeks after the first beta was created, it's time for a stable release!" Features ride only when stabilised. Release day is a Thursday. Breaking changes are opt-in through editions. Major features go through an RFC with a final comment period of "ten calendar days, so that it is open for at least 5 business days". There is no LTS.

**Notes.** The release-note process is the clearest I know of notes written with the change. Triagebot labels pull requests `relnotes`; each gets a tracking issue, "Tracking issue for release notes of #xxxx", where the text is drafted; a tool generates `RELEASES.md`; and "The source of truth is the issue, not the local output of the tool." The headings are fixed: Compatibility Notes, Library, Stabilized APIs, Const Stabilized APIs, Rustdoc, Language, Compiler, Platform Support, Internal Changes, Other. **Compatibility Notes** is the breaking-change section, and it never changes its name.

```markdown
Version 1.100.0 (2026-11-12)
==========================

Language
--------
- [Stabilize never type](https://github.com/rust-lang/rust/pull/155499)
```

The blog post follows a template unchanged for years: what Rust is, how to update (`rustup update stable`), an invitation to test beta and nightly, the highlights with code, then "Contributors to 1.100.0".

**Credit.** thanks.rust-lang.org lists every contributor of every release: 447 individuals for 1.100.0.

**Security.** Reports to security@rust-lang.org, acknowledged within 24 hours. Toolchain advisories on the Rust blog; crate advisories in the community RustSec database.

## Go

**Method.** A release every six months, in February and August. Each cycle is about four months of development and a three-month freeze, in which only bug fixes, test-only changes and doc updates are accepted. A freeze exception is requested as an issue with "[freeze exception]" in the title and must be approved by the Go Release Team. "Each major Go release is supported until there are two newer major releases." As of December 2026, go1.27.0 was released on 2026-08-19.

**Notes.** Three layers: prose notes at go.dev/doc/go1.NN that open by restating the compatibility promise, a highlights blog post, and the Release History page, where each minor release gets one sentence that separates security fixes from bug fixes:

```text
go1.27.5 (released 2026-12-08) includes security fixes to the
encoding/json, encoding/json/v2, mime, mime/multipart, and net/http
packages, as well as bug fixes to cgo, the go command, the compiler, ...
```

Go publishes no GitHub releases.

**Credit.** No individual names in the notes. The blog post thanks "everyone who contributed to this release by writing code, filing bugs, trying out experimental additions, and testing release candidates."

**Commits.** The subject is prefixed by the package and completes the sentence "This change modifies Go to ___": `math: improve Sin, Cos and Tan precision for very large arguments`. `Fixes #12345` closes an issue; `Updates #12345` links it.

**Security.** Every issue gets a CVE, but Go assigns no severity labels and no CVSS scores: "we fundamentally disagree with the applicability of the scoring system to Go". Private fixes ship in the next minor release, with a pre-announcement on golang-announce three to seven days ahead.

## Node.js

**Method.** Node.js changed its schedule in 2026. Up to and including Node 26, a major came every six months and only even majors became LTS. From Node 27 onward, a new line branches once a year in October and spends six months in Alpha; 27.0.0 comes in April and starts the Current phase; the line moves to LTS in October and stays there 30 months, with no Maintenance phase. The announcement gives the reasons: "Odd-numbered releases see minimal adoption," and "Managing security releases across four or five active release lines has become difficult to sustain." Releases are cut by a Releasers team approved by the Technical Steering Committee.

**Notes.** Each release is a GitHub release and a blog post with the same text, generated by `changelog-maker --group --format=markdown`. The title names the releaser: `2026-11-30, Version 24.23.0 'Krypton' (LTS), @aduh95`. Two headings: Notable Changes (from commits labelled `notable-change` or `semver-minor`) and Commits:

```text
* [aefc7f00e3] - **(SEMVER-MINOR)** **buffer**: add Buffer.stringLength()
  (Matteo Collina) #66064
```

**Credit.** The author's full name on every line.

**Commits.** `subsystem: imperative message`, preferably 50 characters or fewer, never more than 72. `Signed-off-by` (the Developer Certificate of Origin, DCO) is required; the landing tool adds `PR-URL:` and `Reviewed-By:`. A recent commit on main also carries an `Assisted-by:` trailer naming the AI model.

**Security.** Reports through HackerOne; advisories on the Node.js blog as "Security Releases" posts, each fix with its CVE and severity.

## C and C++: WG21 and WG14

**Method.** The languages are ISO standards. WG21 (C++) and WG14 (C) are working groups of ISO/IEC JTC1/SC22. C++ ships on a three-year train: C++11, 14, 17, 20, 23, then 26. Every change is a numbered public paper (`PnnnnRn`, with `R` rising on each revision). Papers move through the study groups, then Evolution, then Wording, then a plenary vote into the Working Draft. At the end of a cycle the Committee Draft goes to the national bodies for comments, then to the DIS (Draft International Standard) ballot and ISO publication. Inside WG21, the experts vote; formally, the national bodies sign off.

**C++26, as of December 2026.** Technical work finished at the March 2026 meeting; Herb Sutter titled his trip report "C++26 is done!". At the November 2026 meeting, the DIS ballot had not passed unanimously, which such ballots always had before. The committee answered the extra comments, and a second DIS ballot is expected. On 2026-12-09 ISO had not yet published C++26. On the C side, C23 was published as ISO/IEC 9899:2024, and WG14 is working on "C2y".

**Notes.** The committee writes no release notes. Its record is the papers, the Editors' Report that lists every motion applied to the draft, the trip reports, and the git history of the public LaTeX source of the draft, which is the most detailed changelog of the standard.

**Credit.** Paper author lists. ISO itself credits only the committee.

The lesson is twofold. The papers system is a model for "every change is a numbered, versioned, public document". And the DIS ballot shows that a release can stall after the engineers are done, on governance rather than technical grounds.

## GCC and LLVM

**GCC method.** Trunk moves through stages: Stage 1 ("changes of any nature may be made", at least four months), Stage 3 (bug fixes only), Stage 4 (regression fixes and docs only). The release branch is cut when "no P1 regressions are present on the trunk". One major a year in late April or May (GCC 16.1 on 2026-04-30), with point releases on several branches. The first release of series N is N.1. The release criteria grade platforms: for primary platforms, the DejaGNU testsuite must show "no regressions" against the previous release. The release managers sign off.

**GCC notes.** A hand-written `gcc-N/changes.html` that opens with **Caveats**, the incompatible changes, followed by a companion `porting_to.html`:

```text
Caveats
* The so-called "json" format for -fdiagnostics-format= has been
  removed in this release. Users seeking machine-readable diagnostics
  from GCC should use SARIF.
```

Authors are named in the GNU ChangeLog entries, not on the changes page. `SECURITY.txt` defines what counts as a security bug in a compiler.

**LLVM method.** "LLVM is released on a time-based schedule, with major releases roughly every 6 months." The branch is cut on the second Tuesday of January or July; rc1 three days later, final about six weeks later, then bug-fix releases "every two weeks until X.1.5 or X.1.6". "Releases should be tagged on Tuesdays", and tags are signed. `X.0.0` is never released. As of December 2026 the latest was `llvmorg-23.1.7` (2026-12-02).

**LLVM notes.** `ReleaseNotes.rst` lives in the tree, one per subproject, and contributors edit it in the same pull request as the change. The headings are fixed ("Changes to the LLVM IR", "Changes to the AArch64 Backend"). The notes name no people. Security reports go to the LLVM Security Response Group, which publishes Transparency Reports.

## CMake and Meson: release-note fragments

CMake releases a feature version roughly every four months, with release candidates and patch releases. Its notes use **fragments**: any merge request that adds a feature or changes behaviour must add a file `Help/release/dev/<topic>.rst`. At release time the maintainer merges the fragments into `Help/release/X.Y.rst`, grouped by New Features, Deprecated and Removed Features, and Other Changes. "CMake has no formal governance body", and a maintainer merges with the command `Do: merge`. The release announcement names contributors from `git shortlog`.

Meson works the same way. "trunk should (in theory) be always good enough for release"; feature releases come every three to four months, and each change adds a snippet to `docs/markdown/snippets/`, merged into `Release-notes-for-X.Y.Z.md` at release time.

A fragment is the smallest way to write the note with the change:

```text
Help/release/dev/shopdemo-export.rst

shopdemo-export
---------------

* The ``shopdemo_export()`` command gained a ``FORMAT`` option.
```

## Ruby

**Method.** Every minor release since at least 2.5 came out on **25 December**. Previews come first: 4.1.0-preview2 was a GitHub pre-release on 2026-12-08. Each line has normal maintenance, then legacy maintenance (security plus selected bug fixes), then end of life; two lines receive patches in parallel (4.0.10 and 3.4.13, both 2026-11-18).

**Notes.** The Christmas news post is feature-led prose that ends with the diff statistics and a greeting: "Merry Christmas, a Happy New Year, and Happy Hacking with Ruby 4.0!" `NEWS.md` in the repository is "a list of user-visible feature changes since the 4.0.0 release, except for bug fixes", under fixed headings: Language changes, Core classes updates, Stdlib updates, Compatibility issues, and so on. Patch releases on GitHub put security first:

```text
This release fixes seven vulnerabilities.
* GHSA-34m4-m9fh-gqp5: Heap buffer overflow in case conversion of
  strings (#20005)
```

**Credit.** "by \<handle>" on patch-release lines; the 4.0.0 post gives aggregate statistics only.

**Commits.** A short subject, with `Fixes [Bug #1234]` or `Implements [Feature #3456]`.

**Security.** HackerOne or a private list; advisories on ruby-lang.org and as GHSA entries.

## .NET

**Method.** A major every **November**. Even versions are LTS (three years), odd versions STS: "supported for one year after a subsequent release", so two years in practice. As of December 2026, .NET 11 (STS) shipped on 2026-11-10 and ends support on 2028-11-14, the same day as .NET 10 (LTS). Seven previews and up to three release candidates precede GA; the release candidates are "go-live". Patches ship on Patch Tuesday, the second Tuesday of the month, "however there is no guarantee that there will be a .NET release on any given Patch Tuesday".

**Notes.** In the dotnet/core repository, per component (libraries, runtime, SDK, C#, ASP.NET Core), with machine-readable `changes.json`, `features.json` and `release.json`. Component notes open with "Breaking changes and migration". Monthly patch notes follow a template:

```text
.NET 10.0.15 release carries security and non-security fixes.
* CVE-2026-118741 | ASP.NET Core Elevation of Privilege Vulnerability
```

**Credit.** Preview notes end with "Community contributors", "Thank you contributors!", with linked handles. The GA blog gives an aggregate: ".NET 11 is the work of over 7,000 contributors."

**Security.** Private reports to MSRC; advisories as issues in dotnet/announcements and a `cve.md` per GA.

## Kotlin

**Method.** Since 2.0.0, three release types: language releases (2.x.0) every six months, tooling releases (2.x.20) three months later, and bug-fix releases (2.x.yz) with no fixed schedule. Beta and RC previews precede each. Kotlin 2.5.0 shipped on 2026-12-02. A Language Committee under the Kotlin Foundation approves incompatible changes to stable parts; features go through the KEEP process.

**Notes.** "What's new in Kotlin 2.5.0" opens: "The Kotlin 2.5.0 release is out and Kotlin/Wasm is Stable!", then sections per platform and "Breaking changes and deprecations". The GitHub changelog groups YouTrack issue IDs by subsystem:

```text
- KT-89267 K/Wasm: calling a (T) -> R lambda with an argument that
  isn't a T traps instead of throwing ClassCastException
```

**Credit.** None in the notes.

**Commits.** Capitalised imperative subject, 72-character lines; `^KT-NNN Fixed` in the body closes the issue.

**Security.** From 2.4.0, the JVM standard library has an 18-month support window per release line.

## Swift

**Method.** Roughly March and September (6.4.0 on 2026-09-15). A forum post opens each release: "Swift 6.5 Release Process" cut `release/6.5.x` on 2026-11-17 across about 30 repositories, said "All language and API changes for Swift 6.5 will go through the Swift Evolution process", and named the release managers. Release-branch pull requests need the target version in the title and a filled-in `release.md` form.

**Notes.** A narrative blog post per release citing Swift Evolution (SE) proposals, and a `CHANGELOG.md` keyed to SE numbers. The GitHub releases are nearly empty.

**Credit.** A generic thank-you. The contributing guide is explicit: "Do not add contributor names to the source code or documentation." Git attribution is the record.

**Commits.** A concise title, `[tag]` for one area: `[stdlib] Check string count during unsafe init (#94163)`.

**Security.** Reports through the GitHub Security tab; GitHub Security Advisories credit the reporter.

## TypeScript

**Method.** A release "around every 3 months", in three steps: Beta (x.y.0), RC (x.y.1), Stable (x.y.2). "We strive not to make breaking changes after the Beta release." Each release has an Iteration Plan issue with a dated table; 7.1 Beta was 2026-10-06 and RC 2026-12-01.

TypeScript is **not SemVer**, and says so. In issue #14116: "TypeScript never claimed to follow semantic versioning ... TypeScript, however, promises no breaking changes after a stable release", with the advice to pin `major.minor`. And: "If we followed semver rules exactly, literally every single release would be a major version bump."

**Notes.** The real release note is "Announcing TypeScript X.Y" on the Microsoft devblogs, published for Beta, RC and final. The GitHub releases are thin, and an issue opened on 2026-12-08 complains "GitHub Releases doesn't contain what's new ... Just a link to npm".

**Credit.** None in the 7.0 announcement.

**Commits.** Squash-merged titles with `(#NNNN)`. The typescript-go contributing guide requires disclosure of AI-authored pull requests and bans "bulk, agent-driven contributions".

**Security.** MSRC; crashes and hangs "are generally not considered vulnerabilities unless they result in arbitrary code execution".

## Deno and Bun

**Deno.** A stable minor "on a 12 week schedule", with four channels built into the binary: stable, lts, rc and canary (`deno upgrade lts`). The GitHub release and `Releases.md` hold a flat list of conventional-commit titles, with breaking changes marked inline:

```text
### 2.9.9 / 2026.12.07
- BREAKING(check): error on `export =` when targeting ES modules (#35868)
```

Minor releases get a long blog post with an "Acknowledgments" section naming community contributors. The pull request template asks for `type(scope): message` titles and warns: "PRs will be rejected if there is suspicion of undisclosed AI usage." Security reports go through GitHub private advisories.

**Bun.** No published cadence and no LTS; canary builds come from every commit to main (`bun upgrade --canary`). Every release ends with "Thanks to N contributors!". The blog post for 1.4.5 is factual: "This is a security release. It updates lsquic, c-ares, SQLite, llhttp and BoringSSL." It also shows a small risk of two channels: the GitHub release says 3 contributors, the blog says 4. Commits have no enforced format. Reports go to a security address, acknowledged within five days.

## Comparison: process

Where Webship sits among the languages, by method. The Webship row is my own practice (see Chapter 10, Ladders, Lines and Weekly Trains).

| Project | Cadence | Pre-releases | Support | Freeze or sign-off |
|---|---|---|---|---|
| PHP | Yearly, late Nov | 3 alpha, 3 beta, 4+ RC | 2 years + 2 security | Elected RMs; beta 1 freeze |
| Python | Yearly, October | Alphas, 4 betas, RCs | 2 years + 3 security | One RM; beta 1 freeze |
| OpenJDK | 6 months, Mar/Sep | EA, RDP1, RDP2, RC | Vendor LTS every 2 years | Feature set frozen at RDP 1 |
| Rust | 6 weeks, Thursday | Nightly, beta | None; editions | Release team |
| Go | 6 months, Feb/Aug | RC1 and on | Last two majors | 3-month freeze |
| Node.js 27+ | Yearly, Oct alpha | Alpha channel | 30 months LTS | TSC-approved releasers |
| C++ (WG21) | 3 years | Committee Draft, DIS | ISO standard | Plenary vote, ISO ballots |
| GCC | Yearly, Apr/May | N.0.1 pre-release | Several branches | No P1 regressions |
| LLVM | 6 months | rc1 to rc3 | X.1.N biweekly | Release manager |
| Ruby | Yearly, 25 Dec | Previews, RC | Normal, then legacy | Not documented |
| .NET | Yearly, November | 7 previews, RCs | LTS 3, STS 2 years | Microsoft |
| TypeScript | About 3 months | Beta, RC | None stated | No breaks after Beta |
| Webship cores | Weekly since 2026-12-07 | alpha, beta, rc | Up to 3 lines same day | Green pipeline, owner's go |

## Comparison: release notes and credit

| Project | Primary note | Breaking-change heading | Credit |
|---|---|---|---|
| PHP | Announcement, before/after code | UPGRADING, migration guide | Name on every NEWS line |
| Python | What's New, named editor | "Porting to Python 3.N" | "(Contributed by ...)", ACKS |
| OpenJDK | Notes in JBS sub-tasks | Note per change | `Reviewed-by:` trailers |
| Rust | Blog + RELEASES.md | Compatibility Notes | Thanks page per release |
| Go | go.dev/doc + blog | Compatibility statement | General thanks |
| Node.js | Generated changelog | SEMVER-MAJOR markers | Name on every line |
| GCC | changes.html | Caveats | ChangeLog authors |
| LLVM | In-tree ReleaseNotes.rst | Per-area sections | Git only |
| .NET | devblogs, per-component md | Breaking changes and migration | Community contributors |
| Swift | Blog post | Not fixed | Git only, by policy |
| Webship cores | GitHub release + webship.co page | "Upgrading from ..." | Issue and PR numbers |

My GitHub notes credit by issue and pull request number, not by name. The drupal.org notes of the distribution I have released since 2016 carry 619 contributor-credit links; on GitHub I have not yet carried that habit over, and the table shows it. Chapter 23, Credit Where It Is Due, returns to this.

## Comparison: commits and security

| Project | Commit subject | Security channel |
|---|---|---|
| PHP | `Fixed GH-14009: ...` | GHSA + CVE before release |
| Python | `gh-NNNNN: Title (#PR)` | security-announce list, OSV database |
| OpenJDK | `8338697: Bug title` + `Reviewed-by:` | Vulnerability Group, quarterly CPU |
| Go | `pkg: lowercase change` | Pre-announcement, CVE, no CVSS |
| Node.js | `subsystem: message` + `Signed-off-by:` | "Security Releases" blog posts |
| Swift | `[tag] Summary (#PR)` | GitHub Security Advisories |
| Deno | `type(scope): message` | GitHub private advisories |
| Webship (my practice) | `type: #issue Summary` | Advisory links in routine releases |

The Webship format is the one this book recommends: Conventional Commits 1.0.0 with the issue number, as Drupal core adopted it in November 2025, and the same summary as the issue title and the release-note line (see Chapter 16, Commit Messages).

## Patterns worth copying

1. **Publish the calendar before the work starts.** PHP's first Tuesday of July, Python's October, Go's February and August, Rust's six-week Thursday, Ruby's 25 December, .NET's November. A fixed date turns each release from news into an expected event.
2. **Let the train leave without the late feature.** Reinhold's rule, Rust's nightly and beta, Go's three-month freeze and GCC's stages all fix the date and let the scope move.
3. **Write the note with the change, by its author.** OpenJDK's release-note sub-task "before the fix is reviewed", Rust's tracking issues, Python's `blurb` fragments, LLVM's in-tree notes, CMake and Meson fragments. Nobody reconstructs intent at release time.
4. **Give breaking changes a heading that never moves.** Rust's Compatibility Notes, GCC's Caveats, Python's "Porting to", .NET's "Breaking changes and migration".
5. **Show before and after.** PHP's announcement puts old code beside new code.
6. **Say what the minor release fixed in one sentence.** Go's Release History line separates security fixes from bug fixes and names the packages.
7. **Credit on the line, and in one place per release.** PHP and Node.js name the author on every line; Rust names everyone on one page; Python keeps `Misc/ACKS`.
8. **Name the people who ship.** PHP elects its release managers; Python's schedule PEP names one; Node.js puts the releaser in the title; Swift names its release managers in the process post.
9. **Be honest about the version scheme.** TypeScript says it is not SemVer and tells users what to pin. That is better than a SemVer claim that is not kept.
10. **State the AI policy where contributors see it.** Deno's template, the typescript-go guide, and the `Assisted-by:` trailer on Node.js commits. In my own practice the disclosure is `AI-Generated: Yes` in commits and pull requests, never in a release note.

## Chapter Summary

- The same parts appear at every scale: an issue, a plan, a version bump that does nothing else, a gate, notes with a fixed shape, a publish step, and credit. webship-js 2.0.20 and Rust 1.100.0 show them side by side.
- Mature languages publish their calendar ahead: PHP (November), Python (October), OpenJDK (March and September), Rust (six weeks), Go (February and August), Ruby (25 December), .NET (November).
- Node.js moved to one major a year with every line LTS from Node 27 (2026); C++26 finished technical work in March 2026 and, as of December 2026, awaits a second DIS ballot.
- The strongest note systems write the note with the change: OpenJDK in JBS, Rust in tracking issues, Python in `blurb` files, LLVM in the tree, CMake and Meson in fragments.
- Breaking changes get a fixed heading: Compatibility Notes, Caveats, Porting to.
- Credit ranges from a name on every line (PHP, Node.js) to a thanks page (Rust) to git history only (LLVM, Swift, by policy).
- Webship's weekly train sits among them with the same parts, typed commits with issue numbers, and a fixed four-part note; its GitHub notes credit by number, not yet by name.

## Further reading

- Webship-js 2.0.20: the release in the case study. https://github.com/webship/webship-js/releases/tag/2.0.20
- Webship-js issue #667: the change in the case study. https://github.com/webship/webship-js/issues/667
- Webship-js pull request #668: the fix. https://github.com/webship/webship-js/pull/668
- Webship-js issue #669: the release plan issue. https://github.com/webship/webship-js/issues/669
- Webship-js pull request #670: the version bump. https://github.com/webship/webship-js/pull/670
- Webship Workspace 1.0.68: a Workspace release with the same four parts. https://github.com/webship/workspace/releases/tag/v1.0.68
- PHP release process: cycle, release managers, freezes. https://github.com/php/policies/blob/main/release-process.rst
- PHP feature proposals: RFC discussion and voting rules. https://github.com/php/policies/blob/main/feature-proposals.rst
- PHP supported versions: support table. https://www.php.net/supported-versions.php
- PHP 8.6 announcement: before and after code. https://www.php.net/releases/8.6/en.php
- PHP ChangeLog 8: generated from NEWS. https://www.php.net/ChangeLog-8.php
- php-src NEWS: the file edited with each fix. https://github.com/php/php-src/blob/master/NEWS
- php-src CONTRIBUTING: commit rules. https://github.com/php/php-src/blob/master/CONTRIBUTING.md
- php-src security advisories. https://github.com/php/php-src/security/advisories
- PEP 602: Python's annual release cycle. https://peps.python.org/pep-0602/
- PEP 790: Python 3.15 release schedule. https://peps.python.org/pep-0790/
- Status of Python versions: branches and release managers. https://devguide.python.org/versions/
- What's New in Python 3.15. https://docs.python.org/3/whatsnew/3.15.html
- Python pull request lifecycle: NEWS entries and titles. https://devguide.python.org/getting-started/pull-request-lifecycle/
- CPython Misc/ACKS. https://github.com/python/cpython/blob/main/Misc/ACKS
- Python security. https://www.python.org/dev/security/
- Moving Java Forward Faster: the six-month train proposal. https://mreinhold.org/blog/forward-faster
- JEP 3: JDK release process. https://openjdk.org/jeps/3
- JDK 27 project page: schedule. https://openjdk.org/projects/jdk/27/
- OpenJDK Developers' Guide: release notes and commits. https://openjdk.org/guide/
- Java SE support roadmap: LTS. https://www.oracle.com/java/technologies/java-se-support-roadmap.html
- JDK 27 release notes. https://jdk.java.net/27/release-notes
- OpenJDK vulnerability advisories. https://openjdk.org/groups/vulnerability/advisories/
- How Rust is Made: the train model. https://doc.rust-lang.org/book/appendix-07-nightly-rust.html
- Rust Forge, release process. https://forge.rust-lang.org/release/process.html
- Rust Forge, release notes. https://forge.rust-lang.org/release/release-notes.html
- Rust RELEASES.md. https://github.com/rust-lang/rust/blob/main/RELEASES.md
- Announcing Rust 1.100.0. https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/
- Rust 1.100.0 thanks page. https://thanks.rust-lang.org/rust/1.100.0/
- Rust RFCs. https://github.com/rust-lang/rfcs
- Rust security policy. https://www.rust-lang.org/policies/security
- Go release cycle. https://go.dev/wiki/Go-Release-Cycle
- Go 1.27 release notes. https://go.dev/doc/go1.27
- Go 1.27 blog post. https://go.dev/blog/go1.27
- Go release history. https://go.dev/doc/devel/release
- Go contribution guide: commit format. https://go.dev/doc/contribute
- Go security policy. https://go.dev/doc/security/policy
- Node.js Release working group: schedule and teams. https://github.com/nodejs/Release
- Evolving the Node.js release schedule. https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule
- Node.js releases guide: changelog-maker and labels. https://github.com/nodejs/node/blob/main/doc/contributing/releases.md
- Node.js pull requests guide: commit format and trailers. https://github.com/nodejs/node/blob/main/doc/contributing/pull-requests.md
- Node.js 24.23.0 release. https://github.com/nodejs/node/releases/tag/v24.23.0
- Node.js vulnerability posts. https://nodejs.org/en/blog/vulnerability
- WG21 papers. https://www.open-std.org/jtc1/sc22/wg21/docs/papers/
- The C++ standard draft source. https://github.com/cplusplus/draft
- isocpp.org standard status. https://isocpp.org/std/status
- Herb Sutter, March 2026 trip report. https://herbsutter.com/2026/03/
- WG14 document log. https://www.open-std.org/jtc1/sc22/wg14/www/wg14_document_log
- GCC development plan: stages. https://gcc.gnu.org/develop.html
- GCC 16 release criteria. https://gcc.gnu.org/gcc-16/criteria.html
- GCC 16 changes. https://gcc.gnu.org/gcc-16/changes.html
- How to release LLVM. https://llvm.org/docs/HowToReleaseLLVM.html
- LLVM 23.1.0 release notes. https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html
- LLVM security. https://llvm.org/docs/Security.html
- CMake release notes. https://cmake.org/cmake/help/latest/release/index.html
- CMake maintainer guide. https://github.com/Kitware/CMake/blob/master/Help/dev/maint.rst
- Meson release procedure. https://mesonbuild.com/Release-procedure.html
- Meson release notes. https://mesonbuild.com/Release-notes.html
- Ruby branches and maintenance. https://www.ruby-lang.org/en/downloads/branches/
- Ruby 4.0.0 released. https://www.ruby-lang.org/en/news/2025/12/25/ruby-4-0-0-released/
- Ruby NEWS.md. https://github.com/ruby/ruby/blob/master/NEWS.md
- Ruby 4.0.10 release. https://github.com/ruby/ruby/releases/tag/v4.0.10
- Ruby security. https://www.ruby-lang.org/en/security/
- .NET support policy. https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core
- .NET 11 release notes. https://github.com/dotnet/core/tree/main/release-notes/11.0/11.0.0
- .NET 10.0.15 patch notes. https://github.com/dotnet/core/blob/main/release-notes/10.0/10.0.15/10.0.15.md
- Announcing .NET 11. https://devblogs.microsoft.com/dotnet/announcing-dotnet-11/
- Kotlin release types. https://kotlinlang.org/docs/releases.html
- What's new in Kotlin 2.5.0. https://kotlinlang.org/docs/whatsnew25.html
- Kotlin contributing guide. https://github.com/JetBrains/kotlin/blob/master/docs/contributing.md
- Kotlin security. https://kotlinlang.org/docs/security.html
- Swift 6.4 released. https://www.swift.org/blog/swift-6.4-released/
- Swift 6.5 release process. https://forums.swift.org/t/swift-6-5-release-process/90442
- Contributing to Swift. https://www.swift.org/contributing/
- Swift security. https://www.swift.org/security/
- TypeScript release process. https://github.com/microsoft/TypeScript/wiki/TypeScript's-Release-Process
- TypeScript and semantic versioning, issue #14116. https://github.com/microsoft/TypeScript/issues/14116
- TypeScript 7.1 iteration plan. https://github.com/microsoft/TypeScript/issues/63703
- Announcing TypeScript 7.0. https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/
- typescript-go contributing guide: AI disclosure. https://github.com/microsoft/typescript-go/blob/main/CONTRIBUTING.md
- Deno stability and releases. https://docs.deno.com/runtime/fundamentals/stability_and_releases/
- Deno Releases.md. https://github.com/denoland/deno/blob/main/Releases.md
- Deno pull request template. https://github.com/denoland/deno/blob/main/.github/PULL_REQUEST_TEMPLATE.md
- Bun 1.4.5 blog post. https://bun.com/blog/bun-v1.4.5
- Bun 1.4.5 release. https://github.com/oven-sh/bun/releases/tag/bun-v1.4.5
- Drupal commit message format: the recommended commit standard. https://www.drupal.org/node/3586390
