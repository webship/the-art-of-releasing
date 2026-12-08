# Chapter 25: Long-Term Support and Release Trains

---

Two promises sit behind every release calendar. The first is about time: a train leaves on a fixed date, whatever is on board. The second is about care: a line, once released, will keep receiving fixes until a published date. Users plan around both. This chapter compares how long the world's projects promise to look after a line, how their trains run, how I keep several lines of the same product alive and release them on the same day, how an end of life is announced, and what rules decide which fix travels back to an older line. It ends with a support table you can copy.

---

## The words, defined once

- **A line** is a branch that receives releases: `11.0.x`, `3.15`, `6.12.y`.
- **Active support** (also "bugfix", "mainstream" or "normal maintenance") means the line gets bug fixes and security fixes.
- **Security-only support** (also "extended", "maintenance" or "legacy maintenance") means the line gets security fixes and, sometimes, critical bug fixes.
- **End of life (EOL)** means the line gets nothing more. The code stays downloadable; the promise ends.
- **Long-term support (LTS)** is a line chosen to receive a longer window than its neighbours.
- **A release train** is a schedule where the release date is fixed and the scope is whatever is ready.

The names differ from project to project. The structure is almost always the same: a period of full care, a period of security care, then an end that is printed in advance.

## LTS models compared

Every project below publishes its windows. The numbers are copied from each project's own page as it stood on 2026-12-09; several will move, so treat every date here as "as of December 2026".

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

Reading the three tables together, four models appear.

### Every line is a long-term line

PHP, Python, PostgreSQL and Angular give every line the same window. The newest moves in this direction are both 2026 announcements. Node.js, from Node 27, cuts one line a year: Alpha from October, the first semver-major release in April, then LTS in October with 30 months of Active LTS and no Maintenance phase, 36 months in all. Django, from January 2028, makes one feature release a year, numbered by the year (Django 2028, Django 2029), and every one gets "the LTS-level three years of support". Node.js gave its reason in one line that every maintainer of a short-lived line should read: "Odd-numbered releases see minimal adoption." Its second reason is about people: "Managing security releases across four or five active release lines has become difficult to sustain."

### LTS by schedule

Symfony makes the fifth minor of each major (X.4) its LTS, with 3 years of bug fixes and 4 of security fixes; for a major, the new X.0 and the previous X.4 are developed in parallel with the same features, and X.0 drops the deprecated code. Wagtail makes every fourth feature release an LTS, supported for eighteen months "with a six month overlap", and keeps it compatible with at least one Django LTS. Ubuntu releases in April and October and makes the April release of even years an LTS. OpenSSL makes an LTS every two years since 3.5, supported for at least five years, the final year security-only; 3.5 LTS runs to 2030-04-08. .NET makes even versions LTS (3 years) and odd versions STS, "supported for one year after a subsequent release", which makes STS two years; .NET 11 (STS) and .NET 10 (LTS) both end on 14 November 2028, and .NET 8 and 9 both ended on 10 November 2026.

### LTS by choice

The Linux kernel does not promise LTS in advance. A kernel is designated "long term" when a maintainer has both the need and the time. As of December 2026 the longterm kernels are 6.18 and 6.12 (projected EOL December 2028) and 6.6 and 6.1 (December 2027), all maintained by Greg Kroah-Hartman and Sasha Levin. This is the most honest model for a small team: you name an LTS when you know you can carry it, not before.

### LTS sold separately

Several projects split a free window from a paid one. Oracle's Java SE roadmap lists 8, 11, 17, 21 and 25 as LTS and plans the next for Java 29 in September 2027; OpenJDK itself runs neutral six-month trains, and LTS is "a vendor support promise layered on top", with other vendors publishing their own terms. TYPO3 14 LTS (14.3, released 2026-04-21) is maintained until 2029-06-30 and TYPO3 13 LTS until 2027-12-31; TYPO3 12 and older moved to ELTS, paid extended support. Spring Boot publishes both columns:

| Spring Boot | Released | OSS support ends | Commercial ends |
|---|---|---|---|
| 3.5.x | 2025-05-31 | 2026-06-30 | 2032-06-30 |
| 4.0.x | 2025-11-30 | 2026-12-31 | 2027-12-31 |
| 4.1.x | 2026-06-30 | 2027-07-31 | 2028-07-31 |
| 4.2.x | 2026-11-30 | 2027-12-31 | 2028-12-31 |

OpenSSL's extended support for 3.0, 1.1.1 and 1.0.2 is paid, and Qt gives commercial customers extended LTS. There is nothing wrong with this, as long as both columns are public.

At the far end sits SQLite: "The intent of the developers is to support SQLite through the year 2050." The promise is credible because the test gate behind it is extreme (100% branch coverage and 100% MC/DC), as Chapter 11, Testing Every Part, discusses.

## Release trains: the date is fixed, the scope is not

Mark Reinhold proposed Java's six-month train in September 2017 with the sentence that defines the model:

> "So, let's ship a feature release every six months. That's fast enough to minimize the pain of waiting for the next train, yet slow enough that we can still deliver each release at a high level of quality."

The rule that makes it work came in the same post: "Any particular feature, large or small, is merged only when it's nearly finished. If a feature misses the current train then that's unfortunate but it's not the end of the world, since the next train will already be waiting". The earlier two-year train, he wrote, "was appealing in theory, but proved unworkable in practice." JEP 3 turns it into a process: the feature set is frozen at Rampdown Phase One, and each later phase narrows which bugs may still be fixed.

| Train | Interval | Slow lane |
|---|---|---|
| Chrome | 2 weeks (since September 2026) | Extended Stable, every fourth milestone, 8 weeks |
| Firefox | 14 days between releases on the calendar | ESR |
| Rust | 6 weeks | none; stability without stagnation |
| curl | 8 weeks, on Wednesdays | none |
| Prometheus | 6-week minors | LTS, one year of fixes for CVSS 7.0 or higher |
| GitLab | monthly, third Thursday | patch releases |
| Mesa | features every 3 months | stable releases every 2 weeks |
| Java, Go | 6 months | vendor LTS (Java); two newest (Go) |

### Rust

"Every six weeks, it's time to prepare a new release!" The Rust book calls it "the 'train model' because every six weeks, a release 'leaves the station', but still has to take a journey through the beta channel before it arrives as a stable release." Unstable features stay behind flags on nightly and ride only when stabilised. The promise is "stability without stagnation": "you should never have to fear upgrading to a new version of stable Rust." Release day is a Thursday, and the release must "start and finish within the release day (in UTC)".

### Chrome: faster, with a slow lane

Chrome moved from a four-week to a two-week stable cycle with Chrome 153 on 8 September 2026, a 2026 fact worth dating. Google's reason: "While releases will be more frequent, their smaller scope minimizes disruption and simplifies post-release debugging." A Beta for each version ships three weeks before stable. The slow lane stays: "Extended Stable will continue with its existing eight-week cycle", built by maintaining "every fourth milestone branch for six additional weeks". A fast train needs a slow lane for the people who cannot move every two weeks.

### Firefox ESR

Firefox runs four channels: Nightly, Beta, Release and ESR. On 9 December 2026 they stood at Release 162, Beta 163, Nightly 164 and ESR 153/115. Its published calendar shows releases fourteen days apart in early 2027 (163 on 12 January, 164 on 26 January). The page states no cadence in words; the spacing is read from the dates. Mozilla also answers the question every user asks with a public page, "what train is it now".

### Why trains build trust

A train turns a release from news into an expected event. Readers who know that something ships every second Tuesday, every six weeks or every Thursday stop asking "when?" and start asking "what?". Chapter 3, Trust: Calendars, Support Windows and Honest Stability, makes the general case; Chapter 10, Ladders, Lines and Weekly Trains, describes my weekly train for webship-js and the Workspace core, which started on 2026-12-07: the cores release once a week, packs and plugins when ready.

## Maintained lines in my practice

The distribution I have released since 2016 follows the Drupal majors, and for most of its life more than one line has been alive at once. The peaks in its release count show it: 32 releases in 2018, when three lines (8.x-4, 8.x-5 and 8.x-6) were maintained together, and 26 in 2026, the 11.0 ladder plus three maintained lines (9.2, 10.1 and 11.0).

### Three lines on one day

When Drupal core or a security fix moves, every maintained line moves together. Two days from the record:

| Date | Lines released |
|---|---|
| 2018-11-01 | 8.x-4.27 and 8.x-5.3; 8.x-6.1 the next day |
| 2026-11-27 | 11.0.5, 10.1.5 and 9.2.4 |

Each line gets its own release commit, its own tag, its own release node and its own Back to DEV commit. On 10.1.5 the pair was six minutes apart (07:21 and 07:27), each changing 22 lines of `composer.json`. The commit subjects, with the product name replaced:

```text
task: #NNNNNNN Release <Distribution> 10.1.5
chore: #NNNNNNN Back to DEV.
```

In the standard this book recommends (Chapter 16, Commit Messages), the second line is `task:` as well; `chore` is the common Conventional Commits alias for the same thing.

Other projects do the same, and the record of 2026 is full of it: TYPO3 14.3.13 LTS and 13.4.41 LTS on 8 December; Umbraco 17.8.3 LTS and 18.3.3 on 8 December; Laravel v12.76.0 and v13.46.0 on 8 December; Ruby 4.0.10 and 3.4.13 on 18 November; PrestaShop 9.2.1 and 8.2.9 on 9 November; Spring Boot 4.2.0 with 4.1.3 and 4.0.10 on 19 November.

### A line with one job

In 2026 I opened a line whose only purpose is an upgrade path. Its notes begin with a section I now use whenever the audience is narrow, "Who is this release for?". The 9.2.0 text, with the product name replaced:

```text
The distribution 9.2.0 is for upgrading existing 9.1.x (Drupal ~10.6) sites to
Drupal ~11.4. It is not for starting new projects: start a new project on the
latest ~11.0.0.
```

Its "At a glance" section tells the reader what the upgrade costs them: "Plan an upgrade and QA window, and regression-test the existing flows: sign-in, content authoring, media, Layout Builder, blog, webforms, SEO." A line with one job says so on the first screen, so nobody installs it by mistake.

### Line policy, written in the note

An older line must not grow features, and the note should say where they went. The 9.0.10 and 9.0.15 notes, with the product name replaced:

```text
No additions in this release, All new features will go into the <Distribution>
10.0.x branch
No changes on features in this release, All major changes will go into the
<Distribution> 10.0.x branch
No addition. All new additions will be in <Distribution> ~10.0.0
```

### Lines in the Webship packages

Webship's package repositories make the line explicit in the branch and the tag:

- **webship/patches** has a `11.0.x` branch for Webship 11.0.x and a `12.0.x` branch for Webship 12.0.x and the `website` project template. Only the last segment of the tag moves (`12.0.16`, `12.0.17`). The same upstream change is often released on both lines within minutes, as Chapter 24, Security Releases, shows.
- **webship/drupal-patches** keeps one branch per Drupal core MAJOR.MINOR (`11.4.x`, `12.0.x`), with semantic versions inside the minor (`11.4.0`, `11.4.1`). Because `12.0.x` tags sort above `11.4.x`, each GitHub release is created with `--latest=false` and "Latest" is set by hand.
- **Webship Workspace** versions every package together and publishes in a fixed order: types, bases, providers and plugins, then the core last.

### Where this sits among the big projects

| Project | Lines maintained | How a line is chosen | Upgrade-only line |
|---|---|---|---|
| Drupal core | current and previous minor, previous major | by schedule | no |
| Kubernetes | latest three minors | by schedule | no |
| Linux kernel | stable plus four longterm | by maintainer choice | no |
| TYPO3 | two LTS lines (14, 13), then ELTS | by schedule | no |
| The distribution | up to three lines | by Drupal major | yes, 9.2.x |
| webship/patches | 11.0.x and 12.0.x | by Webship line | no |

## Communicating end of life

An end of life is a release event too, and it deserves the same care as a release note. The best practice is to print the end on every release of the line, then announce it again as it approaches, then say what to do.

### Print the date on the release

Drupal 11.4.0's release node says "Drupal 11.4.x will receive security support until June 2027" and "Drupal 11.3.x will continue to receive security support until December 2026." Django 6.1's notes open with "Mainstream support is expected to end in April 2027. Extended support is expected to end in December 2027." OpenJDK's update notes give a do-not-use-after date: "It is not recommended that this version (27.0.1.1) be used after the next critical patch update scheduled for 2027-01-19." When the date is on the release, nobody can say they were not told.

### Say it again near the end, and say what to do

The distribution's notes carried the upstream end-of-life notices when they mattered to its users:

```text
Drupal 9 is end of life - PSA-2023-11-01
Drush 11 is end of life
What to do about Drupal 9's and Drush 11's end of life?
```

Endings in 2026 show the range of forms. Drupal 10, released 15 December 2022, reaches end of life on 9 December 2026, with 10.6.x as its final minor. PostgreSQL 14 reached end of life on 2026-11-12. Nuxt 3 "reached end of life on 31 July 2026." Strapi's SECURITY.md settles pre-releases in one sentence: "Non-stable releases (RC, Beta, Alpha) are considered End Of Life once the corresponding GA/Stable version is released." Python defines each status on its versions page, ending with "Five years after a release, support ends."

### Notice before you change the schedule

Node.js sets LTS transition dates on the first of the month and changes them "with at least 14 days' notice". A schedule that changes without notice is not a schedule.

### A short end-of-life notice

```markdown
## ShopDemo 1.x reaches end of life on 2027-06-30

- Until then: security fixes only, released on the usual day.
- After then: no releases of any kind. The code and the tags stay available.
- What to do: upgrade to 2.x. The upgrade guide covers 1.4 to 2.0 in one step:
  https://example.com/docs/upgrade-1-to-2
- Who to ask: open an issue with the label `upgrade`.
```

## Backport rules

A backport copies a fix from the newest line to an older one. Every project that maintains lines needs a short written rule for which fixes travel, who moves them, and how the history records it. The best rules fit on a card.

### The Linux kernel's stable rules

The kernel's rules for stable trees, verbatim: "It or an equivalent fix must already exist in Linux mainline (upstream)." "It must be obviously correct and tested." "It cannot be bigger than 100 lines, with context." "It must either fix a real bug that bothers people or just add a device ID." A fix asks for the trip in its own commit, with a trailer: `Cc: stable@vger.kernel.org`, optionally with the target version (`Cc: <stable@vger.kernel.org> # 3.3.x`). The `Fixes:` trailer names the commit that introduced the bug, which also tells the stable team which versions need it.

### Django

Backports are done "exclusively by mergers". The subject carries the branch, and the body names the source commit:

```text
[1.3.x] Fixed #17028 -- Changed diveintopython.org -> diveintopython.net.

Backport of <sha> from main.
```

A script, `scripts/backport.sh`, automates it.

### Ubuntu's Stable Release Updates

Every SRU bug fills a template before a fix reaches a stable release. **[ Impact ]** explains the effect on users and justifies the backport. **[ Test Plan ]** gives "detailed instructions how to reproduce the bug", with automated tests preferred. **[ Where problems could occur ]** asks the author to "Think about what the upload changes in the software", and the risk must never be written as "None" or "Low". **[ Other Info ]** closes it. This is the best risk paragraph in the industry.

### Mesa and TYPO3: the request travels in the commit

Mesa nominates backports with a commit tag, `Cc: mesa-stable`, and collects them on a staging branch. TYPO3 puts the target lines in a footer of the commit, `Releases: main, 14.3`, and states the order: "we always fix things on main first and then backport." Features go to main only.

### Others worth knowing

Node.js keeps a `vN.x-staging` branch per LTS line that only backporters may land on, and a change normally spends at least two weeks in an Alpha or Current release before it is backported. Symfony sends bug fixes to "the oldest maintained branch", and they are "merged up into the newer branches automatically"; Spring Boot forward-merges the same way. Laravel sends all bug fixes to the latest version that supports bug fixes.

### My rule

On the distribution: fix on the newest line first, through its own issue and merge request; carry the fix back only when it is a bug fix, a security fix or a core update the older line needs; never carry a feature back; and say in the older line's note where new features go. On Webship packages: the same change gets its own pull request per branch (the 12.0.17 Entity Embed change and its 11.0.x twin are two PRs), so each branch's `Test patches` run proves it separately.

A backport commit in the standard of Chapter 16 keeps the summary of the original and records its source:

```text
fix: #1234567 Keep the cart when a customer signs in during checkout

Backport of 1a2b3c4 from 3.1.x to 2.4.x.

By: Jane Doe
```

## Template: support table

Use this table on the project page, in the README and in SECURITY.md, and link to it from every release note. Change it on the day a line's status changes, not later.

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

For tools that read it, publish the same data as JSON next to the table. Symfony (`releases.json`) and .NET (`releases.json` with a schema) do:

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

Chapter 30 shows how a train across PHP and Drupal versions is run in practice, with its order and its gates.

## Chapter Summary

- Every support promise has the same shape: full care, security care, a printed end. The windows differ (PHP 2 + 2 years, Python 2 + 3, PostgreSQL 5, OpenSSL LTS at least 5, SQLite to 2050), and the trend in 2026 is toward every line being long-term (Node.js from 27, Django from 2028).
- LTS can be by schedule (Symfony X.4, Wagtail every fourth release, Ubuntu even Aprils), by maintainer choice (the Linux kernel), or sold separately (Java vendors, TYPO3 ELTS, Spring commercial support). Publish both columns.
- A train fixes the date and lets the scope move. Reinhold's six-month proposal, Rust's six weeks and Chrome's two weeks (since September 2026) all keep a slow lane: vendor LTS, Extended Stable, ESR.
- I release up to three maintained lines on the same day, each with its own tag, note and Back to DEV, and I give an upgrade-only line its own "Who is this release for?" section.
- Announce end of life on every release of the line, again near the end, and say what to do; change a schedule only with notice.
- Write backport rules short enough to remember: the kernel's four stable rules, Django's merger-only backports, Ubuntu's SRU template, Mesa's and TYPO3's commit trailers.

## Further reading

- Drupal release process overview: minors, majors and LTS. https://www.drupal.org/about/core/policies/core-release-cycles/release-process-overview
- Drupal core release schedule: support periods and Drupal 10's end. https://www.drupal.org/about/core/policies/core-release-cycles/schedule
- Drupal 11.4.0 release node: support dates printed on the release. https://www.drupal.org/project/drupal/releases/11.4.0
- PHP supported versions. https://www.php.net/supported-versions.php
- PHP release process policy. https://github.com/php/policies/blob/main/release-process.rst
- Python versions and statuses. https://devguide.python.org/versions/
- PEP 602: the annual Python cycle. https://peps.python.org/pep-0602/
- Node.js Release working group: the new schedule. https://github.com/nodejs/Release
- Evolving the Node.js release schedule: odd versions and sustainability. https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule
- Oracle Java SE support roadmap: vendor LTS. https://www.oracle.com/java/technologies/java-se-support-roadmap.html
- Mark Reinhold, Moving Java Forward Faster. https://mreinhold.org/blog/forward-faster
- JEP 3: the JDK release process. https://openjdk.org/jeps/3
- .NET support policy: LTS and STS. https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core
- .NET releases.md. https://github.com/dotnet/core/blob/main/releases.md
- Go release history and support policy. https://go.dev/doc/devel/release
- Rust book, appendix G: the train model. https://doc.rust-lang.org/book/appendix-07-nightly-rust.html
- Rust forge: release process. https://forge.rust-lang.org/release/process.html
- Symfony release process. https://symfony.com/doc/current/contributing/community/releases.html
- Symfony releases and JSON feed. https://symfony.com/releases
- TYPO3 roadmap. https://typo3.org/cms/roadmap
- TYPO3 release API: LTS and ELTS dates. https://get.typo3.org/api/v1/major/
- Wagtail release process: LTS every four releases. https://github.com/wagtail/wagtail/blob/main/docs/releases/release_process.md
- Wagtail release schedule. https://github.com/wagtail/wagtail/wiki/Release-schedule
- Django release process. https://docs.djangoproject.com/en/dev/internals/release-process/
- Django download page: the support table. https://www.djangoproject.com/download/
- Django: the move to an annual release cycle. https://www.djangoproject.com/weblog/2026/aug/10/annual-release-cycle/
- Django 6.1 release notes: support dates at the top. https://docs.djangoproject.com/en/dev/releases/6.1/
- Django committing code: backports. https://docs.djangoproject.com/en/dev/internals/contributing/committing-code/
- Angular releases: cadence and support. https://angular.dev/reference/releases
- Spring Boot supported versions. https://github.com/spring-projects/spring-boot/wiki/Supported-Versions
- Spring Boot generations API: OSS and commercial dates. https://api.spring.io/projects/spring-boot/generations
- Spring support policy. https://spring.io/support-policy
- Ubuntu release cycle: LTS, ESM and Legacy. https://ubuntu.com/about/release-cycle
- Ubuntu SRU bug template. https://ubuntu.com/project/docs/SRU/reference/bug-template/
- Linux kernel releases: the longterm kernels. https://www.kernel.org/category/releases.html
- Linux kernel development process: how LTS is chosen. https://www.kernel.org/doc/html/latest/process/2.Process.html
- Linux kernel stable rules. https://www.kernel.org/doc/html/latest/process/stable-kernel-rules.html
- Kubernetes releases: the latest three minors. https://kubernetes.io/releases/
- Kubernetes release cycle. https://kubernetes.io/releases/release/
- OpenSSL release strategy: LTS every two years. https://openssl-library.org/policies/releasestrat/
- PostgreSQL versioning policy: five years per major. https://www.postgresql.org/support/versioning/
- SQLite long-term support: to 2050. https://sqlite.org/lts.html
- SQLite testing. https://sqlite.org/testing.html
- Qt releasing: minors in April and October, LTS. https://wiki.qt.io/QtReleasing
- Chrome two-week release cycle announcement. https://developer.chrome.com/blog/chrome-two-week-release
- Chromium release cycle: Extended Stable. https://chromium.googlesource.com/chromium/src/+/main/docs/process/release_cycle.md
- What train is it now: Firefox channels and ESR. https://whattrainisitnow.com/
- Firefox release calendar. https://whattrainisitnow.com/calendar
- curl release cycle. https://curl.se/docs/releases.html
- Prometheus release cycle and LTS. https://prometheus.io/docs/introduction/release-cycle/
- GitLab monthly releases. https://handbook.gitlab.com/handbook/engineering/releases/monthly-releases/
- Mesa releasing: stable releases and nominations. https://docs.mesa3d.org/releasing.html
- TYPO3 commit message rules: the Releases footer. https://docs.typo3.org/m/typo3/guide-contributionworkflow/main/en-us/Appendix/CommitMessage.html
- Node.js releases guide: staging and backports. https://github.com/nodejs/node/blob/main/doc/contributing/releases.md
- Laravel releases: support policy. https://laravel.com/docs/13.x/releases
- Nuxt roadmap: Nuxt 3 end of life. https://nuxt.com/docs/4.x/community/roadmap
- Strapi SECURITY.md: pre-releases and end of life. https://github.com/strapi/strapi/blob/develop/SECURITY.md
- OpenJDK 27 release notes: the do-not-use-after date. https://jdk.java.net/27/release-notes
- webship/patches: two maintained lines. https://github.com/webship/patches
- webship/drupal-patches 11.4.1: one branch per core minor. https://github.com/webship/drupal-patches/releases/tag/11.4.1
