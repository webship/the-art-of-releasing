# Chapter 24: Security Releases

---

At 09:40 a library that ShopDemo depends on publishes a security advisory and a fixed version. By 10:00 Jane Doe has a pull request open that raises the minimum version, with the advisory linked in its body. By 10:30 the pipeline is green on the exact commit, the tag is out, and the release note names the advisory at the top. Nothing about the release was special except its order and its speed.

A security release is an ordinary release with a deadline. The tag, the notes, the gates and the close cycle are the same as on any other day. What changes is the order of the steps, who may know what and when, and how loudly the release asks to be installed. This chapter opens Part VI with the rule for dependency advisories, then looks at how operating systems, languages, browsers and foundations handle disclosure, advisories and fixed security days. It ends with two templates.

---

## Follow upstream fast, with a new tag

Most security releases a maintainer makes are not about their own code. Something moved upstream, and the right answer is a fast, routine patch release.

A patch package shows the shape clearly. It carries patches for other projects, so it lives downstream of all of them. When an upstream module ships a release that already contains a fix, the patch no longer applies, `composer-exit-on-patch-failure: true` stops the build, and every new project fails on its first command.

The method that works is the ordinary one, done quickly:

1. **Reproduce on a clean install.** Install a test project with plugins off, and apply every patch in order against what Composer resolves today. One run finds every stale file, not just the first.
2. **Stack the fixes.** One pull request per upstream change, stacked so the last one tests them all together. Merge only when that combined run is green.
3. **Move the changelog.** Move the lines from `[Unreleased]` into the new version, with the date.
4. **Tag the green commit.** Tag only the exact commit whose pipeline passed. Never move a released tag; if upstream moves again tomorrow, the answer is a new tag.
5. **Let consumers pull it.** Packagist or npm picks up the tag, and each project runs its own update to regenerate its lock files.

Each note line names the patch, says why it changed, links the upstream issue and ends with the pull request number:

```markdown
- Remove the Example Module Drupal 12 patch: example_module 1.4.1
  carries the change, and the file no longer applied, which stopped
  `composer create-project` (#84)
```

## An advisory rides a routine patch release

When a dependency publishes an advisory, the fix reaches users through the next routine patch release. The advisory is linked in the body. The release is not typed "Security update".

The reason is simple. A "Security update" release type tells every user that the project's own code had a vulnerability, that a security team coordinated it, and that an advisory for this project exists. A dependency's advisory is none of those things. Calling it a security release sends readers looking for an advisory that does not exist, and teaches them to ignore the label when one does. If the project's own code is ever affected, the security team's process decides the type, and a human publishes. An agent never chooses it.

What the note must do is make the advisory impossible to miss. A large Drupal distribution has put every such line at the top, inside "Highlighted important changes", with the advisory named and linked, since its 8.x-4.12 release (2017-11-09). The line from that release, verbatim:

```text
Updated [Custom Permissions] module from 8.1.0 to 8.1.1, as [Custom Permissions
module had a - Moderately critical - Access bypass - SA-CONTRIB-2017-083]
```

In the commit-type form of Chapter 16, the same line reads:

```markdown
### Highlighted important changes since 11.0.4

- task: #NNNNNNN Update Example Module from 2.1.3 to 2.1.4 for SA-CONTRIB-YYYY-NNN
  (Moderately critical, Access bypass). Update right away.
```

Drupal core shows the other half. Its 11.4.14 security release names what it does not include: "Symfony has issued a security update today that is not included in this release", "Sites are responsible for managing third-party dependency updates." and "It is recommended that you update Symfony along with this release." A release note that says what it leaves to the reader is a security tool.

Chapter 28 gives the maintainer's side of a security issue as a method, step by step.

## Publish an embargo ceiling before you need it

Coordinated disclosure means the finder tells the maintainer in confidence, the maintainer prepares a fix, and the details go public with the fix, on a date both sides know. The embargo is the time in between. Every mature process publishes a ceiling for it, so nobody has to argue about the length under pressure.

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

The kernel team adds a rule worth copying: "The security team does not assign CVEs". The people fixing the bug are not the people classifying it.

Notice is a separate step from disclosure. Go's pre-announcement, OpenSSL's announce mail and Drupal's PSA "on a Monday before a Wednesday security release" tell operators to be ready, without telling attackers what to look for.

## Write the advisory as impact, description, fix, credit

An advisory is the security counterpart of a release note: a short, structured document that says what is affected, how bad it is, what to install, and who found and fixed it. Each format below has one idea worth taking.

| Advisory | Severity | The idea to copy |
|---|---|---|
| Drupal SA | 25-point risk score | a score anyone can recompute; Reported By, Fixed By, Coordinated By |
| Apple | none shown | Impact in user terms before the mechanism; Additional recognition |
| Debian DSA | per CVE list | two sentences and the fixed version per suite |
| Ubuntu USN | per notice | says when a reboot or a module rebuild is needed |
| Android bulletin | per CVE row | two patch levels a month, so partners comply in stages |
| Mozilla MFSA | Impact per CVE | a header with Announced, Impact, Products, Fixed in |
| Chrome release post | per line | bounty, bug ID, CVE, reporter and date on one line |
| OpenSSL | Critical to Low | severity decides the disclosure path |
| Redis | "Update urgency" line | urgency first, so operators can triage |
| Go | none, no CVSS | public, embargoed or urgent track |
| Django | high, moderate, low | a count of issues by severity in the first line |

**A score you can recompute.** Drupal scores risk with the NIST Common Misuse Scoring System. Six factors add up to a number from 0 to 25: access complexity, authentication, confidentiality impact, integrity impact, exploit, and target distribution. The bands run from Not Critical (0 to 4) to Highly Critical (20 to 25). A reader can check the number instead of trusting it.

**Impact before mechanism.** Apple's entry for iOS 26.6 gives the component, then "Impact: An attacker with physical access may be able to access sensitive user data during iPhone Mirroring", then "Description: This issue was addressed through improved state management." The impact is in user terms. The description says how it was fixed, in one sentence, with no exploit detail.

**Tell the operator what to do next.** Ubuntu's USN-8095-2 says "After a standard system update you need to reboot your computer to make all the necessary changes", and warns that "due to an unavoidable ABI change" third-party modules must be rebuilt. Debian ends with "We recommend that you upgrade your glibc packages."

**Let severity decide disclosure.** OpenSSL keeps Critical and High issues confidential until the fix, and they "trigger a new release of all supported versions". Moderate waits for the next scheduled patch release. Low is "developed and fixed in public ... noted in the changelog and commit message". OpenSSL also says plainly: "we do not use the CVSS scoring system to determine the severity". Go goes further and refuses severity labels altogether: "we fundamentally disagree with the applicability of the scoring system to Go".

**Put urgency in the first line.** Redis: "Update urgency: `SECURITY`: There are security fixes in the release." Django: "Django 6.1.4 fixes two security issues with severity "high", one security issue with severity "moderate", four security issues with severity "low", and several bugs in 6.1.3."

The pattern behind all of them, in the order to copy: impact, then description, then fix, then credit, with a severity, an identifier and a fixed version, published on a known day.

## Fix a security day

A fixed day helps the people who apply updates. They can staff for it, plan maintenance windows, and stop refreshing advisory pages.

| Who | Security day | Note |
|---|---|---|
| Drupal | third Wednesday of the month | window from 1200 America/New York |
| Microsoft | second Tuesday, 10:00 PT | "Patch Tuesday"; out-of-band as needed |
| SAP | second Tuesday | "synchronized with ... other major software vendors" |
| Android | first Monday of the month | unless that Monday is a holiday |
| Oracle | third Tuesday of Jan, Apr, Jul, Oct | quarterly Critical Patch Update |
| PostgreSQL | second Thursday of Feb, May, Aug, Nov | out-of-cycle for critical fixes |

Drupal's page adds a sentence every project with a fixed day should borrow: "Not all core security windows will include a core security release," so sites should be ready whenever one is announced.

A fixed day is for the project's own advisories. A dependency advisory does not wait for it, or for a weekly train: it gets its own patch release the day the upstream fix lands, and the next scheduled release includes it.

## Learn the short vocabulary

**SECURITY.md** is a file in the repository that says which versions are supported and how to report a vulnerability in confidence. GitHub shows it on the Security tab. OpenSSF Scorecard's Security-Policy check scores it: contact details (6/10), free text (3/10), disclosure terms and time windows (1/10).

**GHSA** is a GitHub Security Advisory. Maintainers discuss and fix a vulnerability out of public view, then publish with a `GHSA-xxxx-xxxx-xxxx` ID, and "You can give credit to individuals who contributed to a security advisory."

**CVE** is the public identifier for one vulnerability. A **CNA** (CVE Numbering Authority) is an organisation allowed to assign CVE IDs. GitHub is one, and so are the PSF, Symfony, the ASF, the Eclipse Foundation and the OpenJS Foundation.

**OSV** is the Open Source Vulnerability schema, a machine-readable format with a database at osv.dev. **CSAF** is the OASIS Common Security Advisory Framework. **VEX** documents state whether a product is actually affected by a known vulnerability, so a scanner can stop flagging a CVE that does not apply.

For a small project, the practical minimum is SECURITY.md plus confidential reporting and GHSA. Machine-readable feeds come next, when downstream tools start asking for them.

## Know what the standards and the law ask

ISO/IEC 29147:2018 covers receiving vulnerability reports and publishing remediation information, and ISO/IEC 30111:2019 the handling in between. Neither prescribes the layout of an advisory. As Chapter 17 sets out, standards ask that the process exists and leave the format to practice.

The law is moving faster. The EU Cyber Resilience Act brings legal duties for products with digital elements: vulnerability handling, security updates for the support period, and reporting exploited vulnerabilities to ENISA. The reporting duties apply from 11 September 2026 and the full rules from 11 December 2027. For a maintainer this turns three habits into evidence: a published support period (Chapter 25), a confidential intake (SECURITY.md), and a record of when each fix shipped (the release notes and the tag).

In the United States, CISA's Known Exploited Vulnerabilities catalog drives federal patch deadlines, and NIST SP 800-218 (the SSDF) is the secure-development framework of reference. Since OMB memo M-26-05 (23 January 2026), each agency "may choose to use" the self-attestation form, or ask for an SBOM in the contract.

## Credit the finders, and verify AI reports

Security credit has its own manners. Drupal names reporter, fixer and coordinator. WordPress names each reporter in the release post. Wagtail credits both on the bullet: "Security fix: Stored XSS attack via TableBlock (Miguel Segovia Gil, Matt Westcott)". Apache httpd adds a "Credits:" line per CVE. Go asks reporters to "include your preferred attribution as part of the report". Chapter 23 covers credit in depth.

AI-generated reports are the newer question. Statamic says "Do not submit reports generated by automated tools, AI/LLM assistants ... without independent verification"; Grav rejects "LLM-generated code readings". AI help in the fix is disclosed the same way as everywhere in this book: `AI-Generated: Yes` in the commit and the pull request, never in the release note or the advisory text.

## Template: SECURITY.md

Put this file in the root (or `.github/`) of every repository that ships releases. Replace the table and the contact.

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

## What to take away

- A security release is an ordinary release with a deadline: same gates, same tag rules, faster order.
- A dependency's advisory rides a routine patch release, named and linked at the top of the note; never type it "Security update".
- Publish an embargo ceiling in advance, and give operators notice separately from disclosure.
- Write each advisory as impact, description, fix, credit, with a severity, an identifier and a fixed version.
- Start with SECURITY.md, confidential reporting and GHSA; add machine-readable feeds when downstream tools ask.

## Further reading

- Drupal security risk levels: the 25-point scoring. https://www.drupal.org/drupal-security-team/security-risk-levels-defined
- Linux kernel security bugs: the 7 and 14 day embargo. https://www.kernel.org/doc/html/latest/process/security-bugs.html
- Google Project Zero disclosure policy. https://projectzero.google/vulnerability-disclosure-policy.html
- OpenSSL security policy: severity and disclosure. https://openssl-library.org/policies/general/security-policy/
- GitHub: repository security advisories. https://docs.github.com/en/code-security/concepts/vulnerability-reporting-and-management/repository-security-advisories
- OpenSSF vulnerability disclosure guide for maintainers. https://github.com/ossf/oss-vulnerability-guide
