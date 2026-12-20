# Chapter 21: Operating Systems, Mobile and Browsers

---

It is the second Tuesday of the month. An administrator at a small clinic has blocked the evening in her calendar months ago, because she knows the Windows security update arrives that day. She reads the Known issues block first, finds one that touches the clinic's scanner software, and applies the workaround before she installs. Nobody calls her the next morning.

Operating systems, phones and browsers run on more machines than any other software. Their teams cannot ask every user to read a changelog, cannot test every device, and cannot take back an installed update. So they have the most explicit release rules in the industry: merge windows, staged freezes, fixed patch days, risk paragraphs, known-issue blocks, staged rollouts and permanent credit pages. A small library is not an operating system, but the same questions come up at every scale: when the train leaves, what may still board, who says go, what the reader is told, and who gets the credit.

---

## Publish the calendar, not the feature list

The largest platforms fix the date and let features ride the next train.

**The Linux kernel** is the reference. "The merge window lasts for approximately two weeks." After it closes, "Over the next six to ten weeks, only patches which fix problems should be submitted to the mainline." Linus Torvalds tags a release candidate about once a week, and the final release usually follows rc6 to rc9. A feature that misses the merge window waits for the next one.

**Ubuntu**: "Ubuntu releases a new version every six months." "LTS are released every two years and receive 5 years of standard security maintenance." Interim releases get "only 9 months of updates". A company can plan around April and October. **OpenBSD** needs no table: "Every six months, -current is tagged and becomes the next release." **FreeBSD** cuts dot-zero releases "approximately every two (2) years", and "From FreeBSD 15 onward, each stable branch is explicitly supported for 4 years from its dot-zero release."

**Windows** publishes its rhythm as a table. The monthly security update comes on the "Second Tuesday of each month, typically published at 10:00 AM Pacific Time". An optional non-security preview comes in the fourth week, "D week", so administrators can test next month's content early. Out-of-band updates come "as needed". The fixed day and hour are a feature in themselves: an administrator can staff for them.

**Chrome** halved its cycle in 2026: "Starting September 2026, Chrome will move to a two-week release cycle, from the current four-week cycle." The reason given: "While releases will be more frequent, their smaller scope minimizes disruption and simplifies post-release debugging." Not everyone can move that fast, so "Extended Stable will continue with its existing eight-week cycle." A fast train with a slow lane beside it serves both the user who wants the newest build and the enterprise that must test first.

**Firefox** publishes a calendar with release days 14 days apart, and a public page, whattrainisitnow.com, answers the question every user asks.

## Freeze in stages, with a written way through

A freeze that slams shut invites arguments. The best freezes close slowly and leave a written exception path.

**Debian** has four steps. A Transition and Toolchain Freeze ("it's no longer appropriate to start new transitions"). A Soft Freeze ("only small, targeted fixes are appropriate"). A Hard Freeze ("key packages and packages without autopkgtest will be treated as in the Full Freeze"). A Full Freeze ("all packages can only migrate to testing after manual review by the release team"). Freeze dates are time-based; release dates are not.

An exception is a bug with a diff. The maintainer prepares a source debdiff and files it: "Use `reportbug` to report an unblock bug against the `release.debian.org` meta-package".

```bash
reportbug release.debian.org
```

So the record of why a package moved during a freeze is public, searchable and permanent.

**FreeBSD** moves from slush to freeze. In the slush, "bugs in the existing code base take priority over new features". In the freeze, "all commits to the branch require explicit approval from the FreeBSD Release Engineering Team", and the approval is recorded in the commit itself:

```text
Approved by:	re (login)
```

## Keep stable fixes small, and say where they came from

Fixes for released kernels go through the stable team. Its rules fit on one screen. Verbatim:

- "It or an equivalent fix must already exist in Linux mainline (upstream)."
- "It must be obviously correct and tested."
- "It cannot be bigger than 100 lines, with context."
- "It must either fix a real bug that bothers people or just add a device ID."

The commit carries the rest in trailers. A commit in the kernel's shape, with sample names:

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

`Fixes:` names the commit that introduced the bug, which also tells the stable team which series need the fix. `Cc: stable@vger.kernel.org` asks for the backport. "The Reported-by tag gives credit to people who find bugs and report them." The regression guide opens with "We don't cause regressions", and a bot (regzbot) tracks open regressions.

## Make the risk paragraph mandatory

A fix for a released Ubuntu goes through a Stable Release Update (SRU), and every SRU bug carries the same four headings:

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

Copy the third heading. The template says "Think about what the upload changes in the software", and the risk must never be written as "None" or "Low". An author who must name where problems could occur has to think about it. Before:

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

**Fedora** asks the same of large changes. A System-Wide change proposal must state a test plan, a contingency plan and the upgrade impact. After approval, the Program Manager files an issue in the Release Notes repository, so the release note starts the day the change is approved, not the day it ships.

## Decide go or no-go against written criteria

Before each Fedora release, "Development, QA, and Release Engineering meet to determine if the release criteria are met for a particular release". This is the Go/No-Go meeting. Blockers are bugs judged against written release criteria, not against anyone's mood.

A No-Go is a normal, announced outcome. In 2026 the test-announce list carried this line: "due to outstanding blocker bugs F44 Final was declared NO-GO in today's Go/No-GO meeting", with a new target date. Saying no in public, with a new date, keeps the calendar believable.

Debian adds a public checklist. It opens "The following things need to be done for a release:" and lists items such as "Ensure that updates to the release-notes appear on the website" and "Notify the Mirror team of an upcoming Release". Rust's release runbook must "start and finish within the release day (in UTC)" (Chapter 18 covers the Rust train).

## Say what the release is, and who must act

Readers of a point release want two answers: what it is, and whether they must act.

Debian's point releases say what they are and what they are not: "This point release mainly adds corrections for security issues, along with a few adjustments for serious problems." And: "Please note that the point release does not constitute a new version of Debian 13 but only updates some of the packages included." The body is two tables: bug fixes and security updates.

Greg Kroah-Hartman's stable announcement for 6.12.12 says first who must act: "All users of the 6.12 kernel series must upgrade." Rust puts the upgrade command on the first screen:

```bash
rustup update stable
```

**Arch Linux** has no versions at all. It rolls, and its rule for users is short: "Avoid doing partial upgrades. In other words, never run pacman -Sy; instead, always use pacman -Syu." Release notes become news items, issued only when needed: "An appropriate news post will be made when updates require out-of-the-ordinary user intervention." In a rolling model, the note is written by exception and says only what the user must do by hand.

## Always ship a Known issues block, with a workaround

Publishing what is still broken costs a little pride and earns a lot of trust.

Every Windows update has a Knowledge Base article with fixed sections: Overview, Announcements, Improvements, Known issues, and How to get this update, among others. Each known issue has three parts. A template in that shape, with sample content:

```markdown
### Known issues

**Symptom:** Exports from ShopDemo might stop at 99 percent when
the order list holds more than 10,000 rows.

**Workaround:** Export in pages of 5,000 rows.

**Next steps:** We are working on a fix and will update this note
when it is available.
```

Apple's developer release notes give each component the same four headings: New Features, Resolved Issues, Known Issues and Deprecations. A known issue from the iOS 26 notes, with its workaround:

```swift
// Known issue: custom tap gesture callbacks registered using
// onTapGesture might not work as expected on a SwiftUI Map.
// (157612948) (FB19394663)
//
// Workaround: register the callback with simultaneousGesture.
Map()
    .simultaneousGesture(TapGesture().onEnded { handleTap() })
```

The Workaround line turns a release note into a support document. Android adds one sentence to its "Other known issues": "These issues are already known, so there's no need to file additional reports". One sentence saves the tracker from a wave of duplicates.

## Write advisories as Impact, then Description, then Credit

Apple's security content pages use the same fields for every entry. One entry from the iOS 26.6 page:

- Component: "Accessibility"
- Impact: "An attacker with physical access may be able to access sensitive user data during iPhone Mirroring"
- Description: "This issue was addressed through improved state management."
- Credit: the CVE and the researcher's name.

Impact says what an attacker could do, in the user's terms. Description says how it was fixed, in one sentence, with no exploit detail. It is the advisory pattern most worth reusing from this chapter. A sample in that shape:

```markdown
**ShopDemo checkout**

Available for: ShopDemo 4.2 and later

Impact: A signed-in customer may be able to see another
customer's delivery address.

Description: This issue was addressed with improved access checks.

CVE-2026-00000: Jane Doe
```

Publish on a fixed day. The Android Security Bulletin is "published on the first Monday of each month unless that Monday falls on a holiday". Partners hear first: "We notify our Android partners of all issues at least a month before publishing the bulletin." Microsoft publishes on the second Tuesday.

Android also makes security state easy to check: it is a date, the security patch level. "Security patch levels of 2025-12-05 or later address all of these issues." A user can read it in Settings and compare it with the bulletin.

Keep security separate, so readers can filter. Red Hat's errata come in three types: RHSA for security, RHBA for bug fixes and RHEA for enhancements. FreeBSD publishes signed Security Advisories apart from Errata Notices. OpenBSD types each erratum as SECURITY or RELIABILITY. Debian sends each advisory as a signed mail that ends "We recommend that you upgrade your glibc packages." Chapter 24 covers security releases in full.

## Credit at the source, then generate the lists

When credit is recorded where the work happens, the lists build themselves.

The kernel's trailers feed the shortlog in every release mail, grouped by author with a commit count per name. Android keeps a separate acknowledgements page: "The Android Security Team would like to thank the following people and parties for helping to improve Android security." Microsoft credits researchers by CVE on its Acknowledgements page. Apple adds "Additional recognition" after its CVE entries: "We would like to acknowledge … for their assistance." Help that produced no CVE is still named.

Firefox names every person whose first code change shipped in that release, "brand new volunteers!", each with a Bugzilla link. Chrome's security lines show the bounty paid beside each name (Chapter 20 shows one). Chapter 23 places all of these side by side.

## Gate on your users' code

The strongest gates test what users built on top of the platform, not only the platform itself.

Rust runs Crater, "a tool for compiling and running tests for every crate on crates.io (and a few on GitHub)", on each new beta. Debian runs autopkgtest on reverse dependencies before a package migrates. Android's Compatibility Test Suite tests every device maker's build. A library can do the same on a small scale: build a handful of known downstream projects before each release.

## Stage the rollout, and plan to fix forward

Apple's phased release takes seven days: 1%, 2%, 5%, 10%, 20%, 50%, 100%. "During phased release, you may pause the release for up to 30 days, with no limit on the number of pauses." It also warns: "Keep in mind that apps and app updates in phased release can be manually downloaded from the App Store by anyone at any time."

Google Play's staged rollout sends an update to "only a percentage of your users, which you can increase over time". "When you halt a staged rollout, no additional users will receive the app version in your existing staged rollout." Halting rolls no one back. Chrome stages each stable promotion too: "The rollout is staged over time so that any early issues that arise can be addressed before they reach all users." Windows Insiders get the same idea through Controlled Feature Rollout.

The lesson is the same in all of them. Staging is a pause button, not an undo button. Plan the fix-forward release before you need it, because the users who already updated keep the bad build.

A package published to npm or Packagist has no percentage rollout: it reaches everyone at once. There, the ladder of alpha, beta and release candidate stands in for staging, and a bad release is fixed forward with a new tag, never a moved one. Chapter 26 goes deeper.

## Roll back one change, not the release

Windows can undo a single change. "A KIR rolls back a specific change that was applied as part of a nonsecurity Windows Update release. All other changes that were made as a part of that release remain intact." This works only because the change shipped behind a switch. Rolling back one change is a design decision made long before the bad day.

Martin Fowler's definition of that switch: "Feature Toggles (often also refered to as Feature Flags) are a powerful technique, allowing teams to modify system behavior" without changing code. He warns that "Savvy teams view their Feature Toggles as inventory which comes with a carrying cost." A minimal release toggle, with its removal date written next to it:

```typescript
// Release toggle: new checkout for ShopDemo.
// Owner: Jane Doe. Remove after 2027-03-01 (carrying cost).
const flags = { newCheckout: process.env.SHOPDEMO_NEW_CHECKOUT === "1" };

export function checkoutPage(): string {
  return flags.newCheckout ? renderNewCheckout() : renderOldCheckout();
}
```

## A word on store text

App stores limit the note and set its tone: Google Play allows "up to 500 Unicode characters per language", with each language between its own tags. "The release name is used only in Play Console and is not visible to users." Neither store has a place for contributor credit; that belongs in the project's own notes. Chapter 20 covers store notes in full, with a before and after.

## The platforms at a glance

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

## What to take away

- Publish the calendar and let features ride the next train; a fixed day lets users staff for it.
- Freeze in stages, and leave a written, public way to ask for an exception.
- Make every fix name where problems could occur; "None" is not an answer.
- Ship a Known issues block with a workaround, and write advisories as Impact, Description, Credit.
- Staging is a pause button, not an undo button: plan the fix-forward release, and roll back one change behind a flag where you can.

## Further reading

- Linux kernel: the development process. https://www.kernel.org/doc/html/latest/process/2.Process.html
- Linux kernel: stable kernel rules. https://www.kernel.org/doc/html/latest/process/stable-kernel-rules.html
- Debian: freeze policy. https://release.debian.org/testing/freeze_policy.html
- Ubuntu: SRU bug template. https://ubuntu.com/project/docs/SRU/reference/bug-template/
- Windows: release cycle. https://learn.microsoft.com/en-us/windows/deployment/update/release-cycle
- Martin Fowler: feature toggles. https://martinfowler.com/articles/feature-toggles.html
