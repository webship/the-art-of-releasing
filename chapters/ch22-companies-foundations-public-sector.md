# Chapter 22: Big Companies, Foundations and the Public Sector

---

Large companies release thousands of changes a day. Foundations release for communities that include competitors. Governments release software the public paid for. Each has had to write down how it releases, because none can rely on one person remembering.

This chapter reads those written rules: patch days and dated API versions from companies, voting and graduation rules from foundations, and service standards from the public sector. The facts were read from each organisation's own pages on 2026-12-09, and those that changed in 2026 are marked. The chapter ends with the question I asked at the start of this part: is there a United Nations standard for issue titles, commit messages and release notes? The answer is no, and the chapter says what exists instead. Chapter 17, The Standards Question, turns that finding into a recommendation.

---

## Big companies

### Microsoft

Microsoft's security updates for Windows, Office, .NET and other products ship on the second Tuesday of every month, Patch Tuesday. In December 2026 that was 8 December. The Security Update Guide is the system of record. Each CVE row carries a severity (Critical, Important, Moderate or Low), an impact, an "Exploitation More Likely" or "Less Likely" index, FAQs and Acknowledgements that name the external finders. The data is machine-readable through the CVRF and CSAF API. Out-of-band releases are possible for bugs that are being exploited.

Windows adds a public release health dashboard: known issues, the safeguard holds that block an update on affected devices, and servicing milestones. It sets the bar for public status after a release.

.NET ships a major version every November. Even versions are long-term support and odd versions are standard-term support. Per its own table, .NET 11 shipped on 2026-11-10, and .NET 8 and 9 reached end of support the same day. Patches come monthly on Patch Tuesday. The release notes are published in Markdown and in JSON (`releases.json`, with a schema), so tools can read them without scraping a web page.

VS Code ships monthly with an Updates page per version and a "Thank you" section that names community pull-request authors and issue triagers. Azure runs Safe Deployment Practices: staged rings (canary, then pilot, then region by region) with bake time and automatic rollback. The Security Development Lifecycle sets the security gates.

### Google

Chrome is covered in Chapter 21. In short: since September 2026 a new milestone reaches the stable channel every two weeks, weekly refreshes follow, Extended Stable serves enterprises on a slower cycle, and rollouts are staged. On 2026-12-01 Stable moved to 158.0.8127.x. The release posts credit each security reporter with the bounty paid.

Android runs a yearly major release with a quarterly platform release (QPR) train. Since 2025 its security bulletins follow a risk-based system: monthly bulletins carry only high-risk fixes, and the rest ship in quarterly bulletins. Partners receive each bulletin before it is published.

Google Cloud's release notes are one aggregated, filterable feed. Every entry has a type: Feature, Changed, Fixed, Deprecated, Breaking, Issue, Security or Libraries. Products move from Preview to GA.

The SRE book describes release engineering as a discipline with four principles: a self-service model, high velocity, hermetic builds ("insensitive to the libraries and other software installed on the build machine"), and enforcement of policies and procedures. Release branches are never merged back; fixes are cherry-picked into them. Canarying compares a canary population with a control population before the change goes wider.

For its own open source, Google requires an internal approval before every new release, which "typically takes under a week". Abseil takes the opposite view of versions: it asks users to "live at head", with compatibility guarantees and upgrade tools instead of numbered releases.

### Apple

Apple announces its annual platforms at WWDC in June, runs developer and public betas, and releases in September. Version numbers became year-based in 2025 (iOS 26, then iOS 27). Point releases go through beta and release candidate; on 2026-12-07 Apple posted Xcode 27.3 RC and iOS 27.3 RC. Apple publishes no internal release process.

What Apple publishes is a consistent set of documents. Developer release notes use fixed headings (New Features, Resolved Issues, Known Issues, Deprecations), each item with a Feedback ID. Security content pages list, per component, Available for, Impact and Description, the CVE, the finder, and an "Additional recognition" section. Chapter 21 shows both in detail. Swift, Apple's open-source language, keeps Swift Evolution proposals and a `CHANGELOG.md` per release.

### Meta

React follows semantic versioning: "When releasing critical bug fixes, we make a patch release… new features… minor… breaking changes… major". It also has Canary and Experimental channels, and larger changes go through RFCs. In October 2025 Meta announced plans to move React and React Native to a new React Foundation under the Linux Foundation. As of December 2026 the repository redirects to github.com/react/react, whose latest release was v19.3.1 (2026-10-14). The `CHANGELOG.md` is grouped per package (`### React DOM`) with pull-request links and author handles; the blog explains major versions in prose.

Llama shows what a release note becomes when the product is a model. Each model family ships with a Model Card, a License and an Acceptable Use Policy. The repository README tabulates launch date, model sizes, context length, tokenizer, use policy, licence and model card. The model card is the release note: intended use, training data, benchmarks, limitations and safety evaluation.

Facebook's 2017 engineering post "Rapid release at massive scale" describes the move to continuous push: a tiered rollout, first to employees, then to a small percentage, then to everyone, several times a day, with feature flags.

### Amazon and AWS

Amazon deploys continuously through pipelines. The Amazon Builders' Library, now at builder.aws.com, describes the stages: alpha, beta, gamma, one-box, then waves by region. Gamma is "as production-like as possible, including the same deployment configuration, the same monitoring and alarms". One-box sends the change to a single host first. Each stage has bake time, a period of waiting and watching before the next, and rolls back automatically when an alarm fires. Change reviews use checklists with questions such as "Can this change be deployed to Prod without triggering any alarms?"

The release note for people is "What's New with AWS": one short post per launch, with a headline in a fixed form ("Amazon X now supports Y", or "X is now available in Region Z"), a sentence on regions and links to the docs. Two headlines from 2026-12-08, verbatim:

```text
Amazon Aurora now supports PostgreSQL 19.0 in the Amazon RDS
Database Preview Environment

Amazon RDS for MySQL announces Amazon RDS Extended Support minor
versions 5.7.44-rds.20261202 and 8.0.46-rds.20261202
```

AWS has no single official API changelog. The SDK changelogs (botocore, the JavaScript SDK v3, the CLI) record every model change daily. A well-known community tracker, awsapichanges.com, is built from them; it is not an AWS service.

### Netflix

Spinnaker, Netflix's continuous delivery platform, is now a Continuous Delivery Foundation project with versioned releases, a support policy and patch criteria for release branches. As of December 2026 the latest was `spinnaker-release-2026.2.7`, a calendar-style version. Kayenta does automated canary analysis: it compares canary and baseline clusters statistically before a change is promoted.

### GitHub

The GitHub Changelog posts one short entry per change, typed New releases, Improvements, Announcements or Retired, with product labels and an RSS feed. Titles read like facts: "Dependabot alerts now pause on inactive repositories". Features move from public preview to GA to retired, and the public roadmap shows planned work by quarter and stage.

The REST API is versioned by date, sent in the `X-GitHub-Api-Version` header: "API versions are supported for 24 months after a newer API version is released." Breaking changes come only in new versions.

For every project on the platform, GitHub generates release notes from merged pull requests, grouped by labels in `.github/release.yml`. The keys are `changelog.exclude.labels`, `changelog.exclude.authors`, `changelog.categories[*].title` and `changelog.categories[*].labels`, where `*` is the catch-all. A minimal file:

```yaml
changelog:
  exclude:
    labels:
      - skip-changelog
  categories:
    - title: Breaking changes
      labels:
        - breaking
    - title: Added
      labels:
        - feat
    - title: Fixed
      labels:
        - fix
    - title: Other changes
      labels:
        - "*"
```

### Atlassian

Atlassian Cloud is delivered continuously, with a public cloud roadmap and a developer changelog that carries deprecation notices. Data Center has feature releases and Long Term Support releases. Its security bug fix policy sets time-bound objectives: for Data Center, "Critical, High, and Medium severity vulnerabilities to be fixed… within 90 days", and Low within 180 days; Cloud has faster objectives. Advisories come out monthly in a security bulletin.

### Shopify

"Shopify releases a new API version every three months at 5pm UTC on the first day of the quarter. Version names are date-based (for example, 2026-04). Each stable version is supported for a minimum of 12 months, with at least nine months of overlap." There are also `unstable` and release-candidate versions. The changelog is tagged by API and by "action required". Twice a year, the Winter and Summer Editions bundle hundreds of features into one launch.

### Stripe

Stripe pins each account to an API version, and a request can override it with the `Stripe-Version` header. "Starting with the 2024-09-30.acacia release, Stripe follows a new API release process where we release new API versions monthly with no breaking changes. Twice a year, we issue a new major release (for example, Basil) that starts with an API version containing breaking changes." The current version on 2026-12-09 was `2026-11-18.endive`: a date plus an alphabetical botanical name.

```text
Stripe-Version: 2026-11-18.endive
```

A client that sends this header gets the behaviour of that version, whatever the account's default is.

The changelog has one entry per change, each marked breaking or not, with upgrade guides. The 2017 Stripe post "APIs as infrastructure: future-proofing Stripe with versioning" is the classic explanation of why.

### Salesforce

Salesforce releases three times a year, named by season: Spring, Summer and Winter. The Winter release ships in autumn and carries the next year's name (Winter '27). A sandbox preview comes before production, and releases reach instances in waves with published dates.

Each feature in the seasonal release notes answers the same four questions. A template in that shape, with sample content:

```markdown
#### Export orders as CSV from the ShopDemo dashboard

**Where:** This change applies to Professional and Enterprise
editions.

**When:** Available in production from the Winter '27 release.

**Why:** Teams asked to share order lists without admin access.

**How:** From the Orders tab, select Export, then CSV.
```

An "Enabled for users / admins" matrix says which features turn on by themselves and which need opt-in. Enforced changes, Release Updates, carry a published enforcement date.

### SAP

"SAP Security Patch Day" is "scheduled for the second Tuesday of every month, which has been synchronized with the Security Patch Day of other major software vendors." Fixes ship as SAP Security Notes with CVSS scores. Customers need an account to read the notes; the monthly summary is public. On-premise products have support packages and feature packs; the cloud products follow a quarterly or biweekly cadence. help.sap.com has a filterable What's New viewer per product.

### Oracle

"Critical Patch Updates are released on the third Tuesday of January, April, July, and October." The next four dates are 19 January, 20 April, 20 July and 19 October 2027. Each advisory has a risk matrix per product (CVE, component, protocol, whether it is remotely exploitable without authentication, CVSS) and is revised after release, for example "Critical Patch Update - October 2026 Rev 4, 25 November 2026". Emergencies get Security Alerts out of cycle. A "Credit Statement" section names the finders. MySQL and Java patch releases follow the same dates, and in 2026 MySQL moved to calendar versions (26.7.0 in July 2026 was the first).

### IBM and Red Hat

Red Hat errata come in three types: RHSA (security), RHBA (bug fix) and RHEA (enhancement). As of April 2025, RHSA covers "Critical, Important, and Moderate CVEs with a CVSS score of 7 or higher". Severity uses Red Hat's own four-point scale, separate from CVSS. Security data is published in CSAF and VEX, two machine-readable formats. RHEL has a major release about every three years, minor releases about every six months and a ten-year life cycle, with Fedora and CentOS Stream upstream.

IBM publishes Security Bulletins and a PSIRT process. Several products, IBM MQ among them, split their releases into Continuous Delivery and Long Term Support.

### Canonical

Ubuntu releases every April and October (`YY.MM`). The April release in even years is LTS; as of December 2026 that is 26.04 LTS. The Stable Release Update process requires a bug report with Impact, Test Plan and "Where problems could occur" before a fix reaches a stable release (Chapter 21 shows the template). Security notices are numbered USN-NNNN-N, with a CVE tracker.

### JetBrains

JetBrains IDEs use calendar versions (`2026.3`), about three feature releases a year, an Early Access Program before each, and bug-fix updates (`2026.3.1`). Each release has a What's New page and full release notes in the issue tracker. A public table lists fixed security issues by product and version. Kotlin has its own rhythm: "Language releases (2.x.0)… once in 6 months", "Tooling releases (2.x.20)… 3 months after", and bug-fix releases as needed.

### Adobe

Adobe's security bulletins are reported to come on the same second Tuesday as Microsoft's, with Priority 1, 2 or 3, a CVSS table and an Acknowledgments section; the bulletin site blocks automated clients, so this was not verified for this book. Experience Manager as a Cloud Service has monthly feature releases and maintenance releases. Adobe Commerce ships quarterly patch releases (`2.4.x-pN`).

## Foundations

### The Apache Software Foundation

The ASF defines a release as "an 'act of the Foundation'", endorsed by a project management committee (PMC). Its rules are among the strictest in open source:

- **Voting:** "For a release vote to pass, a minimum of three positive binding votes and more positive binding votes than negative binding votes MUST be cast. Releases may not be vetoed."
- **Due diligence:** "Before casting +1 binding votes, individuals are REQUIRED to download all signed source code packages onto their own hardware, verify… validate all cryptographic signatures, compile as provided, and test the result on their own platform."
- **Duration:** "Release votes SHOULD remain open for at least 72 hours".
- **Source first:** "Every ASF release MUST contain one or more source packages." Binaries are a convenience.
- **Signed:** every package "MUST be cryptographically signed with an ASCII-armored detached signature", with SHA-512 checksums. The public keys sit in the project's `KEYS` file.
- **Contents:** LICENSE and NOTICE at the root; Apache RAT checks the licence headers.

The vote mail has a recognisable shape. A sample for an imaginary project:

```text
Subject: [VOTE] Release ShopDemo 2.4.0 (RC1)

Hi all,

Please vote on releasing ShopDemo 2.4.0 from RC1.

Source and signatures: https://dist.example.com/shopdemo-2.4.0-rc1/
KEYS:                  https://downloads.example.com/shopdemo/KEYS
Git tag:               shopdemo-2.4.0-rc1

The vote is open for at least 72 hours.

[ ] +1 Release this package as ShopDemo 2.4.0
[ ]  0 I don't feel strongly about it
[ ] -1 Do not release this package because ...

Jane Doe
```

A `[RESULT][VOTE]` mail closes it. Apache HTTP Server adds a practice of its own: some voters wait for "48-72 hours of usage in production" before they vote.

### The Eclipse Foundation

Eclipse projects need release reviews, or yearly progress reviews, run by the Eclipse Management Organization. They check the intellectual-property due diligence of third-party content, a project plan and PMC approval.

The Eclipse IDE ships as a Simultaneous Release (SimRel) every quarter, named `YYYY-MM`. Each release has three milestones, two release candidates and a GA. Projects build at offsets: +0 for the Eclipse Platform, +1 for the next layer, up to +4 for the packaging. "Each project is required to conform to the published release schedule." Many projects, one train, in dependency order.

### The Linux Foundation and the CNCF

The Cloud Native Computing Foundation has three maturity levels: Sandbox, Incubating and Graduated. The graduation template requires a written release process. Verbatim:

> Document the project's release process and guidelines publicly in a RELEASES.md or equivalent file that defines: Release expectations (scheduled or based on feature implementation); Tagging as stable, unstable, and security related releases; Artifacts included in the release.

And the sentence that explains why:

> "Release expectations are a social contract between the project and its end users"

The template also asks for a "History of regular, quality releases" and the OpenSSF Best Practices passing badge, with silver or gold suggested. A project cannot graduate on code alone. It must show that it releases predictably and say how.

### Kubernetes

Kubernetes ships three minor releases a year. "The Kubernetes project maintains release branches for the most recent three minor releases", each with about a year of patch support. As of December 2026 those are 1.37, 1.36 and 1.35, and the latest patch was 1.37.3 (2026-11-25). A volunteer Release Team per cycle, under SIG Release, has a lead and roles for enhancements, CI signal, bug triage, docs, release notes and communications, each with shadows learning the role. Features go through KEPs (enhancement proposals) and an enhancements freeze, then code freeze, then docs freeze.

Copy the release-note rule: "release notes are required for any pull request with user-visible changes". The pull-request template has a `release-note` block. A bot adds the label `do-not-merge/release-note-label-needed` until the author fills it in or writes `NONE`. A note says whether the change was Added, Changed, Fixed, Removed or Deprecated, whether there is "action required", and which API, field or flag it touches. "Write your release notes in the past tense." The text an author puts in the block reads like this:

```text
Added a `--dry-run` flag to the export command. ShopDemo
operators can now preview an export without writing files.
```

The CHANGELOG opens with "Urgent Upgrade Notes" and the line "(No, really, you MUST read this before you upgrade)". Each entry names the pull request, the author and the SIG:

```markdown
- Kubernetes is now built with Go 1.26.11.
  ([#144357](https://github.com/kubernetes/kubernetes/pull/144357),
  [@jeremyrickard](https://github.com/jeremyrickard)) [SIG Release]
```

relnotes.k8s.io makes all of it searchable.

### Prometheus

"Every 6 weeks, a new Prometheus minor release cycle begins." A volunteer release shepherd owns each minor release. LTS releases get a year of fixes for issues of CVSS 7.0 or higher. CHANGELOG entries take a fixed prefix and a pull-request number:

```markdown
- [CHANGE] OTLP: Deprecate the `otlp-deltatocumulative` feature flag
  in favor of `otlp-native-delta-ingestion`. #19950
```

The prefixes are `[SECURITY]`, `[CHANGE]`, `[FEATURE]`, `[ENHANCEMENT]` and `[BUGFIX]`.

### Envoy

Envoy releases quarterly, with a named Release Manager and a named Fix Lead for each quarter in its `RELEASES.md`. Stable branches receive security and bug backports. The version history has sections for incompatible behaviour, minor behaviour changes, bug fixes, removed config, new features and deprecations.

### OpenJS, PSF, PHP Foundation and Rust Foundation

The language foundations mostly fund and host. Each project's team does the release work, covered in Chapter 18, Languages and Runtimes. Their roles in brief:

- **OpenJS Foundation:** hosts Node.js, whose Release working group runs the LTS schedule, plus jQuery, Electron, webpack and others. Its Cross Project Council sets common policy, and it is a CVE Numbering Authority for its projects.
- **Python Software Foundation:** PEP 101 is the release manager's runbook, and PEP 602 sets annual releases in October. GPG signing was dropped for Python 3.14 and later in favour of Sigstore (PEP 761). The PSF is a CNA and funds a Security Developer-in-Residence.
- **The PHP Foundation:** funds core developers. The release process lives in the `php/policies` repository, with release managers elected per version and a public table of supported versions.
- **Rust Foundation:** funds infrastructure and security. The Rust Project's release team ships stable every six weeks, and the RustSec database covers advisories for crates.

### OpenSSF

The Open Source Security Foundation publishes the nearest thing to a cross-industry standard for release hygiene:

- **Best Practices badge:** passing, silver and gold criteria, including "release notes" and a "vulnerability report process".
- **OSPS Baseline:** control levels that cover releases, such as signed releases and a published changelog.
- **Scorecard:** automated checks on a repository, including Signed-Releases.
- **SLSA:** supply-chain levels, about provenance for build artefacts.
- **Sigstore:** keyless signing.
- **OSV:** a machine-readable vulnerability format and the osv.dev database.
- **A CVD guide for maintainers:** how to run coordinated vulnerability disclosure in an open-source project.

## The public sector

### GOV.UK: the Service Standard and the GDS Way

The GOV.UK Service Standard has 14 points. Three touch releasing: point 12, "Make new source code open"; point 13, "Use and contribute to open standards, common components and patterns"; and point 14, "Operate a reliable service". The Service Manual page "Deploying software regularly" argues for small, frequent, automated releases. The Technology Code of Practice adds "Be open and use open source" and "Make things secure".

The GDS Way is rare among public bodies: it writes down a commit-message standard. Verbatim:

> A good commit message briefly summarises the "what" for scanning purposes, but also includes the "why".
>
> Commit messages should start with a one-line summary no longer than 50 characters… with a leading capital and no full stop. The Git convention is to write these in the imperative mood.
>
> A link to a ticket in an issue tracker should not be seen as an alternative to writing a commit message.

A commit in that style:

```text
Add a footer row to the orders table

Teams asked for the order total under the table. Compute the sum
in the view so the template stays free of logic.
```

### GOV.UK Frontend: "You can now"

The GOV.UK Frontend `CHANGELOG.md` is written for the people who use the components. It opens with a link to guidance on staying up to date, then uses headings such as "New feature", "Breaking change" and "Fixes". Each item is written as "You can now…", with code samples, and ends with "We made this change in pull request #NNNN". Verbatim:

> #### Add a footer row to Table components
> You can now add a footer row to Table components to provide a summary of the table's columns, such as the total or average of numerical data.

The reader is the subject of the sentence. The change is described by what the reader can now do, not by what the code does. A generic before and after for a sample component. Before:

```markdown
- Refactored the table macro to support tfoot (#123)
```

After:

```markdown
- You can now add a footer row to the orders table, for example to
  show a total. We made this change in pull request #123.
```

### The Standard for Public Code and publiccode.yml

The Standard for Public Code, published by the Foundation for Public Code, is the most precise public-sector text on commits and versions I found for this book. Its criterion "Maintain version control" says: "All decisions MUST be documented in commit messages." "Every commit message MUST link to discussions and issues wherever possible." "Maintainers SHOULD mark released versions of the codebase, for example using revision tags." Its criterion "Document codebase maturity" says: "The codebase MUST be versioned." "The codebase SHOULD contain a log of changes from version to version, for example in the CHANGELOG." "The method for assigning version identifiers SHOULD be documented." "It is OPTIONAL to use semantic versioning."

publiccode.yml is a metadata file for public software, started by Italy and now maintained by the Foundation for Public Code. Among its fields are `softwareVersion`, `releaseDate` and `developmentStatus`. A fragment with those three:

```yaml
softwareVersion: "2.4.0"
releaseDate: "2026-12-09"
developmentStatus: stable
```

### The United States

The U.S. Web Design System publishes its releases on GitHub. CISA's Known Exploited Vulnerabilities catalog drives federal patch deadlines, and its Secure by Design programme publishes vendor pledges; both cisa.gov pages refused automated access during research. NIST SP 800-218, the Secure Software Development Framework (SSDF), is the framework that federal software suppliers attest to.

### The European Union

The Cyber Resilience Act brings legal duties for products with digital elements: vulnerability handling, security updates for the support period, and reporting exploited vulnerabilities to ENISA, with the reporting duties applying since 11 September 2026 and the full rules from 11 December 2027. For a vendor in its scope, security releases and support periods are now law, not only good practice. The EU also hosts code.europa.eu; Germany has opencode.de and France has code.gouv.fr.

### The UN and its agencies

The UN Open Source Principles were approved by the UN System Chief Executives Board's Digital and Technology Network and drafted by Open Source United, the UN community of practice. The OSI was the first to endorse them publicly, France was the first government, and dozens of organisations followed. The eight principles, verbatim:

1. Open by Default
2. Contribute back
3. Secure by Design
4. Foster inclusive participation
5. Design for reusability
6. Provide documentation
7. RISE (recognize, incentivize, support, empower)
8. Sustain and scale

The Open Source United Common Policy Framework (July 2025) gives staged guidelines, S1 to S4, for UN entities. Its code-hosting items include "Implement automated CI pipelines" (CH3), "Conduct security scans for hosted code" (CH4), "Enforce Contributor License Agreement (CLA) for external users" (CH7), "Manage merge request approvals by designated UN project leads" (CH10) and "Enable collaborative tools (discussions, issues, milestones)" (CH12). The annexes credit their contributors by agency.

The Digital Public Goods Standard, from the DPG Alliance (UNICEF and UNDP are among its founders), has nine indicators, among them documentation and "standards & best practices". The standard is itself versioned on GitHub and accepts issues. UNICEF's Office of Innovation and Venture Fund require funded start-ups to release their work as open source and to aim for DPG recognition; UNICEF publishes code on GitHub.

### The honest finding

No UN body publishes a standard for issue titles, commit messages or release notes. The research checked the UN Open Source Principles, the Common Policy Framework annexes, the DPG Standard and UNICEF's innovation pages, and none of them sets such a format:

- The Principles stay at the level of principle: "Provide documentation", "Secure by Design".
- The Common Policy Framework names CI, security scans, CLAs, merge-request approvals and issue tools, but no message format.
- The DPG Standard requires documentation and best practices without a changelog or release-note format.

The closest normative texts in the public sector are national or non-UN: the Standard for Public Code ("All decisions MUST be documented in commit messages"; a CHANGELOG) and the GDS Way (a 50-character imperative summary plus the "why"). ISO/IEC/IEEE 15289 lists a change request, a problem report and a release plan among its information items, and has no release-note item. The formats people use come from communities: Conventional Commits, Keep a Changelog, SemVer and CalVer. Chapter 17, The Standards Question, takes this gap and recommends one practical rule set: the same summary as issue title, commit subject and release-note line, in the `type: #issue Summary` form that Drupal core adopted in November 2025.

## Where Webship sits among them

The tables below place my practice, and the Webship team's, beside the organisations in this chapter. The Webship facts come from our own records: Chapter 5, The Plan Issue; Chapter 7, Pre-Release: The Gates Before the Tag; and Chapter 9, Post-Release and Back to DEV.

Cadence and versions:

| Organisation | Cadence | Version scheme |
|---|---|---|
| Microsoft | 2nd Tuesday monthly | KB and CVE; .NET yearly |
| Oracle | 3rd Tuesday, Jan/Apr/Jul/Oct | CPU YYYY-Mon |
| Stripe | monthly; breaking twice a year | `YYYY-MM-DD.name` |
| Shopify | quarterly API | `YYYY-MM` |
| Salesforce | three seasons a year | Spring, Summer, Winter 'YY |
| Kubernetes | 3 minors a year | `1.NN.P` |
| Prometheus | 6-week minors, LTS | `3.NN.P` |
| Eclipse IDE | quarterly | `YYYY-MM` |
| The distribution | patch releases per line | follows Drupal majors |
| Webship cores | weekly (since 2026-12-07) | SemVer, `v` tags on npm |

Gates and sign-off:

| Organisation | Gate before release | Who says go |
|---|---|---|
| ASF | signed source, own build, 72 h vote | 3 binding +1 votes |
| AWS | one-box, waves, bake time, alarms | the pipeline |
| Fedora | written release criteria | Go/No-Go meeting |
| Kubernetes | freezes, CI signal | the Release Team |
| CNCF graduation | RELEASES.md, OpenSSF badge | graduation review |
| Ubuntu SRU | Impact, Test Plan, risk | (not covered) |
| Webship | green pipeline on the exact commit | the owner, every release |

Notes and machine-readable data:

| Organisation | Release-note shape | Machine-readable |
|---|---|---|
| AWS | "What's New" one-liners | SDK changelogs |
| GitHub | typed changelog posts | generated notes, GHSA |
| Salesforce | Where, When, Why, How | (not covered) |
| GOV.UK Frontend | "You can now..." | (not covered) |
| Kubernetes | release-note block per PR | relnotes.k8s.io, CVE feed |
| .NET | per-release Markdown | `releases.json` |
| Red Hat | RHSA, RHBA, RHEA | CSAF and VEX |
| The distribution | five sections, install first | CHANGELOG.md |
| Webship cores | What changed; Upgrading from | CHANGELOG.md, `releases.md` |

Four observations come from the tables.

First, the Plan issue does the job of Kubernetes' release-note block and Fedora's release-notes ticket. In a Plan issue such as `Plan: Release <Distribution> 11.0.5`, the body is the release-notes snippet itself, so the note is written and reviewed before the tag exists. The difference is scale. Kubernetes asks every pull request for its own note, and a bot enforces it. I write the note once per release, from the issue titles. That works because the issue title, the commit subject and the release-note line are the same sentence.

Second, our gate is closer to the ASF's than to a badge. The ASF asks each voter to build and test the source on their own hardware. Our rule is that the pipeline is green on the exact commit to be tagged, read job by job, never from the overall badge: "an overall-green pipeline is not a green build". And no release goes out without the owner's explicit go. We do not have the ASF's signed source packages and `KEYS` file. Our tags are annotated, not signed. That is a gap to close, and OpenSSF's Scorecard has a Signed-Releases check for it.

Third, the release procedure is written down and versioned, like Debian's checklist, PEP 101 and systemd's 27 steps. In our case the procedure lives in the release agents and in `AGENTS.md`, and each rule carries the incident that produced it.

Fourth, the CNCF's sentence applies to us as much as to a graduated project: "Release expectations are a social contract between the project and its end users." The weekly release of webship-js and the Workspace core, announced on 2026-12-07, is such a contract. The test is keeping it.

## Patterns worth copying

1. **A fixed security day.** Microsoft, SAP and Adobe on the second Tuesday; Oracle on the third Tuesday of the quarter; Android on the first Monday. Administrators can plan for a date.
2. **Dated API versions with a published support window.** Stripe's `2026-11-18.endive`, GitHub's 24 months, Shopify's 12 months with nine months of overlap.
3. **A release note per pull request, enforced by a bot.** Kubernetes' `release-note` block and its `do-not-merge` label.
4. **A written RELEASES.md.** The CNCF requires it to graduate: release expectations, tagging, artefacts.
5. **Verification before votes.** The ASF's rule that each binding voter builds and tests the signed source on their own machine.
6. **Stages with bake time and automatic rollback.** AWS one-box and waves; Azure's rings; Netflix's Kayenta canaries.
7. **The reader as subject.** GOV.UK Frontend's "You can now…"; Salesforce's Where, When, Why and How.
8. **One-line headlines in a fixed form.** AWS "X now supports Y"; GitHub's changelog titles.
9. **Machine-readable release data.** .NET's `releases.json`, MSRC's CSAF API, Red Hat's CSAF and VEX, OSV.
10. **Named people per release.** Envoy's Release Manager and Fix Lead per quarter; Prometheus' release shepherd; Kubernetes' release team with shadows.
11. **A model card as release note** when the product is a model: intended use, data, benchmarks, limitations, safety.
12. **Commit messages that carry the why.** The GDS Way and the Standard for Public Code agree: a ticket link is no substitute for an explanation.

## Chapter Summary

- Big companies publish their rhythms: Patch Tuesday (Microsoft, SAP, Adobe), Oracle's quarterly Critical Patch Updates, Salesforce's three seasons, Shopify's quarterly API versions and Stripe's monthly dated versions (`2026-11-18.endive` as of December 2026).
- Deployment at scale is staged: AWS one-box, waves and bake time with automatic rollback; Azure's rings; Netflix's statistical canaries.
- Notes take many shapes: AWS one-liners, GitHub's typed posts, Salesforce's Where/When/Why/How, Llama's model cards, .NET's JSON.
- Foundations write the strictest rules: the ASF's three binding votes on signed, locally tested source; Eclipse's SimRel offsets; the CNCF's RELEASES.md, "a social contract"; Kubernetes' release-note block per pull request; OpenSSF's badge, Scorecard, SLSA, Sigstore and OSV.
- The public sector offers the GOV.UK Service Standard, the GDS Way's commit rule, GOV.UK Frontend's "You can now…", the Standard for Public Code and publiccode.yml; the EU Cyber Resilience Act adds legal duties from 2026.
- No UN body sets a format for issue titles, commits or release notes. Chapter 17 explains the recommendation that fills the gap.
- Placed among them, Webship's practice matches the Plan-issue note, the written procedure and the green-pipeline gate with an owner's go; signed tags are a gap we name.

## Further reading

- Microsoft: Security Update Guide. https://msrc.microsoft.com/update-guide
- Microsoft: monthly security release notes. https://msrc.microsoft.com/update-guide/releaseNote
- Microsoft: Security Updates API. https://github.com/microsoft/MSRC-Microsoft-Security-Updates-API
- Microsoft: product life cycle. https://learn.microsoft.com/en-us/lifecycle/
- Microsoft: Security Development Lifecycle. https://www.microsoft.com/en-us/securityengineering/sdl
- Windows: release health. https://learn.microsoft.com/en-us/windows/release-health/
- .NET: release notes and policies. https://github.com/dotnet/core/tree/main/release-notes
- VS Code: monthly updates. https://code.visualstudio.com/updates
- Azure: safe deployment practices. https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments
- Chromium: release cycle. https://chromium.googlesource.com/chromium/src/+/main/docs/process/release_cycle.md
- Chrome: Releases blog. https://chromereleases.googleblog.com/
- Android: security bulletins. https://source.android.com/docs/security/bulletin
- Google Cloud: release notes. https://docs.cloud.google.com/release-notes
- Google SRE: release engineering. https://sre.google/sre-book/release-engineering/
- Google SRE: canarying releases. https://sre.google/workbook/canarying-releases/
- Google: releasing open source. https://opensource.google/documentation/reference/releasing
- Abseil: philosophy, live at head. https://abseil.io/about/philosophy
- Apple: developer news and releases. https://developer.apple.com/news/releases/
- Apple: iOS and iPadOS release notes. https://developer.apple.com/documentation/ios-ipados-release-notes
- Apple: security releases. https://support.apple.com/en-us/100100
- Swift: CHANGELOG. https://github.com/swiftlang/swift/blob/main/CHANGELOG.md
- React: versioning policy. https://react.dev/community/versioning-policy
- React: introducing the React Foundation, 2025. https://react.dev/blog/2025/10/07/introducing-the-react-foundation
- React: CHANGELOG. https://github.com/react/react/blob/main/CHANGELOG.md
- Meta: Llama models and model cards. https://github.com/meta-llama/llama-models
- Meta: Llama 4 model card. https://github.com/meta-llama/llama-models/blob/main/models/llama4/MODEL_CARD.md
- Meta: rapid release at massive scale, 2017. https://engineering.fb.com/2017/08/31/web/rapid-release-at-massive-scale/
- AWS: What's New. https://aws.amazon.com/new/
- AWS: automating safe, hands-off deployments. https://builder.aws.com/content/3ErTKQOTKc5NIw031UePBPxTQ6I/automating-safe-hands-off-deployments
- AWS: going faster with continuous delivery. https://builder.aws.com/content/3F08Mhh186qOa4VhG19egs06NJa/going-faster-with-continuous-delivery
- AWS: botocore CHANGELOG. https://github.com/boto/botocore/blob/develop/CHANGELOG.rst
- AWS: community API changes tracker. https://awsapichanges.com/
- Spinnaker: releases. https://spinnaker.io/docs/releases/
- Spinnaker: releasing. https://spinnaker.io/docs/community/contributing/code/releasing/
- Netflix: Kayenta. https://github.com/spinnaker/kayenta
- GitHub: Changelog. https://github.blog/changelog/
- GitHub: roadmap. https://github.com/github/roadmap
- GitHub: REST API versions. https://docs.github.com/en/rest/about-the-rest-api/api-versions
- GitHub: automatically generated release notes. https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes
- Atlassian: developer changelog. https://developer.atlassian.com/changelog/
- Atlassian: Long Term Support releases. https://confluence.atlassian.com/enterprise/long-term-support-releases-948227420.html
- Atlassian: security bug fix policy. https://www.atlassian.com/trust/security/bug-fix-policy
- Shopify: API versioning. https://shopify.dev/docs/api/usage/versioning
- Shopify: changelog. https://shopify.dev/changelog
- Shopify: Editions. https://www.shopify.com/editions
- Stripe: API versioning. https://docs.stripe.com/api/versioning
- Stripe: changelog. https://docs.stripe.com/changelog
- Stripe: APIs as infrastructure, 2017. https://stripe.com/blog/api-versioning
- Salesforce: release notes. https://help.salesforce.com/s/articleView?id=release-notes.salesforce_release_notes.htm&type=5
- Salesforce: releases. https://www.salesforce.com/products/innovation/releases/
- SAP: security notes and patch day. https://support.sap.com/en/my-support/knowledge-base/security-notes-news.html
- SAP: What's New viewer. https://help.sap.com/whats-new/
- Oracle: security alerts and Critical Patch Updates. https://www.oracle.com/security-alerts/
- Oracle: Critical Patch Update, October 2026. https://www.oracle.com/security-alerts/cpuoct2026.html
- MySQL: release model, calendar versions. https://dev.mysql.com/doc/refman/26.10/en/mysql-releases.html
- Red Hat: errata policy. https://access.redhat.com/support/policy/updates/errata
- Red Hat: CSAF data. https://security.access.redhat.com/data/csaf/v2/
- IBM: security bulletins. https://www.ibm.com/support/pages/bulletin/
- IBM: security vulnerability management. https://www.ibm.com/trust/security-vulnerability-management
- Ubuntu: release cycle. https://ubuntu.com/about/release-cycle
- Ubuntu: Stable Release Updates. https://ubuntu.com/project/docs/SRU/
- JetBrains: fixed security issues. https://www.jetbrains.com/privacy-security/issues-fixed/
- Kotlin: releases. https://kotlinlang.org/docs/releases.html
- Adobe: security bulletins. https://helpx.adobe.com/security.html
- Adobe: Experience Manager Cloud Service release notes. https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/release-notes/home
- Apache: release policy. https://www.apache.org/legal/release-policy.html
- Apache: voting. https://www.apache.org/foundation/voting.html
- Apache: release signing. https://infra.apache.org/release-signing.html
- Apache HTTP Server: release process and KEYS. https://httpd.apache.org/dev/release.html
- Apache RAT. https://creadur.apache.org/rat/
- Eclipse: project handbook. https://www.eclipse.org/projects/handbook/
- Eclipse: SimRel overview. https://github.com/eclipse-simrel/.github/blob/main/wiki/SimRel/Overview.md
- CNCF: graduation application template. https://github.com/cncf/toc/blob/main/.github/ISSUE_TEMPLATE/template-graduation-application.md
- Kubernetes: releases. https://kubernetes.io/releases/
- Kubernetes: release-note guide for contributors. https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md
- Kubernetes: release team. https://github.com/kubernetes/sig-release/blob/master/release-team/README.md
- Kubernetes: CHANGELOG. https://github.com/kubernetes/kubernetes/tree/master/CHANGELOG
- Kubernetes: searchable release notes. https://relnotes.k8s.io/
- Prometheus: RELEASE.md. https://github.com/prometheus/prometheus/blob/main/RELEASE.md
- Prometheus: CHANGELOG. https://github.com/prometheus/prometheus/blob/main/CHANGELOG.md
- Envoy: RELEASES.md. https://github.com/envoyproxy/envoy/blob/main/RELEASES.md
- OpenJS: Cross Project Council. https://github.com/openjs-foundation/cross-project-council
- Node.js: Release working group. https://github.com/nodejs/Release
- Python: PEP 101, doing Python releases. https://peps.python.org/pep-0101/
- PHP: release process. https://github.com/php/policies/blob/main/release-process.rst
- PHP: supported versions. https://www.php.net/supported-versions.php
- Rust: release process. https://forge.rust-lang.org/release/process.html
- Rust Foundation. https://rustfoundation.org/
- RustSec. https://rustsec.org/
- OpenSSF: Best Practices badge. https://www.bestpractices.dev/
- OpenSSF: OSPS Baseline. https://baseline.openssf.org/
- OpenSSF: Scorecard. https://scorecard.dev/
- SLSA. https://slsa.dev/
- Sigstore. https://www.sigstore.dev/
- OSV. https://osv.dev/
- OpenSSF: vulnerability disclosure guide. https://github.com/ossf/oss-vulnerability-guide
- GOV.UK: Service Standard. https://www.gov.uk/service-manual/service-standard
- GOV.UK: point 12, make new source code open. https://www.gov.uk/service-manual/service-standard/point-12-make-new-source-code-open
- GOV.UK: deploying software regularly. https://www.gov.uk/service-manual/technology/deploying-software-regularly
- GOV.UK: Technology Code of Practice. https://www.gov.uk/guidance/the-technology-code-of-practice
- The GDS Way: working with Git. https://gds-way.digital.cabinet-office.gov.uk/standards/source-code/working-with-git.html
- GOV.UK Frontend: CHANGELOG. https://github.com/alphagov/govuk-frontend/blob/main/CHANGELOG.md
- Standard for Public Code. https://standard.publiccode.net/
- Standard for Public Code: maintain version control. https://standard.publiccode.net/criteria/maintain-version-control.html
- Standard for Public Code: document codebase maturity. https://standard.publiccode.net/criteria/document-codebase-maturity.html
- publiccode.yml. https://yml.publiccode.tools/
- U.S. Web Design System: releases. https://github.com/uswds/uswds/releases
- CISA: Known Exploited Vulnerabilities catalog. https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- NIST: SP 800-218, SSDF. https://csrc.nist.gov/pubs/sp/800/218/final
- EU: Cyber Resilience Act. https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act
- UN: Open Source Principles. https://opensource.un.org/en/news/united-nations-open-source-principles
- UN: Open Source United Common Policy Framework, 2025. https://opensource.un.org/sites/default/files/2025-07/common_policy_framework.pdf
- Digital Public Goods Standard. https://digitalpublicgoods.net/standard/
- DPG Standard on GitHub. https://github.com/DPGAlliance/DPG-Standard
- UNICEF: Innovation. https://www.unicef.org/innovation/
- UNICEF: Venture Fund. https://www.unicef.org/innovation/venturefund
- ISO/IEC/IEEE 15289:2019 preview. https://cdn.standards.iteh.ai/samples/74909/24359dd8f7184f7dbec19eed52a9e9ad/ISO-IEC-IEEE-15289-2019.pdf
- Conventional Commits 1.0.0. https://www.conventionalcommits.org/en/v1.0.0/
- Drupal: the format of the Git commit message. https://www.drupal.org/node/3586390
