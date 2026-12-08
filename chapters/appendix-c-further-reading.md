# Appendix C: Further Reading

---

These are the texts behind the book, grouped by subject. Each one is worth reading in full. All links were checked on 2026-12-09; when one moves, start from the publisher's home page.

## Release engineering and delivery

- **Site Reliability Engineering, "Release Engineering"**: how Google treats releasing as its own engineering discipline, with hermetic builds and repeatable release processes. https://sre.google/sre-book/release-engineering/
- **Site Reliability Engineering, "Reliable Product Launches at Scale"**: launch checklists and the questions to answer before anything goes out. https://sre.google/sre-book/reliable-product-launches/
- **The Site Reliability Workbook, "Canarying Releases"**: how to expose a change to a small share of traffic first and judge it before promotion. https://sre.google/workbook/canarying-releases/
- **Site Reliability Engineering, "Postmortem Culture"**: the blameless review after a release goes wrong. https://sre.google/sre-book/postmortem-culture/
- **Martin Fowler, "CanaryRelease"**: the short definition of a canary release and when to use it. https://martinfowler.com/bliki/CanaryRelease.html
- **Martin Fowler, "BlueGreenDeployment"**: two identical environments and a switch, for a release and a rollback in one step. https://martinfowler.com/bliki/BlueGreenDeployment.html
- **"Feature Toggles" (martinfowler.com)**: the kinds of toggles, how to manage them, and the carrying cost of leaving them in. https://martinfowler.com/articles/feature-toggles.html
- **DORA metrics guide**: the measures of a release system, so that improvement is visible rather than claimed. https://dora.dev/guides/dora-metrics/

## Versioning and changelogs

- **Semantic Versioning 2.0.0**: what MAJOR, MINOR and PATCH promise to the people who depend on you. https://semver.org/
- **Calendar Versioning**: when a date says more than a feature count, and the schemes projects use. https://calver.org/
- **Keep a Changelog 1.1.0**: the Added, Changed, Deprecated, Removed, Fixed and Security sections, newest first, with an Unreleased section on top. https://keepachangelog.com/en/1.1.0/
- **Conventional Commits 1.0.0**: the typed commit subject that tools and people can both read. https://www.conventionalcommits.org/en/v1.0.0/
- **Angular commit message guidelines**: the parent of Conventional Commits, with types, scopes and a mandatory body. https://github.com/angular/angular/blob/main/contributing-docs/commit-message-guidelines.md
- **GitLab changelog trailers**: how a `Changelog:` git trailer feeds a generated changelog. https://docs.gitlab.com/user/project/changelogs/
- **Drupal commit message format**: `type: #issue Summary` with `By:` trailers, adopted by Drupal core in November 2025; the format this book recommends. https://www.drupal.org/node/3586390

## Writing release notes

- **Drupal, release notes snippet guidance**: write what changed, who is affected and what they need to do, inside the issue, before review. https://www.drupal.org/node/3306655
- **Kubernetes, "Adding Release Notes"**: a release-note block on every pull request with a user-facing change, written in the past tense for the end user. https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md
- **The OpenJDK Developers' Guide**: how a release note is written as a sub-task of the change it describes and reviewed with it. https://openjdk.org/guide/
- **Rust Forge, "Release Notes"**: how a tracking issue becomes the source of truth for RELEASES.md. https://forge.rust-lang.org/release/release-notes.html
- **Python Developer's Guide, "Lifecycle of a pull request"**: NEWS entries written in the same pull request as the change. https://devguide.python.org/getting-started/pull-request-lifecycle/
- **Prettier changelog template**: a fragment file per pull request, with input and output examples, written by its author. https://github.com/prettier/prettier/blob/main/changelog_unreleased/TEMPLATE.md
- **Changesets, "Getting started"**: contributors write the change description at pull-request time; the release assembles them. https://changesets.dev/guide/getting-started

## Credit

- **Drupal, "Getting credit for work on issues"**: how individuals, organisations and customers are credited on each issue. https://www.drupal.org/docs/develop/issues/fields-and-other-parts-of-an-issue/getting-credit-for-work-on-issues
- **Drupal, "How credit is granted for Drupal core issues"**: who decides and what counts, published so the rules are the same for everyone. https://www.drupal.org/node/2888804
- **Drupal, "Abuse of the contribution credit system"**: why a credit system needs rules against gaming it. https://www.drupal.org/drupalorg/docs/marketplace/abuse-of-the-contribution-credit-system
- **WordPress, "Contributor attribution (props)"**: props in every commit, and the advice to give them liberally. https://make.wordpress.org/core/handbook/best-practices/contributor-attribution-props/
- **all-contributors specification**: a way to recognise contributions that are not code. https://allcontributors.org/en/project/specification/requirements/
- **Citation File Format (CITATION.cff)**: a citable record of each released version and its authors. https://citation-file-format.github.io/
- **Developer Certificate of Origin**: the meaning of the `Signed-off-by:` trailer. https://developercertificate.org/
- **Creating a commit with multiple authors**: the `Co-authored-by:` trailer and how forges display it. https://docs.github.com/en/pull-requests/how-tos/commit-changes/creating-a-commit-with-multiple-authors

## Security

- **ISO/IEC 29147, Vulnerability disclosure**: the international standard for receiving reports and publishing advisories (browser only). https://www.iso.org/standard/72311.html
- **Project Zero, Vulnerability Disclosure Policy**: a published deadline policy for coordinated disclosure. https://projectzero.google/vulnerability-disclosure-policy.html
- **The linux-distros mailing list**: how an embargo is shared with distributions before a fix is public. https://oss-security.openwall.org/wiki/mailing-lists/distros
- **OpenSSF, Guide to coordinated vulnerability disclosure for open source projects**: a practical playbook for maintainers. https://github.com/ossf/oss-vulnerability-guide
- **Adding a security policy to your repository**: how to write and place a SECURITY.md. https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/add-security-policy
- **About repository security advisories**: drafting, publishing and crediting a GHSA advisory. https://docs.github.com/en/code-security/concepts/vulnerability-reporting-and-management/repository-security-advisories

## Standards and public sector

- **ISO/IEC/IEEE 15289:2019, free preview**: the scope and contents of the information-items standard (change request, problem report, release plan); it has no "release note" item. https://cdn.standards.iteh.ai/samples/74909/24359dd8f7184f7dbec19eed52a9e9ad/ISO-IEC-IEEE-15289-2019.pdf
- **Standard for Public Code, "Maintain version control"**: "All decisions MUST be documented in commit messages." https://standard.publiccode.net/criteria/maintain-version-control.html
- **Standard for Public Code, "Document codebase maturity"**: versioning and a log of changes from version to version. https://standard.publiccode.net/criteria/document-codebase-maturity.html
- **The GDS Way, "Working with Git"**: a written commit-message standard, a short imperative summary plus the why. https://gds-way.digital.cabinet-office.gov.uk/standards/source-code/working-with-git.html
- **United Nations Open Source Principles**: eight principles for UN entities; principle level, with no format for commits or release notes. https://opensource.un.org/en/news/united-nations-open-source-principles
- **Digital Public Goods Standard**: nine indicators, documentation among them, and a standard that is itself versioned on GitHub. https://digitalpublicgoods.net/standard/

## The companion book

- **Automated Functional Testing Recipes, by Rajab Natshah**: the first book; how every part of a release is proved with automated functional acceptance tests before the tag. https://github.com/webship/automated-functional-testing-recipes
