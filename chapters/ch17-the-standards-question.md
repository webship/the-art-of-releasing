# Chapter 17: The Standards Question

---

A new team lead at ShopDemo opens the first planning meeting with a simple request. Before the team argues about commit messages, find the international standard and follow it. Jane Doe takes the task. A week later she has read the UN's open-source pages, the ISO catalogue and two government handbooks, and she has an answer nobody expected: there is no such standard.

This chapter retraces that search. The formal standards ask for records. The public sector asks for clear commit messages and changelogs. The community has written the formats that fill the gap. The chapter ends with one rule set, a table that maps commit types to changelog sections, and a way to meet the ISO information items with a changelog and a release issue.

---

## The short answer

No United Nations body, and no ISO, IEC or IEEE standard, sets the format or wording of issue titles, commit messages or release notes.

The formal standards stop at *recording*. They require that change requests, problem reports, release plans and the status of configuration items be recorded. Some say what those records should contain. None says how a commit subject or a release-note line should read.

That is not a gap to apologise for. The formats are set by practice, and a team can adopt a practice tomorrow.

## What the formal standards do say

These are the standards people name most often when they ask about "the standard" for releases. Each covers something real. None covers the format of the record.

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

### 12207 asks for processes

ISO/IEC/IEEE 12207:2017 defines the software life cycle processes. One of them is configuration management (clause 6.3.5): identify items, control changes, record their status and release them.

It requires the process, not the documents. In the words of 15289, which quotes it, 12207 does not "detail information items in terms of name, format, explicit content, and recording media". For that, it points to 15289.

### 15289 lists the records

ISO/IEC/IEEE 15289:2019 "specifies the purpose and content of all identified systems and software life-cycle and service management information items (documentation)". The items that touch releasing are these:

| Item | Name |
|---|---|
| 10.6 | Change request |
| 10.11 | Configuration status report |
| 10.37 | Problem report |
| 10.47 | Release plan |
| 10.67 | User documentation |
| 10.68 | User notification |

There is no "release note" item. Nothing addresses commit messages or the wording of titles. Presentation format and tooling are out of scope, and for user documentation the standard points to ISO/IEC/IEEE 26514.

This is the closest any formal standard comes to the subject of this book. It says which records should exist and what they contain, and leaves the form to you. This chapter reads its scope and contents from the publisher's free preview; the full text is sold, and its content clauses are not quoted here.

### Configuration and service management

IEEE 828-2012 "establishes the minimum requirements for processes for Configuration Management (CM)": identification, change control, status accounting, audits, and "software builds and release engineering". It sets no message format. On 2023-03-30 its status became "Inactive-Reserved", with a revision project, P828, to follow it.

ISO/IEC 20000-1:2018 is the requirements standard for service management. Clause 8.5.1 covers change management and 8.5.3 release and deployment management. It asks for a change policy, change approval, and planned, tested releases with a way back. It sets no format for the records.

ITIL 4 is a framework published by a company, not a standards body. It defines release management by its purpose: "to make new and changed services and features available for use." The vocabulary is useful. It says nothing about how a commit should read.

### Standards at the edges of a release

Three ISO standards touch a release at its edges:

- **ISO 8601** sets the `YYYY-MM-DD` date. Keep a Changelog recommends it, and this book uses it throughout.
- **ISO/IEC 5962:2021** is SPDX 2.2.1, the software bill of materials format. It governs the SBOM you may attach to a release, not the notes.
- **ISO/IEC 29147:2018** covers vulnerability disclosure, and **ISO/IEC 30111** the handling between report and fix. They come close to a standard for security advisories (Chapter 24), but prescribe no layout.

### The one binding UN text is for cars

The only binding UN text on software release management is UN Regulation No. 156, from the UNECE World Forum for Harmonization of Vehicle Regulations (WP.29). In force since 22 January 2021, it requires vehicle manufacturers to run an audited Software Update Management System (SUMS) before type approval. Software relevant to type approval carries an identifier, the RXSWIN, which must change when that software changes.

It is a real release standard, with real identifiers and real audits. It applies to road vehicles, and it says nothing about issue titles or commit messages. UN/CEFACT, sometimes named here, covers trade documents such as orders and payments, not software change records.

## What the UN asks of software projects

The United Nations publishes principles and frameworks for open-source software. They show what the UN asks for, and what it leaves open.

### The UN Open Source Principles

The UN Open Source Principles were approved by the Digital and Technology Network of the UN System Chief Executives Board and drafted by Open Source United, the UN community of practice. The eight principles, verbatim:

1. Open by Default
2. Contribute back
3. Secure by Design
4. Foster inclusive participation
5. Design for reusability
6. Provide documentation
7. RISE (recognize, incentivize, support, empower)
8. Sustain and scale

Several match the practice in this book. "Provide documentation" is what a release note and a changelog are. "RISE" is what credit in commits and notes does (Chapter 23). "Contribute back" is what an upstream patch with a copied title does (Chapter 13). The principles stay principles. They do not say how to write any of it.

### The Common Policy Framework

The annexes of the Open Source United Common Policy Framework (a July 2025 PDF) give UN entities staged guidelines, S1 to S4. The code-hosting items come closest to this chapter:

- "Implement automated CI pipelines" (CH3)
- "Conduct security scans for hosted code" (CH4)
- "Enforce Contributor License Agreement (CLA) for external users" (CH7)
- "Manage merge request approvals by designated UN project leads" (CH10)
- "Enable collaborative tools (discussions, issues, milestones)" (CH12)

These ask for issues, merge requests, approvals and CI. They set no format for the title, the commit or the note.

### The Digital Public Goods Standard

The Digital Public Goods Standard, maintained by the DPG Alliance (UNICEF and UNDP are among its founders), has nine indicators, among them documentation and "standards and best practices". The standard is itself versioned on GitHub and accepts issues. It sets no release-note format.

So the search through the UN's own publications ends where it began: no rule for commit messages, issue titles or release notes.

## The public-sector texts that come closest

Outside the UN, two public-sector texts speak to commits and changelogs directly. They are national or independent, not international, and they are the closest normative texts there are.

### The Standard for Public Code

The Standard for Public Code, maintained by the Foundation for Public Code, uses the language of requirements: MUST, SHOULD, OPTIONAL. From "Maintain version control":

- "All decisions MUST be documented in commit messages."
- "Every commit message MUST link to discussions and issues wherever possible."
- "Maintainers SHOULD mark released versions of the codebase, for example using revision tags."

From "Document codebase maturity":

- "The codebase MUST be versioned."
- "The codebase SHOULD contain a log of changes from version to version, for example in the CHANGELOG."
- "It is OPTIONAL to use semantic versioning."

These lines say what this book says, in normative words. The format `type: #issue Summary` meets the first two directly, because the issue number is in every subject.

### The GDS Way

The UK Government Digital Service publishes the GDS Way, its engineering standards. Its page on Git sets commit-message rules:

- "A good commit message briefly summarises the "what" for scanning purposes, but also includes the "why"."
- "Commit messages should start with a one-line summary no longer than 50 characters... with a leading capital and no full stop. The Git convention is to write these in the imperative mood."
- "A link to a ticket in an issue tracker should not be seen as an alternative to writing a commit message."

Its 50 characters are shorter than the 72 this book allows, because the type and the issue number take space. The other rules match. Every team should print the last one: the ticket link is not the message.

### publiccode.yml

publiccode.yml is a metadata file that public software carries in its repository root, read by catalogues in Italy and elsewhere. Three of its fields move with every release:

```yaml
# publiccode.yml (fragment): the release fields move with every release.
softwareVersion: "2.4.1"
releaseDate: "2026-12-09"
developmentStatus: stable
```

It is not a release-note format. It records the version and the date in machine-readable form, and a release checklist should update it.

## The community standards fill the gap

Where the formal standards stop, the community standards begin. None has a standards body behind it. All are free, versioned, short and widely used.

| Standard | What it sets | Who uses it (examples) |
|---|---|---|
| Conventional Commits 1.0.0 | The shape of a commit message and its types | Angular, Vue, Vite, ESLint, Drupal core |
| Semantic Versioning 2.0.0 | MAJOR.MINOR.PATCH and pre-releases | Most libraries and tools |
| Calendar Versioning | Version numbers from dates | Ubuntu, pip, JetBrains |
| Keep a Changelog 1.1.0 | Changelog sections and order | Tailwind CSS, Cucumber-js, Behat |
| Git trailers | Credit and references in commits | Linux kernel, Git, Drupal |
| GNU Coding Standards, Change Logs | The GNU change log form | GNU projects |

Conventional Commits calls itself "a lightweight convention on top of commit messages", and that is its strength. A team can adopt it in an afternoon, check it with a hook (Chapter 16), and draft its release notes from it. Drupal core adopted it in November 2025, and its documentation page explains every choice it made.

## One rule set to follow today

Instead of a UN standard, this book recommends one rule set, built from the community standards above and the earlier chapters. It has seven rules.

**1. One summary in three places.** The same summary is the issue title, the commit subject and the release-note line. In the tracker the title is `type: Summary`, and the tracker adds the number. In the merge request title and the commit subject it is `type: #issue Summary`. In the release note it is the same line, with the issue linked.

**2. Drupal's nine types.** `fix`, `feat`, `ci`, `docs`, `perf`, `refactor`, `test`, `task`, `revert`. `task` replaces the Conventional Commits `chore`. A breaking change adds `!` after the type, or a `BREAKING CHANGE:` footer, and goes at the top of the release note.

**3. A body that answers three questions.** What problem the change solves, why this way, and what else was considered, as Git's SubmittingPatches asks.

**4. Trailers for people.** `Co-authored-by:`, `Reported-by:`, `Reviewed-by:`, `Tested-by:`, and `Signed-off-by:` where the project uses the Developer Certificate of Origin. Never `@name`. Where AI took part, `AI-Generated: Yes` in the commit and the merge request, never in the release note.

**5. A Keep a Changelog file.** Added, Changed, Deprecated, Removed, Fixed and Security; an Unreleased section on top; newest version first; ISO 8601 dates; a statement of the versioning scheme.

**6. SemVer, or CalVer where time matters more.** Semantic Versioning for libraries, tools and anything with an API. Calendar Versioning only where the date matters more than compatibility, and then with a changelog and a deprecation policy, because a date says nothing about breaking changes.

**7. Two layers.** The changelog for the record, and a short post for people, as jQuery, Bootstrap and VS Code do (Chapter 6).

### One change, all the way through

Here is one sample change, written once and used everywhere. First, the commit a hurried developer might write:

```text
fixed checkout bug
```

It names no type, no issue and no behaviour. Nobody can build a release note from it. The issue title, in the tracker:

```text
fix: Re-enable the checkout button after a coupon is removed
```

The commit, after the issue became #482:

```text
fix: #482 Re-enable the checkout button after a coupon is removed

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

- The checkout button is enabled again after a coupon is removed
  ([#482](https://example.com/shopdemo/issues/482)). Thanks editor1 for
  the report.
```

The line in the short post:

```markdown
**Coupons:** removing a coupon no longer leaves the checkout button
disabled.
```

Four places, one summary. A reader of the post can follow the changelog to the issue. A developer reading `git blame` five years later reads the same words.

### Where each type goes

The type of a commit decides where its line goes. The table maps each type to a Keep a Changelog section, to the five-section notes of Chapter 6 (Highlighted, Added, Changed, Updates, Fixes), and to the SemVer part it bumps.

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

Three cases need a word more.

**Security fixes** are `fix` commits whose line goes in the Security section, with the advisory ID, and at the top of the note. The five-section notes name the advisory inside Highlighted (Chapter 24).

**Deprecations** have no type of their own. Write them as `feat` or `refactor` with a "Deprecate" summary, and list them under Deprecated. Keep a Changelog puts it plainly: "If you do nothing else, list deprecations, removals, and any breaking changes in your changelog."

**Hidden** means hidden from the note for users, not from the record. The commit stays in history, and a full changelog may list it under a heading for developers.

## Meeting ISO/IEC/IEEE 15289 with a changelog and a release issue

An organisation that must show conformance to a life-cycle standard may ask whether this practice is enough. Going by the scope and contents of 15289, each item that touches releasing is met by a record the team already keeps:

| 15289 item | What it records | What meets it in this practice |
|---|---|---|
| 10.6 Change request | A requested change, its reason and its approval | The issue: title, Problem/Motivation, Proposed resolution, Checkpoints |
| 10.37 Problem report | A defect, how to reproduce it, its status | The fix issue: Steps to reproduce (in Gherkin), versions, the exact error, status |
| 10.47 Release plan | What goes into a release, and when | The Plan issue: `Plan: Release <Project> <version>`, the snippet, the published calendar |
| 10.11 Configuration status report | The state of items and versions | CHANGELOG.md with Unreleased, the tags, the release node, the "✅ Released" links on every issue |

Two more items are met by the release itself. 10.68 User notification is the release note and the short post. 10.67 User documentation is the documentation that Checkpoints 5 and 6 require on every change (Chapter 15).

The Release line of the Checkpoints ties the four together. When it is ticked and linked to the release node, the issue, its steps, the Plan issue and the changelog entry all point at one another. An auditor can start anywhere and reach everything else in a click.

One caution. The mapping is built from the scope and contents of 15289, not its full content clauses. An organisation that must certify conformance should check each item against the full text.

## Why not wait for a standard

A formal standard for commit messages may come one day. Waiting for it costs every release until then. The community formats are free to read, change through public discussion, and are checked by tools. The Standard for Public Code, the GDS Way and the UN principles ask for exactly what those formats deliver: decisions in commits, links to issues, tagged releases, a changelog, documentation and credit.

So the answer to "which standard should we follow?" is the one you can follow today, consistently, everywhere.

## What to take away

- No UN, ISO, IEC or IEEE standard sets the format of issue titles, commit messages or release notes; the formal standards stop at recording.
- ISO/IEC/IEEE 15289 lists the records (change request, problem report, release plan, configuration status) and leaves their form to you.
- The Standard for Public Code and the GDS Way come closest: decisions in commits, links to issues, a short imperative summary plus the "why".
- Follow one rule set: one summary as issue title, commit subject and note line, Drupal's nine types, trailers for people, Keep a Changelog, SemVer or CalVer, and two layers.
- A changelog plus a release issue, linked through the Checkpoints, meets the release-related items of 15289.

## Further reading

- ISO/IEC/IEEE 15289:2019, catalogue page. https://www.iso.org/standard/74909.html
- Standard for Public Code, Maintain version control. https://standard.publiccode.net/criteria/maintain-version-control.html
- The GDS Way, Working with Git. https://gds-way.digital.cabinet-office.gov.uk/standards/source-code/working-with-git.html
- UN Open Source Principles. https://opensource.un.org/en/news/united-nations-open-source-principles
- Conventional Commits 1.0.0. https://www.conventionalcommits.org/en/v1.0.0/
- Keep a Changelog 1.1.0. https://keepachangelog.com/en/1.1.0/
