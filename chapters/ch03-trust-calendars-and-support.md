# Chapter 3: Trust: Calendars, Support Windows and Honest Stability

---

A shop runs its checkout on ShopDemo 2.3. Its developer wants to plan the next quarter. When will 2.5 come out? How long will 2.3 get security fixes? Is the 3.0 beta safe to try on staging? The project's pages answer none of these questions, so the developer pins 2.3 and stops reading the notes. The project has not lost a user yet. It has lost the user's trust.

People do not trust a release because its note says it is good. They trust it because the last releases came when expected, said what they were, and were supported as long as promised. Trust is a forecast that keeps coming true.

This chapter covers what makes that forecast possible: a published calendar, a support window printed on the release, and an honest statement of how stable a release is. It closes with the evidence a release can carry.

---

## Three questions no single note answers

Sooner or later every reader asks three things:

1. **When is the next one?** So they can plan the work to take it.
2. **How long will this one be supported?** So they know when they must move.
3. **How far can I rely on it today?** So they can decide whether to take it at all.

A calendar answers the first, a support statement the second, an honest stability statement the third. All three are written before the reader needs them, and judged later against what happened.

A project that publishes a calendar and keeps it earns more trust than one that publishes nothing. A project that publishes one and misses it loses more. So write calendars carefully, and write the exceptions in advance.

## Publish the calendar

Mature projects publish their dates before the work starts. The dates differ. The habit does not.

| Project | When it releases |
|---|---|
| Drupal core | patch: first Wednesday; security: third Wednesday |
| PHP | GA in late November |
| Python | October, every year (PEP 602) |
| Go | February and August |
| Rust | every six weeks, on Thursday |
| curl | every 8 weeks, on Wednesday |
| Microsoft | second Tuesday of the month |
| Oracle | third Tuesday of Jan, Apr, Jul, Oct |
| PostgreSQL | minors: second Thursday of Feb, May, Aug, Nov |

Each project shaped its calendar for its readers. Drupal's security window starts at 1200 America/New York. curl divides its 56 days into windows: a cool-down for fixes only, a feature window, and a feature freeze. Microsoft also ships an optional preview of next month's non-security fixes, so administrators can test early.

Calendars can also change, and the change is announced like a release. Chrome announced its move from a four-week to a two-week cycle starting September 2026, and said that Extended Stable would keep its eight-week cycle.

### A calendar you can compute

A rule such as "the second Tuesday" is easy to state and easy to get wrong in a script. One small function computes them all:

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

### Fix the date, not the scope

A calendar works only if the date wins over the feature. Mark Reinhold, proposing OpenJDK's six-month train in 2017, put it plainly: "If a feature misses the current train then that's unfortunate but it's not the end of the world, since the next train will already be waiting". The Linux kernel has a two-week merge window. After it closes, "only patches which fix problems should be submitted to the mainline."

A fixed date still needs judgement at the end. Linus Torvalds' mail for Linux 6.18 says it in plain words: "there was nothing that made me feel like this needs more time to cook. So 6.18 is tagged and pushed out."

### Write the exceptions into the calendar

A calendar that pretends nothing can change will break, and the reader will remember. Good calendars write the exceptions in.

Drupal says that "Not all core security windows will include a core security release," so sites should be ready whenever one is announced. .NET ships patches on Patch Tuesday but gives "no guarantee that there will be a .NET release on any given Patch Tuesday". Microsoft ships out-of-band updates as needed.

Fedora holds a Go/No-Go meeting against written release criteria. When the answer is no, it says so and gives a new date. An announced No-Go is a kept promise of another kind: the project promised to ship only what met its criteria, and it did.

### Choose a rhythm users can follow

A team that releases several times a day can still leave users behind. A user who updates on Monday and finds three new versions by Friday cannot plan. A fixed rhythm, such as once a week for the core package, gives them something to plan around. Smaller add-ons can still go out when they are ready.

Keep one exception: a fix that users need does not wait for the train. Give it its own release and its own note. The rhythm stays the default.

The length of the interval matters less than publishing it and keeping it. Laravel releases minor and patch versions weekly. Python releases a feature version once a year. Both are predictable.

## Print the support window on the release

The second question, "how long?", is best answered on the release itself, where the reader already is.

Drupal does this in its release notes. The 11.4.0 note says: "Drupal 11.4.x will receive security support until June 2027." The same note says that 11.3.x will receive security support until December 2026. A reader on 11.3 learns their deadline from the note of the release that replaces them.

OpenJDK puts an expiry date on each update: "It is not recommended that this version (27.0.1.1) be used after the next critical patch update scheduled for 2027-01-19."

### Keep a support table

Several projects publish a table that every release refers to. PHP's rule is two sentences: "Each release branch of PHP is fully supported for two years from its initial stable release." After that, "each branch is then supported for two additional years for critical security issues only." Support ends on 31 December, not on the anniversary, so the table is easy to remember.

Other projects state the rule and let the reader work out the dates:

| Project | Support rule |
|---|---|
| Python | 2 years of bugfixes, then 3 years of security fixes |
| Go | until there are two newer major releases |
| .NET | even versions LTS 3 years; odd versions STS 2 years |
| Ubuntu | LTS: 5 years standard, 10 with ESM |
| PostgreSQL | 5 years per major |

Python names each status in a plain word: **bugfix**, then **security**, then **end-of-life**. It is a clear vocabulary to copy.

### A support statement you can copy

For a small project, the support statement can be a few lines at the end of each note, and one file in the repository:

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
      "security_until": "2027-06-30" }
  ]
}
```

### Several lines cost work

Supporting more than one line costs work on every release. A large Drupal distribution often releases two or three lines on the same day. Each line should have a reason to exist that its note states. A line kept only so older sites can reach a newer platform should say so (Chapter 2).

## State stability honestly

The third question, "how far can I rely on it today?", is where trust is lost most easily. A release that sounds more stable than it is will be found out. A release that says how stable it is will be forgiven its limits.

### Say what a pre-release is not

Chapter 1 gave a short pre-release warning: "For testing only. Do not use on a live site." and "There is no update path from this release." The first line says who must not use it. The second says what is missing. Android says the same of its betas in one clause: the builds "aren't Compatibility Test Suite (CTS)-approved".

### Say what a stable release still depends on

A stable release can still rest on parts that are not stable. The reader should know which. A section of this kind can be copied as is:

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

A reader who sees `dev` in their lock file knows why, and knows where to follow it.

### Say what a release does not include

Drupal's security release 11.4.14 names what it leaves out: "Symfony has issued a security update today that is not included in this release", and "It is recommended that you update Symfony along with this release." Without those sentences, a site owner would update Drupal and think they were safe.

### Say when something was taken back

A retraction belongs in the note too. Zoom's iOS notes for 30 November 2026 record two new policies that were pulled and "will return in an upcoming release". Every Windows update article has a Known issues block. Each admits a limit in public, and each makes the next note more believable.

### Say which rule you follow

TypeScript says plainly that it does not follow SemVer, and what it promises instead: "no breaking changes after a stable release". A declared rule, even an unusual one, is better than an assumed one.

## Say what each line accepts

When a project keeps more than one line, the reader needs to know what each line accepts. Otherwise they wait for a feature on a line that will never get it. One sentence in the note is enough:

```markdown
No new features or feature changes in 9.0.x. They go into 10.0.x.
```

The large projects write the same policy as a rule. PHP: "No feature addition after final x.y.0 release (or x.0.0)." Go's minor releases "don't introduce new APIs". Linux stable patches must fix "a real bug that bothers people or just add a device ID". Ubuntu's Stable Release Updates require a "Where problems could occur" section, and the risk may never be written as "None".

The rule and the note line do the same job at two distances. The rule tells contributors what to send. The note line tells users what to expect.

## Announce the end early

The end of support is the one release event every user of a line will meet. Give it its own notice, written early and repeated in every note before it.

The large projects publish these dates far ahead. Drupal 10 reaches end of life on 9 December 2026. PostgreSQL 14 reached end of life on 2026-11-12. Ruby names its phases ("normal maintenance", "legacy maintenance", "eol") and publishes the expected end date of each line.

A distribution must also announce the end of the platforms beneath it. Its readers often learn that a PHP, Drupal or Node.js version is ending from the distribution, not from the platform.

An end-of-life notice answers the same three questions as any note: what ends, who is affected, and what to do.

## Show evidence, not badges

A calendar, a support window and an honest statement are promises. Evidence lets a reader check them.

### A green badge is not a green build

A badge is a summary, and a summary can hide a failure. Some CI jobs are allowed to fail, and the overall pipeline still shows green. Before the tag, read the per-job status, not the badge. Re-running one failed job proves little; trigger a new pipeline. Chapter 7 sets out the full list of gates.

### Put the proof in the note

Evidence is strongest as a number a reader can repeat: "Validated by 5/5 browser installs", or "tested in Chromium, Firefox and WebKit". Link the test suite from the note, so a reader can see what was checked.

### Test your users' code

The large projects test their users' code, not only their own. Rust runs Crater, which compiles and tests every crate on crates.io, on each new beta. Debian's autopkgtest regressions can block a package from migrating to testing. A plugin host can do the same at a smaller scale: run the main plugins against the release candidate before tagging.

For artefacts, reproducible builds let anyone check that an artefact matches its source. Chapter 8 covers signing and provenance.

## What to take away

- Trust comes from a record: releases that arrived when expected, said what they were, and were supported as promised.
- Publish the calendar, fix the date rather than the scope, and write the exceptions in advance.
- Print the support window on the release, keep a support table, and use plain status words: bugfix, security, end of life.
- State stability honestly: what a pre-release is not, what a stable release still depends on, and what was left out or taken back.
- Say what each line accepts, and announce end of life early and often.
- Show evidence, not badges: per-job status and numbers a reader can repeat.

## Further reading

- Drupal core release schedule. https://www.drupal.org/about/core/policies/core-release-cycles/schedule
- PHP supported versions. https://www.php.net/supported-versions.php
- Status of Python versions. https://devguide.python.org/versions/
- Mark Reinhold: Moving Java Forward Faster. https://mreinhold.org/blog/forward-faster
- curl release procedure. https://github.com/curl/curl/blob/master/docs/RELEASE-PROCEDURE.md
- Reproducible builds: definition. https://reproducible-builds.org/docs/definition/
