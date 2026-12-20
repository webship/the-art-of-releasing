# Chapter 10: Ladders, Lines and Weekly Trains

---

Chapters 7 to 9 follow one release from gate to Back to DEV. This chapter steps back and looks at releases in the plural: how a new major climbs from a development snapshot to a stable version, how several maintained lines are released on the same day, in what order a family of packages must go out, and how a fixed rhythm (a train) replaces the question "is it ready?" with the question "is it on this train or the next?".

Three shapes recur in my own work. The **ladder**: a `-dev` release, then alphas, betas and release candidates, then the stable release, each rung with an honest statement of what it promises. The **lines**: up to three maintained versions of one product, released together when a shared dependency moves. The **train**: since 2026-12-07, a weekly release for the two cores, webship-js and the Workspace core, with packs and plugins released when they are ready. The world uses the same three shapes at every scale, from Rust's six weeks to Chrome's two and Kubernetes' three releases a year.

---

## The ladder

Every new major of the distribution I have released since 2016 climbs the same ladder:

1. A **`X.Y.x-dev` release node**, opened the day the branch starts.
2. **Alphas**: the shape is still moving. Install paths work; update paths may not.
3. **Betas**: the features are in. What changes now is fixed, not added.
4. **Release candidates**: nothing changes unless it must.
5. **`X.Y.0`**, then patch releases on the line.

The dev node comes first so that people can follow the line from its first day: `9.0.x-dev` on 2020-06-04, `10.0.x-dev` on 2022-05-05, `11.0.x-dev` on 2026-01-11. The 11.0 line then took eight months to reach its stable release on 2026-09-08.

### Real counts

The number of rungs depends on how much is moving, not on a rule:

| Line | Alphas | Betas | RCs | Stable |
|---|---|---|---|---|
| 8.x-4 | 13 | 17 | 1 | 8.x-4.0 on 2017-03-21 |
| 10.0 | 2 | 2 | 3 | 10.0.0 |
| 11.0 | 3 | 2 | 1 | 11.0.0 on 2026-09-08 |

The 8.x-4 ladder made 2016 the busiest year in the distribution's history, with 37 release nodes. The 10.0 ladder had more release candidates than alphas or betas. The 11.0 ladder was the shortest at the top: one release candidate, then stable.

Across all 231 release nodes of the distribution, from 2012 to 2026, the stability mix is: 152 stable, 31 alpha, 26 beta, 8 rc and 14 dev-branch nodes.

### Each rung says what it promises

A pre-release that does not say what it is will be installed in production by someone. The early 10.0 notes said it at the top:

```markdown
### Only for testing!. Do not use in production or live sites yet!.

### No Update/Upgrade path at this time yet!. An update path will be managed
when the stable 10.0.0 goes out!.
```

On drupal.org the release type of every pre-release is "Bug fixes", and "New features" is used only when a release adds one. The ladder is visible in the type as well as in the name.

Drupal core states the same rungs as policy. For a minor, "alpha, beta and RC each last about two weeks, with alpha1 about six weeks before release"; for a major, beta "lasts two months once all beta blockers are done, and RC lasts one month". WordPress names the rule of each rung: Beta means "No more commits for new enhancements or feature requests", and the Release Candidate brings "a string freeze from this point on". FreeBSD's first build after the freeze is `BETA1`, and its `releng/` branch is created when the first `RC` is ready.

## Numbering pre-releases so they sort

Ten betas are not unusual. The eleventh exposes a trap: compared as strings, `beta10` sorts before `beta2`. The recipe release agent carries the rule in capitals: "do NOT string-sort, `beta10` < `beta2` lexically."

```bash
$ printf '%s\n' 1.0.0-beta2 1.0.0-beta10 | sort
1.0.0-beta10
1.0.0-beta2

$ printf '%s\n' 1.0.0-beta2 1.0.0-beta10 | sort -V
1.0.0-beta2
1.0.0-beta10

$ git tag --list '1.0.0-beta*' --sort=v:refname
```

Tools differ in what they do with the name. Semantic Versioning compares pre-release identifiers separated by dots, and compares numeric identifiers as numbers, so `1.0.0-beta.10` sorts after `1.0.0-beta.2`, while `beta10` is a single alphanumeric identifier and sorts as text. The safe choices are:

- In SemVer registries (npm, crates.io), write `1.0.0-beta.10`, with the dot.
- In tools that parse the stability word and its number (Composer, drupal.org), `beta10` works, but scripts that sort tags must still use version sort.
- Never pick "the latest beta" with a plain `sort` or `max()` over strings.

Other projects design the scheme so that it sorts itself. systemd writes release candidates with a tilde (`256~rc1`) so that "RCs sort lower", following the UAPI.10 version format. LLVM never releases `X.0.0`: the release branch bumps the version to `X.1.0git`, and `X.1.0` is the first release of major X. GCC does the same with `N.1`: `N.0.0` is the experimental trunk and `N.0.1` the pre-release.

## Several maintained lines, one day

A distribution with sites in production cannot ask every site to move to the newest major the day it ships. So several lines live at once, and when a shared dependency moves (a Drupal core release, a security advisory in a contrib module), every line moves on the same day.

Two days from the distribution's history:

- **2018-11-01**: 8.x-4.27 and 8.x-5.3, then 8.x-6.1 the next day. 2018 had 32 release nodes, with three lines maintained at once.
- **2026-11-27**: 11.0.5, 10.1.5 and 9.2.4, on the same day. Each got its own release commit and its own Back to DEV.

Each line has a stated purpose, and the notes say it. When a line is closed to new work, its notes say where the work goes:

```markdown
No additions in this release, All new features will go into the **10.0.x** branch
```

When a line exists only to carry old sites forward, the notes say who it is for. The 9.2.0 release, under "Who is this release for?", with the product name replaced:

```markdown
<Distribution> 9.2.0 is for upgrading existing 9.1.x (Drupal ~10.6) sites to
Drupal ~11.4. It is not for starting new projects: start a new project on the
latest ~11.0.0.
```

Webship's patch packages make the line structure part of the repository. webship/patches uses one supported branch and tags `11.0.N`, where only the last segment increments. webship/drupal-patches keeps one branch per Drupal core MAJOR.MINOR (11.4.x and 12.0.x), with SemVer inside the minor (`11.4.0`, `11.4.1`), and sets the "Latest" GitHub release explicitly on the newest 11.4.x tag, because the 12.0.x tags would otherwise sort above it (Chapter 8, The Release).

The world does the same. Laravel shipped 12.x and 13.x on the same day, 2026-12-08 (v12.76.0 and v13.46.0). Umbraco released 17 LTS (17.8.3) and 18 (18.3.3) on Tuesday 2026-12-08. Python keeps five branches in bugfix or security status, each with a named release manager. Kubernetes "maintains release branches for the most recent three minor releases", 1.37, 1.36 and 1.35 as of December 2026. GCC ships point releases on several active branches (GCC 16.2 on 2026-08-07, GCC 13.5 on 2026-09-11).

## Workspace 1.0.0: a ladder in a day

The Workspace and all its packages are versioned together. Their 1.0.0 ladder ran 1.0.0-alpha1, beta1, beta2, rc1 and 1.0.0, all on 2026-11-09. The GitHub releases show the hours (UTC):

| Release | Published |
|---|---|
| 1.0.0-beta2 (pre-release) | 02:26 |
| 1.0.0-rc1 (pre-release) | 04:16 |
| 1.0.0 | 05:31 |

Then came 71 releases in 28 days, from v1.0.0-beta2 on 2026-11-09 to v1.0.68 on 2026-12-06. By week:

| Week starting | Releases |
|---|---|
| 2026-11-09 | 18 |
| 2026-11-16 | 14 |
| 2026-11-23 | 25 |
| 2026-11-30 | 14 |

The busiest day was 2026-11-28, with eight. webship-js moved at a similar pace: 2.0.7 to 2.0.20 in 17 days (2026-11-12 to 2026-11-28). Its own 2.0.0 ladder took 17 days in March 2026: 2.0.0-alpha1 on 03-08, beta1 on 03-12, rc1 on 03-23 and 2.0.0 on 03-25.

A ladder in a day and a distribution's eight-month ladder are not in conflict. The rungs exist to protect users from an unfinished product. A new product with few installs, covered by unit and browser suites, can climb quickly and fix forward the same afternoon. A distribution with sites in production gives each rung weeks, because each rung is what those sites test against. The burst also had a purpose of its own: it covered the 1.0.0 ladder and the ten testing rounds of Chapter 11 (Testing Every Part). The index entries of 1.0.16, 1.0.17 and 1.0.18 say so in their own words: "fixes from the first testing rounds of the plugin lifecycle and the pages", "fixes from the rounds on the platform plugins and the AI items", "fixes from the round on tests, lint and CI".

The burst also showed its cost. The 1.0.0 round pushed every version commit before any package was published and left the regenerated lock files uncommitted, and every plugin's CI stayed red until 1.0.2. Speed is safe only when the order is right.

## Topological order

A family of packages that depend on each other must be released from the roots up. "Releasing out of order publishes packages that cannot be installed": the dependant's metadata names a version the registry does not have yet.

The orders I follow:

- **Drupal recipe trains**: tag-only roots, then leaf recipes, then mid-tier recipes, then the starter, then the profile, then the project template.
- **The API line**: the module, then the site templates, then the installer profile, then the project template.
- **The Workspace**: the types (`workspace-plugin-api`), the bases (`workspace-hosting`, `workspace-forge`, `workspace-container`), the providers and other plugins, and the core last.

Between two steps there is always a wait for the registry (Chapter 8): packages.drupal.org can be an hour behind a tag, and npm a minute or two.

The order can be computed instead of remembered. `tsort` reads "A before B" pairs and prints an order that respects them all:

```bash
$ cat order.txt
shopdemo-api     shopdemo-base
shopdemo-base    shopdemo-blog
shopdemo-base    shopdemo-shop
shopdemo-blog    shopdemo-starter
shopdemo-shop    shopdemo-starter
shopdemo-starter shopdemo-profile
shopdemo-profile shopdemo-project

$ tsort order.txt
shopdemo-api
shopdemo-base
shopdemo-blog
shopdemo-shop
shopdemo-starter
shopdemo-profile
shopdemo-project
```

Two items on the same level (here `shopdemo-blog` and `shopdemo-shop`) may go in either order, but both must be out before the starter.

Others write the order into the calendar. The Eclipse Simultaneous Release ships the Eclipse IDE quarterly, named `YYYY-MM`, and its projects build at **offsets**: +0 for the Eclipse Platform, +1 for GEF, and so on to +4 for the EPP packaging. "Each project is required to conform to the published release schedule." Laravel's manual release workflow tags the framework and "37 component repos" in one run. npm's own CLI uses release-please across its workspace packages, each with its own release and tag (`libnpmpack-v8.0.6`).

## Trains: the date is fixed, the scope is not

A release train leaves on a date. A change that is ready rides it; a change that is not waits for the next one. Nobody argues on release day about whether one more fix should go in, because the next train is close. Rust's book describes the model: "every six weeks, a release 'leaves the station', but still has to take a journey through the beta channel before it arrives as a stable release."

### The Webship weekly train

Since 2026-12-07 the owner's rule is: "webship-js and the Workspace core release once a week; packs/plugins when ready." The first weekly releases came on 2026-12-11 (Workspace core 1.0.69) and 2026-12-12 (webship-js 2.0.21). Their drafts were prepared on 2026-12-08 without tagging anything:

- **Workspace core 1.0.69**: four pull requests merged into `1.0.x` since v1.0.68.
- **webship-js 2.0.21**: 29 commits merged into `2.0.x` since 2.0.20, all of them loading another step pack in the pack check.

The drafts carry their own instruction: "Re-check both lists on release day: any PR merged after 2026-12-08 must be added." A train's notes are a snapshot of the branch on the day it leaves, not of the day the notes were written.

Why weekly for the cores and "when ready" for the rest? The cores are what every pack and plugin builds on. A fixed day lets pack and plugin authors plan, and it keeps each core release small enough to read. A pack or a plugin depends on its platform's own releases (a new version of the CMS, a renamed field) and on its own install proof, so it leaves when that proof is done. Listing pull requests (a new platform added to the catalogue) keep merging during the week and ride the next core train; they do not each get a release of their own.

### The world's trains

As of December 2026:

| Project | Train | Note |
|---|---|---|
| Chrome | 2 weeks | since September 2026 (Chrome 153 on 8 September) |
| Firefox | about 14 days | read from the published calendar |
| Rust | 6 weeks | release on Thursday |
| Kubernetes | about 3 a year | last three minors maintained |
| Eclipse IDE | quarterly | `YYYY-MM`, projects at offsets |
| curl | 8 weeks | Wednesdays |

| Project | Majors or minors | Patch rhythm |
|---|---|---|
| Drupal core | minors in June and December | first Wednesday; security third |
| WordPress | three majors in 2026 | 1 to 3 minors between |
| Node.js (from 27) | one major a year | Alpha October, Current April |
| Laravel | major yearly (about Q1) | minor and patch as often as weekly |
| Strapi | weekly minors | 5.56 to 5.65, 30 Sep to 2 Dec 2026 |
| Go | February and August | minors roughly monthly |

A few of these deserve their own words.

**Chrome.** "Starting September 2026, Chrome will move to a two-week release cycle, from the current four-week cycle." The reason given is the train's own argument: "While releases will be more frequent, their smaller scope minimizes disruption and simplifies post-release debugging." A Beta for each version ships three weeks before stable, and "Extended Stable will continue with its existing eight-week cycle" for those who cannot move every two weeks.

**Firefox.** The calendar page states no cadence in words, but its dates are 14 days apart: 163 on 12 January 2027, 164 on 26 January, 165 on 9 February. A public "what train is it now" page answers the question every user asks.

**Node.js.** From Node 27 the even/odd scheme is gone. A new line branches once a year in October and gets Alpha releases for six months; the first semver-major release comes in April; the line becomes LTS in October and stays in Active LTS for 30 months, 36 in total. The reasons are given plainly: "Odd-numbered releases see minimal adoption", and "Managing security releases across four or five active release lines has become difficult to sustain."

**Drupal core.** Minors about every six months, in June and December; patch releases monthly in the first-Wednesday window; security windows on the third Wednesday. The calendar is public more than a year ahead: 12.0.0 and 11.5.0 were scheduled for the week of 7 December 2026, and on the morning of 2026-12-09 the newest core versions were still 12.0.0-rc1 and 11.5.0-rc1.

**WordPress.** "While 2025 saw just two releases, the goal is to return to 3 major releases in 2026": 7.0 on 9 April, 7.1 on 19 August, and 7.2, released on 8 December 2026. "New features are frozen a month before a release."

**Laravel and Strapi** are the closest to Webship's weekly core. Laravel's minor and patch releases "may be released as often as every week" and "should never contain breaking changes"; the major comes once a year. Strapi shipped weekly minors, 5.56 to 5.65, between 30 September and 2 December 2026.

**Kubernetes** shows the other end: about three minor releases a year, a volunteer release team per cycle, and freezes (enhancements, code, docs) with a firm rule: "Adding the in-progress release milestone to pull requests after the Code Freeze is strictly prohibited."

## Choosing a rhythm

The rhythm follows the reader, not the team's taste:

- **A product others build on** (a core, a runtime, a framework): a fixed train. Downstream teams plan around dates. Weekly for a young product, six weeks to six months for a mature one.
- **A product with sites or devices in production**: a ladder for each new major, with rungs long enough to test against, and several lines with stated purposes and end dates.
- **A family of packages**: a topological order, written down, with a registry check between steps.
- **Leaves of the tree** (packs, plugins, themes): "when ready", each with its own proof.
- **Security**: outside the train, always (Chapter 24, Security Releases).

Whatever the choice, publish it. The projects in the tables above publish their rhythm as a policy page, a schedule or a calendar before the work starts.

Chapter 30 gives the release train across runtime and framework versions as a method, step by step.

## Chapter Summary

- The ladder is `-dev` node, alphas, betas, release candidates, stable. Real counts vary with what is moving: 8.x-4 had 13 alphas, 17 betas and 1 rc; 10.0 had 2, 2 and 3; 11.0 had 3, 2 and 1.
- Each rung says what it promises, in the note and in the release type.
- `beta10` sorts before `beta2` as text. Use version sort, or dotted SemVer identifiers (`beta.10`).
- Several maintained lines are released on the same day when a shared dependency moves (2018-11-01; 2026-11-27), each with a stated purpose.
- The Workspace climbed its 1.0.0 ladder in a day and then made 71 releases in 28 days; a distribution with sites in production takes months. Both are right for their readers.
- Release from the roots up: recipes to project template, types to core. `tsort` can compute the order.
- Since 2026-12-07 the cores ride a weekly train; packs and plugins leave when ready. The world's trains run from Chrome's two weeks to Kubernetes' three a year.

## Further reading

- Rust: how Rust is made, the train model. https://doc.rust-lang.org/book/appendix-07-nightly-rust.html
- Rust Forge: the release process. https://forge.rust-lang.org/release/process.html
- Chrome: the move to a two-week release cycle. https://developer.chrome.com/blog/chrome-two-week-release
- Chromium: the release cycle. https://chromium.googlesource.com/chromium/src/+/main/docs/process/release_cycle.md
- Firefox: what train is it now, and the calendar. https://whattrainisitnow.com/calendar
- Kubernetes: the release cycle. https://www.kubernetes.io/releases/release/
- Kubernetes: releases and supported versions. https://kubernetes.io/releases/
- Node.js: evolving the release schedule. https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule
- Node.js: the Release working group. https://github.com/nodejs/Release
- Drupal: core release process overview. https://www.drupal.org/about/core/policies/core-release-cycles/release-process-overview
- Drupal: core release schedule. https://www.drupal.org/about/core/policies/core-release-cycles/schedule
- WordPress: proposal for the 2026 major release schedule. https://make.wordpress.org/project/2025/12/18/proposal-2026-major-release-schedule/
- WordPress: roadmap. https://wordpress.org/about/roadmap/
- WordPress: how the release cycle works. https://make.wordpress.org/core/handbook/about/how-the-release-cycle-works/
- Eclipse: Simultaneous Release overview. https://github.com/eclipse-simrel/.github/blob/main/wiki/SimRel/Overview.md
- Laravel: release notes and support policy. https://laravel.com/docs/13.x/releases
- Strapi: v5.65.0 release. https://github.com/strapi/strapi/releases/tag/v5.65.0
- Go: the release cycle. https://go.dev/wiki/Go-Release-Cycle
- Python: status of Python versions. https://devguide.python.org/versions/
- systemd: release checklist. https://systemd.io/RELEASE/
- LLVM: how to release LLVM. https://llvm.org/docs/HowToReleaseLLVM.html
- GCC: releases. https://gcc.gnu.org/releases.html
- FreeBSD: release engineering. https://docs.freebsd.org/en/articles/freebsd-releng/
- npm CLI: release-please configuration. https://github.com/npm/cli/blob/latest/release-please-config.json
- Semantic Versioning 2.0.0. https://semver.org/
- Webship Workspace releases. https://github.com/webship/workspace/releases
- webship-js releases. https://github.com/webship/webship-js/releases
