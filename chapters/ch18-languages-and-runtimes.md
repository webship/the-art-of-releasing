# Chapter 18: Languages and Runtimes

---

It is a Thursday, and a developer types `rustup update stable`. Before running the build, she opens the release notes and goes straight to one heading: Compatibility Notes. It is always there, under the same name, in every release. Two lines concern her code; the rest she can skip. Five minutes later she knows what to change, and the build is green.

That heading did not appear by chance. Languages and runtimes carry the heaviest promises in software: a release reaches every program written in them. They have had decades to learn what that demands, and most of the practice in this book has an older, clearer form somewhere among them.

Part IV looks at how the rest of the world releases. It is a survey of patterns, not an encyclopedia. Each pattern below is shown with the projects that teach it best. Facts were read from the projects' own pages in December 2026.

---

## Five questions for any ecosystem

The survey asks the same five questions of every project:

1. **Method:** cadence, version scheme, pre-releases, support, freezes, and who signs off.
2. **Notes:** where they live, their fixed headings, and a short example.
3. **Credit:** how contributors are named.
4. **Commits and issues:** the subject format and how issues are referenced.
5. **Security:** where reports go and where advisories appear.

Two words come up often. A **freeze** is a date after which a class of change (features, strings, API) may no longer merge into the release. A **train** is a release model where the date is fixed and the scope is not: what is ready rides, what is not waits for the next one.

## Publish the calendar before the work starts

The mature languages tell users the date long before the release exists. A fixed date turns each release into an expected event, not news.

**PHP** releases a new minor every year in late November. Its process is a policy document, `release-process.rst`. The cycle "starts the first Tuesday of July of each year, and nominally runs for 20 weeks": three alphas, three betas (beta 1 is feature freeze), at least four release candidates, then general availability. Each branch is "fully supported for two years from its initial stable release", then gets two more years of security fixes.

**Python** follows PEP 602: "feature versions are released predictably every twelve months, in October every year." Support is five years, two of bugfix releases and three of security fixes. Every release has its own schedule PEP: PEP 790 for 3.15, released on 9 October 2026.

**.NET** ships a major every November. Even versions are LTS (three years); odd versions are STS, "supported for one year after a subsequent release". **Ruby** has released every minor on 25 December for years, with previews before it. **Go** releases in February and August. **Kotlin** has three release types on a fixed rhythm: language releases (2.x.0) every six months, tooling releases (2.x.20) three months later, and bug-fix releases with no fixed date.

Each of these calendars is a page a user can bookmark. None of them needs an announcement to be believed.

## Let the train leave without the late feature

A calendar only holds if the date wins over the feature. The projects that keep their dates all say so in writing.

In 2017 Mark Reinhold proposed a Java feature release every six months: "fast enough to minimize the pain of waiting for the next train, yet slow enough that we can still deliver each release at a high level of quality." The rule that makes it work:

> If a feature misses the current train then that's unfortunate but it's not the end of the world, since the next train will already be waiting.

JEP 3 turns that into a process. The main line "is always open for new work". Every June and December it forks into a stabilisation branch that passes through Rampdown Phase One, Rampdown Phase Two and the release candidate. "The overall feature set is frozen at RDP 1."

**Rust** says it in one sentence: "Rust development operates on a train schedule." Nightly builds come from the main branch. Every six weeks the beta branch forks, and "Six weeks after the first beta was created, it's time for a stable release!" Features ride only when stabilised. Breaking changes are opt-in through editions.

**Go** works in cycles of about four months of development and a three-month freeze, in which only bug fixes, tests and docs merge. A freeze exception is an issue with "[freeze exception]" in the title, approved by the release team.

**GCC** names its stages. Stage 1 allows "changes of any nature". Stage 3 allows bug fixes only, and Stage 4 regression fixes and docs only. The release branch is cut when "no P1 regressions are present on the trunk". **LLVM** cuts its branch on the second Tuesday of January or July, and "Releases should be tagged on Tuesdays."

**C++** runs the slowest train: a new standard every three years. Every change is a numbered public paper (`PnnnnRn`, with `R` rising on each revision), voted through study groups, Evolution, Wording and a plenary.

## Write the note with the change

The strongest note systems never reconstruct intent at release time. The author writes the note while the change is fresh, in the same place as the change.

**OpenJDK** writes release notes inside its bug tracker, as a sub-task of the issue. "Writing the release note is the responsibility of the engineer who owns the issue. The release note should be generated before the fix is reviewed". The summary should "succinctly describe what has actually changed, not be the original bug title". Notes are reviewed for grammar because "the release notes are often copied verbatim (including typos)".

**Rust** labels pull requests `relnotes`. Each gets a tracking issue where the text is drafted. A tool then generates `RELEASES.md`, and "The source of truth is the issue, not the local output of the tool."

**Python** keeps one file per change in `Misc/NEWS.d/next/<section>/`, managed with the `blurb` tool. "A good NEWS entry is one or two sentences long," starting "with a verb in the imperative mood". **PHP** developers edit the `NEWS` file in the same commit as the fix. **LLVM** keeps `ReleaseNotes.rst` in the tree, edited in the same pull request.

**CMake** and **Meson** use the smallest form: a fragment. Any merge request that adds a feature or changes behaviour adds one small file. At release time the maintainer merges the fragments into one page, grouped by New Features, Deprecated and Removed Features, and Other Changes.

```text
Help/release/dev/shopdemo-export.rst

shopdemo-export
---------------

* The ``shopdemo_export()`` command gained a ``FORMAT`` option.
```

Chapter 31 compares fragments with the other ways to keep a changelog.

## Give breaking changes a heading that never moves

A reader who upgrades looks for one thing first: what will break. The best notes put it under a heading with the same name every time.

| Project | Heading for breaking changes |
|---|---|
| Rust | Compatibility Notes |
| GCC | Caveats, plus a `porting_to.html` page |
| Python | "Porting to Python 3.N" |
| .NET | Breaking changes and migration |
| PHP | `UPGRADING`, and `UPGRADING.INTERNALS` for API and ABI |
| Ruby | Compatibility issues |
| Kotlin | Breaking changes and deprecations |

GCC opens its changes page with Caveats, before any good news:

```text
Caveats
* The so-called "json" format for -fdiagnostics-format= has been
  removed in this release. Users seeking machine-readable diagnostics
  from GCC should use SARIF.
```

PHP goes one step further for new features: its announcement page shows old code beside new code, a "PHP 8.5 and older" block next to a "PHP 8.6" block. A reader sees the change without reading a word of prose.

## Say what a patch release fixed in one sentence

Patch releases come often, and readers want one answer: whether they need to install it now. Go gives it in one sentence per release, and separates security fixes from bug fixes:

```text
go1.27.5 (released 2026-12-08) includes security fixes to the
encoding/json, encoding/json/v2, mime, mime/multipart, and net/http
packages, as well as bug fixes to cgo, the go command, the compiler, ...
```

Ruby's patch releases open with the count of vulnerabilities fixed, then list each advisory. .NET's monthly notes open with "carries security and non-security fixes" and a CVE table. OpenJDK even says when to stop using an update: "It is not recommended that this version (27.0.1.1) be used after the next critical patch update scheduled for 2027-01-19."

## Credit: on every line, on one page, or in git only

The projects disagree most on credit. The range teaches as much as any single choice.

**On every line.** PHP ends each `NEWS` line with the author's name. Node.js puts the author's full name on every changelog line. Python's What's New ends entries with "(Contributed by Jakob Schluse in gh-140450.)".

**On one page per release.** Rust links each release post to a page that names every contributor. Deno's release posts end with "Acknowledgments". .NET preview notes end with "Thank you contributors!" and linked handles.

**In one file for all time.** Python's `Misc/ACKS` promises to "thank everybody who contributed in any way, with code, hints, bug reports, ideas, moral support, endorsement, or even complaints".

**In git only, by policy.** Swift's guide is explicit: "Do not add contributor names to the source code or documentation." LLVM's notes name no people. Go thanks "everyone who contributed to this release" without names.

One small warning comes from Bun, which ends every release with "Thanks to N contributors!". For one release the GitHub page and the blog gave different numbers. Two channels for one release need one source.

Chapter 23 returns to credit in depth.

## Put an identifier in every commit subject

Almost every language links a commit to its issue in the subject line, so the history explains itself.

| Project | Commit subject |
|---|---|
| PHP | `Fixed GH-14009: Fix prototype for trait method.` |
| Python | `gh-163101: Reject NaN deadlines in asyncio.timeout (#163113)` |
| OpenJDK | `8338697: Data race on java.util.Formatter.DFS` |
| Go | `math: improve Sin, Cos and Tan precision for very large arguments` |
| Node.js | `subsystem: imperative message`, with `Signed-off-by:` |
| Swift | `[stdlib] Check string count during unsafe init (#94163)` |
| Deno | `type(scope): message` |

OpenJDK makes its subject the bug ID plus the bug's exact title, and records reviewers in a trailer for good:

```text
8338697: Data race on java.util.Formatter.DFS

Reviewed-by: naoto, liach
```

Go's subject completes the sentence "This change modifies Go to ___". `Fixes #12345` closes an issue; `Updates #12345` only links it. Chapter 16 covers commit messages in full.

## Name the people who ship

A release with a named owner gets decided. PHP has "two hands-on release managers and one hands-off release manager" per version, and the hands-off one "MUST be a veteran release manager"; volunteers are elected. Python's schedule PEP names one release manager. Node.js puts the releaser in the title of every release: `2026-11-30, Version 24.23.0 'Krypton' (LTS), @aduh95`. Swift's process post for each release names its managers.

Rust shows the other side of naming: only authorised members of the release team can run a release, and the run takes 75 to 90 minutes. Knowing who may press the button is part of the method.

## Be honest about the version scheme

TypeScript does not follow SemVer, and says so in issue #14116: "TypeScript never claimed to follow semantic versioning ... TypeScript, however, promises no breaking changes after a stable release." It tells users to pin `major.minor`. An honest scheme beats a SemVer claim that is not kept.

Node.js shows that a schedule may change, as long as the reasons are public. In 2026 it moved to one major a year, every line becoming LTS. The announcement gave the reasons plainly: "Odd-numbered releases see minimal adoption," and "Managing security releases across four or five active release lines has become difficult to sustain."

## Expect governance to stall a release

A release can stop after the engineers are done. C++26 finished its technical work at the March 2026 meeting; Herb Sutter titled his trip report "C++26 is done!". At the November 2026 meeting the Draft International Standard ballot had not passed unanimously, as such ballots always had before, and a second ballot was expected. On 2026-12-09 ISO had not yet published C++26.

The lesson is for any project with a sign-off outside the team: a foundation board, a legal review, a store review. Plan time for it, and do not announce a date the team does not control.

## State the AI policy where contributors look

Several runtimes now say how they treat AI-written work, and they put it where a contributor will see it. Deno's pull request template warns: "PRs will be rejected if there is suspicion of undisclosed AI usage." The typescript-go guide requires disclosure and bans "bulk, agent-driven contributions". Node.js commits may carry an `Assisted-by:` trailer naming the model.

The practice in this book is the same idea: an `AI-Generated: Yes` line in the commit and the pull request, never in the release note.

## The process at a glance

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

## What to take away

- Publish the calendar before the work starts; the mature languages all do.
- Fix the date and let the scope move: a late feature waits for the next train.
- Have the author write the note with the change, in a tracking issue, a fragment or the tracker itself.
- Give breaking changes a heading with the same name in every release.
- Name who ships each release, and be honest about what the version number promises.

## Further reading

- Mark Reinhold, Moving Java Forward Faster. https://mreinhold.org/blog/forward-faster
- JEP 3: JDK release process. https://openjdk.org/jeps/3
- Rust Forge, release notes. https://forge.rust-lang.org/release/release-notes.html
- PEP 602: Python's annual release cycle. https://peps.python.org/pep-0602/
- Go release cycle. https://go.dev/wiki/Go-Release-Cycle
- Evolving the Node.js release schedule. https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule
