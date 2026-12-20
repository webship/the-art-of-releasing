# Chapter 20: UI Libraries, Developer Tools and Applications

---

Languages and CMSs release slowly and formally. The tools in this chapter release fast: a CSS library ships four patches in five weeks, a browser ships a milestone every two weeks, an app store update goes out with 500 characters of text. Speed changes the writing. Some projects answer with a generator that turns commit subjects into notes, some with a hand-kept changelog, some with a blog post for people and nothing else.

This chapter covers UI libraries, JavaScript frameworks, build and test tools, platform tools, editors and forges, and end-user applications, then the app-store rules, then the generators with a short configuration for each. My own work sits close to several of them: webship-js is built on Playwright and Cucumber-js, and Webship Workspace runs projects on DDEV by default and on Docker Compose, Lando, Docksal, Podman and Kubernetes through its plugins. Facts were read on 2026-12-09; 2026 dates are marked.

---

## Three families of release writing

Every release note in this chapter belongs to one of three families:

1. **Curated changelogs**, written by hand in the Keep a Changelog shape (Added, Changed, Deprecated, Removed, Fixed, Security): UIkit, Tailwind CSS, Cucumber-js, Behat, PHPUnit, Composer, Jest, Bulma.
2. **Generated notes**, built from commit types or pull request labels: Angular, Vite, ESLint, Svelte, webpack, Vitest and npm from Conventional Commits or changesets; Bootstrap, Selenium and Docker Compose from GitHub's generated notes and `.github/release.yml`.
3. **Editorial posts** for people, not parsers: the Bootstrap and jQuery blogs, the DDEV blog, VS Code "Updates", Playwright's release-notes page, and the release pages of Firefox, Chrome, Slack, Figma, Notion and Discord.

The best projects run two of them at once: a curated or generated changelog for the record and a written post for the highlights. React, Vue, Angular, Vite, ESLint, DDEV, jQuery, Prettier and Bootstrap do this. My own practice has the same two layers: the GitHub release (or the drupal.org release node) for the record, and a page on webship.co for people (see Chapter 6, Writing the Release Notes).

## UI libraries

**UIkit.** A hand-written changelog with Added, Changed, Deprecated, Removed and Fixed, each line an imperative sentence that starts with the verb of its section. The same text goes to the website and to each GitHub release. Releases are frequent: 3.25.29 on 2 November, 3.25.30 and 3.25.31 on 9 and 10 November, 3.25.32 on 7 December 2026.

```markdown
## 3.25.32 (December 7, 2026)

### Fixed

- Fix Parallax component dropping the background position and Cover
  component leaving a gap if the cover size rounded below the element size
```

Commits are Conventional (`chore(release): v3.25.32`), and each release goes through a release branch and pull request. The notes name no contributors and link no issues, and the repository has no `SECURITY.md`. Clean for users. Nothing ties an entry back to its source.

**Bootstrap.** Two layers. GitHub releases are generated from labelled pull requests through `.github/release.yml`, with categories such as Breaking Changes, Highlights, Features, Bug fixes and CSS, and a `skip-changelog` label to drop noise. A blog post accompanies each release. The Bootstrap 6 Alpha 2 post (2026-11-23) ends with "Community appreciation": "A big welcome to the 26 people who made their first contribution to Bootstrap in Alpha 2," followed by all 26 handles. Commits read `Area: Summary (#PR)`.

**Tailwind CSS.** Keep a Changelog and SemVer, declared at the top of `CHANGELOG.md`, with an Unreleased section. Entries describe the symptom and give an example in parentheses ("e.g. with `NAPI_RS_FORCE_WASI=error` or in WebContainers"). Credit is by pull request link only.

**Foundation.** Long editorial notes by the maintainer, in a personal tone, with requirements and migration notes. The 6.9 note explains why work was deferred to the next major. An honest scope note is worth keeping.

**Bulma.** `CHANGELOG.md` with New Features and Bug Fixes, each line `#issue: summary`. No names.

## JavaScript frameworks

**React.** A curated `CHANGELOG.md` grouped by package and theme, with the authors and pull requests on every line, and blog posts for large releases. The versioning policy is explicit: stable releases "follow semantic versioning (semver) principles", and "if your app has no warnings on the latest release, it will be compatible with the next major release." Channels: Latest, Canary, Experimental. The repository moved to github.com/react/react. Commits read `[Fiber] Fix stale context below a Suspense fallback or hidden Activity (#38547)`.

**Vue.** `CHANGELOG.md` generated from Angular-style commits; the GitHub release points to it. "Vue does not have a fixed release cycle." Minors come every three to six months, and TypeScript definition changes may land in minors, a documented SemVer edge case.

**Angular.** Notes fully generated from commits, grouped by package scope. The commit convention is the origin of Conventional Commits:

```text
<type>(<scope>): <short summary>
  type:    build|ci|docs|feat|fix|perf|refactor|test
  summary: present tense, not capitalized, no period at the end
```

The body is mandatory except for docs, at least 20 characters. "A major release every 12 months", "4-6 minor releases for each major release", and a patch "almost every week"; "Until Angular v22, Angular had a 6-month major release cycle." Twelve months active support, twelve months LTS.

**Svelte.** Changesets: each pull request adds a Markdown file; a bot assembles the notes. Summaries start with the Conventional Commit type (`fix: preserve enclosing DOM boundaries when hydrating async components`). A monthly "What's new in Svelte" post gives the human summary.

**jQuery.** A blog post per release, then a generated changelog grouped by module. The release tool refuses to run without the blog post:

```javascript
if ( !blogURL || !blogURL.startsWith( "https://blog.jquery.com/" ) ) {
  throw new Error( "A valid BLOG_URL must be set in the environment" );
}
```

The post is a hard gate of the release. The 4.1.0 and 3.8.0 post (2026-11-17) ends with a Thanks section naming everyone who sent patches, reported bugs or tested.

## Build tools and component workshops

**Vite.** Generated from Conventional Commits into Features, Bug Fixes, Performance Improvements and Miscellaneous Chores, each line `**scope:** summary (#PR) (sha)`. "Vite does not have a fixed release cycle"; patches "usually every week"; majors "generally align with Node.js EOL schedule". No names in the notes.

**webpack.** Changesets with a custom generator; lines end "(by @author in #PR)", grouped Major, Minor and Patch Changes.

**Storybook.** The most grateful line format in this survey, and the most concrete one:

```text
- Core: Cut the dev server's freeze after a file edit from 39 s to 2.2 s
  in large projects - #37997, thanks @kasperpeulen!
```

The line names the area, quantifies the benefit, links the pull request and thanks the author. Breaking changes go to `MIGRATION.md`.

## Test tools

**Playwright.** Two layers: GitHub releases list fixes by pull request; the docs page is the real release note, with themed sections and code samples, then "Breaking Changes", "Announcements" and "Browser Versions" (for 1.65: Chromium 158.0.8127.18, Firefox 159.0, WebKit 27.2). Commits are Conventional with scopes (`feat(aria): render relative links in AI snapshots (#44564)`). webship-js is built on Playwright and Cucumber-js, so these two release pages describe changes that reach every webship-js user.

**Cucumber-js.** Keep a Changelog and SemVer, entries linked to pull requests. The release process is shared by every Cucumber repository in one `RELEASING.md`: add to `CHANGELOG.md` under Unreleased, "Only people with permission to push to `release/*` branches can make releases", and "Wait until the `release-*` workflows in GitHub Actions have passed."

**Cypress.** The GitHub release is one line pointing to the docs changelog, which is dated ("Released Dec 8, 2026") and grouped (Performance, Bugfixes, Misc, Dependency Updates, Features), each entry ending "Fixes #issue."

**Jest.** A curated `CHANGELOG.md` with `## main` as the Unreleased section, each line prefixed by the package in brackets. GitHub's generated "New Contributors" block is added to the release. A good hybrid.

**Vitest.** Generated by changelogithub, with every line naming its authors, including co-authors read from `Co-authored-by` trailers. One 5.1.2 line reads "by @jszumski and **Claude Opus 5.5**": an AI co-author credited in a release note because the tool reads trailers. Release commits must be `chore: release v$VERSION`, or the publish job does not run.

**Selenium.** GitHub-generated notes plus links to per-language changelogs. The release states its own provenance: `<!-- Release notes generated using configuration in .github/release.yml at selenium-4.54.0 -->`. The configuration excludes a dependency label and the project's CI bot.

**PHPUnit.** Keep a Changelog sections with the issue number first, and a footer: "Learn how to install or update PHPUnit 13.5 in the documentation." It uses "Soft-deprecate" as a distinct term and publishes a supported-versions page.

**Behat.** Keep a Changelog and SemVer, with GitHub-style credit ("by @acoulton in #1911"). The distribution I have released since 2016 ran its acceptance suite on Behat for nine years; in 2025 to 2026 the suite moved to webship-js (Playwright and Cucumber-js) with every feature file copied verbatim.

## Code quality and package managers

**ESLint.** "All ESLint projects follow Conventional Commits for our commit messages. (Note: we don't support the optional scope in messages.)" Subjects are at most 72 characters; issues go in the body as `Fixes #1234` or `Refs #1234`. Notes are generated into Features, Bug Fixes, Documentation and Chores, with the author's name on each line, and a blog post adds a written Highlights section. A rotating Release Manager runs each release.

**Prettier.** Every pull request adds a file under `changelog_unreleased/<language>/<PR>.md` from a template whose heading is `#### Title (#XXXX by @user)` and which asks for input and output code. The author writes the note; the release collects them.

**npm CLI.** release-please across a monorepo; each workspace package gets its own release and tag. Every generated line ends with the author.

**Composer.** A hand-written changelog, one bullet per change starting with the verb, and a `Security:` prefix carrying both identifiers:

```text
* Security: Fixed arbitrary code execution when running Composer in a
  directory whose composer.json and vendor directory were prepared by
  an attacker, a bypass of the CVE-2024-24821 fix (GHSA-374h-4mh9-7rpm)
```

## Platform tools

**Git.** Notes in `Documentation/RelNotes/<version>.adoc`, written by the maintainer through the cycle, under three fixed headings: "UI, Workflows & Features", "Performance, Internal Implementation, Development Support etc.", "Fixes since v2.51". Entries are full sentences that describe behaviour: "A new command "git last-modified" has been added to show the closest ancestor commit that touched each path." The commit rules are the oldest in this book: an `area: ` prefix, about 50 characters, imperative mood ("make xyzzy do frotz"), a body that "explains the problem the change tries to solve" and "justifies the way the change solves the problem". Credit lives in trailers: `Signed-off-by:` (mandatory), `Reported-by:`, `Acked-by:`, `Reviewed-by:`, `Tested-by:`, `Co-authored-by:`, `Helped-by:`, `Mentored-by:`, `Suggested-by:`.

**Docker.** Docker Desktop keeps one docs page, newest first, with Updates and Bug fixes per platform ("Fixed pinned Docker Desktop shortcuts being left behind in the taskbar after an uninstall."). Docker Compose uses GitHub-generated notes with "by @user" on each line.

**Kubernetes.** The most formal open-source release-note system in this chapter. Every pull request must answer "Does this PR introduce a user-facing change?" with a release-note block or `NONE`; otherwise a bot adds `do-not-merge/release-note-label-needed`. "Write your release notes in the past tense", keep them "relevant to the end user", and mark "action required" for upgrade steps. The release team compiles the changelog and the searchable relnotes.k8s.io. Three releases a year, with enhancements and code freezes. Every line credits pull request, author and SIG:

```text
- Kubernetes is now built with Go 1.26.11. (#144357, @jeremyrickard)
  [SIG Release]
```

**Terraform.** Changelog fragments in `.changes/`, rendered under upper-case headings. Even a quiet release says exactly what changed: "This patch release contains dependency bumps ([#39564]) and upgrades the version of Go used to build the Terraform binary to Go 1.26.11 ([#39540])."

**DDEV.** A GitHub release with fixed parts (per-OS Installation, Highlights, security sections, then the generated What's Changed) and a blog post per release. Commits are Conventional with the issue in the subject: `fix(gui): stop memory growth in the tray, Logs tab and status, fixes #9275 (#9304)`. The blog thanks named contributors and the sponsors who fund two maintainers. Releases are built with GoReleaser Pro in GitHub Actions. DDEV is the default runtime of Webship Workspace; Docker Compose, Lando, Docksal, Podman and Kubernetes come through plugins.

## Editors and forges

**VS Code.** A monthly Updates page per minor, opening with a one-line theme, then Release highlights, feature sections, Deprecated features and settings, and "Thank you" with two lists: contributions to the code and "Contributions to our issue tracking". Issue triagers are thanked as contributors.

**JetBrains IDEs.** Calendar versions (`YYYY.MINOR`, 2026.3), about three feature releases a year with an Early Access Program before each, a "What's New" marketing page, full notes as YouTrack lists, and a public table of fixed security issues per product and version. No names in the notes.

**GitHub.** The GitHub Changelog posts one short entry per change, typed (Release, Improvement, Retired, Announcement), with sentence-case titles: "Dependabot alerts now pause on inactive repositories". REST API versions are date-named, and "API versions are supported for 24 months after a newer API version is released."

**GitLab.** A monthly release on the third Thursday: "GitLab has been releasing every month for the last 172 months straight!" Each release post features a community award, formerly the MVP and now the Notable Contributor, chosen through public nomination issues. Commits feed the changelog through a `Changelog:` trailer (see the generators below).

## Applications

**Chrome.** As of December 2026, "Chrome ships a new milestone (major version) to the stable channel every two weeks", with weekly refreshes; the older cycle was four weeks. Each update is a blog post that opens with the build numbers and the staged rollout ("will roll out over the coming days/weeks"). The security list is the gold standard for credit, with the bounty paid:

```text
[$10,000][570347667] Critical CVE-2026-141751: Use after free in Writing
Assistance. Reported by Team Allied (...) on 2026-10-06
```

Reward, bug ID, severity, CVE, class of bug, reporter, date. "Access to bug details and links may be kept restricted until a majority of users are updated with a fix."

**Firefox.** One page per version with New, Fixed, Changed, Enterprise, Developer, Web Platform and **Community Contributions**, which for 162.0 (2026-12-08) names the 21 people who made their first code change ("brand new volunteers!"). Entries are written in user words: "Right-clicking on text on macOS now selects the word or link under the pointer, matching other macOS apps." Security fixes go to separate advisories.

**Slack.** Desktop notes per version, mostly playful: "We tuned up the engine and gave the interiors a thorough clean." Security releases switch to plain words: "This release includes security improvements. Updating is recommended." The playful line tells users nothing. Copy the plain security line.

**Figma.** A filterable feed: date, headline, product tags, a type label, one benefit-first sentence with concrete limits ("You can now attach MP4 videos up to 50 MB to chats in the Figma agent."), RSS.

**Notion.** A "What's New" page with date, sometimes a version, a headline, media and bullets.

**Zoom.** One long support article per app, a block per release date with build numbers per platform, features and resolved issues. The 30 November 2026 block records a retraction: two new policies were pulled and "will return in an upcoming release". Few projects say what was withdrawn. Zoom does.

**Discord.** "Patch Notes" posts about monthly, grouped by area (Chat, Server Administration, Audio/Video, Accessibility). Bug reporters are invited to a megathread but not credited by name.

**Spotify.** The counter-example. A support reply on the community forum: "we really don't post or share release notes anymore since features are rolled out and changed/improved often." A user answered: "Surely as paying customers we have a right to know what software is being installed on our devices." Feature flags and staged rollouts make per-version notes harder. That is a reason to describe the rollouts, not to say nothing.

## App-store What's New norms

Mobile and desktop stores set the length and the tone:

- **Apple** asks for "What's New in This Version", "Limited to 4000 characters", required for every version after the first and localisable. Its guidance: "If you added a feature or fixed a bug based on feedback, use What's New to let users know that you've listened to them. List new features, content, or functionality in order of importance."
- **Google Play** allows "up to 500 Unicode characters per language", between language tags such as `<en-US>...</en-US>`, and forbids promotion: "Do not use release notes for promotional purposes or to solicit user actions."

The common failure has its own site. Michael Tsai's post on "Bad Release Notes", tagline "Bug fixes and performance improvements", collects years of complaints: "Over 45 updates today and none of them indicate what changes were made." The sentence is true of every release, so it says nothing. It hides security fixes users should hurry to install. It wastes the one place users read. The cure is in this chapter: name the thing fixed in user words (Firefox, Figma), give numbers for performance (Storybook), and say security plainly (Slack's security line, Chrome's CVE lines). A generic before and after. Before:

```text
<en-US>
Bug fixes and performance improvements.
</en-US>
```

After, within 500 characters:

```text
<en-US>
Fixed: the cart total now updates when you remove the last item.
Faster: product pages open in about half the time on older phones.
Security: this update fixes a sign-in issue. Updating is recommended.
</en-US>
```

Chapter 21, Operating Systems, Mobile and Browsers, follows the platform side of these stores.

## The generators, with a short configuration each

A generator turns commit subjects, pull request labels or fragment files into notes. It is as good as its input and its configuration, no better. Each example below uses generic names and the commit types this book recommends (`fix feat ci docs perf refactor test task revert`; see Chapter 16, Commit Messages).

**Drupal's one-liner.** The simplest generator is git itself. Drupal's commit-format page gives it as "the most basic option", grouping commits by type and ordering them by issue:

```bash
git log --pretty=format:%s 1.4.0..1.5.0 | sort
```

**semantic-release.** "Fully automated release" from commit messages: it reads commits since the last tag, computes the bump (`fix` a patch, `feat` a minor, a `BREAKING CHANGE:` footer a major), writes notes, tags and publishes, with npm provenance support. No release if no relevant commits. A minimal `.releaserc.json`:

```json
{
  "branches": ["main"],
  "plugins": [
    "@semantic-release/commit-analyzer",
    "@semantic-release/release-notes-generator",
    "@semantic-release/changelog",
    "@semantic-release/npm",
    "@semantic-release/github"
  ]
}
```

It suits a library where every merge may be released. It removes the human from the release decision. That is why I do not use it for the Webship cores: each release there waits for my explicit go.

**release-please.** Keeps a standing **Release PR** "kept up-to-date as additional work is merged"; merging it updates the changelog and manifest, tags and creates the GitHub release. It "assumes you are using Conventional Commit messages", and `chore` and `build` are "not a releasable unit". A `release-please-config.json` that also knows the `task` type:

```json
{
  "packages": {
    ".": { "release-type": "node" }
  },
  "changelog-sections": [
    { "type": "feat", "section": "Added" },
    { "type": "fix", "section": "Fixed" },
    { "type": "perf", "section": "Changed" },
    { "type": "task", "section": "Tasks", "hidden": true }
  ]
}
```

The release PR is close to my plan issue and release pull request: a reviewable place where the next release is visible before the tag.

**Changesets.** Contributors declare intent in a Markdown file with front matter; a bot opens a "Version Packages" pull request that bumps versions and writes the changelogs. Built for monorepos. Its strength: the changelog line is written by a human at pull request time. A changeset and its configuration:

```markdown
---
"@acme/shopdemo-cart": minor
"@acme/shopdemo-ui": patch
---

feat: #42 Keep the cart total in step when the last item is removed
```

```json
{
  "changelog": ["@changesets/changelog-github", { "repo": "acme/shopdemo" }],
  "commit": false,
  "access": "public",
  "baseBranch": "main"
}
```

**GitHub generated notes and `.github/release.yml`.** GitHub generates "a list of merged pull requests", "a list of contributors to the release", and "a link to a full changelog", plus a New Contributors block in practice. The configuration chooses categories by label and excludes bots and noise:

```yaml
changelog:
  exclude:
    labels:
      - skip-changelog
    authors:
      - dependabot
  categories:
    - title: Breaking Changes
      labels: [breaking]
    - title: Added
      labels: [feat]
    - title: Fixed
      labels: [fix]
    - title: Other Changes
      labels: ["*"]
```

Bootstrap and Selenium configure theirs; Selenium also writes a comment saying which configuration produced the notes. Do the same, and keep the New Contributors block.

**GitLab changelog trailers.** A git trailer on the commit names the category: `added`, `fixed`, `changed`, `deprecated`, `removed`, `security`, `performance`, `other`, which are Keep a Changelog's six plus two. The notes are generated through the API or `glab changelog generate`, configured in `.gitlab/changelog_config.yml`. For a multi-commit merge request, put the trailer on the first commit so squashing keeps it:

```text
fix: #42 Keep the cart total in step when the last item is removed

Changelog: fixed
By: jane.doe
```

```yaml
date_format: "%Y-%m-%d"
categories:
  added: Added
  fixed: Fixed
  changed: Changed
  security: Security
```

**Which to choose.** The generators differ in where the human writes: in the commit subject (semantic-release, release-please, the Drupal one-liner), in the pull request label (GitHub), in a trailer (GitLab), or in a fragment file (Changesets, Prettier, Terraform, Kubernetes). When the commit subject is written as a release-note line from the start (the same summary as the issue title, with a type and the issue number), every one of them works. When it is not, none of them can repair it.

## Comparison

Where Webship sits among the tools in this chapter.

| Project | Notes source | Sections | Credit in notes |
|---|---|---|---|
| UIkit | Hand-written | Keep a Changelog | None |
| Bootstrap | Generated + blog | Label categories | "by @user", first-timers |
| Tailwind CSS | Hand-written | Keep a Changelog | PR links |
| React | Curated | By package | Names per line |
| Angular | Generated | By scope | None |
| jQuery | Generated + blog gate | By module | Thanks section |
| Storybook | Generated | `Area: Summary` | "thanks @user!" |
| Playwright | Docs page + GitHub | Themed + browsers | None |
| Cucumber-js | Hand-written | Keep a Changelog | None |
| Jest | Curated + generated | Features/Fixes/Chore | New contributors |
| Vitest | changelogithub | Emoji by scope | Authors and co-authors |
| ESLint | Generated + blog | Features/Fixes/Docs | Author per line |
| Composer | Hand-written | Flat, `Security:` | None |
| Git | Maintainer's RelNotes | Three fixed headings | Trailers in commits |
| Kubernetes | PR note blocks | By kind and SIG | Author and SIG |
| DDEV | GitHub + blog | Installation, Highlights | Names, sponsors |
| VS Code | Monthly page | Highlights, Thank you | Code and triage |
| GitLab | Release post + trailers | Keep a Changelog-like | Notable Contributor |
| Chrome | Releases blog | CVE lines | Reporter and bounty |
| Firefox | Page per version | New/Fixed/Changed | First-timers named |
| Spotify | None | None | None |
| Webship cores | Hand-written | Upgrading, Added/Changed/Fixed | Issue and PR numbers |

My notes are curated, two-layered and upgrade-first. Kubernetes, Storybook and Firefox credit people more fully than I do on GitHub today.

## Patterns worth copying

1. **Two layers, always.** A changelog for the record and a post for people. jQuery makes the post a gate.
2. **One summary in three places.** The issue title, the commit subject and the release-note line say the same thing, with a type. Then any generator works.
3. **Write for the user, with numbers.** Kubernetes' past tense, Storybook's "39 s to 2.2 s", Figma's "up to 50 MB".
4. **Make breaking changes impossible to miss.** Kubernetes' "action required", Bootstrap's Breaking Changes category, Playwright's "Breaking Changes", Storybook's `MIGRATION.md`.
5. **Say "nothing user-visible" precisely.** Terraform's dependency-bump note, never "bug fixes and performance improvements".
6. **Thank people by name.** Storybook, Bootstrap's first-timers, Firefox's Community Contributions, VS Code's triagers, GitLab's Notable Contributor; co-authors from trailers (Vitest).
7. **Treat security as its own line, with IDs and credit.** Composer's `Security:` prefix, Chrome's CVE lines, Slack's plain sentence.
8. **Let the author write the note at pull request time.** Changesets, Prettier, Terraform, Kubernetes.
9. **Configure the generator; do not accept its defaults.** Bootstrap's and Selenium's `release.yml`, npm's changelog sections.
10. **Say what was withdrawn.** Zoom's retraction line.

## Four more families: game engines, databases, cloud CLIs and stores

The families above are the ones most web developers meet. Four more release software to millions of people, and each adds one habit worth taking.

### Game engines

Godot, Unreal Engine, Bevy and O3DE ship about two feature releases a year, or three to four for Bevy. Only Unity offers an LTS: "Released once a year" and "Supported for two years". Godot says the opposite plainly, "we do not provide long-term support (LTS) releases", and prints a support table with one level per row, such as "Receives fixes for security and platform support issues only."

Three notes are worth copying. Godot opens each GitHub release with the kind of release in one sentence: "**Godot 4.7.2** is a maintenance release addressing stability and usability issues, and fixing all sorts of bugs." Unity puts "Known Issues" above the changes, so the reader who decides whether to upgrade reads the risks first. Bevy writes the note inside the pull request: each fragment in `_release-content/` carries `authors:` and `pull_requests:`, so credit is exact before release day, and the post opens with it: "Thanks to 227 contributors, 817 pull requests, community reviewers, and our generous donors".

O3DE shows the cost of a calendar name. Its releases are named `YY.MM`, and "26.10.0" was "released on Nov 20, 2026". A name that carries a date is a promise about the date; when it slips, the note should say so.

### Databases

Database users plan upgrades years ahead, so the support statement is the note's first job.

| Project | Long support | First line of a patch note |
|---|---|---|
| MySQL | LTS: 5 years premier, 3 extended | the track, LTS or Innovation, in words |
| MariaDB | a yearly LTS, binaries for 3 years | Preview, RC or Stable |
| DuckDB | every other version is LTS, one year | the kind of release |
| Redis | per line | "Update urgency: `SECURITY`: There are security fixes in the release." |
| Valkey | per line | "Upgrade urgency SECURITY: This release includes security fixes we recommend you apply as soon as possible." |
| SQL Server | 5 years mainstream | a separate security-only (GDR) lane |

Two of them changed a promise in 2026 and show how to do it. MySQL moved to calendar versions after 9.7, and "A calendar version does not determine whether a release is an Innovation or LTS release." So every note must name the track. MariaDB shortened community binaries from 5 to 3 years and printed it as a dated footnote: "For releases up to MariaDB 11.4, the binaries are released for 5 years". DuckDB publishes its dates ahead, marks them tentative, and prints each extension as an exception: "the support for DuckDB 1.4 was extended until November 17, 2026".

### Cloud CLIs

Cloud CLIs release often, from about weekly (gcloud, the GitHub CLI) to nearly daily (AWS CLI v2). At that pace the reader cannot read every note, so the note has to sort itself:

- AWS CLI types every line: `api-change`, `bugfix`, `enhancement`.
- Azure CLI says which months can break users: "Breaking change releases occur during the second and fourth quarters of each year." Every other month is a safe upgrade.
- gcloud puts "Breaking Changes" first, every time.
- OpenTofu opens each branch changelog with its end date: "The v1.13.x release series is supported until **August 1 2027**." Security fixes go to every supported line on the same day.
- The GitHub CLI puts a short section a person wrote above the generated list: "Users are advised to update `gh` to version `v2.108.0` as soon as possible."

### Stores and channels

The store norms earlier in this chapter set limits on length. Their review rules matter as much. Apple's guideline 2.3.12: "Simple bug fixes, security updates, and performance improvements may rely on a generic description, but more significant changes must be listed in the notes." Google Play warns that some reviews take "up to 7 days or longer in exceptional cases". Flathub keeps the note in the package itself, `<release version="1.0.1" date="2024-01-18">`. Its rule is plain: "Release dates must not be in the future and versions must be properly ordered." Snapcraft names its ladder in the channel, `<track>/<risk>/<branch>`, with "four risk-levels: stable, candidate, beta and edge". F-Droid rebuilds the app from source and publishes the developer's signed APK only after "a proper match".

### What the four families add

1. Put the end-of-support date in the Plan issue and in the first line of the branch changelog (OpenTofu, DuckDB).
2. Open the note with the kind of release and how fast to act (Godot, Redis, Valkey). Known issues next (Unity), breaking changes before the list (gcloud).
3. Write the note and the credit inside the change (Bevy).
4. Pass the green gate on every rung of the ladder: Preview, RC, Stable (MariaDB); edge, beta, candidate, stable (Snapcraft).
5. Give every rebuild a new number. MySQL's fourth "Update" digit (`9.7.4.1`) and Unity's `f1` suffix exist so a build is never delivered twice under one name.
6. Keep security fixes in their own lane, on every supported line, on the same day (SQL Server, OpenTofu, Valkey).
7. When a promise changes, say it in the note, with the date (MariaDB, MySQL).
8. Add a line per store to the release checklist: the "What's New" rule, the review time, the channel to promote.

## Chapter Summary

- Three families of release writing exist side by side: curated changelogs, generated notes, editorial posts. The best projects run two layers.
- UI libraries range from anonymous, clean changelogs (UIkit, Tailwind) to generated notes with community appreciation (Bootstrap).
- Test and build tools show the most concrete lines (Storybook) and the most automated credit (Vitest's co-authors, GitHub's New Contributors).
- Kubernetes requires a release note on every user-visible pull request; Git defines the credit trailers the rest of the world reuses.
- Applications run from Firefox's first-contributor list and Chrome's bounty lines to Spotify's silence; app stores allow 4,000 (Apple) or 500 (Google Play) characters, and "bug fixes and performance improvements" wastes them.
- semantic-release, release-please, Changesets, GitHub's `release.yml` and GitLab's `Changelog:` trailers all work when the commit subject is already a release-note line.
- Game engines, databases, cloud CLIs and stores add eight habits: the end date in line 1, the kind of release and its urgency first, notes written in the change, a gate on every rung, a new number for every rebuild, a security-only lane, changed promises stated with a date, and a checklist line per store.

## Further reading

- UIkit releases. https://github.com/uikit/uikit/releases
- UIkit changelog. https://getuikit.com/changelog
- Bootstrap release.yml. https://github.com/twbs/bootstrap/blob/main/.github/release.yml
- Bootstrap v5.3.9 release. https://github.com/twbs/bootstrap/releases/tag/v5.3.9
- Bootstrap 6 Alpha 2 post. https://blog.getbootstrap.com/2026/11/23/bootstrap-6-alpha-2/
- Tailwind CSS changelog. https://github.com/tailwindlabs/tailwindcss/blob/main/CHANGELOG.md
- Foundation 6.9.0 release. https://github.com/foundation/yeti/releases/tag/v6.9.0
- Bulma 1.0.4 release. https://github.com/jgthms/bulma/releases/tag/1.0.4
- React versioning policy. https://react.dev/community/versioning-policy
- React v19.3.1 release. https://github.com/react/react/releases/tag/v19.3.1
- Vue release policy. https://vuejs.org/about/releases
- Angular releases. https://angular.dev/reference/releases
- Angular commit message guidelines. https://github.com/angular/angular/blob/main/contributing-docs/commit-message-guidelines.md
- Svelte changeset config. https://github.com/sveltejs/svelte/blob/main/.changeset/config.json
- jQuery release-it config. https://github.com/jquery/jquery/blob/main/.release-it.cjs
- jQuery 4.1.0 and 3.8.0 post. https://blog.jquery.com/2026/11/17/jquery-4-1-0-and-3-8-0-released-passing-the-torch/
- Vite releases policy. https://vite.dev/releases
- webpack v5.113.0 release. https://github.com/webpack/webpack/releases/tag/v5.113.0
- Storybook v11.0.3 release. https://github.com/storybookjs/storybook/releases/tag/v11.0.3
- Playwright release notes. https://playwright.dev/docs/release-notes
- Cucumber RELEASING.md. https://github.com/cucumber/.github/blob/main/RELEASING.md
- Cucumber-js v13.3.0 release. https://github.com/cucumber/cucumber-js/releases/tag/v13.3.0
- Cypress changelog. https://docs.cypress.io/app/references/changelog
- Jest v30.5.2 release. https://github.com/jestjs/jest/releases/tag/v30.5.2
- Vitest v5.1.2 release. https://github.com/vitest-dev/vitest/releases/tag/v5.1.2
- Vitest publish workflow. https://github.com/vitest-dev/vitest/blob/main/.github/workflows/publish.yml
- Selenium release.yml. https://github.com/SeleniumHQ/selenium/blob/trunk/.github/release.yml
- PHPUnit 13.5.2 release. https://github.com/sebastianbergmann/phpunit/releases/tag/13.5.2
- PHPUnit supported versions. https://phpunit.de/supported-versions.html
- Behat v4.1.1 release. https://github.com/Behat/Behat/releases/tag/v4.1.1
- ESLint pull requests and commits. https://eslint.org/docs/latest/contribute/pull-requests
- ESLint release management. https://github.com/eslint/eslint/blob/main/docs/src/maintain/manage-releases.md
- Prettier changelog template. https://github.com/prettier/prettier/blob/main/changelog_unreleased/TEMPLATE.md
- npm CLI release-please config. https://github.com/npm/cli/blob/latest/release-please-config.json
- Composer 2.11.3 release. https://github.com/composer/composer/releases/tag/2.11.3
- Git release notes. https://github.com/git/git/blob/master/Documentation/RelNotes/2.52.0.adoc
- Git SubmittingPatches: commit rules and trailers. https://git-scm.com/docs/SubmittingPatches
- git interpret-trailers. https://git-scm.com/docs/git-interpret-trailers
- Docker Desktop release notes. https://docs.docker.com/desktop/release-notes/
- Docker Compose v5.8.1 release. https://github.com/docker/compose/releases/tag/v5.8.1
- Kubernetes release notes guide. https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md
- Kubernetes release cycle. https://kubernetes.io/releases/release/
- Kubernetes CHANGELOG 1.37. https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.37.md
- Kubernetes release notes search. https://relnotes.k8s.io/
- Terraform changelog fragments. https://github.com/hashicorp/terraform/tree/main/.changes
- Terraform v1.17.3 release. https://github.com/hashicorp/terraform/releases/tag/v1.17.3
- DDEV v1.25.6 release. https://github.com/ddev/ddev/releases/tag/v1.25.6
- DDEV v1.25.6 blog post. https://ddev.com/blog/release-v1-25-6/
- DDEV release management. https://github.com/ddev/ddev/blob/main/docs/content/developers/release-management.md
- VS Code updates v1.149. https://code.visualstudio.com/updates/v1_149
- IntelliJ IDEA What's New. https://www.jetbrains.com/idea/whatsnew/
- JetBrains fixed security issues. https://www.jetbrains.com/privacy-security/issues-fixed/
- GitHub Changelog. https://blog.github.com/changelog/
- GitHub REST API versions. https://docs.github.com/en/rest/about-the-rest-api/api-versions
- GitLab monthly releases. https://handbook.gitlab.com/handbook/engineering/releases/monthly-releases/
- GitLab Notable Contributor process. https://handbook.gitlab.com/handbook/marketing/developer-relations/engineering/notable-contributor-process/
- Chrome release cycle. https://chromium.googlesource.com/chromium/src/+/main/docs/process/release_cycle.md
- Chrome stable update, December 2026. https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop.html
- Firefox 162.0 release notes. https://www.firefox.com/en-US/firefox/162.0/releasenotes/
- Mozilla security advisories. https://www.mozilla.org/en-US/security/advisories/
- Slack desktop release notes. https://slack.com/release-notes/windows
- Figma release notes. https://www.figma.com/release-notes/
- Notion releases. https://www.notion.com/releases
- Zoom Workplace release notes. https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0061222
- Discord Patch Notes, November 2026. https://discord.com/blog/discord-patch-notes-november-9-2026
- Spotify community thread on release notes. https://community.spotify.com/forum/en/discussion/comment/3001451#Comment_3001451
- Apple, platform version information. https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information
- Apple, product page guidance. https://developer.apple.com/app-store/product-page/
- Google Play release notes. https://support.google.com/googleplay/android-developer/answer/9859348
- Bad Release Notes. https://mjtsai.com/blog/2019/03/12/bad-release-notes/
- Keep a Changelog 1.1.0. https://keepachangelog.com/en/1.1.0/
- Semantic Versioning 2.0.0. https://semver.org/
- Conventional Commits 1.0.0. https://www.conventionalcommits.org/en/v1.0.0/
- Drupal commit message format. https://www.drupal.org/node/3586390
- semantic-release. https://semantic-release.gitbook.io/semantic-release
- release-please. https://github.com/googleapis/release-please
- Changesets. https://changesets.dev/guide/getting-started
- GitHub automatically generated release notes. https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes
- GitLab changelogs. https://docs.gitlab.com/user/project/changelogs/
- Co-authored-by on GitHub. https://docs.github.com/en/pull-requests/how-tos/commit-changes/creating-a-commit-with-multiple-authors
- Godot release policy. https://docs.godotengine.org/en/stable/about/release_policy.html
- Godot releases on GitHub. https://github.com/godotengine/godot/releases
- Unity 6 support. https://unity.com/releases/unity-6/support
- Bevy release content fragments. https://github.com/bevyengine/bevy/tree/main/_release-content
- O3DE release notes. https://docs.o3de.org/docs/release-notes/
- MariaDB maintenance policy. https://mariadb.org/about/#maintenance-policy
- DuckDB release calendar. https://duckdb.org/release_calendar
- Valkey releases. https://github.com/valkey-io/valkey/releases
- SQL Server servicing models. https://learn.microsoft.com/en-us/troubleshoot/sql/releases/servicing-models-sql-server
- AWS CLI v2 changelog. https://github.com/aws/aws-cli/blob/v2/CHANGELOG.rst
- Azure CLI support lifecycle. https://learn.microsoft.com/en-us/cli/azure/azure-cli-support-lifecycle
- OpenTofu 1.13 changelog. https://github.com/opentofu/opentofu/blob/v1.13/CHANGELOG.md
- GitHub CLI releases. https://github.com/cli/cli/releases
- Apple App Review Guidelines. https://developer.apple.com/app-store/review/guidelines/
- Flathub MetaInfo guidelines. https://docs.flathub.org/docs/for-app-authors/metainfo-guidelines
- Snapcraft channels and tracks. https://snapcraft.io/docs/explanation/how-snaps-work/channels-and-tracks/
- F-Droid reproducible builds. https://f-droid.org/docs/Reproducible_Builds/
- MySQL: release model, calendar versions. https://dev.mysql.com/doc/refman/26.10/en/mysql-releases.html
- Google Play: review times. https://support.google.com/googleplay/android-developer/answer/9859751
