# Chapter 19: CMSs and Web Frameworks

---

A site owner logs in on Wednesday morning and sees a yellow banner: a new version is available. Her question is simple: update today, or wait? In the same hour, the agency developer who built the site reads the same release and asks a different one: what will break in our custom code? One release note has to answer both.

A content management system (CMS) and a web framework always release to these two audiences. The projects in this chapter answer them in many ways: a release node with a Composer command, a dated field guide, a plain-text file in the repository, a seasonal blog post. Drupal gets a little more space, because many of the standards in Part II have a close relative there. It is not the only good way, and several projects solve some problems better.

---

## Write one layer for each reader

The strongest projects do not force one page to serve everyone. They write layers, each for one reader, and link them.

**Drupal core** runs three. A blog post for each minor speaks to everyone. The release node on drupal.org speaks to site owners: an Install block with the Composer command, downloads with checksums, and fixed headings such as Important update information, Changes to site-owner-managed files, API and behavior changes, and Known issues. **Change records**, one page per API or behaviour change, speak to developers. The notes link the change record, not the issue thread.

**WordPress** also runs three. **Dev notes** are posts written during beta, one per important change, with "a description of the change, the decision that led to this change, and a description of how developers are supposed to work with that change." The **Field Guide** gathers them and is published on the release candidate date. The **release post** on wordpress.org/news is for everyone.

**Symfony** keeps four channels: a blog post per release, the raw changelog on GitHub, `CHANGELOG-X.Y.md` and `UPGRADE-X.Y.md` in the repository, and "New in Symfony X.Y" posts, one per feature. **Rails** has per-gem changelogs, a blog post, and a Guides page per minor that opens with "Upgrading to Rails 8.1". **Spring Boot** has wiki notes that open with "Upgrading from Spring Boot 4.1", a generated GitHub changelog, and a blog post.

The pattern is the same everywhere. The person who decides whether to update gets a short page. The person who does the work gets the details, one link away.

## Publish fixed windows a year ahead

Site owners plan maintenance. A fixed window lets them book the time before the release exists.

**Drupal** has two monthly windows. The **patch window** is the first Wednesday of the month, with a commit freeze from the Tuesday. The **security window** is the third Wednesday; the schedule warns that "Not all core security windows will include a core security release". A minor comes in June and December, and the schedule is public more than a year ahead.

**Backdrop CMS** releases minors "every 4 months on the 15th of January, May, and September". **Symfony** releases a minor "every six months: one in May and one in November", and a major "every two years in November of odd years". **MediaWiki** counts back from release day: branch at T-6, `rc.0` at T-5, "No extension changes" at T-3, "No backports are accepted" at T-1. **Umbraco** publishes a release calendar on which several lines ship on one day.

**Django** says "Django uses a time-based release schedule", with a freeze at each step: features at the alpha, non-blocking bug fixes at the beta, translation strings at the release candidate. "Ideally, the final release will ship two weeks after the last release candidate."

## Draft the note in the issue

Release day is the worst time to work out what a change meant. The CMS projects with the best notes start them in the issue.

Drupal's issue summary template has a "Release notes snippet" section, and "Major and critical issues should have a snippet that can be pulled into the release notes." A *Needs release note* tag is a work order for it. The handbook asks each snippet to "explain what changed, who is affected, and what (if anything) the affected users need to do as a result." That sentence is a good test for any release-note line.

WordPress dev notes are written during beta, by the people who made the change. **Plone** uses towncrier fragments in `news/`, named by issue number: `42.bugfix`, `42.feature`, `42.breaking`. **Wagtail** keeps one Markdown file per version in the docs, and every bullet already carries the name of the person who did the work.

## Put the support date on the release itself

A release page is the one page every user sees. Print the support date there.

Each Drupal release node states its own: "Drupal 11.4.x will receive security support until June 2027." A Django feature release opens "Welcome to Django 6.1!" and gives the support dates in the first lines. TYPO3 states the LTS end date with the release: 14.3 LTS, released 2026-04-21, is maintained until 2029-06-30.

A reader should never need a second page to learn how long a version will be fixed.

## Tell the reader how much work the upgrade is

Developers plan an upgrade like any other task. A few projects help them size it.

**Laravel** groups its upgrade guide into High, Medium and Low Impact, tags each item with "Likelihood Of Impact", and gives an "Estimated Upgrade Time: 10 Minutes". **Wagtail** ends each release note with three kinds of **Upgrade considerations**. **MediaWiki** keeps fixed headings such as Upgrading notes, Configuration changes for system administrators, and Breaking changes.

**TYPO3** marks breaking changes in the commit itself, with `[!!!]` in front of the type, and gives each one its own page under Breaking Changes. A developer can scan the list in minutes.

## Make security releases short and urgent

A security release has one job: get people to update. The best ones are short and use a fixed form.

A Drupal security release says "Sites are urged to update immediately". It also says what it does not include, as the 11.4.14 node did: "Symfony has issued a security update today that is not included in this release." WordPress uses a fixed sentence: "This security and maintenance release features 7 security fixes and 4 bug fixes ... Because this is a security release, it is recommended that you update your sites immediately."

Django opens with a severity summary: "Django 6.1.4 fixes two security issues with severity "high", one security issue with severity "moderate", four security issues with severity "low"". Craft CMS links each security line to its advisory and a severity: "Fixed a high-severity RCE vulnerability. (GHSA-9p3q-pccj-957r)".

Drupal's advisories show how to credit the people behind a fix. Every advisory has three credit sections: **Reported By**, **Fixed By**, **Coordinated By**. Its identifiers are predictable (`SA-CORE-YYYY-NNN`, `SA-CONTRIB-YYYY-NNN`, and `PSA-YYYY-MM-DD` for advance notice).

Projects differ on advance notice. Django tells the django-announce list the date and severity about a week before disclosure. Rails gives none: "We regret that we cannot make exceptions." Spring puts a guard in its pull request template: "STOP! If your contribution fixes a security vulnerability, please do not submit it." Chapter 24 covers security releases in full.

## Say what the version number means

Not every CMS uses SemVer, and the honest ones say so.

WordPress: "WordPress version numbers have three parts, and the first two define a major release ... 4.0 is no bigger than 3.9 or 4.1." Rails: "Rails follows a shifted version of semver", where a minor serves as a SemVer major, and security releases add a fourth number (8.1.4.1). Plone also adds a fourth part for security fixes (5.2.10.1). DokuWiki uses dates with a codename and a sequence number: "DokuWiki 2026-07-14 'Mort' [57]", with hotfixes from 2026-07-14a.

Django announced a change in August 2026: "From January 2028, Django will make one feature release a year, giving every feature release the LTS-level three years of support, and version numbers will carry the feature release year: Django 2028, then Django 2029." A scheme can change, as long as the change is announced well ahead.

## Write commits a changelog can use

Most CMSs and frameworks shape their commit subjects so the changelog can be read straight from history.

| Project | Commit subject |
|---|---|
| Drupal | `feat: #3582769 Add clickLink() to HttpKernelUiHelperTrait`, with `By:` lines |
| WordPress | `Component: Brief summary.`, then `Props` and `Fixes #N.` |
| TYPO3 | `[BUGFIX] ...`, `[!!!][FEATURE] ...`, with `Resolves:` and `Releases:` |
| MediaWiki | `component: Short subject line`, with `Bug: T00000` |
| Django | `Fixed #18307 -- Added git workflow guidelines.` |
| Symfony | `[Component] Capitalised imperative sentence` |
| Laravel | `[13.x] Fix LazyCollection::sole() with duplicate keys` |
| NestJS, Payload, Nuxt | `type(scope): subject` |

Drupal's change is the clearest story here. Until November 2025 a core commit read `Issue #3412422 by dww, catch, longwave: Use 'present' for end year in COPYRIGHT.txt`. Credit sat in the subject, and the summary came last. Then Drupal core adopted Conventional Commits:

```text
feat: #3582769 Add clickLink() to HttpKernelUiHelperTrait

By: joachim
By: smustgrave
By: dww
```

The types are `fix feat ci docs perf refactor test task revert`, with `chore` replaced by `task`. Release notes now come from history almost for free: `git log --pretty=format:%s previousVersion..currentVersion | sort`. This is the format this book recommends (Chapter 16).

WordPress puts credit in the commit body:

```text
Formatting: Remove footnotes from excepts even when data-fn attribute
is mixed-case.

Props 3rkadir, dmsnell.
Fixes #66984. See #66668.
```

TYPO3 declares backports in the commit, with `Releases: main, 14.3`, because "we always fix things on main first and then backport."

## Give credit by rule, not by memory

Credit that depends on someone remembering will miss people. The projects that do it well have rules.

**Drupal** has the most structured record. Each issue has a Contribution record, where contributors attribute their work to an employer, a customer, or their own time. Committers "manually review the credit suggested by the Drupal.org user interface", and "Contributions must help to move the issue forward to receive credit." An abuse policy exists because organisational credit ranks the marketplace. For contrib modules, the drupal-mrn tool puts "Contributors (N)" with every name linked before any change.

**WordPress** calls it props: "'Props' is short for 'proper respect'." A script reads the commit logs and feeds the release post and the Credits screen in every WordPress admin. The rule is generous: "Err on the side of giving props liberally ... props should also be given to the reporter of the bug."

**Wagtail** adds first-time contributors to `CONTRIBUTORS.md` and asks: "Use their preferred name ... If in doubt ... ask them how they want to be named." **Rails** promises "All contributions get credit in Rails Contributors", a site listing every contributor. **Symfony** thanks one contributor at random in the footer of every page on its site.

Chapter 23 covers credit in depth.

## Name the release team

A named team is accountable in public. Each WordPress release has a squad formed by open nomination: Release Lead, Release Coordination, Core Tech Lead, Triage, Documentation, Accessibility, Test and more. The rule is written down: "Every decision needs to be clearly made in public and with reasons that future release squads can learn from." During the release candidate, "all commits to `trunk` will require double sign-off by two core committers".

## State the AI policy in the contributor path

CMS projects now say how they treat AI-written work, where contributors will meet it. TYPO3 recommends `Signed-off-by:`, but "AI tools must not add this line." Joomla's pull request template has a Generative AI policy checkbox. Drupal grants no credit for undisclosed AI-generated comments or code. Grav rejects "LLM-generated code readings" as security reports, and Statamic refuses unverified AI-generated reports. A MediaWiki core commit may end with `Assisted-by:` and the model's name.

## Mistakes to avoid

These mistakes are real, recent and small. Any team can make them.

**A release that only points elsewhere.** DokuWiki's GitHub release says only "Please see https://www.dokuwiki.org/changes for what's new." Readers on GitHub learn nothing.

**Template carry-over.** The CakePHP 5.4.5 release text says "changes in 5.4.4" and "Contributors to 5.4.4". Two Drupal minor release nodes both read "a a feature minor release". Copying the last note is the right start; reading it back after saving catches the slip.

**Deleting the welcome for first-timers.** Laravel's release workflow removes GitHub's "New Contributors" block from generated notes. Each line still credits by handle, but the first-time welcome is gone.

**Long notes with no people in them.** Magento's 2.4.9 notes list hundreds of fixed issues and link many contributions, yet carry no named contributor table. The work is visible; the workers are not.

**No pre-release channel for a fast train.** Laravel ships minors weekly with no public beta. That works for small, safe changes, and leaves no place to try a risky one first. Chapter 10 shows how a weekly train can keep an alpha, beta and rc ladder for larger changes.

## The process at a glance

| Project | Cadence | Support | Freeze | Sign-off |
|---|---|---|---|---|
| Drupal core | Minor Jun/Dec, patch monthly | 6 + 2 months; LTS majors | Commit freeze in window | Release managers |
| WordPress | About 4-month cycles | Latest only | Beta, RC string freeze | Named squad, 2 committers |
| TYPO3 | ~18-month major cycle | LTS ~3 years + ELTS | Before LTS minor | Release managers |
| MediaWiki | 6 months, LTS 2 years | LTS 3 years | rc.1, rc.final | Release managers |
| Wagtail | 3 months | LTS 18 months | After RC | Core team |
| Django | ~8 months; yearly from 2028 | LTS 3 years | Alpha, beta, RC | Releaser checklist |
| Symfony | Minor May/Nov | X.4 LTS 3 + 4 years | 2 months | Core team |
| Laravel | Major yearly, weekly minors | 18 months + 2 years | None stated | Core team |
| Rails | ~6 months | 1 year + 2 security | Beta, RC | Core team |
| Spring Boot | May/Nov | 12+ months OSS | M1, M2, RC | Release workflows |

## Notes and credit at a glance

| Project | Primary note | Breaking heading | Credit |
|---|---|---|---|
| Drupal core | Blog + release node | Important update information | Contribution record, `By:` |
| WordPress | News post + Field Guide | Dev notes | Props to Credits API |
| TYPO3 | get.typo3.org + news | `[!!!]`, Breaking Changes | "(thanks to ...)" per line |
| MediaWiki | RELEASE-NOTES-1.NN | Breaking changes | CREDITS file |
| Wagtail | docs/releases/X.Y.md | Upgrade considerations | "(Name)" per bullet |
| Django | Docs page per release | Backwards incompatible changes | AUTHORS, commit thanks |
| Symfony | Blog + CHANGELOG/UPGRADE | `[BC BREAK]`, UPGRADE file | Author per line |
| Laravel | Docs + generated releases | Upgrade guide by impact | "by @user" per line |
| Rails | Blog + Guides page | Upgrading to Rails X.Y | Author per entry |
| Spring Boot | Wiki + blog | Upgrading from ... | Contributors list |

## What to take away

- Write one layer per reader: a short page for the person who decides, details one link away for the person who does the work.
- Publish fixed release and security windows well ahead, so site owners can book the time.
- Start the release-note line in the issue: what changed, who is affected, what they need to do.
- Print the support date on the release page, and tell developers how much work the upgrade is.
- Give credit by a written rule, and read every note back after saving it.

## Further reading

- Drupal core release schedule: windows and dates. https://www.drupal.org/about/core/policies/core-release-cycles/schedule
- Writing release notes for Drupal core. https://www.drupal.org/node/3306655
- WordPress release cycle. https://make.wordpress.org/core/handbook/about/how-the-release-cycle-works/
- WordPress props. https://make.wordpress.org/core/handbook/best-practices/contributor-attribution-props/
- Django release process. https://docs.djangoproject.com/en/dev/internals/release-process/
- Laravel upgrade guide. https://laravel.com/docs/13.x/upgrade
