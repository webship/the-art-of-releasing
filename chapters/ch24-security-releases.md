# Chapter 24: Security Releases

---

A security release is an ordinary release with a deadline. The tag, the notes, the gates and the close cycle are the same as on any other day. What changes is the order of the steps, who may know what and when, and how loudly the release asks to be installed. This chapter opens Part VI with a release that followed an upstream change within minutes. Then it sets out the rule I keep for dependency advisories, and places that rule beside the way operating systems, languages, browsers and foundations handle disclosure, advisories and fixed security days.

---

## Case study: webship/patches 12.0.17 follows its upstreams

webship/patches is a Composer plugin package that carries the curated contrib patches for Webship. Its `12.0.x` branch serves the Webship 12.0.x line and the `website` project template. A patch package lives downstream of everything it patches: when a module upstream ships a release that already contains the fix, the patch no longer applies, `composer-exit-on-patch-failure: true` stops the build, and every new project fails on its first command. That is the shape of a dependency advisory. Something moved upstream, and the right answer is a fast, routine patch release.

On 2026-11-22 the walk looked like this (all times UTC):

1. **The upstream change.** AI Validations 1.4.1 shipped the `RequirementSeverity` change in its own install file. `composer create-project drupal/webship_project:12.0.x-dev` stopped with `No available patcher was able to apply patch ...`.
2. **The issue, in the pull request.** Issues are disabled on webship/patches, so PR #84 (opened 10:20:27) carries the issue itself: Problem/Motivation with the exact error, Steps to reproduce (two lines), Proposed resolution. The title copies the upstream facts and the target line: "Remove the patch for the AI Validations module on Drupal 12 compatibility ... for Webship 12.0.x".
3. **The gate finds the next failure.** The `Test patches` workflow has two jobs, "Patch files exist" and "Patches apply (composer-patches ~2.0)". On #84 the second job failed again, at the next stale file. Instead of fixing one failure per run, I installed the CI test project with Composer plugins off and applied each package's patches in order against what Composer resolved that day. Of 149 entries, 9 failed, on three packages: ai_content_suggestions 1.5.3 (3), display_builder_ai 1.0.0-alpha4 (1) and entity_embed 1.8.0 (5).
4. **Stacked fixes, one green run.** #85 added the two Entity Embed feature patches re-rolled for Entity Embed 1.8.0 to the `patches` file branch. #86 and #87 removed the patches the new upstream releases already carry. #88, stacked on the others, changed the Entity Embed entries; its run tested all four changes together and both jobs passed. The four PRs merged between 10:28:26 and 10:28:28.
5. **The changelog.** PR #90, `docs: Add the 12.0.17 changelog entry`, moved the lines from `[Unreleased]` into `[12.0.17] - 2026-11-22` and merged at 10:30:39.
6. **Green on the exact commit, then the tag.** The push run on `12.0.x` for commit `f4f253d4` finished green at 10:31:15. The annotated tag `12.0.17` points at that commit. The GitHub release, titled with the tag only, was published at 10:31:46: thirty-one seconds after the gate, eleven minutes after the first PR opened.
7. **The notes.** A bare list, one bullet per merged PR, each starting with Remove or Change, naming the patch, linking the upstream issue and ending with the PR number.
8. **The other line.** At 10:32:34 the matching Entity Embed change merged for `11.0.x` (#89), which goes out with that line's next tag.
9. **Downstream.** Packagist picks the tag up through the GitHub webhook. A project on `12.0.x-dev` runs `composer update webship/patches`, which regenerates `composer.lock` and `patches.lock.json`. Project templates keep their locks on their own tags (Back to DEV removes them from the branch), so the next template tag carries the regenerated locks.

The story did not end there. The scheduled `Test patches` runs on `12.0.x` were red again on 2026-11-30 and 2026-12-07: upstream had moved again. The answer will be the same: a new tag, never a moved one.

Two of the note's four lines, with the links shortened to their numbers:

```markdown
- Remove the AI Validations Drupal 12 patch (`RequirementSeverity`): ai_validations
  1.4.1 carries the change, and the file no longer applied, which stopped
  `composer create-project drupal/webship_project:12.0.x-dev` (#84)
- Change the two Entity Embed feature patches (#3070343, #2679875) to the files
  re-rolled for Entity Embed 1.8.0, which moved its hooks into a class, and remove
  the three files 1.8.0 now carries (#88, patch files in #85)
```

## The rule: an advisory rides a routine patch release

I have released a large Drupal distribution since 2016. In all of its 231 release nodes, none is typed "Security update". When a dependency publishes an advisory, the fix reaches users through the next routine patch release of the distribution, and the advisory is linked in the body. My release agents carry the rule in plain words: "NEVER tick 'Security update' ... list the SA-* advisory links in the release-notes body". The release type is "Bug fixes" for a pre-release and "New features" only when the release adds one.

The reason is simple. A "Security update" release type tells every site that the project's own code had a vulnerability, that a security team coordinated it, and that an advisory for this project exists. A dependency's advisory is none of those things. Calling it a security release would send readers looking for an advisory that does not exist, and it would teach them to ignore the label when one does. An agent never chooses that type. If the project's own code is ever affected, the security team's process decides, and a human publishes.

What the note must do is make the advisory impossible to miss. Since 8.x-4.12 (2017-11-09), every such line sits inside "Highlighted important changes", with the advisory named and linked; 21 release notes of the distribution carry SA-CORE, SA-CONTRIB or PSA lines. The line from 8.x-4.12, verbatim:

```text
Updated [Custom Permissions] module from 8.1.0 to 8.1.1, as [Custom Permissions
module had a - Moderately critical - Access bypass - SA-CONTRIB-2017-083]
```

Today I write the same line in the commit-type form of Chapter 16, Commit Messages, still at the top of the note:

```markdown
### Highlighted important changes since 11.0.4

- task: #NNNNNNN Update Example Module from 2.1.3 to 2.1.4 for SA-CONTRIB-YYYY-NNN
  (Moderately critical, Access bypass). Update right away.
```

Drupal core shows the other half. The 11.4.14 security release names what it does not include: "Symfony has issued a security update today that is not included in this release", "Sites are responsible for managing third-party dependency updates." and "It is recommended that you update Symfony along with this release." A release note that says what it leaves to the reader is a security tool.

Chapter 28 gives the maintainer's side of a security issue as a method, step by step.

## Coordinated disclosure and embargo ceilings

Coordinated disclosure means the person who found the problem tells the maintainer in confidence, the maintainer prepares a fix, and the details go public with the fix, on a date both sides know. The embargo is the time in between. Every mature process publishes a ceiling for it, so nobody has to argue about the length under pressure.

| Policy | Ceiling or notice | Detail |
|---|---|---|
| Linux kernel security team | 7 days | "exceptional extension to 14 calendar days" |
| linux-distros list | 14 days maximum | "shorter than 7 days are preferable" |
| Google Project Zero | 90 days | 60 from 2 Feb 2027, 30 from 3 Jan 2028 |
| Project Zero, in the wild | 7 days | applies to bugs already exploited |
| Go | 90 days | pre-announcement 3 to 7 days before |
| OpenSSL | about 1 week notice | distributors get details about 2 weeks ahead |
| Django | about 1 week notice | date and severity to django-announce |
| Android | at least 1 month | partners first; source within 48 hours |
| Craft CMS | 30 days after the fix | then the GHSA and CVE go public |
| Rails | no advance notice | "We regret that we cannot make exceptions." |

The Project Zero dates are 2026 facts about the future: as of December 2026 the deadline is 90 days, and it falls to 60 in February 2027. The kernel team adds a rule to copy: "The security team does not assign CVEs". Requests go to the kernel CVE team, so the people fixing the bug are not the people classifying it.

Two lessons. A ceiling published in advance removes the argument. The notice to downstream users (Go's pre-announcement, OpenSSL's openssl-announce mail, Drupal's PSA on a Monday before a highly critical Wednesday release) is a separate step from disclosure. It tells operators to be ready without telling attackers what to look for.

## Advisory formats compared

An advisory is the security counterpart of a release note: a short, structured document that says what is affected, how bad it is, what to install, and who found and fixed it. The formats differ, and each has one idea to take.

| Advisory | Severity | Structure | Credit |
|---|---|---|---|
| Drupal SA | 25-point risk score | Project, Date, Risk, Vulnerability, CVE; Description; Solution | Reported By, Fixed By, Coordinated By |
| Debian DSA | per CVE list | one-paragraph summary, fixed version per suite | signed by the issuer |
| Ubuntu USN | per notice | Details, Update instructions, References | finder in Details |
| Apple | none shown | per component: Available for, Impact, Description | "CVE: Name"; Additional recognition |
| Android bulletin | per CVE row | patch levels; table of CVE, Type, Severity | separate acknowledgements page |
| Mozilla MFSA | Impact per CVE | Announced, Impact, Products, Fixed in | Reporter per CVE |

| Advisory | Severity | Structure | Credit |
|---|---|---|---|
| Chrome release post | per line | one line per fix with bug ID and CVE | bounty, name and report date |
| Microsoft guide | Critical to Low | per CVE row with exploitability index | Acknowledgements per CVE |
| OpenSSL | Critical to Low | severity decides the disclosure path | reporter per advisory |
| Redis | "Update urgency" line | urgency first, then Security fixes | handles |
| Go | none, no CVSS | public, embargoed or urgent track | attribution added to the CVE |
| Django | high, moderate, low | one heading per CVE in the release notes | "Thanks to X for the report." |

### Drupal: a score you can recompute

Drupal scores risk with the NIST Common Misuse Scoring System. Six factors add up to a number from 0 to 25: access complexity, authentication, confidentiality impact, integrity impact, exploit, and target distribution. The bands are Not Critical (0 to 4), Less Critical (5 to 9), Moderately Critical (10 to 14), Critical (15 to 19) and Highly Critical (20 to 25). SA-CORE-2026-019, an access bypass, scored 21 out of 25 and was exploited in the wild (25 November 2026). The three credit fields, Reported By, Fixed By and Coordinated By, name the people who did each kind of work. Coordination is real work, and Drupal names it.

### Apple: impact before mechanism

Apple's entry for iOS 26.6 gives the component ("Accessibility"), then "Impact: An attacker with physical access may be able to access sensitive user data during iPhone Mirroring", then "Description: This issue was addressed through improved state management." The impact is written in user terms; the description says how it was fixed in one sentence, with no exploit detail. "Additional recognition" thanks people whose help produced no CVE.

### Debian, Ubuntu, Mozilla, Android

DSA-6693-1 for glibc (8 December 2026) covers eight CVEs in two sentences and ends with "We recommend that you upgrade your glibc packages." USN-8095-2 names the consequence an administrator needs: "After a standard system update you need to reboot your computer to make all the necessary changes", and warns that "due to an unavoidable ABI change" third-party modules must be rebuilt. MFSA 2026-141 opens with "Announced: December 8, 2026 / Impact: high / Products: Thunderbird / Fixed in: Thunderbird 153.9". The Android bulletin publishes two patch levels per month, so partners can comply in stages, and states "We notify our Android partners of all issues at least a month before publishing the bulletin."

### Chrome and Microsoft

Each Chrome security line carries the reward, the bug ID, the severity, the CVE, a short class of bug, the reporter and the report date, for example `[$10,000][570347667] Critical CVE-2026-141751: Use after free in Writing Assistance`. Bug details "may be kept restricted until a majority of users are updated with a fix." Microsoft's Security Update Guide is the system of record for Patch Tuesday: each CVE row has a severity, an impact, an "Exploitation More/Less Likely" index and Acknowledgements.

### OpenSSL: severity decides disclosure

OpenSSL ties each severity to a disclosure path. Critical and High stay confidential until the fix and "trigger a new release of all supported versions". Moderate stays confidential until the next scheduled patch release. Low is "developed and fixed in public ... noted in the changelog and commit message". It also says plainly: "we do not use the CVSS scoring system to determine the severity".

### Redis, Go and Django

Redis opens every release note with one line an operator can triage on: "Update urgency: `SECURITY`: There are security fixes in the release." Go refuses severity labels and CVSS scores altogether ("we fundamentally disagree with the applicability of the scoring system to Go") and sorts each issue onto a public, an embargoed or an urgent track. Django's patch notes open with a count by label: "Django 6.1.4 fixes two security issues with severity "high", one security issue with severity "moderate", four security issues with severity "low", and several bugs in 6.1.3."

The pattern behind all of them, in the order I copy it: impact, then description, then fix, then credit, with a severity, an identifier and a fixed version, published on a known day.

## Fixed security days

A fixed day helps the people who apply updates. They can staff for it, plan maintenance windows, and stop refreshing advisory pages.

| Who | Security day | Note |
|---|---|---|
| Drupal | third Wednesday of the month | window from 1200 America/New York |
| Microsoft | second Tuesday, 10:00 PT | "Patch Tuesday"; out-of-band as needed |
| SAP | second Tuesday | "synchronized with ... other major software vendors" |
| Android | first Monday of the month | unless that Monday is a holiday |
| Oracle | third Tuesday of Jan, Apr, Jul, Oct | next: 19 Jan 2027 |
| PostgreSQL | second Thursday of Feb, May, Aug, Nov | out-of-cycle for critical fixes |
| .NET | Patch Tuesday | "no guarantee" of a release each month |

Drupal's page adds a sentence every project with a fixed day should borrow: "Not all core security windows will include a core security release," so sites should be ready whenever one is announced. Drupal also gives early warning: a PSA "on a Monday before a Wednesday security release" for highly critical issues.

My own rhythm since 2026-12-07 is a weekly release of webship-js and the Workspace core. A dependency advisory does not wait for that train. It gets its own patch release the day it lands, as in the 12.0.17 case, and the next weekly release includes it.

## SECURITY.md, GHSA, CVE, CNA, OSV, CSAF and VEX

The vocabulary is short:

- **SECURITY.md** is a file in the repository that says which versions are supported and how to report a vulnerability in confidence. GitHub shows it on the Security tab. OpenSSF Scorecard's Security-Policy check scores it: contact details (6/10), free text (3/10), disclosure terms and time windows (1/10).
- **GHSA** is a GitHub Security Advisory. Repository security advisories let maintainers discuss and fix a vulnerability out of public view, then publish; each gets a `GHSA-xxxx-xxxx-xxxx` ID, and "You can give credit to individuals who contributed to a security advisory." PHP, Wagtail, Laravel and Swift publish this way.
- **CVE** is the public identifier for one vulnerability, issued from cve.org.
- **CNA** is a CVE Numbering Authority, an organisation allowed to assign CVE IDs. GitHub is one ("authorized to assign CVE identification numbers"), and so are the PSF, Symfony, the ASF, the Eclipse Foundation and the OpenJS Foundation. Symfony publishes the CVE record "no later than one day after the blog" post.
- **OSV** is the Open Source Vulnerability schema, a machine-readable format with a database at osv.dev. The PSF publishes Python's advisory database in it, curl offers an OSV feed, and the GitHub Advisory Database is OSV-compatible.
- **CSAF** is the OASIS Common Security Advisory Framework, a machine-readable advisory document. Microsoft exposes Patch Tuesday data through its CVRF/CSAF API, and Red Hat publishes its security data as **CSAF/VEX**. VEX documents state whether a product is actually affected by a known vulnerability, so a scanner can stop flagging a CVE that does not apply.

For a small project the practical minimum is SECURITY.md plus confidential reporting and GHSA. Machine-readable feeds come next, when downstream tools start asking for them.

A note on my own repositories: as of 2026-12-09 none of the four Webship repositories I checked (workspace, webship-js, patches, drupal-patches) carries a SECURITY.md of its own. The template below is written to close that gap.

## The standards and the law

Two ISO standards cover this ground. ISO/IEC 29147:2018 covers receiving vulnerability reports and publishing remediation information; ISO/IEC 30111:2019 covers the internal handling process in between. Both were reconfirmed as current (2024 and 2025). Neither prescribes the layout of an advisory. As Chapter 17, The Standards Question, sets out, standards ask that the process exists and leave the format to practice.

The law is moving faster than the standards. The EU Cyber Resilience Act brings legal obligations for products with digital elements: vulnerability handling, security updates for the support period, and reporting exploited vulnerabilities to ENISA, with the reporting duties applying since 11 September 2026 and the full rules from 11 December 2027. For a maintainer this turns three habits into evidence: a published support period (Chapter 25, Long-Term Support and Release Trains), a confidential intake (SECURITY.md), and a record of when each fix shipped (the release notes and the tag).

In the United States, CISA's Known Exploited Vulnerabilities catalog drives federal patch deadlines, and NIST SP 800-218 (the SSDF) is the secure-development framework of reference. Since OMB memo M-26-05 (23 January 2026) the self-attestation form is no longer required everywhere: each agency "may choose to use" it, or ask for an SBOM in the contract.

## Credit in security work

Security credit has its own manners. Drupal names reporter, fixer and coordinator. WordPress names each reporter in the release post ("reported by Trail of Bits in collaboration with OpenAI", "reported by Anthropic"). Wagtail credits reporters and fixers on the bullet: "Security fix: Stored XSS attack via TableBlock (Miguel Segovia Gil, Matt Westcott)". Apache httpd adds a "Credits:" line per CVE. curl's 2026 lists credit AI-assisted reporters too. Go asks reporters to "include your preferred attribution as part of the report".

The newer question is AI-generated reports. Go asks reporters not to send LLM-generated reports without proper curation; Statamic says "Do not submit reports generated by automated tools, AI/LLM assistants ... without independent verification"; Grav rejects "LLM-generated code readings". My own rule for AI disclosure applies here as everywhere: `AI-Generated: Yes` belongs in the commit and the pull request that fix the issue, never in the release note or the advisory text.

## Template: SECURITY.md

Use this file in the root (or `.github/`) of every repository that ships releases. Replace the table and the contact.

```markdown
# Security Policy

## Supported versions

| Line   | Status            | Security fixes until |
| ------ | ----------------- | -------------------- |
| 2.0.x  | Active            | 2027-12-31           |
| 1.0.x  | Security only     | 2026-12-31           |
| < 1.0  | Not supported     | ended                |

Pre-releases (alpha, beta, rc) are not supported once their stable release is out.

## Reporting a vulnerability

Report in confidence, never in a public issue:

- GitHub: the Security tab of this repository, "Report a vulnerability".
- Email: security@example.com

Include the version, the steps to reproduce, the impact you observed, and how you
would like to be credited. Reports produced by AI tools are welcome only when a person
has verified them and can answer questions.

## What happens next

1. We acknowledge the report within 3 working days.
2. We confirm or decline it within 10 working days, and agree a disclosure date.
3. The embargo is at most 90 days, shorter if the issue is exploited.
4. The fix ships in a patch release of every supported line on the agreed day.
5. We publish an advisory (GHSA, with a CVE) and credit the reporter, the fixers and
   the coordinator, unless they ask not to be named.

## Dependencies

Advisories in dependencies are carried by our next patch release, released the day
the upstream fix is available, with the upstream advisory linked in the notes.
```

## Template: advisory

Use this shape for a GHSA body, a blog post or a mailing-list announcement. It follows the order impact, description, fix, credit.

```markdown
# EXAMPLE-SA-2026-001: Access bypass in ShopDemo checkout

- Project: acme/shopdemo
- Date: 2026-12-16
- Severity: High (scoring method and vector, if you publish one)
- Vulnerability: Access bypass
- Affected versions: >= 2.0.0, < 2.0.7; >= 1.4.0, < 1.4.12
- Fixed versions: 2.0.7, 1.4.12
- CVE: CVE-YYYY-NNNNN
- GHSA: GHSA-xxxx-xxxx-xxxx

## Impact

An authenticated customer can view another customer's order summary by changing
the order number in the confirmation URL.

## Description

The confirmation page loaded the order before checking its owner. The fix checks
ownership first and returns 404 for orders that belong to someone else.

## Solution

Update to 2.0.7 or 1.4.12:

    composer require acme/shopdemo:^2.0.7

No configuration change is needed. Lines before 1.4 are not supported; upgrade.

## Workaround

If you cannot update today, deny public access to /checkout/confirm/* at the web
server until you can.

## Credit

- Reported by: Jane Doe
- Fixed by: John Doe
- Coordinated by: editor1, release manager

## Timeline

- 2026-11-30: reported in confidence
- 2026-12-02: confirmed; disclosure date agreed
- 2026-12-16: fixed releases and this advisory published
```

## Chapter Summary

- A patch package that follows upstream is the everyday form of a security release: webship/patches 12.0.17 went from first PR to green tag in eleven minutes, through the same issue, PR, `Test patches` gate, annotated tag and lock regeneration as any release.
- A dependency's advisory rides a routine patch release, named and linked inside "Highlighted"; an agent never chooses a "Security update" release type. The distribution has carried 21 such SA lines since 2017 without a single security-typed release.
- Publish an embargo ceiling (kernel 7 to 14 days, linux-distros 14, Project Zero 90 falling to 60 in February 2027) and give operators notice separately from disclosure.
- Copy the best advisory ideas: Drupal's 25-point score and three-field credit, Apple's impact before mechanism, Redis's urgency line, OpenSSL's severity-to-disclosure rule, Ubuntu's reboot and ABI warnings.
- A fixed security day (Drupal's third Wednesday, Microsoft's second Tuesday, Android's first Monday) is a service to the people who patch.
- SECURITY.md, GHSA and a CNA-issued CVE are the minimum kit; OSV and CSAF/VEX make it machine-readable. ISO/IEC 29147 and 30111 require the process, not the format, and the EU Cyber Resilience Act turns support periods and reporting into obligations.

## Further reading

- webship/patches 12.0.17: the release in the case study. https://github.com/webship/patches/releases/tag/12.0.17
- webship/patches PR #84: the PR that carries the issue. https://github.com/webship/patches/pull/84
- webship/patches PR #88: the stacked change tested as one run. https://github.com/webship/patches/pull/88
- webship/drupal-patches 11.4.1: a core patch removed when core carried the fix. https://github.com/webship/drupal-patches/releases/tag/11.4.1
- Drupal security advisories: SA, PSA and the advisory list. https://www.drupal.org/security
- Drupal security risk levels: the 25-point scoring. https://www.drupal.org/drupal-security-team/security-risk-levels-defined
- Drupal SA-CORE-2026-019: an advisory with three credit fields. https://www.drupal.org/sa-core-2026-019
- Drupal 11.4.14: a security release that names what it leaves out. https://www.drupal.org/project/drupal/releases/11.4.14
- Drupal security advisory policy: coverage and opt-in. https://www.drupal.org/security-advisory-policy
- Drupal SA process policy: Wednesday releases and Monday PSAs. https://www.drupal.org/drupal-security-team/security-advisory-process-and-permissions-policy
- Drupal core release schedule: the security window. https://www.drupal.org/about/core/policies/core-release-cycles/schedule
- Linux kernel security bugs: the 7 and 14 day embargo. https://www.kernel.org/doc/html/latest/process/security-bugs.html
- linux-distros list: the 14-day maximum. https://oss-security.openwall.org/wiki/mailing-lists/distros
- Google Project Zero disclosure policy: 90, then 60, then 30 days. https://projectzero.google/vulnerability-disclosure-policy.html
- Debian DSA-6693-1: a glibc advisory. https://lists.debian.org/debian-security-announce/2026/msg00616.html
- Ubuntu USN-8095-2: reboot and ABI instructions. https://ubuntu.com/security/notices/USN-8095-2
- Apple iOS 26.6 security content: Impact and Description. https://support.apple.com/en-us/128066
- Apple security releases index. https://support.apple.com/en-us/100100
- Android Security Bulletin, December 2025: patch levels and partner notice. https://source.android.com/docs/security/bulletin/2025-12-01
- Android bulletin overview: the first-Monday rule. https://source.android.com/docs/security/bulletin/asb-overview
- Mozilla MFSA 2026-141: Reporter, Impact, Description. https://www.mozilla.org/en-US/security/advisories/mfsa2026-141/
- Chrome Releases: security lines with bounty and reporter. https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop.html
- Microsoft Security Update Guide. https://msrc.microsoft.com/update-guide
- Windows release cycle: Patch Tuesday at 10:00 PT. https://learn.microsoft.com/en-us/windows/deployment/update/release-cycle
- MSRC security updates API (CVRF/CSAF). https://github.com/microsoft/MSRC-Microsoft-Security-Updates-API
- OpenSSL security policy: severity and disclosure. https://openssl-library.org/policies/general/security-policy/
- Redis releases: the "Update urgency" line. https://github.com/redis/redis/releases
- Go security policy: tracks, pre-announcement, no CVSS. https://go.dev/doc/security/policy
- Django security policy. https://docs.djangoproject.com/en/dev/internals/security/
- Django security archive. https://docs.djangoproject.com/en/dev/releases/security/
- Django 6.1.4 release notes: the severity count. https://docs.djangoproject.com/en/dev/releases/6.1.4/
- Craft CMS security policy: the 30-day wait. https://github.com/craftcms/cms/security/policy
- Rails security policy. https://rubyonrails.org/security
- SAP security notes. https://support.sap.com/en/my-support/knowledge-base/security-notes-news.html
- Oracle Critical Patch Updates. https://www.oracle.com/security-alerts/
- PostgreSQL versioning policy: minor release dates. https://www.postgresql.org/support/versioning/
- .NET support policy: Patch Tuesday servicing. https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core
- WordPress 7.1.3: reporters named in a security release. https://wordpress.org/news/2026/10/wordpress-7-1-3-maintenance-and-security-release/
- Wagtail 8.1.1: reporters and fixers on the bullet. https://github.com/wagtail/wagtail/releases/tag/v8.1.1
- Apache httpd CHANGES: Credits per CVE. https://downloads.apache.org/httpd/CHANGES_2.4
- curl vulnerabilities table, JSON and OSV feed. https://curl.se/docs/vulnerabilities.html
- Statamic security policy: unverified AI reports. https://github.com/statamic/cms/blob/6.x/SECURITY.md
- Grav security policy. https://github.com/getgrav/grav/blob/develop/SECURITY.md
- GitHub: adding a security policy. https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/add-security-policy
- GitHub: repository security advisories and GitHub as a CNA. https://docs.github.com/en/code-security/concepts/vulnerability-reporting-and-management/repository-security-advisories
- GitHub Advisory Database. https://github.com/advisories
- CVE program. https://www.cve.org/
- Symfony security process: a CNA. https://symfony.com/doc/current/contributing/code/security.html
- Python security: PSRT, OSV database, CNA. https://www.python.org/dev/security/
- OSV schema. https://ossf.github.io/osv-schema/
- OSV database. https://osv.dev/
- OASIS CSAF documentation. https://oasis-open.github.io/csaf-documentation/
- Red Hat CSAF/VEX data. https://security.access.redhat.com/data/csaf/v2/
- OpenSSF Scorecard checks: Security-Policy. https://github.com/ossf/scorecard/blob/main/docs/checks.md
- OpenSSF vulnerability disclosure guide for maintainers. https://github.com/ossf/oss-vulnerability-guide
- ISO/IEC 29147: vulnerability disclosure. https://iso.org/standard/72311.html
- ISO/IEC 30111: vulnerability handling. https://iso.org/standard/69725.html
- NIST overview of the ISO vulnerability standards. https://csrc.nist.gov/projects/vulnerability-disclosure-guidelines/iso-pubs
- EU Cyber Resilience Act. https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act
- CISA Known Exploited Vulnerabilities catalog. https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- NIST SP 800-218 (SSDF). https://csrc.nist.gov/pubs/sp/800/218/final
- OMB M-26-05, Adopting a Risk-based Approach to Software and Hardware Security (2026-01-23). https://www.whitehouse.gov/wp-content/uploads/2026/01/M-26-05-Adopting-a-Risk-based-Approach-to-Software-and-Hardware-Security.pdf
