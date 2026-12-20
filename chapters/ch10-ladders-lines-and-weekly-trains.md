# Chapter 10: Ladders, Lines and Weekly Trains

ShopDemo 3.0.0-beta1 is out, and a shop owner installs it on the live site on Friday. On Monday the update to beta2 fails, because betas have no update path yet. The note never said so. In the same week a security fix lands in a shared library, and the team has to ship it on 2.x and 3.x at once. Then someone asks whether one more fix can go into this week's release or must wait.

Chapters 7 to 9 follow one release from gate to Back to DEV. This chapter looks at releases in the plural. Three shapes recur. The **ladder**: a `-dev` release, then alphas, betas and release candidates, then stable, each rung saying what it promises. The **lines**: several maintained versions of one product, released together when a shared dependency moves. The **train**: a release on a fixed date, with whatever is ready.

---

## The ladder

A new major climbs the same ladder:

1. A **`X.Y.x-dev` release**, opened the day the branch starts.
2. **Alphas**: the shape is still moving. Install paths work; update paths may not.
3. **Betas**: the features are in. What changes now is fixed, not added.
4. **Release candidates**: nothing changes unless it must.
5. **`X.Y.0`**, then patch releases on the line.

The dev release comes first so people can follow the line from its first day.

The number of rungs depends on how much is moving, not on a rule. A large Drupal distribution's 8.x-4 line had 13 alphas, 17 betas and one release candidate before 8.x-4.0 on 2017-03-21, because the shape kept moving. Its 11.0 line had three alphas, two betas and one release candidate before 11.0.0 on 2026-09-08.

### Say what each rung promises

A pre-release that does not say what it is will end up in production somewhere. Put the promise at the top of the note:

```markdown
Before:
## ShopDemo 3.0.0-beta1
- Many improvements.

After:
## ShopDemo 3.0.0-beta1
For testing only. Do not use on production sites.
No update path from 2.x yet. It comes with 3.0.0-rc1.
```

Projects write the rungs down as policy. Drupal core says that for a minor, "alpha, beta and RC each last about two weeks, with alpha1 about six weeks before release"; for a major, beta "lasts two months once all beta blockers are done, and RC lasts one month". WordPress names the rule of each rung: Beta means "No more commits for new enhancements or feature requests", and the Release Candidate brings "a string freeze from this point on". FreeBSD's first build after the freeze is `BETA1`, and its `releng/` branch is created when the first `RC` is ready.

## Number pre-releases so they sort

Ten betas are not unusual. The tenth exposes a trap: compared as strings, `beta10` sorts before `beta2`. Never string-sort tags.

```bash
$ printf '%s\n' 1.0.0-beta2 1.0.0-beta10 | sort
1.0.0-beta10
1.0.0-beta2

$ printf '%s\n' 1.0.0-beta2 1.0.0-beta10 | sort -V
1.0.0-beta2
1.0.0-beta10

$ git tag --list '1.0.0-beta*' --sort=v:refname
```

Semantic Versioning compares pre-release identifiers separated by dots, and compares numeric identifiers as numbers. So `1.0.0-beta.10` sorts after `1.0.0-beta.2`, while `beta10` is a single identifier and sorts as text.

In SemVer registries (npm, crates.io), write `1.0.0-beta.10`, with the dot. Tools that parse the stability word and its number (Composer, drupal.org) accept `beta10`, but scripts that sort tags must still use version sort. Never pick "the latest beta" with a plain `sort` or `max()` over strings.

Some projects design the scheme so it sorts itself. systemd writes release candidates with a tilde (`256~rc1`) so that "RCs sort lower". LLVM never releases `X.0.0`: the release branch bumps the version to `X.1.0git`, and `X.1.0` is the first release of major X. GCC does the same with `N.1`.

## Several lines, one day

A product with sites in production cannot ask every site to move to the newest major the day it ships. So several lines live at once. When a shared dependency moves (a core release, a security advisory), every line moves the same day. On 2026-11-27 a large Drupal distribution released 11.0.5, 10.1.5 and 9.2.4, each with its own release commit and its own Back to DEV.

Give each line a stated purpose, and say it in the notes. When a line is closed to new work, the note says where the work goes. When a line exists only to carry old sites forward, the note says who it is for:

```markdown
ShopDemo 2.9.0 is for upgrading existing 2.8.x sites to the new platform
version. It is not for starting new projects: start a new project on 3.x.
```

A repository can carry the line structure too: one branch per line (`11.0.x`, `12.0.x`), tags where only the last segment increments, and the "Latest" release set by hand, because the forge's own sorting would otherwise choose it (Chapter 8, The Release).

The world does the same. Laravel shipped 12.x and 13.x on the same day, 2026-12-08 (v12.76.0 and v13.46.0). Python keeps several branches in bugfix or security status, each with a named release manager. Kubernetes "maintains release branches for the most recent three minor releases".

## Fast ladders and slow ladders

A ladder can take a day or eight months. The Webship Workspace climbed from 1.0.0-alpha1 to 1.0.0 on one day, 2026-11-09. The distribution's 11.0 line took eight months.

The two do not conflict. The rungs protect users from an unfinished product. A new product with few installs, covered by unit and browser suites, can climb fast and fix forward the same afternoon. A product with sites in production gives each rung weeks, because those sites test against each rung.

Speed has one condition: the order must be right. A fast round that pushes every version commit before any package is published, and leaves the regenerated lock files uncommitted, leaves every dependant's CI red until the next release.

## Release from the roots up

A family of packages that depend on each other is released from the roots up. Out of order, you publish packages that cannot be installed: the dependant names a version the registry does not have yet.

Write the order down. For Drupal recipes it runs from tag-only roots, to leaf recipes, to mid-tier recipes, to the starter, the profile and the project template. For a plugin family it runs from the shared types, to the base packages, to the plugins, and the core last. Between two steps, wait for the registry (Chapter 8): a package index can be an hour behind a tag.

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

Others write the order into the calendar. The Eclipse Simultaneous Release ships the Eclipse IDE quarterly, named `YYYY-MM`, and its projects build at **offsets**: +0 for the Eclipse Platform, +1 for GEF, and so on to +4 for the EPP packaging. npm's own CLI uses release-please across its workspace packages, each with its own release and tag (`libnpmpack-v8.0.6`).

## Trains: the date is fixed, the scope is not

A release train leaves on a date. A change that is ready rides it. A change that is not waits for the next one. Nobody argues on release day about one more fix, because the next train is close. Rust's book describes the model: "every six weeks, a release 'leaves the station', but still has to take a journey through the beta channel before it arrives as a stable release."

Train notes show the branch on the day the train leaves, not the day the notes were written. If you draft the notes early, add a line to the draft: "Re-check the list on release day: add any pull request merged after the draft."

A product others build on suits a fixed train, because downstream authors plan around the date. Its leaves (plugins, packs, themes) depend on their own platforms and their own install proof, so they leave when that proof is done. The Webship tools follow that split: webship-js and the Workspace core release once a week, and packs and plugins when ready.

### The world's trains

| Project | Rhythm | Note |
|---|---|---|
| Chrome | 2 weeks | since September 2026 |
| Firefox | about 14 days | read from the published calendar |
| Rust | 6 weeks | release on Thursday |
| curl | 8 weeks | Wednesdays |
| Eclipse IDE | quarterly | `YYYY-MM`, projects at offsets |
| Drupal core | minors in June and December | patches first Wednesday, security third |
| Go | February and August | minors roughly monthly |
| Kubernetes | about 3 minors a year | last three minors maintained |
| Node.js (from 27) | one major a year | Alpha October, Current April |

A few need their own words.

**Chrome.** "Starting September 2026, Chrome will move to a two-week release cycle, from the current four-week cycle." The reason is the train's own argument: "While releases will be more frequent, their smaller scope minimizes disruption and simplifies post-release debugging." For those who cannot move every two weeks, "Extended Stable will continue with its existing eight-week cycle".

**Node.js.** From Node 27 the even and odd scheme is gone. A new line branches once a year in October and gets Alpha releases for six months; the first semver-major release comes in April; the line becomes LTS in October. The reasons are plain: "Odd-numbered releases see minimal adoption", and "Managing security releases across four or five active release lines has become difficult to sustain."

**WordPress.** The 2026 plan was to "return to 3 major releases in 2026", and "New features are frozen a month before a release."

**Laravel.** Minor and patch releases "may be released as often as every week" and "should never contain breaking changes"; the major comes once a year.

**Kubernetes** shows the other end: a volunteer release team per cycle, and freezes with a firm rule: "Adding the in-progress release milestone to pull requests after the Code Freeze is strictly prohibited."

## Choose a rhythm for the reader

The rhythm follows the reader, not the team's taste.

A product others build on (a core, a runtime, a framework) gets a fixed train. Weekly suits a young product; six weeks to six months suits a mature one.

A product with sites or devices in production gets a ladder for each new major, with rungs long enough to test against, and several lines with stated purposes and end dates.

A family of packages gets a written topological order, with a registry check between steps. The leaves of the tree leave "when ready", each with its own proof.

Security releases go outside the train, always (Chapter 24, Security Releases).

Whatever you choose, publish it. Every project in the table above publishes its rhythm as a policy page, a schedule or a calendar before the work starts. Chapter 30 gives the release train across runtime and framework versions as a method.

## What to take away

- The ladder is dev, alphas, betas, release candidates, stable; the number of rungs follows how much is moving.
- Each pre-release says at the top what it promises and what it does not.
- `beta10` sorts before `beta2` as text: use version sort, or dotted identifiers (`beta.10`).
- When a shared dependency moves, release every maintained line the same day, each with a stated purpose.
- Release a family of packages from the roots up; `tsort` can compute the order.
- A train fixes the date, not the scope; publish the rhythm before the work starts.

## Further reading

- Rust: how Rust is made, the train model. https://doc.rust-lang.org/book/appendix-07-nightly-rust.html
- Chrome: the move to a two-week release cycle. https://developer.chrome.com/blog/chrome-two-week-release
- Node.js: evolving the release schedule. https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule
- Drupal: core release process overview. https://www.drupal.org/about/core/policies/core-release-cycles/release-process-overview
- Kubernetes: the release cycle. https://www.kubernetes.io/releases/release/
- Semantic Versioning 2.0.0. https://semver.org/
