# Chapter 17: The Standards Question

---

When I planned this part of the book, I wanted to point readers to "the UN standard" for issue titles and git commits. The idea was simple: if one international standard says how an issue title and a commit message should look, every team could follow it, and every release note could be built from it.

So we looked for it, carefully, in the United Nations' own publications, in ISO, IEC and IEEE standards, in management frameworks and in public-sector rules. This chapter reports what we found, honestly. The short answer is that no such standard exists. The longer answer is more useful: the formal standards ask for records, the public sector asks for clear commit messages and changelogs, and the community has written the formats that fill the gap. The chapter ends with the one rule set this book recommends, a table that maps commit types to changelog sections, and a way to meet the ISO information items with a changelog and a release issue.

---

## The short answer

No United Nations body, and no ISO, IEC or IEEE standard, sets the format or wording of issue titles, commit messages or release notes.

The formal standards stop at *recording*. They require that change requests, problem reports, release plans and the status of configuration items be recorded, and in some cases what those records should contain. None of them says how a commit subject or a release-note line should read. Three research passes reached the same finding from different directions, through the UN's open-source publications, through the ISO and IEEE catalogues, and through the public-sector standards of several countries.

That is not a gap to apologise for. It means the formats are set by practice, and practice is something a reader can adopt tomorrow.

## What the formal standards do say

The standards below are the ones most often named when people ask about "the standard" for releases. Each covers something real. None covers the format of the record.

| Standard | What it covers | Format of commits, titles or notes? |
|---|---|---|
| ISO/IEC/IEEE 12207:2017 | Software life cycle processes | No |
| ISO/IEC/IEEE 15289:2019 | Content of life-cycle information items | Partly: content, not wording |
| IEEE 828-2012 | Configuration management | No |
| ISO/IEC 20000-1:2018 | Service management, change and release | No |
| ITIL 4 | Release management as a practice | No |
| ISO 8601 | Dates and times | Dates only |
| ISO/IEC 5962:2021 | SPDX, the SBOM format | The SBOM, not the notes |
| ISO/IEC 29147 and 30111 | Vulnerability disclosure and handling | Advisories, not commits |
| UN Regulation No. 156 | Software updates for road vehicles | No, and vehicles only |

### ISO/IEC/IEEE 12207: processes, not documents

ISO/IEC/IEEE 12207:2017 defines the software life cycle processes, among them the configuration management process (clause 6.3.5), which covers identifying items, controlling changes, recording their status and releasing them. It requires the process. In the words of 15289, which quotes it, 12207 does not "detail information items in terms of name, format, explicit content, and recording media". For that, it points to 15289.

### ISO/IEC/IEEE 15289: the information items

ISO/IEC/IEEE 15289:2019 "specifies the purpose and content of all identified systems and software life-cycle and service management information items (documentation)". It defines generic document types (description, plan, policy, procedure, report, request, specification) and a list of specific information items. The ones that touch releasing are:

| Item | Name |
|---|---|
| 10.6 | Change request |
| 10.11 | Configuration status report |
| 10.37 | Problem report |
| 10.47 | Release plan |
| 10.67 | User documentation |
| 10.68 | User notification |

There is no "release note" item and no "version description" item. Nothing in the standard addresses commit messages or the wording of titles. Presentation format, delivery media and tooling are out of its scope, and for the format of user documentation it points to ISO/IEC/IEEE 26514.

This is the closest any formal standard comes to our subject, and it is worth reading closely: 15289 tells you which records should exist and what they should contain, and leaves the form to you. We read its scope and table of contents from the publisher's free preview. The full text is sold, and I have not quoted its content clauses.

### IEEE 828: configuration management

IEEE 828-2012 "establishes the minimum requirements for processes for Configuration Management (CM)": identification, change control, status accounting, audits, and "software builds and release engineering". It sets no message format. As of December 2026 its status is "Inactive-Reserved", since 2023-03-30, with a revision (P828) in progress.

### ISO/IEC 20000-1 and ITIL 4: service management

ISO/IEC 20000-1:2018 is the requirements standard for service management systems. Its clause 8.5.1 covers change management and 8.5.3 release and deployment management, with "shall" requirements for a change policy, change approval, and planned, tested releases with a way back. The exact wording is behind the publisher's paywall, and it sets no format for the records.

ITIL 4, a management framework published by a company rather than a standards body, defines release management by its purpose: "to make new and changed services and features available for use." Deployment management is a separate practice. It is a useful vocabulary, and it says nothing about how a commit should read.

### The ISO standards at the edges of releasing

Three ISO standards do touch a release, at its edges:

- **ISO 8601** sets the `YYYY-MM-DD` date. Keep a Changelog recommends it for the date of each version, and this book uses it throughout.
- **ISO/IEC 5962:2021** is SPDX 2.2.1, the software bill of materials format. It governs the SBOM you may attach to a release, not the notes.
- **ISO/IEC 29147:2018** covers vulnerability disclosure, "receiving reports about potential vulnerabilities and ... disclosing vulnerability remediation information", and **ISO/IEC 30111** the handling between the two. They are close to a standard for security advisories (Chapter 24), but they prescribe no layout.

### UN Regulation No. 156: the only binding UN text, for vehicles

The only binding UN text on software release management that the research found is UN Regulation No. 156, from the UNECE World Forum for Harmonization of Vehicle Regulations (WP.29). In force since 22 January 2021, it requires vehicle manufacturers to run an audited Software Update Management System (SUMS) before type approval. Software relevant to type approval is identified by an RXSWIN, which must change when that software changes.

It is a real release standard, with real identifiers and real audits. It applies to road vehicles, and it says nothing about issue titles or commit messages. Another UN body, UN/CEFACT, is sometimes named in this context; its standards cover trade documents, such as orders and payments, not software change records.

## What the UN does publish about software

The United Nations has published principles and frameworks for open-source software in recent years. They are worth knowing, and they are worth quoting exactly, because they show what the UN asks of software projects.

### The UN Open Source Principles

The UN Open Source Principles were approved by the Digital and Technology Network of the UN System Chief Executives Board, and drafted by Open Source United, the UN community of practice. They have been publicly endorsed by the Open Source Initiative (the first to do so), by France (the first government) and by dozens of organisations. The eight principles, verbatim:

1. Open by Default
2. Contribute back
3. Secure by Design
4. Foster inclusive participation
5. Design for reusability
6. Provide documentation
7. RISE (recognize, incentivize, support, empower)
8. Sustain and scale

Several of them speak to the practice in this book. "Provide documentation" is what a release note and a changelog are. "RISE (recognize, incentivize, support, empower)" is what credit in commits and release notes does (Chapter 23). "Contribute back" is what an upstream patch with a copied title does (Chapter 13). But the principles stay at the level of principle. They do not say how to write any of it.

### The Open Source United Common Policy Framework

The annexes of the Common Policy Framework (a July 2025 PDF) give UN entities staged guidelines, from S1 to S4, covering governance, licensing, a software catalogue, code hosting and capacity building. The code-hosting items come closest to our subject:

- "Implement automated CI pipelines" (CH3)
- "Conduct security scans for hosted code" (CH4)
- "Enforce Contributor License Agreement (CLA) for external users" (CH7)
- "Manage merge request approvals by designated UN project leads" (CH10)
- "Enable collaborative tools (discussions, issues, milestones)" (CH12)

These ask for issues, merge requests, approvals and CI. They set no format for the issue title, the commit or the release note. The annexes credit their own contributors by agency, which is a good habit in any document.

### The Digital Public Goods Standard

The Digital Public Goods Standard, maintained by the DPG Alliance (UNICEF and UNDP are among its founders), has nine indicators: relevance to the Sustainable Development Goals, open licensing, clear ownership, platform independence, documentation, a mechanism for extracting data, privacy and applicable laws, standards and best practices, and do-no-harm. The standard is itself versioned on GitHub under CC-BY-SA 4.0 and accepts issues. It requires documentation and best practice, and sets no release-note format.

### The finding

The research searched the UN open-source site, the Common Policy Framework annexes, the DPG Standard and UNICEF's innovation pages. None of them contains a rule for commit messages, issue titles or release notes. That is the honest answer to the question this chapter began with.

## The public-sector texts that come closest

Outside the UN, two public-sector texts do speak to commits and changelogs directly. They are national or independent, not international, and they are the closest normative texts we found.

### The Standard for Public Code

The Standard for Public Code, maintained by the Foundation for Public Code, is written in the language of requirements: MUST, SHOULD, OPTIONAL. Two of its criteria matter here. From "Maintain version control":

- "All decisions MUST be documented in commit messages."
- "Every commit message MUST link to discussions and issues wherever possible."
- "Maintainers SHOULD mark released versions of the codebase, for example using revision tags."

From "Document codebase maturity":

- "The codebase MUST be versioned."
- "The codebase SHOULD contain a log of changes from version to version, for example in the CHANGELOG."
- "The method for assigning version identifiers SHOULD be documented."
- "It is OPTIONAL to use semantic versioning."

These lines say what this book says, in normative words: decisions belong in commits, commits link to issues, releases are tagged, and a changelog records each version. The format `type: #issue Summary` meets the first two directly, because the issue number is in every subject.

### The GDS Way

The UK Government Digital Service publishes the GDS Way, its engineering standards. Its page on working with Git sets commit-message rules:

- "A good commit message briefly summarises the "what" for scanning purposes, but also includes the "why"."
- "Commit messages should start with a one-line summary no longer than 50 characters... with a leading capital and no full stop. The Git convention is to write these in the imperative mood."
- "A link to a ticket in an issue tracker should not be seen as an alternative to writing a commit message."

The GDS Way's 50-character summary is shorter than the 72 characters this book allows, because the type and the issue number take space. Its other rules match: a capital, no full stop, the imperative, and the "why" in the body. Its last rule is one every team should print: the ticket link is not the message.

### publiccode.yml

publiccode.yml, started in Italy and now maintained by the Foundation for Public Code, is a metadata file that public software carries in its repository root. Among its fields are `softwareVersion`, `releaseDate` and `developmentStatus`. Catalogues in Italy and elsewhere read it. A fragment, for a sample project:

```yaml
# publiccode.yml (fragment): the release fields move with every release.
softwareVersion: "2.4.1"
releaseDate: "2026-12-09"
developmentStatus: stable
```

It is not a release-note format, but it is a place where the version and the date are recorded in a machine-readable way, in ISO 8601, which a release checklist should update.

## The community standards that fill the gap

Where the formal standards stop, the community standards begin. None has a standards body behind it. All are free, versioned, short and widely used:

| Standard | What it sets | Who uses it (examples) |
|---|---|---|
| Conventional Commits 1.0.0 | The shape of a commit message and its types | Angular, Vue, Vite, ESLint, Drupal core |
| Semantic Versioning 2.0.0 | MAJOR.MINOR.PATCH and pre-releases | Most libraries and tools |
| Calendar Versioning | Version numbers from dates | Ubuntu, pip, JetBrains |
| Keep a Changelog 1.1.0 | Changelog sections and order | Tailwind CSS, Cucumber-js, Behat |
| Git trailers | Credit and references in commits | Linux kernel, Git, Drupal |
| GNU Coding Standards, Change Logs | The GNU change log form | GNU projects |

Conventional Commits calls itself "a lightweight convention on top of commit messages", and that is its strength. A team can adopt it in an afternoon, check it with a hook (Chapter 16), and generate a draft of its release notes from it. When Drupal core adopted it in November 2025, it showed that a large community with fifteen years of its own format can move to it, and its page explains every choice it made.

## The recommendation: one rule set

So, instead of a UN standard, the book recommends one rule set, built from the community standards above and from the practice of the earlier chapters. It has seven rules.

**1. One summary in three places.** The same summary serves as the issue title, the commit subject and the release-note line. In the tracker the title is `type: Summary`, and the tracker adds the number. In the merge request title and the commit subject it is `type: #issue Summary`. In the release note it is the same line, with the issue linked.

**2. Drupal's nine types.** `fix`, `feat`, `ci`, `docs`, `perf`, `refactor`, `test`, `task`, `revert`. `task` replaces `chore`, which is the common Conventional Commits alias. A breaking change adds `!` after the type, or a `BREAKING CHANGE:` footer, and goes at the top of the release note.

**3. A body that answers three questions.** What problem the change solves, why this way, and what else was considered, as Git's SubmittingPatches asks. Not a ticket link instead of text.

**4. Trailers for people.** `Co-authored-by:`, `Reported-by:`, `Reviewed-by:`, `Tested-by:`, and `Signed-off-by:` where the project uses the Developer Certificate of Origin. On drupal.org, `By:` lines. Never `@name`. Where AI took part, `AI-Generated: Yes`, in the commit and the merge request, never in the release note.

**5. A Keep a Changelog file.** Sections Added, Changed, Deprecated, Removed, Fixed and Security, an Unreleased section at the top, the newest version first, ISO 8601 dates, and a statement of the versioning scheme.

**6. SemVer, or CalVer where time matters more.** Semantic Versioning for libraries, tools and anything with an API. Calendar Versioning only where the date matters more than compatibility: applications, yearly releases, distributions on a fixed train. Pair CalVer with a changelog and a deprecation policy, because a date says nothing about breaking changes.

**7. Two layers.** The changelog for the record, and a short post for people, as jQuery, Bootstrap and VS Code do. My own release node on drupal.org and the GitHub release beside it fit that pattern (Chapter 6).

### One change, all the way through

A sample change, written once and used everywhere. The issue title, in the tracker:

```text
fix: Checkout button stays disabled after a coupon is removed
```

The commit, after the issue became #482:

```text
fix: #482 Checkout button stays disabled after a coupon is removed

Removing a coupon recalculated the total but never re-ran the form
validation, so the button kept the state from the coupon check. Re-run the
validation after every total change. A per-field listener was considered
and dropped: it missed totals changed by the shipping method.

Reported-by: editor1
Co-authored-by: Jane Doe <jane@example.com>
AI-Generated: Yes
```

The changelog entry:

```markdown
## [2.4.1] - 2026-12-09

### Fixed

- Checkout button stays disabled after a coupon is removed
  ([#482](https://example.com/shopdemo/issues/482)). Thanks editor1 for
  the report.
```

The line in the short post for people:

```markdown
**Coupons:** removing a coupon no longer leaves the checkout button
disabled.
```

Four places, one summary. A reader of the post can follow the changelog to the issue, and a developer reading `git blame` five years later reads the same words.

### Mapping types to changelog sections

The type of a commit decides where its line goes. The table below maps each type to a Keep a Changelog section, to the five sections my own release notes have used since 2017 (Highlighted, Added, Changed, Updates, Fixes), and to the Semantic Versioning part it bumps.

| Type | Keep a Changelog | Five-section notes | SemVer |
|---|---|---|---|
| `feat` | Added | Added | MINOR |
| `fix` | Fixed | Fixes | PATCH |
| `perf` | Changed | Changed | PATCH |
| `refactor` | Hidden, or Changed if users see it | Changed | PATCH |
| `revert` | Removed or Changed | Changed or Fixes | As the reverted change |
| `task` (dependency update) | Changed, or hidden | Updates | PATCH |
| `task` (other) | Hidden unless users see it | Changed | PATCH |
| `docs` | Hidden, unless user docs | Added or Changed | None |
| `ci`, `test` | Hidden | Added (for new tests) | None |
| Any type with `!` | Changed or Removed, flagged at the top | Highlighted | MAJOR |

Three cases need a word more:

- **Security fixes** are `fix` commits whose line goes in the Security section, with the advisory ID, and at the top of the note. My own notes name the advisory inside Highlighted, with its link (Chapter 24).
- **Deprecations** have no type of their own. Write them as `feat` or `refactor` with a "Deprecate" summary, and list them under Deprecated. Keep a Changelog: "If you do nothing else, list deprecations, removals, and any breaking changes in your changelog."
- **Hidden** means hidden from the release note for users, not from the record. The commit stays in history, and a full changelog may list it under a separate heading for developers.

## Meeting ISO/IEC/IEEE 15289 with a changelog and a release issue

An organisation that must show conformance to a life-cycle standard may ask whether this practice is enough. From the scope and contents of 15289, the information items that touch releasing can each be met by records this book already keeps:

| 15289 item | What it records | What meets it in this practice |
|---|---|---|
| 10.6 Change request | A requested change, its reason and its approval | The issue: title, Problem/Motivation, Proposed resolution, Checkpoints |
| 10.37 Problem report | A defect, how to reproduce it, its status | The fix issue: Steps to reproduce (in Gherkin), versions, the exact error, status |
| 10.47 Release plan | What goes into a release, and when | The Plan issue: `Plan: Release <Project> <version>`, the snippet, the published weekly calendar |
| 10.11 Configuration status report | The state of items and versions | CHANGELOG.md with Unreleased, the tags, the release node, the "✅ Released" links on every issue |

Two more items are met by the release itself. 10.68 User notification is the release note and the short post; 10.67 User documentation is the documentation that Checkpoints 5 and 6 require on every change (Chapter 15).

The Release line of the Checkpoints ties the four items together. When it is ticked and linked to the release node, the change request (the issue), the problem report (its steps), the release plan (the Plan issue that lists it) and the configuration status (the changelog entry and the tag) point at one another. An auditor can start anywhere and reach everything else in a click.

One caution. We read the scope and the table of contents of 15289, not its full content clauses, which are sold separately. An organisation that must certify conformance should check each item's required content against the full text. The mapping above shows where the records live; it does not replace that check.

## Why not wait for a standard

A formal standard for commit messages may come one day. Waiting for it costs every release until then. The community formats are already what most projects use, they are free to read, they change through public discussion, and tools check them. The Standard for Public Code, the GDS Way and the UN Open Source Principles ask for what those formats deliver: decisions in commits, links to issues, tagged releases, a changelog, documentation and credit.

So the answer to "which standard should we follow?" is: the one you can follow today, consistently, everywhere. Conventional Commits with Drupal's nine types for the summary, git trailers for the people, Keep a Changelog for the record, SemVer or CalVer for the number, and a short post for the reader.

## Chapter Summary

- No UN, ISO, IEC or IEEE standard sets the format of issue titles, commit messages or release notes. The formal standards stop at recording.
- ISO/IEC/IEEE 12207 requires processes. ISO/IEC/IEEE 15289 lists information items, among them 10.6 Change request, 10.11 Configuration status report, 10.37 Problem report and 10.47 Release plan, and has no release-note item. IEEE 828, ISO/IEC 20000-1 and ITIL 4 cover configuration, change and release management without a message format.
- ISO 8601, ISO/IEC 5962 (SPDX) and ISO/IEC 29147 and 30111 touch the edges of a release: dates, the SBOM, and advisories.
- UN Regulation No. 156 is the only binding UN text on software updates, and it covers road vehicles only.
- The UN Open Source Principles, the Common Policy Framework and the Digital Public Goods Standard ask for openness, documentation, CI, issues and credit, without a format.
- The Standard for Public Code ("All decisions MUST be documented in commit messages") and the GDS Way (a 50-character imperative summary plus the "why") come closest.
- The book's rule set: one summary as issue title, commit subject and release-note line, `type: #issue Summary`; Drupal's nine types; trailers for people; Keep a Changelog; SemVer or CalVer; two layers.
- A well-kept changelog plus a release issue, linked through the Release line of the Checkpoints, meets the release-related information items of 15289.

## Further reading

- ISO/IEC/IEEE 15289:2019, catalogue page. https://www.iso.org/standard/74909.html
- ISO/IEC/IEEE 15289:2019, free preview with scope and contents. https://cdn.standards.iteh.ai/samples/74909/24359dd8f7184f7dbec19eed52a9e9ad/ISO-IEC-IEEE-15289-2019.pdf
- ISO/IEC/IEEE 12207:2017, summary. https://quality.arc42.org/standards/iso12207
- ISO/IEC/IEEE 26514:2022, catalogue page. https://www.iso.org/standard/77451.html
- IEEE 828-2012, standard page. https://standards.ieee.org/ieee/828/5367/
- ISO/IEC 20000-1:2018, catalogue entry. https://standards.iteh.ai/catalog/standards/iso/903ab242-c4e0-41ca-b2fb-a5cbac49ea20/iso-iec-20000-1-2018
- ITIL 4, release management (courseware). https://www.oreilly.com/library/view/itil-4-create/9781787783393/xhtml/Chap10.html
- Axelos, Release management is different to change enablement. https://axelos.com/resource-hub/blog/release-management-its-different-to-change-enablement
- ISO 8601, date and time format. https://www.iso.org/iso-8601-date-and-time-format.html
- SPDX becomes ISO/IEC 5962:2021. https://www.linuxfoundation.org/press/featured/spdx-becomes-internationally-recognized-standard-for-software-bill-of-materials
- ISO/IEC 29147:2018, vulnerability disclosure. https://www.iso.org/standard/72311.html
- ISO/IEC 30111, vulnerability handling. https://iso.org/standard/69725.html
- UN Regulation No. 156, in EUR-Lex. https://eur-lex.europa.eu/eli/reg/2021/388/oj
- UN/CEFACT, overview. https://en.wikipedia.org/wiki/UN/CEFACT
- UN Open Source Principles. https://opensource.un.org/en/news/united-nations-open-source-principles
- Open Source United, Common Policy Framework (annexes, July 2025). https://opensource.un.org/sites/default/files/2025-07/common_policy_framework.pdf
- Digital Public Goods Standard. https://digitalpublicgoods.net/standard/
- Digital Public Goods Standard on GitHub. https://github.com/DPGAlliance/DPG-Standard
- Standard for Public Code. https://standard.publiccode.net/
- Standard for Public Code, Maintain version control. https://standard.publiccode.net/criteria/maintain-version-control.html
- Standard for Public Code, Document codebase maturity. https://standard.publiccode.net/criteria/document-codebase-maturity.html
- publiccode.yml. https://yml.publiccode.tools/
- The GDS Way, Working with Git. https://gds-way.digital.cabinet-office.gov.uk/standards/source-code/working-with-git.html
- Conventional Commits 1.0.0. https://www.conventionalcommits.org/en/v1.0.0/
- Drupal, The format of the Git commit message. https://www.drupal.org/node/3586390
- Semantic Versioning 2.0.0. https://semver.org/
- Calendar Versioning. https://calver.org/
- Keep a Changelog 1.1.0. https://keepachangelog.com/en/1.1.0/
- Git, SubmittingPatches. https://git-scm.com/docs/SubmittingPatches
- GNU Coding Standards, Change Logs. https://www.gnu.org/prep/standards/html_node/Change-Logs.html
