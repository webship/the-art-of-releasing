# Chapter 25: Long-Term Support and Release Trains

It is March. A hosting company runs ShopDemo 2.4 on two hundred client sites and must budget next year's upgrades. It opens the project page and looks for one line: how long will 2.4 get security fixes? The page lists versions and download links, but no dates. The company plans as if support ends tomorrow, and moves its clients to another product.

Every release calendar makes two promises. The first is about time: a train leaves on a fixed date, whatever is on board. The second is about care: a released line gets fixes until a published date. Users plan around both. This chapter compares how projects support their lines and run their trains, then shows how to keep several lines alive, announce an end of life, and decide which fixes travel back. It ends with a support table to copy.

---

## The words, defined once

- **A line** is a branch that receives releases: `11.0.x`, `3.15`, `6.12.y`.
- **Active support** (also "bugfix", "mainstream" or "normal maintenance") means the line gets bug fixes and security fixes.
- **Security-only support** (also "extended" or "maintenance") means the line gets security fixes and, sometimes, critical bug fixes.
- **End of life (EOL)** means the line gets nothing more. The code stays downloadable; the promise ends.
- **Long-term support (LTS)** is a line chosen to receive a longer window than its neighbours.
- **A release train** is a schedule where the date is fixed and the scope is whatever is ready.

The names differ from project to project. The shape is almost always the same: full care, then security care, then an end printed in advance.

## How long projects look after a line

Every project below publishes its windows. The tables state each project's policy. Policies change, so check the project's own page before planning on one.

### Languages and runtimes

| Project | Cadence | Support per line | LTS model |
|---|---|---|---|
| PHP | yearly, late November | 2 years active + 2 years security | every line; ends 31 December |
| Python | yearly, October | 2 years bugfix + 3 years security | every line (from 3.13) |
| Node.js 27 on | yearly line | 6 months Current, 30 months Active LTS | every line becomes LTS |
| Java (Oracle) | every 6 months | non-LTS superseded at once | vendor LTS: 8, 11, 17, 21, 25 |
| .NET | yearly, November | LTS 3 years, STS 2 years | even versions LTS |
| Go | every 6 months | until two newer majors exist | none |
| Rust | every 6 weeks | latest stable only | none; editions instead |

### CMSs and frameworks

| Project | Cadence | Support per line | LTS model |
|---|---|---|---|
| Drupal | minor every 6 months | 6 months full + 2 months security | previous major gets LTS minors |
| Symfony | minor May and November | 8 months bugs + 8 months security | X.4: 3 years bugs, 4 years security |
| TYPO3 | major cycle, LTS minor | LTS about 3 years | then paid ELTS |
| Wagtail | feature every 3 months | to the next feature release | every 4th: 18 months |
| Django to 6.2 | about every 8 months | x.2 LTS 3 years | every third release |
| Django from 2028 | yearly, January | 1 year mainstream + 2 extended | every release |
| Angular | major every 12 months | 12 months active + 12 LTS | every major |
| Spring Boot | minor May and November | OSS at least 12 months | longer under commercial support |

### Systems and libraries

| Project | Cadence | Support per line | LTS model |
|---|---|---|---|
| Ubuntu | every 6 months | interim 9 months | LTS every 2 years: 5 years, ESM 10, Legacy +5 |
| Linux kernel | every 9 to 10 weeks | stable until the next | LTS chosen by the maintainers |
| Kubernetes | 3 minors a year | about 1 year of patches | the latest three minors |
| OpenSSL | April and October | non-LTS 13 months | LTS every 2 years, at least 5 years |
| PostgreSQL | yearly major | 5 years per major | every major |
| SQLite | when ready | one line | "through the year 2050" |
| Qt | April and October | patch releases as needed | selected minors (6.2, 6.5, 6.8) |

The tables show four models.

### Every line is a long-term line

PHP, Python, PostgreSQL and Angular give every line the same window. Two projects have announced a move this way.

From Node 27, Node.js cuts one line a year. Alpha starts in October, the first semver-major release comes in April, and LTS follows in October with 30 months of Active LTS: 36 months in all. Node.js gave its reason in one line: "Odd-numbered releases see minimal adoption." Its second reason is about people: "Managing security releases across four or five active release lines has become difficult to sustain."

From January 2028, Django makes one feature release a year, named by the year (Django 2028, Django 2029). Every one gets "the LTS-level three years of support".

### LTS by schedule

Here the calendar decides which line is long-term.

Symfony makes the fifth minor of each major (X.4) its LTS, with 3 years of bug fixes and 4 of security fixes. Wagtail makes every fourth feature release an LTS, supported for eighteen months "with a six month overlap". Ubuntu makes the April release of even years an LTS. OpenSSL makes an LTS every two years, supported for at least five years; 3.5 LTS runs to 2030-04-08.

.NET makes even versions LTS (3 years) and odd versions STS, "supported for one year after a subsequent release", which makes STS two years. The result is tidy: .NET 11 (STS) and .NET 10 (LTS) both end on 14 November 2028.

### LTS by choice

The Linux kernel does not promise LTS in advance. A kernel becomes "long term" when a maintainer has both the need and the time, and kernel.org lists each longterm kernel with its maintainers and projected end of life.

For a small team this is the most honest model. Name an LTS when you know you can carry it, not before.

### LTS sold separately

Some projects split a free window from a paid one. OpenJDK runs neutral six-month trains, and LTS is "a vendor support promise layered on top"; Oracle lists 8, 11, 17, 21 and 25 as its LTS releases. TYPO3 14 LTS is maintained until 2029-06-30, and older lines move to ELTS, paid extended support. Spring Boot publishes both columns:

| Spring Boot | Released | OSS support ends | Commercial ends |
|---|---|---|---|
| 3.5.x | 2025-05-31 | 2026-06-30 | 2032-06-30 |
| 4.0.x | 2025-11-30 | 2026-12-31 | 2027-12-31 |
| 4.1.x | 2026-06-30 | 2027-07-31 | 2028-07-31 |
| 4.2.x | 2026-11-30 | 2027-12-31 | 2028-12-31 |

Paid support is fine, as long as both columns are public.

At the far end sits SQLite: "The intent of the developers is to support SQLite through the year 2050." The promise is credible because the test gate behind it is extreme: 100% branch coverage and 100% MC/DC (Chapter 11, Testing Every Part).

## Release trains: the date is fixed, the scope is not

Mark Reinhold proposed Java's six-month train in September 2017 with the sentence that defines the model:

> "So, let's ship a feature release every six months. That's fast enough to minimize the pain of waiting for the next train, yet slow enough that we can still deliver each release at a high level of quality."

The rule that makes it work came in the same post: "Any particular feature, large or small, is merged only when it's nearly finished. If a feature misses the current train then that's unfortunate but it's not the end of the world, since the next train will already be waiting". JEP 3 turns this into a process: the feature set freezes at Rampdown Phase One, and each later phase narrows which bugs may still be fixed.

| Train | Interval | Slow lane |
|---|---|---|
| Chrome | 2 weeks (from Chrome 153) | Extended Stable, every fourth milestone, 8 weeks |
| Firefox | 14 days between releases on the calendar | ESR |
| Rust | 6 weeks | none; stability without stagnation |
| curl | 8 weeks, on Wednesdays | none |
| Prometheus | 6-week minors | LTS, one year of fixes for CVSS 7.0 or higher |
| GitLab | monthly, third Thursday | patch releases |
| Mesa | features every 3 months | stable releases every 2 weeks |
| Java, Go | 6 months | vendor LTS (Java); two newest (Go) |

### Rust: a train that leaves every six weeks

The Rust book calls it "the 'train model' because every six weeks, a release 'leaves the station', but still has to take a journey through the beta channel before it arrives as a stable release." Unstable features stay behind flags on nightly and ride only when they are stable. The promise is "stability without stagnation": "you should never have to fear upgrading to a new version of stable Rust."

### Chrome: a fast train needs a slow lane

Chrome moved from a four-week to a two-week stable cycle with Chrome 153 on 8 September 2026. Google's reason: "While releases will be more frequent, their smaller scope minimizes disruption and simplifies post-release debugging."

The slow lane stays: "Extended Stable will continue with its existing eight-week cycle." Firefox keeps the same kind of lane in ESR. Some users cannot move every two weeks, and a train that ignores them loses them.

### Why trains build trust

A train turns a release from news into an expected event. When readers know that something ships every six weeks, they stop asking "when" and start asking "what". Chapter 3 makes the general case, and Chapter 10, Ladders, Lines and Weekly Trains, describes a weekly train.

## Keeping several lines alive

A large Drupal distribution follows the Drupal majors, and for most of its life more than one line was alive at once. When Drupal core or a security fix moves, every maintained line moves with it, often on the same day:

| Date | Lines released |
|---|---|
| 2018-11-01 | 8.x-4.27 and 8.x-5.3; 8.x-6.1 the next day |
| 2026-11-27 | 11.0.5, 10.1.5 and 9.2.4 |

Each line gets its own release commit, tag, release note and Back to DEV commit. On 10.1.5 the pair was six minutes apart:

```text
task: #NNNNNNN Release <Distribution> 10.1.5
chore: #NNNNNNN Back to DEV.
```

In the standard this book recommends (Chapter 16, Commit Messages), the second line is `task:` as well; `chore` is the common Conventional Commits alias.

Other projects do the same. On 8 December 2026 TYPO3 released 14.3.13 LTS and 13.4.41 LTS, and Laravel released v12.76.0 and v13.46.0. On 19 November 2026 Spring Boot released 4.2.0 with 4.1.3 and 4.0.10.

### Give a narrow line a clear job

The distribution's 9.2.x line has one job: an upgrade path. Its notes open with a section worth using whenever the audience is narrow, "Who is this release for?":

```text
The distribution 9.2.0 is for upgrading existing 9.1.x (Drupal ~10.6) sites to
Drupal ~11.4. It is not for starting new projects: start a new project on the
latest ~11.0.0.
```

A line with one job says so on the first screen, so nobody installs it by mistake.

### Say where the features went

An older line does not grow features, and its note says where they went:

```text
No additions in this release, All new features will go into the <Distribution>
10.0.x branch
```

### Name the line in the branch and the tag

Package repositories make the line visible. One branch per line (`11.0.x`, `12.0.x`) and tags that move only in the last segment (`12.0.16`, `12.0.17`) tell a reader which line a release belongs to at a glance. When newer tags of an older line would sort below a newer line, set the forge's "Latest" release by hand, so it always points at the newest line.

## Announcing an end of life

An end of life is a release event too. Print the end on every release of the line, say it again as it comes close, and say what to do.

### Print the date on the release

Drupal 11.4.0's release note says "Drupal 11.4.x will receive security support until June 2027". Django 6.1's notes open with "Mainstream support is expected to end in April 2027. Extended support is expected to end in December 2027." OpenJDK's update notes give a do-not-use-after date: "It is not recommended that this version (27.0.1.1) be used after the next critical patch update scheduled for 2027-01-19."

When the date is on the release, nobody can say they were not told.

### Say it again near the end

Endings come in many forms. Drupal 10 reached end of life on 9 December 2026, with 10.6.x as its final minor. PostgreSQL 14 reached end of life on 2026-11-12. Strapi settles pre-releases in one sentence: "Non-stable releases (RC, Beta, Alpha) are considered End Of Life once the corresponding GA/Stable version is released."

A distribution carries the upstream notices when they matter to its users, and links the guide on what to do.

### Give notice before changing the schedule

Node.js changes LTS transition dates "with at least 14 days' notice". A schedule that changes without notice is not a schedule.

### A short end-of-life notice

```markdown
## ShopDemo 1.x reaches end of life on 2027-06-30

- Until then: security fixes only, released on the usual day.
- After then: no releases of any kind. The code and the tags stay available.
- What to do: upgrade to 2.x. The upgrade guide covers 1.4 to 2.0 in one step:
  https://example.com/docs/upgrade-1-to-2
- Who to ask: open an issue with the label `upgrade`.
```

## Which fixes travel back

A backport copies a fix from the newest line to an older one. A project with several lines needs a short written rule: which fixes travel, who moves them, and how the history records it. The best rules fit on a card.

### The Linux kernel's four rules

The kernel's rules for stable trees fit in four sentences: "It or an equivalent fix must already exist in Linux mainline (upstream)." "It must be obviously correct and tested." "It cannot be bigger than 100 lines, with context." "It must either fix a real bug that bothers people or just add a device ID."

A fix asks for the trip in its own commit, with a trailer: `Cc: stable@vger.kernel.org`. The `Fixes:` trailer names the commit that introduced the bug, which tells the stable team which versions need it.

### Django: the subject names the branch

Backports are done "exclusively by mergers". The subject carries the branch, and the body names the source commit:

```text
[1.3.x] Fixed #17028 -- Changed diveintopython.org -> diveintopython.net.

Backport of <sha> from main.
```

### Ubuntu: a risk paragraph that never says "None"

Every Stable Release Update fills a template before a fix reaches a stable release. **[ Impact ]** explains the effect on users. **[ Test Plan ]** gives "detailed instructions how to reproduce the bug". **[ Where problems could occur ]** asks the author to "Think about what the upload changes in the software", and the risk must never be written as "None" or "Low".

### Mesa and TYPO3: the request travels in the commit

Mesa nominates backports with a commit tag, `Cc: mesa-stable`. TYPO3 puts the target lines in a footer, `Releases: main, 14.3`, and states the order: "we always fix things on main first and then backport."

Symfony goes the other way: bug fixes land on "the oldest maintained branch" and are "merged up into the newer branches automatically".

### A backport rule to copy

Fix on the newest line first, through its own issue and merge request. Carry the fix back only when it is a bug fix, a security fix or an upstream update the older line needs. Never carry a feature back. Give each branch its own merge request, so each branch's pipeline proves the change separately.

A backport commit keeps the summary of the original and records its source:

```text
fix: #1234567 Keep the cart when a customer signs in during checkout

Backport of 1a2b3c4 from 3.1.x to 2.4.x.

By: Jane Doe
```

## Template: support table

Put this table on the project page, in the README and in SECURITY.md, and link to it from every release note. Change it on the day a line's status changes.

```markdown
## Supported versions

Releases follow semantic versioning. A new minor ships every six months (June and
December); patch releases ship on the first Wednesday of each month; security
releases ship on the third Wednesday when needed.

| Line  | Status         | Released   | Bug fixes until | Security fixes until |
| ----- | -------------- | ---------- | --------------- | -------------------- |
| 3.1.x | Active         | 2026-12-02 | next minor      | 2027-08-31           |
| 3.0.x | Security only  | 2026-06-03 | 2026-12-02      | 2027-02-28           |
| 2.4.x | LTS            | 2025-12-03 | 2027-12-31      | 2028-12-31           |
| 2.3.x | End of life    | 2025-06-04 | ended           | 2026-02-28           |

Pre-releases are not supported once their stable release is out.
Upgrading from an end-of-life line: see UPGRADE.md.
```

For tools, publish the same data as JSON next to the table, as Symfony and .NET do with their `releases.json` files:

```json
{
  "project": "acme/shopdemo",
  "updated": "2026-12-09",
  "lines": [
    {"line": "3.1", "status": "active", "released": "2026-12-02",
     "bugfix_until": null, "security_until": "2027-08-31"},
    {"line": "2.4", "status": "lts", "released": "2025-12-03",
     "bugfix_until": "2027-12-31", "security_until": "2028-12-31"},
    {"line": "2.3", "status": "eol", "released": "2025-06-04",
     "bugfix_until": "2026-02-28", "security_until": "2026-02-28"}
  ]
}
```

Chapter 30 shows a train across PHP and Drupal versions in practice, with its order and its gates.

## What to take away

- Every support promise has the same shape: full care, security care, and an end printed in advance.
- LTS comes by schedule, by maintainer choice, or sold separately; if part is paid, publish both columns.
- A train fixes the date and lets the scope move, and a fast train keeps a slow lane.
- Release every maintained line on the same day, each with its own tag, note and Back to DEV.
- Print the end-of-life date on every release of the line, repeat it near the end, and say what to do.
- Write backport rules short enough to fit on a card.

## Further reading

- Drupal core release schedule: support periods. https://www.drupal.org/about/core/policies/core-release-cycles/schedule
- Python versions and statuses. https://devguide.python.org/versions/
- Mark Reinhold, Moving Java Forward Faster. https://mreinhold.org/blog/forward-faster
- Rust book, appendix G: the train model. https://doc.rust-lang.org/book/appendix-07-nightly-rust.html
- Linux kernel stable rules. https://www.kernel.org/doc/html/latest/process/stable-kernel-rules.html
- Ubuntu SRU bug template. https://ubuntu.com/project/docs/SRU/reference/bug-template/
