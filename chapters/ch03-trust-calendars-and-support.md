# Chapter 3: Trust: Calendars, Support Windows and Honest Stability

---

People do not trust a release because its note says it is good. They trust it because the last ten releases came when they were expected, said what they were, and were supported for as long as promised. Trust is a forecast that keeps coming true.

This chapter is about the three things that make that forecast possible: a published calendar, a support window printed on the release, and statements that say honestly how stable a release is. It closes with the evidence a release can carry, and with the weekly rhythm I adopted for my own cores in December 2026.

---

## Trust is a record, not a claim

Every reader of Chapter 2 asks, sooner or later, three questions that no single note can answer:

1. **When is the next one?** So they can plan the work to take it.
2. **How long will this one be supported?** So they know when they must move.
3. **How far can I rely on it today?** So they can decide whether to take it at all.

The first question is answered by a calendar, the second by a support statement, the third by an honest stability statement. All three are written before the reader needs them, and all three are judged later against what actually happened. A project that publishes a calendar and keeps it earns more trust than one that publishes nothing, and a project that publishes a calendar and misses it loses more. That is why the best projects write their calendars carefully and their exceptions in advance.

## Published calendars

The mature projects in this book publish their dates before the work starts. The dates differ. The habit does not.

| Project | When it releases | Since or note |
|---|---|---|
| Drupal core | patch: first Wednesday; security: third Wednesday | monthly windows |
| PHP | GA in late November | cycle starts first Tuesday of July |
| Python | October, every year | PEP 602 |
| Go | February and August | 3-month freeze before each |
| Rust | every six weeks, on Thursday | train model |
| Ruby | 25 December | every minor since at least 2.5 |
| .NET | November, every year | patches on Patch Tuesday |
| curl | every 8 weeks, on Wednesday | 56-day cycle |
| Microsoft | second Tuesday, 10:00 Pacific | Patch Tuesday |
| Oracle | third Tuesday of Jan, Apr, Jul, Oct | Critical Patch Updates |
| Android | first Monday of the month | security bulletin |
| PostgreSQL | minors: second Thursday of Feb, May, Aug, Nov | "at least once every three months" |
| Chrome | every two weeks | since Chrome 153, September 2026 |

The details behind each row are worth reading, because each project shaped its calendar for its readers.

### The Drupal Wednesdays

The Drupal core release schedule sets two windows a month. The patch window is the first Wednesday, "running 1200 UTC Tuesday to 1200 UTC Thursday", with a commit freeze from 1200 UTC Tuesday. The security window is the third Wednesday: "Release windows for security releases begin at 1200 America/New York (1600 or 1700 UTC depending on the season)." The schedule is published more than a year ahead. As of December 2026 it lists 12.0.0 and 11.5.0 for the week of 7 December 2026, and 12.1.0 and 11.6.0 for the week of 14 June 2027.

### Languages on a calendar

PHP's release process "starts the first Tuesday of July of each year, and nominally runs for 20 weeks", ending in a GA release in late November, with patch releases every four weeks for the first two years. Python's PEP 602 says: "feature versions are released predictably every twelve months, in October every year." Go ships every six months, with the release in the second week of August and February, after a three-month freeze. Rust's release day is Thursday, and the release must "start and finish within the release day (in UTC)". Ruby's minor releases have come out on 25 December: 3.2, 3.3, 3.4 and 4.0 all did. .NET ships a major every November.

### Libraries and vendors on a calendar

curl writes its rhythm in one sentence: "We normally do releases every 8 weeks on Wednesdays." The 56 days are divided into windows: 10 days of cool-down for fixes only, a 21-day feature window, and 25 days of feature freeze. Microsoft ships its security updates on the "Second Tuesday of each month, typically published at 10:00 AM Pacific Time", and an optional preview of next month's non-security fixes in the fourth week, so administrators can test early. SAP's Security Patch Day falls on the same Tuesday, "synchronized with the Security Patch Day of other major software vendors". Oracle: "Critical Patch Updates are released on the third Tuesday of January, April, July, and October." Its next four dates, as published in December 2026, are 19 January, 20 April, 20 July and 19 October 2027. GitLab releases on the third Thursday of every month, and its handbook records that "GitLab has been releasing every month for the last 172 months straight!"

### Browsers on faster trains

Browser calendars moved in 2026. Chrome announced: "Starting September 2026, Chrome will move to a two-week release cycle, from the current four-week cycle." The first release on the new cycle was Chrome 153 on 8 September 2026. "Extended Stable will continue with its existing eight-week cycle." Firefox's published calendar, as of December 2026, shows release days 14 days apart (163 on 12 January 2027, 164 on 26 January). The page states no cadence in words; the spacing is read from the dates.

### A calendar you can compute

A rule such as "the second Tuesday" is easy to state and easy to get wrong in a script. The same small function computes all of them:

```python
import calendar
from datetime import date


def nth_weekday(year: int, month: int, weekday: int, n: int) -> date:
    """weekday: calendar.MONDAY ... calendar.SUNDAY; n: 1 for the first."""
    first = date(year, month, 1)
    offset = (weekday - first.weekday()) % 7
    return first.replace(day=1 + offset + 7 * (n - 1))


print(nth_weekday(2026, 12, calendar.TUESDAY, 2))    # Patch Tuesday: 2026-12-08
print(nth_weekday(2026, 12, calendar.WEDNESDAY, 1))  # Drupal patch: 2026-12-02
print(nth_weekday(2026, 12, calendar.WEDNESDAY, 3))  # Drupal security: 2026-12-16
print(nth_weekday(2027, 1, calendar.TUESDAY, 3))     # Oracle CPU: 2027-01-19
```

### The date is fixed, the scope is not

A calendar only works if the date wins over the feature. Mark Reinhold, proposing OpenJDK's six-month train in 2017, stated the rule: "Any particular feature, large or small, is merged only when it's nearly finished. If a feature misses the current train then that's unfortunate but it's not the end of the world, since the next train will already be waiting". Rust's book says the same of its train: "every six weeks, a release 'leaves the station'". The Linux kernel has a two-week merge window, and after it closes, "only patches which fix problems should be submitted to the mainline."

A fixed date still needs judgement at the end. Linus Torvalds' mail for Linux 6.18 shows the judgement in plain words: "there was nothing that made me feel like this needs more time to cook. So 6.18 is tagged and pushed out."

### Write the exceptions into the calendar

A calendar that pretends nothing can change will be broken, and the reader will remember. The good ones write the exceptions in:

- Drupal: "Not all core security windows will include a core security release," so sites should be ready whenever one is announced.
- .NET: patches ship on Patch Tuesday, "however there is no guarantee that there will be a .NET release on any given Patch Tuesday".
- Microsoft ships out-of-band updates "as needed"; Oracle issues Security Alerts for emergencies.
- Fedora holds a Go/No-Go meeting against written release criteria. When the answer is no, it says so and gives a new date: "due to outstanding blocker bugs F44 Final was declared NO-GO in today's Go/No-GO meeting".

An announced No-Go is a kept promise of a different kind: the project promised to ship only what met its criteria, and it did.

## Support windows printed on the release

The second question, "how long?", is best answered on the release itself, where the reader already is.

Drupal does this in its release notes. From the 11.4.0 node: "Drupal 11.4.x will receive security support until June 2027." And in the same note: "Drupal 11.3.x will continue to receive security support until December 2026." A reader on 11.3 learns their deadline from the note of the release that replaces them.

OpenJDK puts an expiry date on each update: "It is not recommended that this version (27.0.1.1) be used after the next critical patch update scheduled for 2027-01-19."

### Support tables

Several projects publish a table that every release refers to. PHP's supported-versions page, as of 8 December 2026:

| Branch | Initial release | Active support until | Security support until |
|---|---|---|---|
| 8.2 | 8 Dec 2022 | 31 Dec 2024 | 31 Dec 2026 |
| 8.3 | 23 Nov 2023 | 31 Dec 2025 | 31 Dec 2027 |
| 8.4 | 21 Nov 2024 | 31 Dec 2026 | 31 Dec 2028 |
| 8.5 | 20 Nov 2025 | 31 Dec 2027 | 31 Dec 2029 |
| 8.6 | 19 Nov 2026 | 31 Dec 2028 | 31 Dec 2030 |

The rule behind it is two sentences: "Each release branch of PHP is fully supported for two years from its initial stable release." After that, "each branch is then supported for two additional years for critical security issues only." Support ends on 31 December, not on the anniversary, which makes the table easy to remember.

Other projects state the rule and let the reader work out the dates:

| Project | Support rule (as of December 2026) |
|---|---|
| Drupal core | each major "between 4 and 4.5 years" |
| Python | 2 years of bugfixes, then 3 years of security fixes |
| Go | "until there are two newer major releases" |
| .NET | even versions LTS 3 years; odd versions STS 2 years |
| Ubuntu | LTS: 5 years standard, 10 with ESM |
| PostgreSQL | 5 years per major |
| FreeBSD | from 15 on, each stable branch 4 years |
| OpenBSD | "the two most recent OpenBSD releases" |
| Linux | longterm kernels, each with a projected end of life |

Python's version page names each status in a sentence, which is the clearest support vocabulary I know. **Bugfix**, then **security**: "After two years (18 months for versions before 3.13), only security fixes are accepted and no more binaries are released." Then **end-of-life**: "Five years after a release, support ends."

### A support statement you can copy

For a small project, the support statement can be four lines at the end of each note, and one file in the repository:

```markdown
### Support

- 2.4.x: bug and security fixes until the release of 2.6.0.
- 2.3.x: security fixes only, until 2027-06-30.
- 2.2.x and older: end of life. Upgrade to 2.4.x.
```

.NET publishes its release data as JSON as well as Markdown, so tools can read it. A small project can do the same. The shape below is a sketch, not a standard:

```json
{
  "product": "acme/shopdemo",
  "lines": [
    { "line": "2.4", "status": "bugfix", "latest": "2.4.1",
      "security_until": "2027-12-31" },
    { "line": "2.3", "status": "security", "latest": "2.3.9",
      "security_until": "2027-06-30" },
    { "line": "2.2", "status": "end-of-life", "latest": "2.2.14",
      "security_until": "2026-06-30" }
  ]
}
```

### Several lines at once

Supporting more than one line is a promise that costs work every release. The distribution I release has done it for most of its life. In 2018, three lines were maintained at once (8.x-4, 8.x-5 and 8.x-6), and on 2018-11-01 two of them were released the same day, with the third the next day. In November 2026, three lines were released on one day: 11.0.5, 10.1.5 and 9.2.4, on 2026-11-27. Each line has a reason to exist that its note states. The 9.2 line exists so that older sites can reach Drupal 11.4; its notes say who it is for (Chapter 2).

## Honest stability statements

The third question, "how far can I rely on it today?", is where trust is most easily lost. A release that sounds more stable than it is will be found out. A release that says exactly how stable it is will be forgiven its limits.

### Say what a pre-release is not

Chapter 1 quoted the first alpha of the distribution's 10.0 line. Its two warnings are the shortest honest stability statement I have written:

```markdown
### Only for testing!. Do not use in production or live sites yet!.

### No Update/Upgrade path at this time yet!. An update path will be
managed when the stable 10.0.0 goes out!.
```

The first line says who must not use it. The second says what is missing, and when it will come. Android says the same of its betas in a single clause: the builds "aren't Compatibility Test Suite (CTS)-approved".

### Say what a stable release still depends on

A stable release can still rest on parts that are not stable, and the reader deserves to know which. The 11.0.0 note of the distribution has a section titled "Stability of 11.0.0". It explains that the stable release still needs `minimum-stability: dev`, because four upstream packages have no stable release yet. For each one, it names the package, its newest release, and the upstream issue that asks for a stable. A reader who sees `dev` in their lock file knows why, and knows where to follow it.

A section of that kind can be copied as it is:

```markdown
### Stability of ShopDemo 3.0.0

ShopDemo 3.0.0 is stable. It still needs `"minimum-stability": "dev"`,
because two packages it requires have no stable release yet:

- acme/payment-bridge: newest release 2.0.0-beta4.
  Upstream issue asking for a stable: https://example.com/issues/123
- acme/media-tools: newest release 1.3.0-rc1.
  Upstream issue asking for a stable: https://example.com/issues/456

When both have stable releases, a patch release will drop the setting.
```

### Say what a release does not include

Drupal's security release 11.4.14 does something uncommon. Its "Important update information" names what the release leaves out: "Symfony has issued a security update today that is not included in this release", "Sites are responsible for managing third-party dependency updates." and "It is recommended that you update Symfony along with this release." Without those three sentences, a site owner would update Drupal and believe they were safe.

Debian's point releases are equally careful about what they are: "Please note that the point release does not constitute a new version of Debian 13 but only updates some of the packages included."

### Say when something was taken back

Zoom's release notes for 30 November 2026 (iOS 7.2.6) record a retraction: two new FIPS policies were pulled and "will return in an upcoming release". Foundation's 6.9 note explains why a change was deferred: moving `@include` to `@use` "will need to be moved to the F7 release". Every Windows update article has a Known issues block, with Symptoms, Workaround and Next steps. Each of these admits a limit in public, and each makes the next note more believable.

### Say which rule you follow

TypeScript says plainly that it does not follow SemVer, and what it promises instead: "no breaking changes after a stable release". A reader who pins `major.minor` because of that sentence will not be surprised. A declared rule, even an unusual one, is better than an assumed one.

## Line-policy statements

When a project keeps more than one line, the reader needs to know what each line will accept. Otherwise they wait for a feature on a line that will never get it.

The 9.0.10 note of the distribution says it in two lines:

```markdown
No additions in this release, All new features will go into the
**10.0.x** branch

No changes on features in this release, All major changes will go into
the **10.0.x** branch
```

The 9.0.15 note repeats it: "No addition. All new additions will be in ~10.0.0".

The large projects write the same policy as a rule:

- PHP: "No feature addition after final x.y.0 release (or x.0.0)."
- Go: minor releases "don't introduce new APIs".
- Linux stable: a patch "must either fix a real bug that bothers people or just add a device ID", and "It cannot be bigger than 100 lines, with context."
- Ubuntu's Stable Release Updates require an **[ Impact ]**, a **[ Test Plan ]** and a **[ Where problems could occur ]** section, and the risk must never be written as "None" or "Low".

The rule and the note line do the same job at two distances. The rule tells contributors what to send. The note line tells users what to expect.

## End-of-life notices

The end of support is the one release event that every user of a line will meet. It deserves its own notice, written early, and repeated in the notes of every release that comes before it.

The distribution's notes carried end-of-life notices for the platforms beneath it: "Drupal 9 is end of life", with a link to the public service announcement PSA-2023-11-01, "Drush 11 is end of life", and "What to do about Drupal 9's and Drush 11's end of life?". The reader of a distribution often learns about the end of its platform from the distribution, so the distribution must say it.

The large projects publish the dates far ahead:

- Drupal 10 (released 15 December 2022) reaches end of life on 9 December 2026, with 10.6.x as its final minor.
- PostgreSQL 14 reached end of life on 2026-11-12.
- .NET 8 and .NET 9 both reached end of support on 2026-11-10.
- Ruby names its phases ("normal maintenance", "legacy maintenance", "eol") and publishes the expected end date of each line, for example 3.3 until 2027-03-31.
- GitHub's REST API versions are "supported for 24 months after a newer API version is released."

An end-of-life notice should answer the same three questions as any note: what ends, who is affected, and what to do. The 9.2 line of the distribution is my answer to the third question for older sites: a line whose only purpose is the upgrade path.

## Trust and evidence

A calendar, a support window and an honest statement are promises. Evidence is what lets a reader check them. The rule I keep is short: **evidence over badges**.

### The note shows the tests

For eight years, the notes of the distribution have linked the automated functional test suite and its Gherkin features: 127 notes carry those two links. The CI result is shown at the top of the note, first as a Travis CI build link, then as a CircleCI badge, and from 11.0 as a git.drupalcode.org pipeline badge. Since 8.x-4.05 the update instructions themselves have been written in Gherkin:

```gherkin
When we run drush "updb" or go to "/update.php"
Then we should see the steps of updates.
When we run drush "updb" or go to "/update.php" again
Then we will have the site update with the new 8.4.05 version
```

### A green badge is not a green build

The badge is a summary, and a summary can hide a failure. The release agents carry the rule that came from that lesson: "an overall-green pipeline is not a green build", because some jobs are allowed to fail. Before I tag, the per-job status is read, not the badge. "Re-running one failed job proves nothing (stale dependency lock); trigger a genuinely new pipeline." Chapter 7, Pre-Release: The Gates Before the Tag, sets out the full list.

### Numbers in the note

Evidence is strongest when it is a number a reader can repeat. Some from the releases in this book:

- webship-js 2.0.11: every one of the 425 built-in steps through a feature, in Chromium, Firefox and WebKit, on Node 20, 22 and 24.
- A fix to a project template: "Validated by 5/5 browser installs".
- The first book's release: its page count, and "The EPUB passes epubcheck with no errors or warnings."

### Evidence the large projects ship

The large projects test their users' code, not only their own. Rust runs Crater, "a tool for compiling and running tests for every crate on crates.io", on every new beta. Debian's autopkgtest regressions can block a package from migrating to testing. Kubernetes has a Release Signal role whose job is to say whether CI is green. For artefacts, the OpenSSF Scorecard checks for signed releases and SLSA provenance, and reproducible builds let anyone check that an artefact matches its source: "A build is reproducible if given the same source code, build environment and build instructions, any party can recreate bit-by-bit identical copies of all specified artifacts."

Webship's version of "test your users' code" is the step packs. A step pack is proved from its tarball on a real project before it is published, and a new webship-js is checked against the packs. The 2.0.12 note says: "every step pack dry-runs with 0 undefined and 0 ambiguous steps on this release."

## Weekly core releases

My own calendar changed in December 2026, and the reason is in the numbers.

During the 1.0.0 ladder and the ten testing rounds that followed, Webship Workspace published 71 releases in 28 days, from v1.0.0-beta2 on 2026-11-09 to v1.0.68 on 2026-12-06. webship-js went from 2.0.7 to 2.0.20 in 17 days. Every one of those releases was real, tested and documented. But a user who updates on Monday and finds three new versions by Friday cannot plan.

So since 2026-12-07 the rule is: **webship-js and the Workspace core release once a week; step packs and plugins release when they are ready.** The cores are what everyone installs, and they get a rhythm. A pack or a plugin is used by the people of one platform, and it goes out when its own work is done and proved.

The first weekly releases show how the rhythm works. On 2026-12-08 the notes for Workspace core 1.0.69 (four merged pull requests since v1.0.68) and webship-js 2.0.21 (29 commits since 2.0.20) were drafted, with the release page body, the banner and the line for `releases.md`. Nothing was tagged that day. Anything merged before release day was added. Workspace 1.0.69 shipped on 2026-12-11 and webship-js 2.0.21 on 2026-12-12. That is a small train: the date is set, and what is ready rides it.

The record also shows that a rhythm is easier to state than to keep. Between 2026-12-11 and 2026-12-19 the Workspace core published six releases, 1.0.69 to 1.0.74, while webship-js kept to one. A fix that users need does not wait for the train. The rule still holds as the default, and every extra release has its own note.

Weekly is not unusual. In 2026 Chrome moved to two weeks, Firefox's calendar shows two weeks, and Laravel releases minor and patch versions weekly. What matters is not the length of the interval but that it is published and kept.

## Webship among the big projects

| Project | Calendar | Support statement | Stability statement |
|---|---|---|---|
| Drupal core | first and third Wednesdays | on every release node | "Important update information" |
| PHP | November GA, 4-week patches | supported-versions table | `UPGRADING` file |
| Rust | six weeks, Thursday | stable only | "Compatibility Notes" |
| curl | 8 weeks, Wednesday | versions page | changes, bugfixes, refs |
| Microsoft | second Tuesday | lifecycle pages | KB "Known issues" |
| Webship cores | weekly, since 2026-12-07 | the lines named in each note | "Stability of ...", "Upgrading from" |

## Chapter Summary

- Trust comes from a record: releases that arrived when expected, said what they were, and were supported as promised.
- Publish the calendar before the work starts: Drupal's Wednesdays, PHP's November, Python's October, Go's February and August, Rust's six weeks, Ruby's 25 December, .NET's November, curl's eight-week Wednesdays, Microsoft's second Tuesday, Oracle's quarterly Critical Patch Updates.
- Fix the date, not the scope. What misses the train takes the next one. Write the exceptions into the calendar, and announce a No-Go with a new date.
- Print the support window on the release ("will receive security support until June 2027"), keep a support table, and use plain status words: bugfix, security, end of life.
- State stability honestly: what a pre-release is not ("Only for testing!"), what a stable release still depends on ("Stability of 11.0.0"), what a release does not include, and what was taken back.
- Say what each line accepts ("No additions in this release"), and announce end of life early and often.
- Show evidence, not badges: per-job status, tests linked from the note, numbers a reader can repeat.
- Since 2026-12-07, webship-js and the Workspace core release once a week; packs and plugins release when ready.

## Further reading

- Drupal core release schedule. https://www.drupal.org/about/core/policies/core-release-cycles/schedule
- Drupal release process overview. https://www.drupal.org/about/core/policies/core-release-cycles/release-process-overview
- Drupal 11.4.0 release node. https://www.drupal.org/project/drupal/releases/11.4.0
- Drupal 11.4.14 security release node. https://www.drupal.org/project/drupal/releases/11.4.14
- PHP release process. https://github.com/php/policies/blob/main/release-process.rst
- PHP supported versions. https://www.php.net/supported-versions.php
- PEP 602: annual release cycle for Python. https://peps.python.org/pep-0602/
- Status of Python versions. https://devguide.python.org/versions/
- Go release cycle. https://go.dev/wiki/Go-Release-Cycle
- Go release history and support policy. https://go.dev/doc/devel/release
- Rust book: how Rust is made. https://doc.rust-lang.org/book/appendix-07-nightly-rust.html
- Rust Forge: release process. https://forge.rust-lang.org/release/process.html
- Ruby branches and maintenance status. https://www.ruby-lang.org/en/downloads/branches/
- .NET support policy. https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core
- .NET release notes. https://github.com/dotnet/core/tree/main/release-notes
- curl release procedure. https://github.com/curl/curl/blob/master/docs/RELEASE-PROCEDURE.md
- curl releases. https://curl.se/docs/releases.html
- Windows release cycle. https://learn.microsoft.com/en-us/windows/deployment/update/release-cycle
- Windows release health. https://learn.microsoft.com/en-us/windows/release-health/
- Windows KB5135566. https://support.microsoft.com/help/5135566
- Microsoft Security Update Guide release notes. https://msrc.microsoft.com/update-guide/releaseNote
- Oracle Critical Patch Updates and Security Alerts. https://www.oracle.com/security-alerts/
- Android Security Bulletin overview. https://source.android.com/docs/security/bulletin/asb-overview
- PostgreSQL versioning policy. https://www.postgresql.org/support/versioning/
- Chrome two-week release cycle. https://developer.chrome.com/blog/chrome-two-week-release
- Chromium release cycle. https://chromium.googlesource.com/chromium/src/+/main/docs/process/release_cycle.md
- Firefox release calendar. https://whattrainisitnow.com/calendar
- GitLab monthly releases. https://handbook.gitlab.com/handbook/engineering/releases/monthly-releases/
- Mark Reinhold: Moving Java Forward Faster. https://mreinhold.org/blog/forward-faster
- OpenJDK JEP 3: JDK release process. https://openjdk.org/jeps/3
- JDK 27 release notes. https://jdk.java.net/27/release-notes
- Linux kernel development process. https://www.kernel.org/doc/html/latest/process/2.Process.html
- Linux kernel releases. https://www.kernel.org/category/releases.html
- Linux stable kernel rules. https://www.kernel.org/doc/html/latest/process/stable-kernel-rules.html
- Linux 6.18 release mail. https://lkml.iu.edu/2511.3/03963.html
- Fedora test-announce (Go/No-Go). https://lists.fedoraproject.org/archives/list/test-announce@lists.fedoraproject.org/latest
- Fedora Go/No-Go meeting. https://www.fedoraproject.org/wiki/Go_No_Go_Meeting
- Ubuntu release cycle. https://ubuntu.com/about/release-cycle
- Ubuntu SRU bug template. https://ubuntu.com/project/docs/SRU/reference/bug-template/
- FreeBSD security information. https://www.freebsd.org/security/
- OpenBSD FAQ 5. https://www.openbsd.org/faq/faq5.html
- Debian 13.8 point release. https://www.debian.org/News/2026/20261121
- Zoom Workplace release notes. https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0061222
- Foundation 6.9.0 release. https://github.com/foundation/yeti/releases/tag/v6.9.0
- Android 16 release notes. https://developer.android.com/about/versions/16/release-notes
- TypeScript issue #14116 on semantic versioning. https://github.com/microsoft/TypeScript/issues/14116
- GitHub REST API versions. https://docs.github.com/en/rest/about-the-rest-api/api-versions
- Rust Crater. https://rustc-dev-guide.rust-lang.org/tests/crater.html
- Debian CI (autopkgtest). https://ci.debian.net/doc/
- Kubernetes release team. https://github.com/kubernetes/sig-release/blob/master/release-team/README.md
- OpenSSF Scorecard checks. https://github.com/ossf/scorecard/blob/main/docs/checks.md
- Reproducible builds: definition. https://reproducible-builds.org/docs/definition/
- webship-js releases. https://github.com/webship/webship-js/releases
- Webship Workspace releases. https://github.com/webship/workspace/releases
