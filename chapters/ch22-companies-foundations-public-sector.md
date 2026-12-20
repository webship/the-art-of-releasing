# Chapter 22: Big Companies, Foundations and the Public Sector

---

A payments provider ships a new API version overnight, with a breaking change to how refunds are reported. At ShopDemo, nothing happens. Every request the shop sends carries a header with a dated version, and that version still behaves exactly as it did yesterday. Next month, Jane Doe reads the upgrade guide, changes one line, runs the tests, and moves the header forward on her own schedule.

That calm morning was designed. Large companies release thousands of changes a day. Foundations release for communities that include competitors. Governments release software the public paid for. None of them can rely on one person remembering how it is done, so each has written its rules down. This chapter reads those rules and keeps the patterns worth copying.

---

## Fix a security day

Administrators plan for dates. A fixed security day lets them staff for it.

Microsoft's security updates ship on the second Tuesday of every month, Patch Tuesday. SAP's Security Patch Day is "scheduled for the second Tuesday of every month, which has been synchronized with the Security Patch Day of other major software vendors." Android's bulletin comes on the first Monday (Chapter 21).

Oracle runs a quarterly rhythm: "Critical Patch Updates are released on the third Tuesday of January, April, July, and October." Each advisory has a risk matrix per product, a "Credit Statement" that names the finders, and is revised after release ("Critical Patch Update - October 2026 Rev 4, 25 November 2026"). Emergencies get Security Alerts out of cycle.

Atlassian adds a promise about speed. For Data Center, "Critical, High, and Medium severity vulnerabilities to be fixed… within 90 days", and Low within 180 days. A published fix objective tells customers what to expect before they ask.

## Version the API by date, and publish the window

When thousands of integrations depend on an API, the version is a contract. The strongest companies name it with a date and say how long it holds.

Stripe pins each account to an API version, and any request can override it with a header:

```text
Stripe-Version: 2026-11-18.endive
```

The version is a date plus an alphabetical botanical name. "Starting with the 2024-09-30.acacia release, Stripe follows a new API release process where we release new API versions monthly with no breaking changes. Twice a year, we issue a new major release (for example, Basil) that starts with an API version containing breaking changes." Each changelog entry is marked breaking or not, with an upgrade guide.

GitHub's REST API is also versioned by date: "API versions are supported for 24 months after a newer API version is released." Shopify: "Shopify releases a new API version every three months at 5pm UTC on the first day of the quarter. Version names are date-based (for example, 2026-04). Each stable version is supported for a minimum of 12 months, with at least nine months of overlap."

Google's Abseil library takes the opposite view and asks users to "live at head", backed by compatibility guarantees and upgrade tools instead of numbered releases. Both work, because both are written down.

## Ship in stages, with bake time and automatic rollback

At scale, nobody ships to everyone at once.

Amazon describes its pipeline stages as alpha, beta, gamma, one-box, then waves by region. Gamma is "as production-like as possible, including the same deployment configuration, the same monitoring and alarms". One-box sends the change to a single host first. Each stage has bake time, a period of waiting and watching, and rolls back automatically when an alarm fires. Change reviews ask questions such as "Can this change be deployed to Prod without triggering any alarms?"

Azure runs the same idea as rings: canary, then pilot, then region by region. Netflix's Kayenta compares canary and baseline clusters statistically before a change is promoted. Facebook's 2017 post "Rapid release at massive scale" describes a tiered rollout several times a day: employees first, then a small percentage, then everyone.

Google's SRE book adds two rules a small team can use today. Builds are hermetic: "insensitive to the libraries and other software installed on the build machine". Release branches are never merged back; fixes are cherry-picked into them. Chapter 26 covers rollouts and rollbacks in depth.

## Write each note in a fixed form

A fixed form lets readers scan thousands of notes a year.

AWS posts one short entry per launch in "What's New with AWS", with a headline in a fixed shape: "Amazon X now supports Y", or "X is now available in Region Z". Two headlines from 2026-12-08, verbatim:

```text
Amazon Aurora now supports PostgreSQL 19.0 in the Amazon RDS
Database Preview Environment

Amazon RDS for MySQL announces Amazon RDS Extended Support minor
versions 5.7.44-rds.20261202 and 8.0.46-rds.20261202
```

The GitHub Changelog types each entry (New releases, Improvements, Announcements, Retired), and titles read like facts: "Dependabot alerts now pause on inactive repositories". Google Cloud types every entry too: Feature, Changed, Fixed, Deprecated, Breaking, Issue, Security or Libraries.

Salesforce releases three times a year, named by season, and each feature answers the same four questions. A template in that shape:

```markdown
#### Export orders as CSV from the ShopDemo dashboard

**Where:** This change applies to Professional and Enterprise
editions.

**When:** Available in production from the Winter '27 release.

**Why:** Teams asked to share order lists without admin access.

**How:** From the Orders tab, select Export, then CSV.
```

An "Enabled for users / admins" matrix says which features turn on by themselves and which need opt-in.

## Make the reader the subject of the sentence

The GOV.UK Frontend changelog is written for the people who use the components. Each item starts "You can now…" and ends "We made this change in pull request #NNNN". Verbatim:

> #### Add a footer row to Table components
> You can now add a footer row to Table components to provide a summary of the table's columns, such as the total or average of numerical data.

The change is described by what the reader can now do, not by what the code does. Before:

```markdown
- Refactored the table macro to support tfoot (#123)
```

After:

```markdown
- You can now add a footer row to the orders table, for example to
  show a total. We made this change in pull request #123.
```

## Publish release data that tools can read

Large customers read release notes with scripts. Give them something to read.

.NET publishes its release notes in Markdown and in JSON (`releases.json`, with a schema), so tools can read them without scraping a page. Microsoft's Security Update Guide offers its data through a CSAF API. Red Hat publishes security data in CSAF and VEX, and types its errata so readers can filter: RHSA for security, RHBA for bug fixes, RHEA for enhancements. OSV gives open-source projects a machine-readable vulnerability format and a public database.

## Verify before you vote

The Apache Software Foundation has some of the strictest release rules in open source. A release is "an 'act of the Foundation'", endorsed by the project management committee:

- "For a release vote to pass, a minimum of three positive binding votes and more positive binding votes than negative binding votes MUST be cast. Releases may not be vetoed."
- "Before casting +1 binding votes, individuals are REQUIRED to download all signed source code packages onto their own hardware, verify… validate all cryptographic signatures, compile as provided, and test the result on their own platform."
- "Release votes SHOULD remain open for at least 72 hours".
- "Every ASF release MUST contain one or more source packages." Binaries are a convenience.
- Every package "MUST be cryptographically signed with an ASCII-armored detached signature", with the public keys in the project's `KEYS` file.

The vote mail has a recognisable shape. A sample for an imaginary project:

```text
Subject: [VOTE] Release ShopDemo 2.4.0 (RC1)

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

A `[RESULT][VOTE]` mail closes it. Some Apache HTTP Server voters wait for "48-72 hours of usage in production" before they vote. A small team without voters can still keep the core of the rule: build and test the exact artefact before anyone says go.

## Write the release process down

The Cloud Native Computing Foundation will not graduate a project that cannot say how it releases. Its graduation template asks:

> Document the project's release process and guidelines publicly in a RELEASES.md or equivalent file that defines: Release expectations (scheduled or based on feature implementation); Tagging as stable, unstable, and security related releases; Artifacts included in the release.

And it explains why in one sentence:

> "Release expectations are a social contract between the project and its end users"

Eclipse shows the same discipline across many projects. The Eclipse IDE ships as a Simultaneous Release every quarter, named `YYYY-MM`. Projects build at offsets, +0 for the Platform up to +4 for the packaging, and "Each project is required to conform to the published release schedule." Many projects, one train, in dependency order. Python's PEP 101 is the release manager's runbook for the same reason.

## Name the people for each release

A role with a name gets done. Envoy names a Release Manager and a Fix Lead for each quarter in its `RELEASES.md`. Prometheus has a volunteer release shepherd for each minor release, and its changelog entries take a fixed prefix (`[SECURITY]`, `[CHANGE]`, `[FEATURE]`, `[ENHANCEMENT]`, `[BUGFIX]`):

```markdown
- [CHANGE] OTLP: Deprecate the `otlp-deltatocumulative` feature flag
  in favor of `otlp-native-delta-ingestion`. #19950
```

Kubernetes runs a volunteer Release Team per cycle, with a lead and roles for enhancements, CI signal, bug triage, docs, release notes and communications, each with shadows learning the role. The shadows are how the next team is trained. Kubernetes also requires a release note on every pull request with user-visible changes (Chapter 20), and opens its changelog with "Urgent Upgrade Notes" and the line "(No, really, you MUST read this before you upgrade)".

## Treat a model card as the release note

When the product is a model, the release note changes shape. Each Llama model family ships with a Model Card, a License and an Acceptable Use Policy. The model card is the release note: intended use, training data, benchmarks, limitations and safety evaluation. Any team that releases a model can copy those five headings.

## Use the shared hygiene standards

The Open Source Security Foundation publishes the nearest thing to a cross-industry standard for release hygiene. Its Best Practices badge has passing, silver and gold criteria, among them "release notes" and a "vulnerability report process". Scorecard checks a repository automatically, including Signed-Releases. SLSA defines supply-chain levels for build provenance, and Sigstore offers keyless signing. Chapter 24 shows how these fit into a security release.

## Know where release practice becomes law

In the European Union, the Cyber Resilience Act brings legal duties for products with digital elements: vulnerability handling, security updates for the support period, and reporting exploited vulnerabilities to ENISA. The reporting duties apply from 11 September 2026 and the full rules from 11 December 2027. For a vendor in its scope, security releases and support periods are now law, not only good practice.

In the United States, NIST SP 800-218, the Secure Software Development Framework, is the framework federal software suppliers attest to, and CISA's Known Exploited Vulnerabilities catalog drives federal patch deadlines.

## What the public sector and the UN ask for

The GOV.UK Service Standard asks services to "Make new source code open" and "Operate a reliable service", and its Service Manual argues for small, frequent, automated releases. The GDS Way and the Standard for Public Code go further and write rules for commit messages and changelogs. publiccode.yml records the version and release date of public software in a machine-readable file. The UN Open Source Principles, the Open Source United Common Policy Framework and the Digital Public Goods Standard ask for openness, documentation, CI, issues and credit.

None of them, and no UN body, sets a format for issue titles, commit messages or release notes. Chapter 17 quotes these texts in full and turns that finding into one rule set.

## The organisations at a glance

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

Gates and sign-off:

| Organisation | Gate before release | Who says go |
|---|---|---|
| ASF | signed source, own build, 72 h vote | 3 binding +1 votes |
| AWS | one-box, waves, bake time, alarms | the pipeline |
| Fedora | written release criteria | Go/No-Go meeting |
| Kubernetes | freezes, CI signal | the Release Team |
| CNCF graduation | RELEASES.md, OpenSSF badge | graduation review |

## What to take away

- Fix a security day and a fix-time objective, so customers can plan before they ask.
- Version an API by date, and publish how long each version is supported.
- Ship in stages with bake time and automatic rollback; nobody at scale ships to everyone at once.
- Write each note in a fixed form, with the reader as the subject, and publish the data in a form tools can read.
- Write the release process down and name who runs each release; release expectations are a social contract.

## Further reading

- Apache: release policy. https://www.apache.org/legal/release-policy.html
- CNCF: graduation application template. https://github.com/cncf/toc/blob/main/.github/ISSUE_TEMPLATE/template-graduation-application.md
- AWS: automating safe, hands-off deployments. https://builder.aws.com/content/3ErTKQOTKc5NIw031UePBPxTQ6I/automating-safe-hands-off-deployments
- Stripe: APIs as infrastructure, 2017. https://stripe.com/blog/api-versioning
- GOV.UK Frontend: CHANGELOG. https://github.com/alphagov/govuk-frontend/blob/main/CHANGELOG.md
- OpenSSF: Best Practices badge. https://www.bestpractices.dev/
