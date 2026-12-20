# Chapter 21: Operating Systems, Mobile and Browsers

---

Operating systems, phones and browsers run on more machines than any other software. Their release teams cannot ask every user to read a changelog, cannot test every device, and cannot take back an installed update. So they have the most explicit release rules in the industry: merge windows, staged freezes, fixed patch days, risk paragraphs, known-issue blocks, staged rollouts and permanent credit pages.

This chapter reads those rules from the projects' own pages, as they stood on 2026-12-09. Several changed during 2026, and the text marks those facts. At the end, a comparison table places the way I and the Webship team release among them. A distribution or a test framework is not an operating system. The same questions still come up at every scale: when does the train leave, what may still board, who says go, what do we tell the reader, and who gets the credit.

---

## The Linux kernel

The kernel is the reference for a release process that runs on a calendar, not on a feature list.

### Merge window and release candidates

The process document: "The merge window lasts for approximately two weeks." After it closes, "Over the next six to ten weeks, only patches which fix problems should be submitted to the mainline." Linus Torvalds tags a release candidate (`-rc1`, `-rc2`, and so on) about once a week, and the final release usually follows rc6 to rc9. A mainline release comes every 9 to 10 weeks.

Features do not set the date. A feature that misses the merge window waits about ten weeks for the next one.

### Stable rules

Fixes for released kernels go through the stable team. Its rules fit on one screen. Verbatim:

- "It or an equivalent fix must already exist in Linux mainline (upstream)."
- "It must be obviously correct and tested."
- "It cannot be bigger than 100 lines, with context."
- "It must either fix a real bug that bothers people or just add a device ID."

A patch asks for a backport with a tag in its own message, `Cc: stable@vger.kernel.org`, and may name the oldest series it applies to.

### The release mail and the shortlog

Linus announces each release in a plain mail. Linux 6.18 (30 November 2025) opens: "So I'll have to admit that I'd have been happier with slightly less bugfixing noise in this last week of the release, but while there's a few more fixes than I would hope for, there was nothing that made me feel like this needs more time to cook. So 6.18 is tagged and pushed out."

Then comes a shortlog grouped by author, with a commit count per name and one line per commit:

```text
Achim Gratz (1):
      iio: pressure: bmp280: correct meas_time_us calculation
```

The stable maintainers write shorter mails. Greg Kroah-Hartman's 6.12.12 announcement says first who must act: "All users of the 6.12 kernel series must upgrade."

### Trailers

Kernel commit messages use the imperative mood ("Describe your changes in imperative mood") and a subject of the form `subsystem: summary phrase` of "no more than 70-75 characters". Credit and history go into trailers at the end of the message. A commit in that shape, with sample names:

```text
net: example: fix a use-after-free on device removal

Free the queue only after the last reader has gone. The old order
let a reader touch freed memory when the device was unplugged.

Fixes: 0123456789ab ("net: example: add device removal")
Reported-by: John Doe <john@example.com>
Tested-by: Jane Doe <jane@example.com>
Reviewed-by: editor1 <editor1@example.com>
Signed-off-by: Jane Doe <jane@example.com>
Cc: stable@vger.kernel.org # 6.12.x
```

The kernel documents each tag. "The Reported-by tag gives credit to people who find bugs and report them." "A Tested-by: tag indicates that the patch has been successfully tested (in some environment) by the person named." `Reviewed-by:` means the patch "has been reviewed and found acceptable". `Co-developed-by:` must be followed by that co-author's `Signed-off-by:`. `Fixes:` names the commit that introduced the bug, which also tells the stable team which series need the fix.

The regression rule sits beside them. The regression guide opens with "We don't cause regressions", asks for `Closes:` tags that point to every report, and a bot (regzbot) tracks open regressions.

### Longterm kernels

Long-term support is not promised in advance. A kernel becomes "long term" when a maintainer has both the need and the time. As of December 2026 the longterm kernels are 6.18 (released 2025-11-30, projected end of life December 2028), 6.12 (December 2028), 6.6 (December 2027) and 6.1 (December 2027).

## Debian

Debian closes the door slowly and leaves a written way through it.

### Freezes in stages

The freeze policy has four steps. A Transition and Toolchain Freeze ("it's no longer appropriate to start new transitions"). A Soft Freeze ("only small, targeted fixes are appropriate"). A Hard Freeze ("key packages and packages without autopkgtest will be treated as in the Full Freeze"). A Full Freeze ("all packages can only migrate to testing after manual review by the release team").

Freeze dates are time-based; Debian adopted time-based freezes in 2009. Release dates are not. The trixie hard freeze began on 2025-05-15, and the full freeze was dated later.

### Unblock bugs

An exception is a bug with a diff. The maintainer prepares a source debdiff between testing and unstable and files it: "Use `reportbug` to report an unblock bug against the `release.debian.org` meta-package".

```bash
reportbug release.debian.org
```

So the record of why a package moved during a freeze is public, searchable and permanent.

### The release notes as a book

The Debian 13 (trixie) release notes have eight chapters: Introduction; What's new; Installation System; Upgrades from Debian 12; Issues to be aware of for trixie; More information; Managing your bookworm system before the upgrade; Contributors to the Release Notes. The introduction asks readers to file errors as bugs against the `release-notes` package. The notes are a maintained document with their own tracker and credits ("Many thanks to all the translators!").

The release team also keeps a public checklist. It opens "The following things need to be done for a release:" and lists items such as "Ensure that updates to the release-notes appear on the website" and "Notify the Mirror team of an upcoming Release".

### Point releases and DSAs

Point releases say what they are, and what they are not. Debian 13.8 (21 November 2026): "This point release mainly adds corrections for security issues, along with a few adjustments for serious problems." And: "Please note that the point release does not constitute a new version of Debian 13 but only updates some of the packages included." The body is two tables: Miscellaneous Bugfixes (package and reason) and Security Updates (DSA and package).

A Debian Security Advisory is a signed mail. DSA-6693-1 for glibc (8 December 2026) reads: "Several vulnerabilities were discovered in the GNU C library." and "We recommend that you upgrade your glibc packages." It lists eight CVEs and the fixed version for trixie, 2.41-12+deb13u6.

## Ubuntu

### Cadence and support

"Ubuntu releases a new version every six months." "LTS are released every two years and receive 5 years of standard security maintenance." Ubuntu Pro's Expanded Security Maintenance extends the Main repository to ten years, and a Legacy add-on covers five more. Interim releases get "only 9 months of updates". A company can plan around April and October.

Point releases follow hardware enablement. 24.04.3 moved the HWE kernel from 6.11 to 6.14, and its notes begin: "This is a brief summary of bugs fixed between Ubuntu 24.04.2 and 24.04.3." Tables by area follow, with Launchpad bug numbers.

### The SRU template

A fix for a released Ubuntu goes through a Stable Release Update, and every SRU bug carries the same four headings:

```markdown
[ Impact ]
Who is hit by the bug, and why the fix belongs in the stable release.

[ Test Plan ]
Exact steps to reproduce the bug and to prove the fix.
Automated tests preferred.

[ Where problems could occur ]
What the upload changes, and what could break because of it.

[ Other Info ]
Anything else the reviewer should know.
```

Copy the third heading. The template says "Think about what the upload changes in the software", and the risk must never be written as "None" or "Low". An author who must name where problems could occur has to think about it. A generic before and after, for a sample package. Before:

```markdown
[ Where problems could occur ]
None, it is a small fix.
```

After:

```markdown
[ Where problems could occur ]
The fix changes how shopdemo parses dates in imported orders. An
import with a date in another format could now be rejected instead
of saved. Watch the import log for "invalid date" after the update.
```

Ubuntu Security Notices close the same loop for security. USN-8095-2 (16 March 2026) names the finder where known ("Qualys discovered that several vulnerabilities existed in the AppArmor…"), says "After a standard system update you need to reboot your computer to make all the necessary changes", and warns that "due to an unavoidable ABI change" third-party modules must be rebuilt.

## Fedora and RHEL

Fedora turns a feature into a change proposal. Proposals are Self-Contained or System-Wide, and "FESCo will vote to approve or deny a change proposal". After approval, the Program Manager files trackers, including an issue in the Release Notes repository, so the release note starts the day the change is approved, not the day it ships. A System-Wide change must state a test plan, a contingency plan and the upgrade impact.

Before each release, "Development, QA, and Release Engineering meet to determine if the release criteria are met for a particular release". This is the Go/No-Go meeting. Blockers are tracker bugs judged against written release criteria. A No-Go is a normal, announced outcome. In 2026 the test-announce list carried this line: "due to outstanding blocker bugs F44 Final was declared NO-GO in today's Go/No-GO meeting", with a new target of 28 April 2026. Fedora supports release N "until four weeks after the release of Release N+2", about 13 months.

Red Hat Enterprise Linux has "a ten-year life cycle across three production phases (Full Support, Maintenance Support, and Extended Life Phase)". Its errata come in three types: RHSA for security, RHBA for bug fixes and RHEA for enhancements. A reader who only wants security fixes filters on one prefix.

## Arch Linux: news by exception

Arch has no versions. It rolls. The rule for users is short: "Avoid doing partial upgrades. In other words, never run pacman -Sy; instead, always use pacman -Syu."

```bash
pacman -Syu
```

Release notes become news items, issued only when needed: "An appropriate news post will be made when updates require out-of-the-ordinary user intervention." Tools can block an upgrade until the user has read the news. In a rolling model the note is written by exception and says only what the user must do by hand.

## FreeBSD

FreeBSD moves from slush to freeze. In the slush, "bugs in the existing code base take priority over new features". In the freeze, "all commits to the branch require explicit approval from the FreeBSD Release Engineering Team", and the approval is recorded in the commit itself:

```text
Approved by:	re (login)
```

The first build after the freeze is `BETA1`; the `releng/` branch is created when the first `RC` is ready. Dot-zero releases are cut from main "approximately every two (2) years". "From FreeBSD 15 onward, each stable branch is explicitly supported for 4 years from its dot-zero release." stable/15 has an expected end of life of 31 December 2029.

Security advisories and errata are two separate streams. "Advisories are always signed using the FreeBSD Security Officer PGP key." Errata Notices cover "Errata affecting the base system but not classified as security vulnerabilities".

## OpenBSD

OpenBSD's rule needs no table: "Every six months, -current is tagged and becomes the next release." "Only the two most recent OpenBSD releases receive security and reliability fixes for the base system."

The release page has the same shape every time: a header ("Released Oct 22, 2025. (59th OpenBSD release)"), links, What's New grouped by area, install, upgrade, source and ports. Each change is one terse line that starts with a verb: "Disable hvn(4) TCP checksum offload, broken on newer hyper-v versions."

Errata are numbered and typed: "001: RELIABILITY FIX: October 26, 2025". A fix is either SECURITY or RELIABILITY, and binary fixes ship through `syspatch(8)`.

## Windows

### Patch Tuesday and D week

Windows publishes its rhythm as a table:

- The monthly security update, cumulative, on the "Second Tuesday of each month, typically published at 10:00 AM Pacific Time". It is also called Patch Tuesday, Update Tuesday or "B week".
- An optional non-security preview in the fourth week, "D week". Administrators use it to test next month's content early.
- Out-of-band updates "as needed".
- An annual feature update in the second half of the year, which starts 24 months of support for Home and Pro, or 36 months for Enterprise and Education.

The fixed day and hour are a feature in themselves. An administrator can staff for them. The D-week preview turns willing customers into an acceptance-test ring two weeks before the real release.

### Insider channels

In 2026 the Insider channels were renamed: Experimental, Beta and Release Preview. "Many features in the Experimental channel are rolled out using Controlled Feature Rollout (CFR) technology, starting with a subset of Insiders and ramping up over time." Beta has no CFR: "all users get the same features". Experimental also offers a Feature flags page for turning features on by hand.

### The KB article and its Known issues block

Every Windows update has a Knowledge Base article with fixed sections: Overview, Announcements, Improvements, Known issues, Component updates, How to get this update, and File information. KB5135566 (8 December 2026) is an example. Its improvement line reads: "This update fixes an issue where the Copilot key for new users might open Settings instead of Microsoft 365 Copilot." Its known issue reads: "Files synced through Autodesk Desktop Connector might become unreadable".

Each known issue has three parts. A template in that shape, with sample content:

```markdown
### Known issues

**Symptom:** Exports from ShopDemo might stop at 99 percent when
the order list holds more than 10,000 rows.

**Workaround:** Export in pages of 5,000 rows.

**Next steps:** We are working on a fix and will update this note
when it is available.
```

Publishing what is still broken costs a little pride and earns a lot of trust. The release health hub gathers known and resolved issues per Windows version on one public page.

### Known Issue Rollback

"A KIR rolls back a specific change that was applied as part of a nonsecurity Windows Update release. All other changes that were made as a part of that release remain intact." Consumers get it automatically; enterprises apply it through Group Policy. This works only because the change shipped behind a switch. Rolling back one change instead of the release is a design decision made long before the bad day.

Credit sits elsewhere. KB articles name no one; security researchers are credited by CVE on the Security Update Guide's Acknowledgements page.

## macOS

Apple writes two documents for two readers. The update notes for users are short: "macOS Sonoma 14 updates improve the stability, performance, or compatibility of your Mac", with a heading and one sentence or a short list per version. Developers get full release notes, with Known Issues and Workaround lines, in the same system as iOS. Security content pages and betas also follow the iOS process described below.

## Android

### QPR and source twice a year

Android builds are tied to quarterly platform releases (QPR). The build-numbers table maps each version to an API level and a quarter, for example "Android17 | 17 | API level 37 | 17 | 26Q2".

In 2026 the source cadence slowed. From 2026, the Android Open Source Project publishes source only in Q2 and Q4, in line with its trunk-stable development model. Security patches continue on a security-only branch. Development is continuous. The public source drop is now twice a year.

### Platform release notes

Each Android developer build has a fact table (release date, build, emulator support, security patch level, Play services version, API diff), then fixes with public Issue Tracker links, then "Other known issues". That section says: "These issues are already known, so there's no need to file additional reports". One sentence saves the tracker from a wave of duplicates. A fix line reads: "Fixed an issue that impacted haptic performance ([Issue #392319999])".

### The security bulletin and patch levels

The Android Security Bulletin is "published on the first Monday of each month unless that Monday falls on a holiday". Partners hear first: "We notify our Android partners of all issues at least a month before publishing the bulletin." Source follows quickly: "Within 48 hours after the initial publication of this bulletin, we will release the corresponding source code patches".

The release identity a user can see is a date, the security patch level. Each bulletin has two levels, so device makers can ship in stages: "Devices that use the 2025-12-01 security patch level must include all issues associated with that security patch level", and "Security patch levels of 2025-12-05 or later address all of these issues." Each row is short: CVE, reference, type, severity, affected versions.

```text
| CVE-2025-48601 | A-426207912 | EoP | High | 13, 14, 15, 16 |
```

Since 2025, Google has used a risk-based update system: monthly bulletins carry only high-risk fixes, and the rest ship in quarterly bulletins. July 2025 was the first bulletin in 120 with no fixes listed.

### Acknowledgements

Credit lives on a separate page: "The Android Security Team would like to thank the following people and parties for helping to improve Android security." Rows list the researcher and their CVEs, grouped by month. Platform release notes name no one, but each fix links the public issue its reporter filed. Chapter 23, Credit Where It Is Due, returns to this pattern.

## iOS and iPadOS

### Developer release notes

Apple's developer release notes give each component the same four headings: New Features, Resolved Issues, Known Issues and Deprecations. Each entry carries an internal ID and often a Feedback number. A known issue from the iOS 26 notes, with its workaround:

```swift
// Known issue: custom tap gesture callbacks registered using
// onTapGesture might not work as expected on a SwiftUI Map.
// (157612948) (FB19394663)
//
// Workaround: register the callback with simultaneousGesture.
Map()
    .simultaneousGesture(TapGesture().onEnded { handleTap() })
```

The Workaround line turns a release note into a support document. The reader can keep working without a ticket.

Betas run through a published process. "Apple beta software, also referred to as a preview, seed, or release candidate, is for developers". Feedback goes through Feedback Assistant ("submit feedback right away to increase the likelihood that the issue will be addressed by the public release"), and TestFlight takes "up to 10,000 testers". Apple's version numbers became year-based in 2025 (iOS 26, then iOS 27), and on 2026-12-07 Apple posted iOS 27.3 RC and Xcode 27.3 RC.

### Security content: Impact and Description

Each release has its own security content page, listed on an index that begins: "For the protection of our customers, Apple doesn't disclose, discuss, or confirm security issues until an investigation has occurred and patches or releases are available". Each entry has the same fields. The iOS 26.6 page reads, for one entry:

- Component: "Accessibility"
- Impact: "An attacker with physical access may be able to access sensitive user data during iPhone Mirroring"
- Description: "This issue was addressed through improved state management."
- Credit: the CVE and the researcher's name.

Impact says what an attacker could do, in the user's terms. Description says how it was fixed, in one sentence, with no exploit detail. It is the advisory pattern I reuse most from this chapter. A sample in that shape:

```markdown
**ShopDemo checkout**

Available for: ShopDemo 4.2 and later

Impact: A signed-in customer may be able to see another
customer's delivery address.

Description: This issue was addressed with improved access checks.

CVE-2026-00000: Jane Doe
```

### Additional recognition

After the CVE entries comes "Additional recognition": "We would like to acknowledge … for their assistance." Help that produced no CVE is still named. Chapter 23 places this beside other credit styles.

## App-store text

Store notes are a different kind of text. Apple: "When you update your app, you can use What's New to communicate changes to users. This text appears on your product page and on the Updates tab." And: "If you added a feature or fixed a bug based on feedback, use What's New to let users know that you've listened to them. List new features, content, or functionality in order of importance". Promotional text, 170 characters, can change without a new version. The 4,000-character limit for What's New is reported by third parties and by Mozilla's Firefox for iOS release script; Apple's own help page was not read for this book.

Google Play is stricter: "You can enter release notes using up to 500 Unicode characters per language." Release notes should not be used for promotions or to ask users to take action. Each language goes between its own tags, on separate lines:

```text
<en-US>
You can now search orders by customer name.
Fixed a crash when opening an empty cart.
</en-US>
<fr-FR>
Vous pouvez maintenant chercher une commande par nom de client.
</fr-FR>
```

"The release name is used only in Play Console and is not visible to users." Neither store has a place for contributor credit. That belongs in the project's own notes.

## Phased and staged rollouts

Apple's phased release takes seven days: 1%, 2%, 5%, 10%, 20%, 50%, 100%. "During phased release, you may pause the release for up to 30 days, with no limit on the number of pauses." It also warns: "Keep in mind that apps and app updates in phased release can be manually downloaded from the App Store by anyone at any time."

Google Play's staged rollout sends an update to "only a percentage of your users, which you can increase over time". The percentage "won't increase automatically", and users are "chosen at random for each new release rollout". "When you halt a staged rollout, no additional users will receive the app version in your existing staged rollout." Halting rolls no one back. Google's advice is to watch crashes and feedback and to fix a bad bundle with a new release.

Chrome stages each stable promotion too: "The rollout is staged over time so that any early issues that arise can be addressed before they reach all users."

The lesson is the same in all three. Staging is a pause button, not an undo button. Plan the fix-forward release before you need it, because the users who already updated keep the bad build. Chapter 26, Rollbacks, Staged Rollouts and Release Metrics, goes deeper.

## Feature flags

Martin Fowler's definition: "Feature Toggles (often also refered to as Feature Flags) are a powerful technique, allowing teams to modify system behavior" without changing code. He names four kinds (release, experiment, ops and permissioning toggles) and warns that "Savvy teams view their Feature Toggles as inventory which comes with a carrying cost." Google's SRE book describes flag frameworks that "roll out many changes in parallel, each to a few servers, users, entities, or datacenters" and can "independently revert each such change immediately".

The platforms in this chapter all use the idea. Windows has CFR and a Feature flags page for Insiders, and KIR for rollback. Rust gates unstable features behind flags that only work on nightly. A minimal release toggle in TypeScript, with a date for its removal written next to it:

```typescript
// Release toggle: new checkout for ShopDemo.
// Owner: Jane Doe. Remove after 2027-03-01 (carrying cost).
const flags = { newCheckout: process.env.SHOPDEMO_NEW_CHECKOUT === "1" };

export function checkoutPage(): string {
  return flags.newCheckout ? renderNewCheckout() : renderOldCheckout();
}
```

## Chrome

### Two weeks since September 2026

In 2026 Chrome halved its cycle. "Starting September 2026, Chrome will move to a two-week release cycle, from the current four-week cycle." The first release on the new cycle was Chrome 153 on 8 September 2026. The reason given: "While releases will be more frequent, their smaller scope minimizes disruption and simplifies post-release debugging." "A Chrome Beta for each version will ship three weeks before the stable release." On 2026-12-01 the Stable channel moved to 158.0.8127.x.

The process document: "Chrome ships a new milestone (major version) to the stable channel every two weeks." Each milestone is developed on main for two weeks, branched from the daily Canary, stabilised on its branch, sent to early stable for "a small percentage of stable channel users", then to Stable. The channels are Canary, Dev, Beta and Stable.

### Extended Stable

Not everyone can move every two weeks. "Extended Stable will continue with its existing eight-week cycle." "Chrome Browser also maintains every fourth milestone branch for six additional weeks". A fast train with a slow lane beside it serves the user who wants the newest build and the enterprise that must test before it moves.

### Security lines with bounty

Chrome's release posts give each external security fix one line with the bounty paid, the bug ID, the severity, the CVE, a short title, the reporter and the report date. A 2026 line, verbatim:

```text
[$10,000][570347667] Critical CVE-2026-141751: Use after free in
Writing Assistance. Reported by Team Allied (...) on 2026-10-06
```

The post adds a standing sentence: "Note: Access to bug details and links may be kept restricted until a majority of users are updated with a fix." And a general thanks to "all security researchers that worked with us during the development cycle to prevent security bugs from ever reaching the stable channel." Internal finds are credited as "Reported by Google". The money, the date and the name on one line make the credit checkable.

## Firefox

### The calendar

Firefox runs Nightly, Beta, Release and ESR. On 9 December 2026 they stood at Release 162, Beta 163, Nightly 164 and ESR 153 and 115, with the next merge day on 7 January. The published calendar shows release days 14 days apart: 163 on 12 January 2027, 164 on 26 January, 165 on 9 February, 166 on 23 February. The page does not state the cadence in words. The spacing is read from the dates. A public page, whattrainisitnow.com, answers the question every user asks.

### Community Contributions

The release notes have fixed sections: New, Fixed, Changed, Enterprise, Developer, Web Platform, and Community Contributions. The last one names every person whose first code change shipped in that release, "brand new volunteers!", each with a Bugzilla link. Firefox 162 named 21 of them. Thanking first-time contributors in the release note costs one section. It tells every newcomer that their work was seen.

### MFSA

Security fixes go to separate advisories. MFSA 2026-141 has a header ("Announced: December 8, 2026 / Impact: high / Products: Thunderbird / Fixed in: Thunderbird 153.9") and then, per CVE, Reporter, Impact and Description.

## The Rust train

Rust's book explains the model: "Every six weeks, it's time to prepare a new release!" "This is called the 'train model' because every six weeks, a release 'leaves the station', but still has to take a journey through the beta channel before it arrives as a stable release." The promise is "stability without stagnation": "you should never have to fear upgrading to a new version of stable Rust." Unstable features stay behind flags on nightly until they are ready.

Release week is a runbook. Branches are promoted on Monday ("prioritize landing the stable promotion first (to maximize the pre-release testing period)"). Crater, "a tool for compiling and running tests for every crate on crates.io (and a few on GitHub)", runs on the new beta. The release is on Thursday and must "start and finish within the release day (in UTC)". "As of September 2024 a release takes between 75 and 90 minutes to complete."

The announcement puts the upgrade command on the first screen. The 1.100.1 point release (27 November 2026):

```bash
rustup update stable
```

and closes with credit: "Many people came together to create Rust 1.100.1. We couldn't have done it without all of you." The link goes to a permanent thanks page for that version. For 1.100.0, that page lists 447 people (see Chapter 23).

## Where Webship sits among them

The projects above ship to billions of devices. A distribution and a test framework ship to far fewer people. The parts are the same. The tables below set my practice, and the Webship team's, beside them. The Webship rows come from our own records (Chapter 4, Thirteen Years of Release Notes, and Chapter 10, Ladders, Lines and Weekly Trains).

Cadence and gate:

| Project | Cadence | Pre-release lanes | Main gate |
|---|---|---|---|
| Linux kernel | 9 to 10 weeks | weekly -rc | KernelCI, 0-day, regzbot |
| Debian | about 2 years | unstable, testing | staged freezes, autopkgtest |
| Ubuntu | April and October | -proposed | SRU test plan, autopkgtest |
| Fedora | about 6 months | Rawhide, Beta | written criteria, Go/No-Go |
| Windows | 2nd Tuesday monthly | Insider channels, D week | Insider rings, CFR |
| Android | quarterly; source Q2, Q4 | DP, Beta, QPR betas | CTS |
| Chrome | 2 weeks (since Sep 2026) | Canary, Dev, Beta | Commit Queue, fuzzing |
| Firefox | 14 days per calendar | Nightly, Beta | (not covered) |
| Rust | 6 weeks | Nightly, Beta | Crater |
| The distribution | up to 3 lines on one day | alpha, beta, rc | green pipeline on the tag |
| Webship cores | weekly (since 2026-12-07) | alpha, beta, rc | unit, lint, browser suite |

Notes and credit:

| Project | Release-note form | Known issues | Credit style |
|---|---|---|---|
| Linux kernel | Linus's mail + shortlog | regzbot list | trailers; shortlog |
| Debian | release-notes book | "Issues to be aware of" | contributors chapter |
| Ubuntu | per-point bug tables | SRU risk paragraph | finder in USN |
| Windows | KB article | Symptom, Workaround, Next steps | MSRC acknowledgements |
| iOS | New, Resolved, Known, Deprecations | Known Issues + Workaround | CVE name; Additional recognition |
| Firefox | New, Fixed, Changed, ... | (not covered) | first-time contributors |
| Rust | blog + RELEASES.md | Compatibility Notes | thanks page per release |
| The distribution | five sections, install first | "Stability of" section | `By:` links; issue credit |
| Webship cores | What changed; Upgrading from | "Behaviour change for" | Credit contributors checkpoint |

Three observations come from the tables.

First, my release notes already carry several of these patterns. The distribution's notes have opened with install instructions since 2018, like Rust's upgrade command. The 11.0.0 note had a section on its own stability that named four upstream packages without a stable release: a Known issues block under another name. The Workspace and webship-js notes have an "Upgrading from" section that often says "Nothing to do", the short form of the kernel's "who must upgrade" line.

Second, the release identity is a version, not a date. Android's patch level and Debian's point release show that a date can be easier for a reader to check. For weekly trains, the date is part of the plan: webship-js and the Workspace core release once a week, and packs and plugins when they are ready.

Third, I do not stage rollouts by percentage. A Composer or npm release is available to everyone the moment it is published, and a tag is never moved ("Re-release = a NEW tag, never `git tag -f`"). What stands in for staging is the ladder of alpha, beta and release candidate, and the rule that the pipeline is green on the exact commit before it is tagged. Like the stores' halt button, a bad release is fixed forward with a new tag.

## Patterns worth copying

1. **Publish the calendar, not the feature list.** Kernel merge windows, Ubuntu's April and October, Windows' second Tuesday, Rust's six weeks, Chrome's two weeks. Features ride the next train.
2. **Freeze in stages, with a written exception path.** Debian's four freezes and unblock bugs; FreeBSD's slush and `Approved by: re` in the commit.
3. **Make the risk paragraph mandatory.** Ubuntu's "Where problems could occur", where "None" is not an answer; Fedora's contingency plan.
4. **Decide go or no-go against written criteria, and treat No-Go as normal.** Fedora announces it with a new date.
5. **Keep a public release checklist.** Debian's wiki checklist; Rust's runbook that must "start and finish within the release day".
6. **Structure every note the same way.** Apple's four headings; Firefox's seven sections; Windows' KB sections.
7. **Always ship a Known issues block,** with a workaround. Windows, Apple and Android ("no need to file additional reports").
8. **Put the upgrade command and "who must upgrade" first.** `rustup update stable`; "All users of the 6.12 kernel series must upgrade."
9. **Credit at the source, then generate the lists.** Kernel trailers feed the shortlog; Firefox thanks first-time contributors; Rust keeps a page per release; Apple names help that produced no CVE.
10. **Write advisories as Impact, then Description, then Credit,** on a fixed day: Android on the first Monday, Microsoft on the second Tuesday.
11. **Gate on your users' code.** Crater builds every crate; autopkgtest runs reverse dependencies; CTS tests every device maker's build.
12. **Stage the rollout, and plan to fix forward.** A halt is not a rollback.
13. **Roll back one change, not the release.** Windows KIR and feature flags, with the flag's carrying cost paid later.

## Chapter Summary

- Operating systems, phones and browsers release on published calendars: the kernel's merge window and weekly -rc, Ubuntu's April and October, Windows' second Tuesday, Android's first-Monday bulletin, Rust's six weeks and, since September 2026, Chrome's two weeks.
- Freezes work when they come in stages and leave a written exception path: Debian's unblock bugs, FreeBSD's `Approved by: re`.
- The best templates force the hard sentence: Ubuntu's "Where problems could occur", Windows' Known issues with Symptom, Workaround and Next steps, Apple's Impact and Description.
- Android publishes AOSP source twice a year from 2026, and identifies security state by a patch-level date.
- Staged and phased rollouts pause a release; they do not undo it. Plan the fix-forward release.
- Credit is built into the process: kernel trailers and shortlogs, Android's acknowledgements, Apple's "Additional recognition", Chrome's bounty lines, Firefox's first-time contributors, Rust's thanks page.
- Placed beside them, my practice shares the install-first note, the honest stability section, same-day releases on several lines, a green pipeline on the tagged commit and, since 2026-12-07, a weekly train for the Webship cores. It does not use percentage rollouts; it fixes forward with a new tag.

## Further reading

- Linux kernel: the development process, merge window and release candidates. https://www.kernel.org/doc/html/latest/process/2.Process.html
- Linux kernel: release types and longterm kernels. https://www.kernel.org/category/releases.html
- Linux kernel: stable kernel rules. https://www.kernel.org/doc/html/latest/process/stable-kernel-rules.html
- Linux kernel: submitting patches, commit messages and trailers. https://www.kernel.org/doc/html/latest/process/submitting-patches.html
- Linux kernel: handling regressions. https://www.kernel.org/doc/html/latest/process/handling-regressions.html
- Linux 6.18 release mail (mirror). https://lkml.iu.edu/2511.3/03963.html
- Linux 6.12.12 stable announcement (LWN copy). https://lwn.net/Articles/1007440
- Debian: freeze policy. https://release.debian.org/testing/freeze_policy.html
- Debian: time-based freezes, 2009. https://debian.org/News/2009/20090729
- Debian: trixie freeze dates (Phoronix). https://www.phoronix.com/news/Debian-13-Freeze-Dates
- Debian: release checklist. https://wiki.debian.org/Teams/ReleaseTeam/ReleaseCheckList/TrixieCheckList
- Debian: trixie release notes. https://www.debian.org/releases/trixie/release-notes/
- Debian: release-notes contributors. https://www.debian.org/releases/trixie/release-notes/contributors.en.html
- Debian: 13.8 point release, 2026. https://www.debian.org/News/2026/20261121
- Debian: DSA-6693-1 glibc, 2026. https://lists.debian.org/debian-security-announce/2026/msg00616.html
- Ubuntu: release cycle. https://ubuntu.com/about/release-cycle
- Ubuntu: SRU bug template. https://ubuntu.com/project/docs/SRU/reference/bug-template/
- Ubuntu: 24.04.3 release notes. https://documentation.ubuntu.com/release-notes/24.04/3/
- Ubuntu: USN-8095-2, 2026. https://ubuntu.com/security/notices/USN-8095-2
- Fedora: Changes policy. https://docs.fedoraproject.org/lt/operations/changes_policy/
- Fedora: Changes rationale, contingency plans. https://docs.fedoraproject.org/bg/operations/changes_rationale/
- Fedora: Go/No-Go meeting. https://www.fedoraproject.org/wiki/Go_No_Go_Meeting
- Fedora: blocker bug process. https://www.fedoraproject.org/wiki/QA:SOP_blocker_bug_process
- Fedora: test-announce archive (F44 No-Go, 2026). https://lists.fedoraproject.org/archives/list/test-announce@lists.fedoraproject.org/latest
- Fedora: release lifecycle. https://docs.fedoraproject.org/my/releases/lifecycle/
- Red Hat: errata and life-cycle policy. https://access.redhat.com/support/policy/updates/errata
- Arch Linux: system maintenance. https://wiki.archlinux.org/title/System_maintenance
- Arch Linux: news. https://archlinux.org/news/
- FreeBSD: release engineering. https://docs.freebsd.org/en/articles/freebsd-releng/
- FreeBSD: security and support. https://www.freebsd.org/security/
- OpenBSD: FAQ, release cycle. https://www.openbsd.org/faq/faq5.html
- OpenBSD: 7.8 release page. https://www.openbsd.org/78.html
- OpenBSD: 7.8 errata. https://www.openbsd.org/errata78.html
- Windows: release cycle. https://learn.microsoft.com/en-us/windows/deployment/update/release-cycle
- Windows: Insider flighting and channels. https://learn.microsoft.com/en-us/windows-insider/flighting
- Windows: release health. https://learn.microsoft.com/en-us/windows/release-health/
- Windows: Known Issue Rollback. https://learn.microsoft.com/troubleshoot/windows-server/installing-updates-features-roles/known-issue-rollback
- Windows: KB5135566, 2026. https://support.microsoft.com/help/5135566
- Microsoft: MSRC acknowledgements. https://msrc.microsoft.com/update-guide/acknowledgement
- macOS: Sonoma update notes. https://support.apple.com/en-us/109035
- Android: build numbers. https://source.android.com/docs/setup/about/build-numbers
- Android: AOSP source twice a year (Android Authority). https://androidauthority.com/aosp-source-code-schedule-3630018/
- Android: AOSP schedule (heise). https://heise.de/-11132493
- Android: what's new in AOSP. https://source.android.com/docs/whatsnew
- Android: 16 release notes. https://developer.android.com/about/versions/16/release-notes
- Android: security bulletin overview. https://source.android.com/docs/security/bulletin/asb-overview
- Android: December 2025 bulletin. https://source.android.com/docs/security/bulletin/2025-12-01
- Android: security acknowledgements. https://source.android.com/docs/security/overview/acknowledgements
- Android: Compatibility Test Suite. https://source.android.com/docs/compatibility/cts
- Apple: iOS 26 release notes (data). https://developer.apple.com/tutorials/data/documentation/ios-ipados-release-notes/ios-ipados-26-release-notes.json
- Apple: iOS and iPadOS release notes. https://developer.apple.com/documentation/ios-ipados-release-notes
- Apple: beta software. https://developer.apple.com/support/beta-software/
- Apple: developer news and releases. https://developer.apple.com/news/releases/
- Apple: security releases index. https://support.apple.com/en-us/100100
- Apple: iOS 26.6 security content. https://support.apple.com/en-us/128066
- Apple: App Store product page and What's New. https://developer.apple.com/app-store/product-page/
- Apple: phased release. https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases
- Mozilla: Firefox for iOS release-notes script. https://searchfox.org/mozilla-mobile/source/firefox-ios/scripts/update_release_notes.py
- Google Play: prepare and roll out a release. https://support.google.com/googleplay/android-developer/answer/9859348
- Google Play: staged rollouts. https://support.google.com/googleplay/android-developer/answer/6346149
- Martin Fowler: feature toggles. https://martinfowler.com/articles/feature-toggles.html
- Google SRE: reliable product launches. https://sre.google/sre-book/reliable-product-launches/
- Chrome: two-week release cycle, 2026. https://developer.chrome.com/blog/chrome-two-week-release
- Chrome: the two-week cycle starts, 2026. https://developer.chrome.com/blog/chrome-two-week-start
- Chromium: release cycle. https://chromium.googlesource.com/chromium/src/+/main/docs/process/release_cycle.md
- Chromium: Commit Queue. https://chromium.googlesource.com/chromium/src/+/main/docs/infra/cq.md
- Chrome: Releases blog. https://chromereleases.googleblog.com/
- Firefox: what train is it now. https://whattrainisitnow.com/
- Firefox: release calendar. https://whattrainisitnow.com/calendar
- Firefox: release notes. https://www.firefox.com/en-US/firefox/notes/
- Mozilla: MFSA 2026-141. https://www.mozilla.org/en-US/security/advisories/mfsa2026-141/
- Rust: the train model (book appendix). https://doc.rust-lang.org/book/appendix-07-nightly-rust.html
- Rust: release process (Forge). https://forge.rust-lang.org/release/process.html
- Rust: Crater. https://rustc-dev-guide.rust-lang.org/tests/crater.html
- Rust: 1.100.1 announcement, 2026. https://blog.rust-lang.org/2026/11/27/Rust-1.100.1/
- Rust: thanks pages. https://thanks.rust-lang.org/
- Webship: Workspace 1.0.29 release, "Upgrading from". https://github.com/webship/workspace/releases/tag/v1.0.29
- Webship: webship-js 2.0.11 release. https://github.com/webship/webship-js/releases/tag/2.0.11
