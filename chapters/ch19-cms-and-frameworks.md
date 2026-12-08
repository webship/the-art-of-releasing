# Chapter 19: CMSs and Web Frameworks

---

A content management system (CMS) and a web framework release to two audiences at once. Site owners need to know whether to update today; developers need to know what will break in their code. The projects in this chapter answer both, each in its own way, and the variety is wide: a release node with a Composer command, a dated field guide, a plain-text file in the repository, an emoji-headed GitHub release, a seasonal blog post.

Drupal gets the most space here, because it is where I learned to release and because its standards (the calendar windows, the release node, the issue summary snippet, the credit system, the commit format) are the closest relatives of the method in Part II. It is not the only good way. WordPress, TYPO3, MediaWiki, Wagtail, Django, Symfony, Rails and the others solve the same problems with different tools, and several solve some of them better. Each project gets the same five questions as in Chapter 18: method, notes, credit, commits and issues, security. Facts were read on 2026-12-09; 2026 dates are marked.

---

## Drupal core and contrib

**Method.** "Drupal uses semantic versioning with a predictable release schedule." A major every two years in even years, a minor about every six months in June and December, a patch release monthly. Each minor gets six months of bug and security fixes, then two more of security fixes only. When a new major ships, the previous major enters Long-Term Support.

The calendar has two monthly windows. The **patch window** is the first Wednesday of the month, from 1200 UTC Tuesday to 1200 UTC Thursday, with a commit freeze from the Tuesday. The **security window** is the third Wednesday; the schedule warns that "Not all core security windows will include a core security release". As of December 2026, Drupal 12.0.0 and 11.5.0 were scheduled for the week of 7 December 2026; on the morning of 2026-12-09 the update feed listed 12.0.0-rc1 as the newest. Drupal 10 reaches end of life on 9 December 2026. The schedule is public more than a year ahead.

Pre-releases are timed too: for a minor, alpha, beta and RC each last about two weeks. Core release managers are responsible for releases; the Security Team works with them on security releases.

**The release node.** Every Drupal release, core or contrib, is a node on drupal.org: an Install block with the Composer command, downloads with checksums, and the notes. The 11.4.0 node keeps these headings, in order: Release notes, Important update information, Upgrading from Drupal 6 and 7, Changes to site-owner-managed files, API and behavior changes, Deprecated extensions, PHP dependency changes, Frontend production dependency changes, Known issues, All changes since Drupal 11.4.0-rc2, What's next? Each node states its own support date: "Drupal 11.4.x will receive security support until June 2027." The change list uses the commit types as link text:

```text
task: #3606377 Update eslint and stylelint to latest minors
revert: #3605262 Database write optimizations result in inconsistent
  data in data and revision tables
```

A security release is short and urgent ("Sites are urged to update immediately"), and the 11.4.14 node names what it does not include: "Symfony has issued a security update today that is not included in this release."

**Who writes the notes.** The handbook page on core release notes asks each snippet to "explain what changed, who is affected, and what (if anything) the affected users need to do as a result." The snippet is born in the issue: the issue summary template has a "Release notes snippet" section, and "Major and critical issues should have a snippet that can be pulled into the release notes." A *Needs release note* tag is a work order for it. Notes link a **change record**, one page per API or behaviour change, not the issue thread. Minors also get a blog post. Drupal core therefore runs three layers: the blog post for everyone, the release node for site owners, the change records for developers.

**Contrib notes.** Maintainers write their own release node. The common tool is drupal-mrn, which "Extracts contributor information from Drupal.org's commit format for recognition" and groups issues by type. Its output puts a one-line summary first, then "Contributors (N)" with every name linked, then the changes:

```html
<h3>Contributors (15)</h3>
<p><a href="https://www.drupal.org/u/berdir">Berdir</a>, ...</p>
<h3>Changelog</h3>
<h4>Task</h4>
<ul><li>#3445829 by Berdir, ankitv18, deepakkm: Drupal 11 compatibility</li></ul>
```

The contributor list comes before any change. My own Webship module notes are shorter still, one bullet per shipped work item: `chore: #3591752 Update Web Config to support Drupal ~11.4.0` (webconfig 11.0.2). Today I write `task` there; `chore` is the common Conventional Commits alias that my older notes still show.

**The commit format change.** For about fifteen years a core commit read `Issue #3412422 by dww, catch, longwave: Use 'present' for end year in COPYRIGHT.txt`. Credit sat in the subject. "As of November 2025, the Drupal Core project adopted Git commit messages formatted to comply with the Conventional Commits specification":

```text
feat: #3582769 Add clickLink() to HttpKernelUiHelperTrait

By: joachim
By: smustgrave
By: dww
By: amateescu
```

The types are `fix feat ci docs perf refactor test task revert`, from conventional-changelog with `chore` replaced by `task`. `Co-authored-by:`, `Reported-by:` and `Reviewed-by:` are allowed. `By:` lines "are not used for issue credit"; credit comes from the issue's Contribution Record. Release notes then come from history almost for free: `git log --pretty=format:%s previousVersion..currentVersion | sort`. This is the format this book recommends (see Chapter 16, Commit Messages).

**Credit.** Drupal is the only project in this survey where credit is a structured, organisation-aware record. Each issue has a Contribution record: contributors attribute their work to employers, to customers, or to "I'm volunteering my own time". Core committers "manually review the credit suggested by the Drupal.org user interface", and "Contributions must help to move the issue forward to receive credit." Undisclosed AI-generated comments or code earn none. An abuse policy exists because organisational credit ranks the marketplace.

**Security.** Advisories are `SA-CORE-YYYY-NNN`, `SA-CONTRIB-YYYY-NNN`, and `PSA-YYYY-MM-DD` for advance notice. Risk is scored on a 25-point scale from six factors (access complexity, authentication, confidentiality, integrity, exploit, target distribution). Every advisory has Description, Solution, and three credit sections: **Reported By**, **Fixed By**, **Coordinated By**. Coverage applies to stable releases of projects that opted in; alpha, beta and RC releases are not covered.

I owe these standards a great deal. The five-section notes I have written since 2017 grew from them; Chapter 23, Credit Where It Is Due, says so properly.

## WordPress

**Method.** Not SemVer: "WordPress version numbers have three parts, and the first two define a major release ... 4.0 is no bigger than 3.9 or 4.1." A cycle lasts about four months: Planning, Development, Beta ("No more commits for new enhancements or feature requests"), Release Candidate (a hard string freeze), Launch. The 2026 goal was three majors: 7.0 in April, 7.1 in August, 7.2 "Vince" on 2026-12-08. During RC, "all commits to `trunk` will require double sign-off by two core committers". There is no LTS: only the latest version is supported, and older ones get security backports "as a courtesy".

**The release squad.** Each release has a named squad formed through open nomination: Release Lead, Release Coordination, Core Tech Lead, Triage, Design, Documentation, Accessibility, Performance, Test and more. "Every decision needs to be clearly made in public and with reasons that future release squads can learn from."

**Notes.** Three layers. **Dev notes** are posts written during beta, one per important change, with "a description of the change, the decision that led to this change, and a description of how developers are supposed to work with that change." The **Field Guide** gathers them and is published on the RC1 date. The **release post** on wordpress.org/news names the squad and every contributor. Security releases use a fixed form: "This security and maintenance release features 7 security fixes and 4 bug fixes ... Because this is a security release, it is recommended that you update your sites immediately."

**Credit: props.** "'Props' is short for 'proper respect'." A script parses the commit logs; the results go into the About page, the release post and the Credits API, which feeds the Credits screen in every WordPress admin. "Err on the side of giving props liberally ... props should also be given to the reporter of the bug." The 7.2 post: "This release was made possible by more than 800 contributors from 71 countries, including 204 people contributing to WordPress Core for the first time."

**Commits.** `Component: Brief summary.`, then links, then the props line and the ticket:

```text
Formatting: Remove footnotes from excepts even when data-fn attribute
is mixed-case.

Props 3rkadir, dmsnell.
Fixes #66984. See #66668.
```

On GitHub, a Props Bot action writes `Co-authored-by:` trailers instead.

**Security.** HackerOne; advisories as news posts in the Security category, naming each reporter.

## TYPO3

**Method.** Each major runs `.0` (breaking changes), then feature integration, then feature freeze, then an LTS minor: 14.3 LTS was released 2026-04-21 and is maintained until 2029-06-30. Older majors move to paid Extended LTS. Backports are declared in the commit itself with `Releases: main, 14.3`, and "we always fix things on main first and then backport."

**Notes.** get.typo3.org lists checksums, an Upgrading section and every commit, each line crediting a person:

```text
2026-12-08 cee4f6a8cf8 [BUGFIX] Show parent folder after current folder
deletion (thanks to Simon Schaufelberger)
```

A short news article announces each release, and the core changelog has one page per change under Breaking Changes, Features, Deprecation and Important.

**Commits.** `[BUGFIX]`, `[FEATURE]`, `[TASK]`, `[DOCS]`, `[SECURITY]`, and `[!!!]` in front for breaking changes. Footers: `Resolves:` (required), `Releases:`, `Change-Id`, and Gerrit's `Reviewed-by:` and `Tested-by:`. `Signed-off-by:` is recommended, but "AI tools must not add this line."

**Security.** `TYPO3-CORE-SA-YYYY-NNN` and `TYPO3-EXT-SA-YYYY-NNN`, with a feed.

## MediaWiki

**Method.** "A major release will be made every six months. A minor release ... every quarter. A long-term support release (LTS) will be made every two years." As of December 2026, 1.47 LTS was released on 2026-11-30 with end of life in 2029-11. The schedule counts back from release day: branch at T-6, `rc.0` at T-5, "No extension changes" at T-3, "No backports are accepted" at T-1.

**Notes.** A plain-text `RELEASE-NOTES-1.NN` per branch, older notes in `HISTORY`. Fixed headings include Upgrading notes, Configuration changes for system administrators, New user-facing features, Breaking changes and Deprecations. Each line carries the Phabricator task; security lines carry the CVE:

```text
* (T279120) RawAction: Enable full CDN caching for canonical CSS/JSON/JS
  URLs.
```

**Credit.** A `CREDITS` file of about 1,200 lines, shown under Special:Version/Credits.

**Commits.** `component: Short subject line`, imperative, no task IDs in the subject; footers `Bug: T00000` and `Change-Id`. Draft guidance discloses AI help in a footer; a real core commit ends `Assisted-by:` with the model's name.

**Security.** Coordinated disclosure; `SECURITY:` lines in the notes and posts to mediawiki-announce.

## Wagtail

**Method.** "Feature releases ... happen every three months." An LTS comes once every four feature releases and is supported for eighteen months; 7.4 LTS (May 2026) is supported to November 2027. After the RC, "only release blockers and documentation fixes should be backported".

**Notes.** One Markdown file per version, `docs/releases/X.Y.md`: What's new (each feature ends "This feature was developed by Name"), Other features, Bug fixes, Documentation, Maintenance, then three kinds of **Upgrade considerations**. Every bullet credits people:

```text
* Show allowed file types as part of document upload form help text
  (Bhavesh Sharma)
```

**Credit.** First-time contributors go into `CONTRIBUTORS.md` "in chronological order ... Use their preferred name ... If in doubt ... ask them how they want to be named."

**Security.** GitHub Security Advisories; patch notes credit reporters and fixers.

## Other CMSs in brief

**Joomla.** SemVer; only the latest minor of each major is supported, and a major reaches end of life at least two years after its last minor. A Release Team runs QA, and each minor's release lead decides. The GitHub release lists testers with counts ("Thank you to all the testers") and new contributors. The pull request template has a Generative AI policy checkbox. Advisories carry IDs like `[20261201]`.

**Backdrop CMS.** Minor releases "every 4 months on the 15th of January, May, and September"; bug fixes when ready. Commits end with a by-line: `By @argiepiano, @indigoxela, and @kswan.` Ports from Drupal credit the Drupal authors. Security releases cover the last two minors or eight months.

**Craft CMS.** `CHANGELOG.md` copied into GitHub releases, with security lines linked to a severity scale: "Fixed a high-severity RCE vulnerability. (GHSA-9p3q-pccj-957r)". Each major gets at least two years of active support and a year of security fixes. Advisories go public 30 days after the fixing release. Lines cite numbers, not names.

**Ghost.** Generated GitHub releases about weekly. A leading emoji in the squash commit opts the change into the notes; summaries are past tense ("Added member segments for emailing posts to the members you choose").

**Strapi.** Weekly minors; `type: subject` commits "to help us generate changelogs"; a "Thank You" section with names and handles. 5.x is LTS; pre-releases are "considered End Of Life once the corresponding GA/Stable version is released."

**Umbraco.** GitHub-generated notes configured by `.github/release.yml` categories, including Breaking Changes, Accessibility Improvements and Security. A public calendar ships several lines on one day: 17 LTS and 18 both on 2026-12-08.

**Magento Open Source and Adobe Commerce.** Notes on Experience League with Highlights and Fixed issues ("We have fixed 580 issues"), each item with an internal ID and often a "GitHub code contribution" link, but no named contributor table. Security patches as `-pN` versions; a three-year support window plus one year.

**PrestaShop.** A four-month development phase, then feature freeze (9.2 entered it on 9 July 2026), regression fixing, public beta, RC. The GitHub changelog credits "(by @nicosomb)". A monthly post spotlights contributors from outside the core team; the pull request template has a "Sponsor company" field.

**Grav.** A grouped `CHANGELOG.md` ("Thanks @NginxL [#4444]") and a support table in `SECURITY.md`. The policy rejects reports without a working proof of concept and "LLM-generated code readings".

**Concrete CMS.** SemVer since version 8, GitHub releases with "(thanks user)" credits, and a CVE program for supported core versions.

**Directus.** Notes generated by Changesets, with "Potential Breaking Changes" first and a per-package version list; each line names its author.

**Payload.** A stable 3.x line beside 4.0 betas; notes with Features, Bug Fixes, Performance and a Contributors list; pull request titles must be Conventional Commits because the title becomes the squash commit. The reporter is credited in each advisory.

**Statamic.** "What's new" and "What's fixed" with "by @user", several releases a week. Pull request titles carry the target major (`[6.x]`), and unverified AI-generated security reports are refused.

**DokuWiki.** Calendar versions with a codename and a sequence number: "DokuWiki 2026-07-14 'Mort' [57]", hotfixes as 2026-07-14a to 2026-07-14d. The GitHub release only points elsewhere.

**Plone.** towncrier fragments in `news/`, named by issue number (`42.bugfix`, `42.feature`, `42.breaking`), rendered with "@handle #issue". A fourth version part for security fixes (5.2.10.1). New features are proposed as PLIPs.

## Django

**Method.** "Django uses a time-based release schedule": up to 6.2, a feature release about every eight months, X.2 being LTS. Feature freeze comes with the alpha, a "Non-release blocking bug fix freeze" with the beta, a translation string freeze with the RC, and "Ideally, the final release will ship two weeks after the last release candidate." Tags are signed with the release key. As of December 2026, Django is changing: "From January 2028, Django will make one feature release a year, giving every feature release the LTS-level three years of support, and version numbers will carry the feature release year: Django 2028, then Django 2029." A releaser checklist and a release script are public.

**Notes.** One page per release in the docs. A feature release opens "Welcome to Django 6.1!" with the support dates, then What's new, then "Backwards incompatible changes in 6.1". A security release opens with a severity summary: "Django 6.1.4 fixes two security issues with severity "high", one security issue with severity "moderate", four security issues with severity "low"". Django does not use GitHub releases.

**Credit.** The `AUTHORS` file ("an inevitably incomplete list of MUCH-APPRECIATED CONTRIBUTORS"), commit thanks ("Thanks A for the report and B for review"), and per-CVE thanks in security posts.

**Commits.** Past tense, ending in a period, ticket first: `Fixed #18307 -- Added git workflow guidelines.` `Refs #N --` only comments. Backports: `[A.B.x]` prefix and `Backport of <sha> from main.`

**Security.** Reports answered "within 3 working days"; the django-announce list gets the date and severity about a week before disclosure.

## Symfony

**Method.** Patch releases "roughly every month", a minor "every six months: one in May and one in November", a major "every two years in November of odd years". Each cycle is four months of development and two of stabilisation. X.4 is the LTS: three years of bug fixes and four of security fixes. "There is no roadmap written or defined in advance." As of December 2026, 8.2.0 is current and 7.4 is the LTS.

**Notes.** Four channels: a blog post per release, GitHub releases with the raw changelog, `CHANGELOG-X.Y.md` and `UPGRADE-X.Y.md` in the repository, and "New in Symfony X.Y" feature posts. Entries are typed and end with the author:

```text
* bug #68481 [ExpressionLanguage] Fix compiling an unknown name followed
  by `??` inside an operation (@nicolas-grekas)
```

**Credit.** A contributors page ("Symfony code has 4,494 contributors"), "Contributed by" on each feature post, and a footer on every symfony.com page that thanks one contributor at random.

**Commits.** `[Component] Capitalised imperative sentence`; changes in behaviour update `CHANGELOG.md` with `[BC BREAK]` or `[DEPRECATION]` and the `UPGRADE` file. The pull request template is a question table (Branch? Bug fix? New feature? Deprecations? Issues).

**Security.** Symfony is a CVE Numbering Authority; the CVE record is published "no later than one day after the blog" post.

## Laravel

**Method.** SemVer with a major "every year (~Q1)"; minor and patch releases "may be released as often as every week" and "should never contain breaking changes". Each major gets 18 months of bug fixes and two years of security fixes. Two lines shipped on 2026-12-08 (12.76.0 and 13.46.0). There is no public pre-release channel.

**Notes.** A release-notes page in the docs describes the major in prose. Weekly GitHub releases are generated, then trimmed by the release workflow, which deletes everything from "New Contributors" onward. The upgrade guide groups changes into High, Medium and Low Impact, gives an "Estimated Upgrade Time: 10 Minutes", and tags each item with "Likelihood Of Impact".

**Credit.** "by @user in \<PR URL>" on every line.

**Commits.** Pull request titles carry the branch: `[13.x] Fix LazyCollection::sole() with duplicate keys`.

**Security.** A security address with a PGP key; GitHub advisories.

## Ruby on Rails

**Method.** "Rails follows a shifted version of semver": a minor serves as a SemVer major. Security releases add a fourth number (8.1.4.1) and are "built from the last released version". A feature release about every six months, with betas and RCs; bug fixes for one year, security fixes for two.

**Notes.** Per-gem CHANGELOGs, a blog post per release, and a Guides page per minor with "Upgrading to Rails 8.1", Major Features, per-component Removals, Deprecations, Notable changes, and Credits. Each CHANGELOG entry ends with its author in italics:

```text
`ActiveSupport::MessagePack` no longer deserializes an unsafe
`ActiveSupport::SafeBuffer` as `html_safe`. [GHSA-2w9f-fxwj-w2qf]
*Jean Boussier*
```

**Credit.** "All contributions get credit in Rails Contributors": a site listing 7,365 people. The feature post for 8.1 counted "over 500 contributors across 2500 commits".

**Commits.** "Short summary (ideally 50 characters or less)", body at 72. `[ci skip]` for documentation changes.

**Security.** GitHub private reporting or HackerOne, a named coordinator, no advance notice: "We regret that we cannot make exceptions."

## Spring Boot

**Method.** "Spring Boot releases a new major or minor version every six months (in May and November)." Milestones and RCs before GA: 4.2.0 went M1, M2, RC1, RC2, GA on 2026-11-19, with two patch lines the same day. Minors get at least 12 months of open-source support; commercial support runs longer.

**Notes.** Three layers: wiki release notes per minor that open with "Upgrading from Spring Boot 4.1"; a generated GitHub changelog (New Features, Bug Fixes, Documentation, Dependency Upgrades, Contributors) from a changelog generator in the release workflow; a blog post ("I'm happy to announce that Spring Boot 4.2.0 has been released").

**Credit.** Every GitHub release ends with "Thank you to all the contributors who worked on this release", followed by handles.

**Commits.** A DCO `Signed-off-by` on every commit; `Closes gh-NNNNN`; changes forward-merged between maintenance branches.

**Security.** A filterable advisory table on spring.io. The pull request template: "STOP! If your contribution fixes a security vulnerability, please do not submit it."

## Other frameworks in brief

**CodeIgniter.** GitHub release plus `CHANGELOG.md` with Security first, entries prefixed by area; new contributors flagged. "All git commits must be GPG-signed", certifying the DCO.

**CakePHP.** "The CakePHP core team is happy to announce the immediate availability of CakePHP 5.4.5." Notes close with a contributors list and thanks to issue reporters. SemVer; minors may deprecate but never remove.

**Yii.** A news post and GitHub release ending with "Special thanks goes to ...", and `CHANGELOG.md` lines like `Bug #21150: Fix ... (rob006)`. A lifecycle table with security-only and end-of-life dates.

**Laminas.** Notes generated from GitHub milestones: "Total issues resolved: 0 / Total pull requests resolved: 4 / Total contributors: 4", each entry "thanks to @user". The Technical Steering Committee put laminas-mvc into security-only mode until 2028; advisories carry `LP-YYYY-NN` IDs.

**Flask (Pallets).** `CHANGES.rst` with "Version 3.1.3 / Released 2026-02-18"; "we do not promise any particular release schedule". Publishing through PyPI Trusted Publisher; team members need two-factor authentication.

**Express.** GitHub releases with Highlights, "by @user in #PR" and New Contributors. "Only the latest version of any given major release line is supported."

**NestJS.** Angular-style `type(scope): subject`, because "we use the git commit messages to generate the Nest change log"; releases end with "Committers: 20" and the names.

**Next.js.** Daily canaries; stable releases with "Credits: Huge thanks to @... for helping!"; publishing through a workflow with a four-eyes approval gate. The previous major is in Maintenance LTS for two years.

**Nuxt.** Long GitHub releases with highlights, security, an "Upgrading" command, and a full changelog ending with new contributors; pull request titles must follow Conventional Commits. "Nuxt 3 reached end of life on 31 July 2026."

**ASP.NET Core.** "What's new" on Microsoft Learn, monthly servicing notes in dotnet/core, generated GitHub releases; LTS three years, STS two.

**Phoenix.** A `CHANGELOG.md` and GitHub releases with Security fixes first. "Phoenix applies bug fixes only to the latest minor branch. Security patches are available for the last 4 minor branches."

## Comparison: process

The Webship row is my practice (see Part II).

| Project | Cadence | Support | Freeze | Sign-off |
|---|---|---|---|---|
| Drupal core | Minor Jun/Dec, patch monthly | 6 + 2 months; LTS majors | Commit freeze in window | Release managers |
| WordPress | 3 majors in 2026 | Latest only | Beta, RC string freeze | Named squad, 2 committers |
| TYPO3 | ~18-month major cycle | LTS ~3 years + ELTS | Before LTS minor | Release managers |
| MediaWiki | 6 months, LTS 2 years | LTS 3 years | rc.1, rc.final | Release managers |
| Wagtail | 3 months | LTS 18 months | After RC | Core team |
| Django | ~8 months; yearly 2028 | LTS 3 years | Alpha, beta, RC | Releaser checklist |
| Symfony | Minor May/Nov | X.4 LTS 3 + 4 years | 2 months | Core team |
| Laravel | Major yearly, weekly minors | 18 months + 2 years | None stated | Core team |
| Rails | ~6 months | 1 year + 2 security | Beta, RC | Core team |
| Spring Boot | May/Nov | 12+ months OSS | M1, M2, RC | Release workflows |
| Webship | Weekly cores; packs when ready | Up to 3 lines | Green pipeline | Owner approves each |

## Comparison: notes and credit

| Project | Primary note | Breaking heading | Credit |
|---|---|---|---|
| Drupal core | Blog + release node | Important update information | Contribution record, `By:` |
| Drupal contrib | Release node (drupal-mrn) | Summary line | "Contributors (N)" first |
| WordPress | News post + Field Guide | Dev notes | Props to Credits API |
| TYPO3 | get.typo3.org + news | `[!!!]`, Breaking Changes | "(thanks to ...)" per line |
| MediaWiki | RELEASE-NOTES-1.NN | Breaking changes | CREDITS file |
| Wagtail | docs/releases/X.Y.md | Upgrade considerations | "(Name)" per bullet |
| Django | Docs page per release | Backwards incompatible changes | AUTHORS, commit thanks |
| Symfony | Blog + CHANGELOG/UPGRADE | `[BC BREAK]`, UPGRADE file | Author per line |
| Laravel | Docs + generated releases | Upgrade guide by impact | "by @user" per line |
| Rails | Blog + Guides page | Upgrading to Rails X.Y | Author per entry |
| Spring Boot | Wiki + blog | Upgrading from ... | Contributors list |
| Webship | Release node or GitHub release | Upgrading from ... | Credit links, `By:` |

## Comparison: commits and security

| Project | Commit subject | Advisory naming | Advisory credit |
|---|---|---|---|
| Drupal | `fix: #N Summary` + `By:` | SA-CORE, SA-CONTRIB, PSA | Reported, Fixed, Coordinated By |
| WordPress | `Component: Summary.` + Props | News posts | Reporter per fix |
| TYPO3 | `[BUGFIX] ...` + `Resolves:` | TYPO3-CORE-SA | Not stated |
| MediaWiki | `component: Subject` + `Bug:` | `SECURITY:` + CVE | Not stated |
| Django | `Fixed #N -- Past tense.` | Weblog, severity labels | Per-CVE thanks |
| Symfony | `[Component] Imperative` | Blog, own CNA | Not stated |
| Angular style | `type(scope): subject` | GHSA | Varies |
| Webship | `type: #issue Summary` | SA links in routine notes | Upstream SA, linked |

## What to avoid (observed)

These are real, recent, and small. Each is easy to make.

- **A release that only points elsewhere.** DokuWiki's GitHub release says only "Please see https://www.dokuwiki.org/changes for what's new." Readers on GitHub learn nothing, and the link refused automated readers on the research date.
- **Template carry-over.** The CakePHP 5.4.5 release text says "changes in 5.4.4" and "Contributors to 5.4.4". The Drupal 11.3.0 and 11.4.0 nodes both read "a a feature minor release". Copying last release's note is the right start; reading it before saving is the step that catches this. I read every release node back after saving it for the same reason.
- **Removing first-time-contributor credit from generated notes.** Laravel's release workflow deletes GitHub's "New Contributors" block. The rest of each line still credits by handle, but the welcome for first-timers is gone.
- **Long notes with no people in them.** Magento's 2.4.9 notes fix 580 issues and link hundreds of contributions, yet carry no named contributor table; Craft cites numbers only. The work is visible, the workers are not.
- **No pre-release channel for a weekly train.** Laravel ships minors weekly with no public beta or RC. That can work for small, safe changes, but it leaves no place to try a risky one first. My own weekly train keeps the alpha, beta and rc ladder for anything larger than a patch (see Chapter 10, Ladders, Lines and Weekly Trains).

## Patterns worth copying

1. **Fixed windows, published a year ahead.** Drupal's first and third Wednesdays; Backdrop's 15 January, May and September; Symfony's May and November.
2. **The note is drafted in the issue.** Drupal's Release notes snippet and *Needs release note* tag; WordPress dev notes; Plone fragments.
3. **One page per API change.** Drupal change records and TYPO3's changelog pages let a developer link one change, not a thread.
4. **Support dates on the release itself.** Drupal and Django print them on the release page.
5. **Credit with rules.** Drupal's contribution record and abuse policy; WordPress props with "Err on the side of giving props liberally".
6. **Tell the reader how much work the upgrade is.** Laravel's estimated upgrade time and "Likelihood Of Impact".
7. **Name the release team.** WordPress names the squad in the release post.
8. **State the AI policy in the contributor path.** Drupal's credit rules, TYPO3's `Signed-off-by` rule, Joomla's checkbox, Grav and Statamic on security reports.

## Chapter Summary

- Drupal publishes its calendar a year ahead, writes the note in the issue, links change records, prints support dates on each release node, credits through contribution records, and since November 2025 writes `type: #issue Summary` commits with `By:` trailers.
- WordPress runs a named release squad, three layers of notes (dev notes, the Field Guide at RC1, the release post) and props that flow into the Credits API.
- TYPO3, MediaWiki and Wagtail keep fixed breaking-change headings and credit on every line or in a credits file.
- Fifteen more CMSs show the range from Backdrop's dated minors to DokuWiki's codenames and Plone's fragments.
- Django (moving to yearly CalVer releases from 2028), Symfony, Laravel, Rails and Spring Boot show time-based framework releases with explicit LTS.
- What to avoid is small and common: pointer-only releases, carried-over templates, deleted first-timer credit, notes without people.

## Further reading

- Drupal release process overview. https://www.drupal.org/about/core/policies/core-release-cycles/release-process-overview
- Drupal core release schedule: windows and dates. https://www.drupal.org/about/core/policies/core-release-cycles/schedule
- Drupal core release history feed. https://updates.drupal.org/release-history/drupal/current
- Drupal 11.4.0 release node. https://www.drupal.org/project/drupal/releases/11.4.0
- Drupal 11.4.14 security release node. https://www.drupal.org/project/drupal/releases/11.4.14
- Writing release notes for Drupal core. https://www.drupal.org/node/3306655
- Drupal issue summary template. https://www.drupal.org/node/1155816
- Drupal 11.4.0 is available: the blog post. https://www.drupal.org/blog/drupal-11-4-0
- Making change logs and release notes for contrib. https://www.drupal.org/node/3171848
- drupal-mrn: contrib release notes. https://github.com/mglaman/drupal-mrn
- token 8.x-1.15: a drupal-mrn style node. https://www.drupal.org/project/token/releases/8.x-1.15
- webconfig 11.0.2: a Webship module release node. https://www.drupal.org/project/webconfig/releases/11.0.2
- The format of the Git commit message (Drupal). https://www.drupal.org/node/3586390
- Drupal core commits on GitHub. https://github.com/drupal/drupal/commits/11.x
- How credit is granted for Drupal core issues. https://www.drupal.org/node/2888804
- Getting credit for work on issues. https://www.drupal.org/docs/develop/issues/fields-and-other-parts-of-an-issue/getting-credit-for-work-on-issues
- Abuse of the contribution credit system. https://www.drupal.org/drupalorg/docs/marketplace/abuse-of-the-contribution-credit-system
- Drupal security advisories. https://www.drupal.org/security
- Drupal security risk levels. https://www.drupal.org/drupal-security-team/security-risk-levels-defined
- Drupal security advisory policy. https://www.drupal.org/security-advisory-policy
- WordPress release cycle. https://make.wordpress.org/core/handbook/about/how-the-release-cycle-works/
- WordPress release team and focus leads. https://make.wordpress.org/core/handbook/about/how-the-release-cycle-works/wordpress-release-team-and-focus-leads/
- WordPress version numbering. https://make.wordpress.org/core/handbook/about/release-cycle/version-numbering/
- WordPress 2026 major release schedule proposal. https://make.wordpress.org/project/2025/12/18/proposal-2026-major-release-schedule/
- WordPress 7.1 Field Guide. https://make.wordpress.org/core/2026/08/05/wordpress-7-1-field-guide/
- WordPress 7.1 RC phase. https://make.wordpress.org/core/2026/08/05/wordpress-7-1-release-candidate-phase/
- WordPress 7.2 "Vince". https://wordpress.org/news/2026/12/vince/
- WordPress 7.1.3 security release. https://wordpress.org/news/2026/10/wordpress-7-1-3-maintenance-and-security-release/
- WordPress props. https://make.wordpress.org/core/handbook/best-practices/contributor-attribution-props/
- WordPress commit messages. https://make.wordpress.org/core/handbook/best-practices/commit-messages/
- WordPress security. https://wordpress.org/about/security/
- TYPO3 14.3.13 release notes. https://get.typo3.org/release-notes/14.3.13
- TYPO3 roadmap. https://typo3.org/cms/roadmap
- TYPO3 core changelog 14.3. https://docs.typo3.org/c/typo3/cms-core/main/en-us/Changelog/14.3/Index.html
- TYPO3 commit message rules. https://docs.typo3.org/m/typo3/guide-contributionworkflow/main/en-us/Appendix/CommitMessage.html
- TYPO3 security advisories. https://typo3.org/help/security-advisories
- MediaWiki version lifecycle. https://www.mediawiki.org/wiki/Version_lifecycle
- MediaWiki RELEASE-NOTES-1.47. https://github.com/wikimedia/mediawiki/blob/REL1_47/RELEASE-NOTES-1.47
- MediaWiki commit message guidelines. https://www.mediawiki.org/wiki/Gerrit/Commit_message_guidelines
- MediaWiki CREDITS. https://github.com/wikimedia/mediawiki/blob/master/CREDITS
- Wagtail release process. https://github.com/wagtail/wagtail/blob/main/docs/releases/release_process.md
- Wagtail 8.1 release notes. https://github.com/wagtail/wagtail/blob/main/docs/releases/8.1.md
- Wagtail committing guide. https://github.com/wagtail/wagtail/blob/main/docs/contributing/committing.md
- Joomla 6.2.0 release. https://github.com/joomla/joomla-cms/releases/tag/6.2.0
- Joomla development strategy. https://developer.joomla.org/development-strategy.html
- Backdrop CMS 1.35.0 release. https://github.com/backdrop/backdrop/releases/tag/1.35.0
- Craft CMS supported versions. https://craftcms.com/knowledge-base/supported-versions
- Craft CMS security policy. https://github.com/craftcms/cms/security/policy
- Ghost contributing guide. https://github.com/TryGhost/Ghost/blob/main/.github/CONTRIBUTING.md
- Strapi security policy. https://github.com/strapi/strapi/blob/develop/SECURITY.md
- Umbraco release.yml. https://github.com/umbraco/Umbraco-CMS/blob/main/.github/release.yml
- Umbraco release calendar. https://releases.umbraco.com/
- Magento Open Source 2.4.9 release notes. https://experienceleague.adobe.com/en/docs/commerce-operations/release/notes/magento-open-source/2-4-9
- PrestaShop minor release lifecycle. https://devdocs.prestashop-project.org/9/project/release/minor-release-lifecycle/
- Grav security policy. https://github.com/getgrav/grav/blob/develop/SECURITY.md
- Concrete CMS security. https://www.concretecms.org/security
- Directus v12.7.0 release. https://github.com/directus/directus/releases/tag/v12.7.0
- Payload contributing guide. https://github.com/payloadcms/payload/blob/main/CONTRIBUTING.md
- Statamic contributing guide. https://github.com/statamic/cms/blob/6.x/CONTRIBUTING.md
- DokuWiki release-2026-07-14. https://github.com/splitbrain/dokuwiki/releases/tag/release-2026-07-14
- Plone release schedule. https://plone.org/download/release-schedule
- Plone news fragments. https://raw.githubusercontent.com/plone/plone.releaser/master/ADD-A-NEWS-ITEM.rst
- Django release process. https://docs.djangoproject.com/en/dev/internals/release-process/
- Django annual release cycle. https://www.djangoproject.com/weblog/2026/aug/10/annual-release-cycle/
- Django 6.1 release notes. https://docs.djangoproject.com/en/dev/releases/6.1/
- Django 6.1.4 release notes. https://docs.djangoproject.com/en/dev/releases/6.1.4/
- Django committing code. https://docs.djangoproject.com/en/dev/internals/contributing/committing-code/
- Django security policy. https://docs.djangoproject.com/en/dev/internals/security/
- Symfony release process. https://symfony.com/doc/current/contributing/community/releases.html
- Symfony releases. https://symfony.com/releases
- Symfony 7.4.25 GitHub release. https://github.com/symfony/symfony/releases/tag/v7.4.25
- Symfony pull requests guide. https://symfony.com/doc/current/contributing/code/pull_requests.html
- Symfony contributors. https://symfony.com/contributors
- Symfony security. https://symfony.com/doc/current/contributing/code/security.html
- Laravel release notes and support policy. https://laravel.com/docs/13.x/releases
- Laravel upgrade guide. https://laravel.com/docs/13.x/upgrade
- Laravel v13.46.0 release. https://github.com/laravel/framework/releases/tag/v13.46.0
- Rails maintenance policy. https://guides.rubyonrails.org/maintenance_policy.html
- Rails 8.1 release notes. https://guides.rubyonrails.org/8_1_release_notes.html
- Rails v8.1.4.1 release. https://github.com/rails/rails/releases/tag/v8.1.4.1
- Rails contributors. https://contributors.rubyonrails.org/
- Rails security. https://rubyonrails.org/security
- Spring Boot supported versions. https://github.com/spring-projects/spring-boot/wiki/Supported-Versions
- Spring Boot 4.2 release notes. https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes
- Spring Boot v4.2.0 release. https://github.com/spring-projects/spring-boot/releases/tag/v4.2.0
- Spring security advisories. https://spring.io/security
- CodeIgniter v4.7.7 release. https://github.com/codeigniter4/CodeIgniter4/releases/tag/v4.7.7
- CakePHP 5.4.5 release. https://github.com/cakephp/cakephp/releases/tag/5.4.5
- Yii release cycle. https://www.yiiframework.com/release-cycle
- laminas-mvc 3.8.0 release. https://github.com/laminas/laminas-mvc/releases/tag/3.8.0
- Pallets versions policy. https://palletsprojects.com/versions
- Express support. https://expressjs.com/en/support/
- NestJS contributing guide. https://raw.githubusercontent.com/nestjs/nest/master/CONTRIBUTING.md
- Next.js support policy. https://nextjs.org/support-policy
- Nuxt roadmap. https://nuxt.com/docs/4.x/community/roadmap
- ASP.NET Core in .NET 10. https://learn.microsoft.com/en-us/aspnet/core/release-notes/aspnetcore-10.0
- Phoenix security policy. https://github.com/phoenixframework/phoenix/blob/main/SECURITY.md
