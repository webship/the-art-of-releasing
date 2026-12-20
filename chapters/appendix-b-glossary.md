# Appendix B: Glossary

---

These terms are used across the book. Each entry gives the meaning the book uses; where projects differ, the entry says so. Chapter numbers point to the fuller treatment.

## A

**Acceptance testing.** Testing that a release does what its users need, end to end, usually in a real browser or on a real install. In this book it means automated functional acceptance tests written in Gherkin and run with a tool such as webship-js (Chapter 11).

**Advisory.** A published notice about a security problem: what is affected, how serious it is, which versions fix it, and who reported and fixed it. Examples are Drupal SAs, Debian DSAs, Ubuntu USNs and GitHub GHSAs (Chapter 24).

**AI-Generated.** A one-line trailer, `AI-Generated: Yes`, that discloses AI help in a commit or a merge or pull request. It belongs there, never in a release note.

**Alpha.** The first pre-release rung. Features are still arriving and anything may change. It is for early testers only.

**Annotated tag.** A git tag stored as its own object, with a message, the tagger's name and a date. Releases should use annotated tags, not lightweight ones.

**Artefact.** A file a release delivers for people to install: a tarball, a package in a registry, a binary, a PDF. Good artefacts come with checksums and, where possible, signatures.

## B

**Back to DEV.** The commit made right after a release that returns the branch to its development state, for example constraints back to `x-dev` and the version back to `X.Y.x-dev`. The tag keeps the pinned state; the branch moves on (Chapter 9).

**Backport.** A fix copied from the main development line to an older, supported line. Most projects require the fix to land on the main line first.

**Beta.** The pre-release rung after alpha. Features are frozen, and only fixes are accepted.

**Blue/green deployment.** Two production environments, as identical as possible. Traffic moves from one to the other, and switching back is the rollback.

**Breaking change.** A change that requires users to change their code, configuration or data. Under SemVer it requires a new major version; good notes give it a fixed, findable heading.

**By: trailer.** A commit trailer, `By: <username>`, one per contributor, used in the Drupal commit format since November 2025. It lists contributors; issue credit itself is recorded on drupal.org.

## C

**CalVer.** Calendar Versioning: a version number built from the date, such as Ubuntu's `YY.0M` or JetBrains' `YYYY.MINOR`. It says when a release was made, not how big the change is.

**Canary release.** Releasing a change first to a small part of the traffic or users, and comparing it with the rest before going further. Google's SRE workbook advises running only one canary at a time.

**Change.** In ITIL 4, the authorised alteration of something in service, with its risk assessed. It is not the same as a release or a deployment.

**Change record.** A drupal.org page that documents one API or behaviour change for developers. Drupal core release notes link change records rather than issue threads.

**Changelog.** A file listing the notable changes of each version, newest first. Keep a Changelog defines the most common shape.

**Changesets.** A tool and a practice in which each pull request adds a small file declaring the version bump and the note line. The release collects them.

**Checkpoints.** The checklist that ends every issue and merge or pull request in my practice, from "File an issue" to "Release": fifteen lines marked ✅, ❌ or ➖ in a drupal.org issue summary, nineteen task-list lines in a merge request, a pull request or a GitHub issue. The two review lines are never ticked by AI (Chapter 15).

**CNA.** CVE Numbering Authority: an organisation allowed to assign CVE IDs. GitHub, the PSF and the Linux kernel CVE team are examples.

**Code freeze.** A date after which only approved changes may land on a release branch. Debian, FreeBSD and Kubernetes publish their freeze dates and the way to request an exception.

**Co-authored-by.** A git trailer that names a co-author of a commit. GitHub and several release-note tools read it to credit people.

**Commit type.** The prefix of a commit subject that says what kind of change it is: `fix`, `feat`, `ci`, `docs`, `perf`, `refactor`, `test`, `task` or `revert` in the Drupal list (Chapter 16).

**Contribution record.** The drupal.org record of who contributed to an issue, and on whose behalf: an organisation, a customer or a volunteer. It is the source of Drupal issue credit.

**Conventional Commits.** A specification for commit subjects of the form `type(scope): description`, with `!` or a `BREAKING CHANGE:` footer for breaking changes. Version 1.0.0 is the base of the commit standard this book recommends.

**Coordinated disclosure.** Fixing a vulnerability out of public view and publishing the fix and the advisory together, on an agreed date. The waiting period is the embargo.

**Critical Patch Update.** Oracle's quarterly security release, on the third Tuesday of January, April, July and October.

**CVE.** Common Vulnerabilities and Exposures: a public identifier for one vulnerability, such as `CVE-2024-24821`. Advisories and release notes cite it so security teams can match it.

**CVSS.** The Common Vulnerability Scoring System, a numeric severity score. Some projects use their own scale instead; Drupal scores risk out of 25, and Go uses no severity scores at all.

## D

**DCO.** Developer Certificate of Origin: a short statement that the contributor has the right to submit the change. A contributor agrees to it with a `Signed-off-by:` trailer.

**Deployment.** Moving a version into an environment. A deployment can happen without a release, for example behind a feature flag.

**Deprecation.** A notice that something still works but will be removed in a later version. Good notes list deprecations even when nothing else is listed.

**Dev release.** A release node or version that points at a moving branch, such as `11.0.x-dev`. Each new major of the distribution I release opens with one on the day its branch starts.

**DORA metrics.** Five measures of software delivery from the DORA research programme: change lead time, deployment frequency, failed deployment recovery time, change fail rate and deployment rework rate (Chapter 26).

**Draft merge request.** A merge or pull request marked as not ready, so nobody merges it by mistake. Open work goes up as a draft instead of a title like "WIP" (Chapter 29).

## E

**Embargo.** The period in which a vulnerability is known to a few people and kept confidential while a fix is prepared. Published ceilings range from 7 days (Linux kernel, extendable to 14) to 90 days (Project Zero).

**End of life.** The date after which a line receives no more fixes, not even for security. Also written EOL.

**ESR.** Extended Support Release: Firefox's slower channel for organisations that cannot move with every release. Chrome's equivalent is Extended Stable.

## F

**Feature flag.** A switch in the code that turns a feature on or off without a new deployment. It separates deploying code from releasing a feature, and it has a carrying cost until removed.

**Feature freeze.** The point after which no new features enter a release, only fixes. PHP and Python freeze at beta 1.

**Fix forward.** Correcting a bad release with a new release instead of rolling back. It is the only option once users hold the bad version, as in app stores.

**Fragment file.** A small file, one per change, that holds the release-note line for that change, such as Python's `NEWS.d` entries or Prettier's `changelog_unreleased` files. The release collects the fragments.

## G

**Gherkin.** The plain-language format of behaviour-driven tests: `Given`, `When`, `Then`. The distribution's update instructions and its acceptance tests have been written in it since 2016.

**GHSA.** GitHub Security Advisory identifier, of the form `GHSA-xxxx-xxxx-xxxx`. It often appears beside a CVE.

**Go/No-Go.** A meeting or decision, against written criteria, on whether a release ships. Fedora announces a No-Go together with the new target date.

**Green gate.** The rule that a commit is tagged only after a full CI run on that exact commit has passed, judged job by job and not by the badge (Chapter 7).

## H

**Highlight post.** The short, human layer of a release: a blog post, an announcement or a release page. It sits above the reference note and the full log.

## I

**Issue fork.** On git.drupalcode.org, a fork of the project made for one issue, where anyone with access can push the fix and open the merge request against the canonical project (Chapter 29).

**Issue summary template.** Drupal's fixed outline for an issue: Problem/Motivation, Steps to reproduce, Proposed resolution, Remaining tasks, interface, API and data model changes, and a Release notes snippet (Chapter 14).

## K

**Keep a Changelog.** A convention for changelogs: newest first, one entry per version with its date, an Unreleased section on top, and the groups Added, Changed, Deprecated, Removed, Fixed and Security.

**Known issue.** A problem the release ships with, stated in the note with its symptom and workaround. Windows, Apple and Android notes all carry a known issues block.

## L

**Line-policy statement.** A sentence in a note that says what a line accepts, for example "No additions in this release, All new features will go into the 10.0.x branch".

**LTS.** Long-Term Support: a line that receives fixes for longer than usual, such as Ubuntu LTS, Node.js LTS lines or the Linux longterm kernels.

## M

**Major release.** A release that may contain breaking changes. Under SemVer it increments the first number.

**Merge window.** The period in which new features may be merged. The Linux kernel's lasts about two weeks, after which only fixes are accepted.

**Minor release.** A release that adds backward-compatible features. Under SemVer it increments the second number.

## N

**Nightly.** A build made every day from the main branch, for people who want the newest code and accept its risk. Rust's nightly is where unstable features live.

## O

**Order title.** An issue title written as an imperative command, verb first, as if to a robot or an AI agent: "Fix the login redirect loop after a password reset". Its words return in the past tense under the release-note heading (Chapter 13).

## P

**Patch release.** A release with backward-compatible fixes only. Under SemVer it increments the last number.

**Patch Tuesday.** Microsoft's monthly security release on the second Tuesday, at about 10:00 Pacific time. SAP and others release on the same day.

**Plan issue.** The issue that carries a release before it exists, titled for example `Plan: Release <Project> 11.0.5`. Its body is the release-notes snippet, so the notes are written and reviewed before the tag (Chapter 5).

**Point release.** A release that updates an existing version without making it new, such as Debian 13.8 or Ubuntu 24.04.3.

**Pre-release.** Any version below stable: dev, alpha, beta or release candidate. SemVer marks it with a hyphen, as in `1.0.0-beta.2`.

**Provenance.** Signed information about how and where an artefact was built. npm can publish it with `--provenance`, and SLSA defines levels for it.

**PSA.** Public service announcement: a Drupal Security Team notice that gives advance warning, for example before a highly critical security release.

## R

**Release.** Making a new or changed version available for use, with a version, a tag, artefacts, notes, a support statement and an announcement (Chapter 1).

**Release candidate.** The last pre-release rung: the version the project intends to ship unchanged unless a serious problem appears. Also written RC.

**Release manager.** The person responsible for cutting a release and deciding what goes in. PHP elects them; Python names one per version in its schedule PEP.

**Release node.** A release page on drupal.org, holding the install command, downloads with checksums and the release notes. For the Drupal projects in this book it is the release of record.

**Release notes snippet.** The section of a Drupal issue summary that holds the release-note line for that change, written while the change is fresh.

**Release of record.** The one place a project treats as the authoritative release. For the distribution it is the drupal.org release node; for webship-js and the Workspace core, the GitHub release.

**Release train.** A release model in which versions leave on a fixed schedule and a feature that is not ready waits for the next one. Rust, Chrome, Firefox and OpenJDK use it.

**Reproducible build.** A build that anyone can repeat from the same source, environment and instructions and get bit-for-bit identical artefacts.

**Rollback.** Returning a service to its previous version. It is possible for servers and blue/green setups, but not for software users have already installed.

## S

**SA.** A Drupal security advisory, numbered `SA-CORE-YYYY-NNN` for core and `SA-CONTRIB-YYYY-NNN` for contributed projects. Each credits who reported, fixed and coordinated it.

**SBOM.** Software Bill of Materials: a machine-readable list of the components in a release. SPDX, standardised as ISO/IEC 5962:2021, and CycloneDX are the common formats.

**Security window.** A fixed date on which a project may publish security releases, such as Drupal's third Wednesday. Not every window carries a release.

**SemVer.** Semantic Versioning: `MAJOR.MINOR.PATCH`, where the number that changes says whether the release breaks, adds or fixes.

**Signed-off-by.** A git trailer by which a contributor agrees to the Developer Certificate of Origin. Git and the Linux kernel require it.

**SLSA.** Supply-chain Levels for Software Artifacts: a framework of levels for build provenance and hardening.

**SRU.** Stable Release Update: Ubuntu's process for changing a released version. Its template requires Impact, Test Plan and "Where problems could occur", and never accepts "None" as the risk.

**Stability statement.** A section of a note that says how far a release can be relied on: "Only for testing!", or which upstream packages a stable release still depends on (Chapter 3).

**Staged rollout.** Increasing the share of users who get an update in steps, watching for problems between them. Google Play's version can be halted but not reversed.

**Step pack.** A package of webship-js step definitions for one platform, such as WordPress, Odoo or Joomla. More than a hundred platforms have one.

**Support window.** The period during which a line receives fixes, often split into a bugfix phase and a security-only phase. It should be printed on the release.

## T

**Tag.** A named pointer to one commit, used to mark a release. A released tag never moves; a re-release is a new tag.

**Trailer.** A `Key: value` line at the end of a commit message, such as `Co-authored-by:`, `Reported-by:`, `Tested-by:`, `Reviewed-by:` or `By:`. Tools can read trailers to credit people.

## U

**Unreleased section.** The section at the top of a changelog that collects changes not yet released. At release time it becomes the new version's entry.

**Upgrade path.** The supported way to move a site or project from one version to another, with its steps and update hooks. A pre-release should say when it has none.

## W

**webship-js.** The Webship test tool that runs Gherkin features in real browsers with Playwright and Cucumber-js. Its releases since 2.0.6 follow the note form described in Chapter 2.

**Webship Workspace.** The Webship development and testing workspace, with a web dashboard and plugins. It is container-based: DDEV by default, and Docker Compose, Lando, Docksal, Podman and Kubernetes through plugins.

**Work item.** An issue in a GitLab project, as used on git.drupalcode.org by the Webship Drupal projects. Its number is per project, so it is linked by its own URL.

## Y

**Yanked release.** A release marked as not to be used, but kept in the record. Keep a Changelog writes it as `## [0.0.5] - 2014-12-13 [YANKED]`.
