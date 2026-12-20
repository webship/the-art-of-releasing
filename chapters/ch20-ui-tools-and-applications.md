# Chapter 20: UI Libraries, Developer Tools and Applications

---

A phone shows a list of app updates waiting overnight. One by one, the notes read the same: "Bug fixes and performance improvements." One of those updates closes a sign-in hole that attackers already use. Nothing in the list says which one. The user taps "Update all" next week, or never.

The tools and applications in this chapter release fast. A CSS library ships several patches in a month, a browser ships a milestone every two weeks, an app store update goes out with 500 characters of text. Speed changes the writing. Some projects answer with a generator that turns commit subjects into notes, some with a hand-kept changelog, some with a blog post for people and nothing else. This chapter sorts what they do into patterns, then shows the generators with a short configuration for each.

---

## Three families of release writing

Every release note in this chapter belongs to one of three families.

**Curated changelogs** are written by hand, usually in the Keep a Changelog shape (Added, Changed, Deprecated, Removed, Fixed, Security). UIkit, Tailwind CSS, Cucumber-js, Behat, PHPUnit, Composer and Jest keep one.

**Generated notes** are built from commit types, pull request labels or fragment files. Angular, Vite, ESLint, Svelte, webpack, Vitest and npm generate from Conventional Commits or changesets. Bootstrap, Selenium and Docker Compose use GitHub's generated notes.

**Editorial posts** are written for people, not parsers: the Bootstrap and jQuery blogs, VS Code "Updates", Playwright's release-notes page, and the release pages of Firefox, Chrome, Figma and Discord.

## Run two layers, and make the post a gate

The best projects run two families at once: a changelog for the record and a written post for the highlights. React, Vue, Angular, Vite, ESLint, DDEV, Prettier and Bootstrap all do this (Chapter 6 shows the same two layers).

jQuery goes one step further. Its release tool refuses to run without the blog post:

```javascript
if ( !blogURL || !blogURL.startsWith( "https://blog.jquery.com/" ) ) {
  throw new Error( "A valid BLOG_URL must be set in the environment" );
}
```

The post is a hard gate of the release, not a task for later. A gate like this costs three lines and ends the "we will write the post next week" habit.

## Write the line for the user, with numbers

A good release-note line says what the user will notice. The best ones add a number.

Storybook's lines name the area, quantify the benefit, link the pull request and thank the author:

```text
- Core: Cut the dev server's freeze after a file edit from 39 s to 2.2 s
  in large projects - #37997, thanks @kasperpeulen!
```

Figma states the limit in the sentence: "You can now attach MP4 videos up to 50 MB to chats in the Figma agent." Firefox writes in the user's words: "Right-clicking on text on macOS now selects the word or link under the pointer, matching other macOS apps." Git's maintainer writes full sentences that describe behaviour: "A new command "git last-modified" has been added to show the closest ancestor commit that touched each path."

Even a quiet release can be exact. Terraform: "This patch release contains dependency bumps ([#39564]) and upgrades the version of Go used to build the Terraform binary to Go 1.26.11 ([#39540])." That is what "nothing user-visible" should look like.

## Let the author write the note at pull request time

The person who made the change knows what it does. Several tools make that person write the note before the merge.

**Kubernetes** has the most formal system. Every pull request must answer "Does this PR introduce a user-facing change?" with a release-note block or `NONE`. Without one, a bot adds `do-not-merge/release-note-label-needed`. The guide says "Write your release notes in the past tense", keep them "relevant to the end user", and mark "action required" for upgrade steps. Every line credits the pull request, the author and the special interest group:

```text
- Kubernetes is now built with Go 1.26.11. (#144357, @jeremyrickard)
  [SIG Release]
```

**Prettier** asks each pull request to add a file under `changelog_unreleased/<language>/` from a template whose heading is `#### Title (#XXXX by @user)` and which asks for input and output code. **Terraform** keeps fragments in `.changes/`. **Bevy**, a game engine, writes each fragment with `authors:` and `pull_requests:` fields, so credit is exact before release day. **Changesets** does the same for JavaScript monorepos (see the generators below).

## Make breaking changes impossible to miss

The reader who upgrades looks first for what will break. These projects put it where nobody can miss it.

Kubernetes marks upgrade steps "action required". Bootstrap has a Breaking Changes category in its generated notes. Playwright's release page has a "Breaking Changes" section, and Storybook moves breaking changes into a separate `MIGRATION.md`. The gcloud CLI puts "Breaking Changes" first, every time. Unity puts "Known Issues" above the list of changes, so the reader who decides reads the risks first.

Azure CLI goes further and fixes when breaking changes may come at all: "Breaking change releases occur during the second and fourth quarters of each year." Every other month is a safe upgrade, and users can plan around it.

## Open with the kind of release and how fast to act

When releases come weekly or daily, nobody reads every note. The first line has to tell the reader whether to read on.

Godot opens each GitHub release with one sentence: "**Godot 4.7.2** is a maintenance release addressing stability and usability issues, and fixing all sorts of bugs." Redis opens with "Update urgency: `SECURITY`: There are security fixes in the release." Valkey: "Upgrade urgency SECURITY: This release includes security fixes we recommend you apply as soon as possible." The GitHub CLI puts a short line written by a person above its generated list: "Users are advised to update `gh` to version `v2.108.0` as soon as possible."

Slack shows the contrast in one app. Most of its desktop notes are playful: "We tuned up the engine and gave the interiors a thorough clean." That line tells users nothing. Its security releases switch to plain words: "This release includes security improvements. Updating is recommended." Copy the plain line.

AWS CLI, which releases almost daily, types every line instead: `api-change`, `bugfix`, `enhancement`. The reader filters by type.

## Give security its own line, with identifiers

A security fix hidden in a list of fixes will not be installed in time. Give it its own line, with every identifier a scanner or an auditor will look for.

Composer prefixes the line and carries both identifiers:

```text
* Security: Fixed arbitrary code execution when running Composer in a
  directory whose composer.json and vendor directory were prepared by
  an attacker, a bypass of the CVE-2024-24821 fix (GHSA-374h-4mh9-7rpm)
```

Chrome's security list is the most complete form of credit in this chapter. Each line gives the reward, the bug ID, the severity, the CVE, the class of bug, the reporter and the date:

```text
[$10,000][570347667] Critical CVE-2026-141751: Use after free in Writing
Assistance. Reported by Team Allied (...) on 2026-10-06
```

Chrome also says why some details wait: "Access to bug details and links may be kept restricted until a majority of users are updated with a fix." Chapter 24 covers security releases in full.

## Thank people by name

Fast tools still find room for people. Bootstrap's blog post for 6 Alpha 2 ended with "Community appreciation", welcoming the people who made their first contribution. Firefox's notes have a **Community Contributions** section that names first-time contributors ("brand new volunteers!"). VS Code's monthly page thanks two groups: contributors to the code, and "Contributions to our issue tracking". Issue triagers count as contributors. GitLab picks a Notable Contributor for each monthly release through public nomination issues. jQuery's posts end with a Thanks section for everyone who sent patches, reported bugs or tested.

Git defines the trailers much of the world reuses: `Signed-off-by:` (mandatory in Git itself), `Reported-by:`, `Acked-by:`, `Reviewed-by:`, `Tested-by:`, `Co-authored-by:`, `Helped-by:`, `Mentored-by:`, `Suggested-by:`.

Trailers have a side effect worth knowing. Vitest's generator reads `Co-authored-by` trailers, and one release line read "by @jszumski and **Claude Opus 5.5**": an AI co-author credited in a release note because the tool reads trailers. Decide in advance what the generator should show.

## State the support window first

Some users plan upgrades years ahead. For them the support statement is the note's first job.

| Project | Long support | First line of a patch note |
|---|---|---|
| MySQL | LTS: 5 years premier, 3 extended | the track, LTS or Innovation, in words |
| MariaDB | a yearly LTS, binaries for 3 years | Preview, RC or Stable |
| DuckDB | every other version is LTS, one year | the kind of release |
| SQL Server | 5 years mainstream | a separate security-only (GDR) lane |
| Unity | LTS "Released once a year", "Supported for two years" | Known Issues, above the changes |

OpenTofu opens each branch changelog with its end date: "The v1.13.x release series is supported until **August 1 2027**." Godot says the opposite just as plainly: "we do not provide long-term support (LTS) releases", and prints a support table with one level per row.

When a promise changes, say so in the note, with the date. MySQL moved to calendar versions after 9.7, and "A calendar version does not determine whether a release is an Innovation or LTS release," so every note must name the track. MariaDB shortened community binaries from five years to three and printed a dated footnote: "For releases up to MariaDB 11.4, the binaries are released for 5 years". DuckDB marks future dates tentative and prints each extension: "the support for DuckDB 1.4 was extended until November 17, 2026".

A name that carries a date is also a promise. O3DE names releases `YY.MM`, and "26.10.0" was "released on Nov 20, 2026". When a dated name slips, the note should say so.

## Say what was withdrawn, and say something

Zoom's release article records a retraction: two new policies were pulled and "will return in an upcoming release". Few projects say what was withdrawn. Users who saw the feature announced deserve that line.

Spotify is the counter-example. A support reply on its forum: "we really don't post or share release notes anymore since features are rolled out and changed/improved often." A user answered: "Surely as paying customers we have a right to know what software is being installed on our devices." Feature flags and staged rollouts make per-version notes harder. That is a reason to describe the rollouts, not to say nothing.

## Write for the stores

Mobile and desktop stores set the length and the tone.

**Apple** asks for "What's New in This Version", "Limited to 4000 characters", required for every version after the first. Its guidance: "If you added a feature or fixed a bug based on feedback, use What's New to let users know that you've listened to them. List new features, content, or functionality in order of importance." Review guideline 2.3.12 adds: "Simple bug fixes, security updates, and performance improvements may rely on a generic description, but more significant changes must be listed in the notes."

**Google Play** allows "up to 500 Unicode characters per language" between language tags such as `<en-US>...</en-US>`, and forbids promotion: "Do not use release notes for promotional purposes or to solicit user actions." Some reviews take "up to 7 days or longer in exceptional cases", so the store date is not the tag date.

The common failure has its own collection. Michael Tsai's post "Bad Release Notes" gathers years of complaints: "Over 45 updates today and none of them indicate what changes were made." "Bug fixes and performance improvements" is true of every release, so it says nothing, and it hides the security fix users should hurry to install. Before:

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

Other channels keep the note in the package. Flathub stores it as `<release version="1.0.1" date="2024-01-18">`, with a plain rule: "Release dates must not be in the future and versions must be properly ordered." Snapcraft names its ladder in the channel, with "four risk-levels: stable, candidate, beta and edge". Add a line per store to the release checklist: its note rule, its review time, and the channel to promote. Chapter 21 follows the platform side of these stores.

## The generators, with a short configuration each

A generator turns commit subjects, pull request labels or fragment files into notes. It is as good as its input and its configuration, no better. Each example uses generic names and the commit types this book recommends (Chapter 16).

**The git one-liner.** The simplest generator is git itself. Drupal's commit-format page gives it as "the most basic option":

```bash
git log --pretty=format:%s 1.4.0..1.5.0 | sort
```

**semantic-release.** A "Fully automated release" from commit messages. It reads commits since the last tag, computes the bump (`fix` a patch, `feat` a minor, a `BREAKING CHANGE:` footer a major), writes notes, tags and publishes. A minimal `.releaserc.json`:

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

It suits a library where every merge may be released. It also removes the human from the release decision, so a team that wants an explicit go before each tag should choose another tool.

**release-please.** Keeps a standing **Release PR**, "kept up-to-date as additional work is merged". Merging it updates the changelog, tags and creates the GitHub release. It "assumes you are using Conventional Commit messages". A configuration that also knows the `task` type:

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

The release PR is close to the Plan issue and release pull request of Chapter 5: a place to review the next release before the tag.

**Changesets.** Contributors declare intent in a Markdown file with front matter. A bot opens a "Version Packages" pull request that bumps versions and writes the changelogs. Its strength is that a human writes the line at pull request time:

```markdown
---
"@acme/shopdemo-cart": minor
"@acme/shopdemo-ui": patch
---

feat: #42 Keep the cart total in step when the last item is removed
```

**GitHub generated notes.** GitHub generates "a list of merged pull requests", "a list of contributors to the release", and "a link to a full changelog". A `.github/release.yml` chooses categories by label and drops noise:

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

Selenium also writes a comment into each release saying which configuration produced the notes. Do the same, and keep the New Contributors block.

**GitLab changelog trailers.** A trailer on the commit names the category: `added`, `fixed`, `changed`, `deprecated`, `removed`, `security`, `performance`, `other`. The notes are generated through the API or `glab changelog generate`. For a multi-commit merge request, put the trailer on the first commit so squashing keeps it:

```text
fix: #42 Keep the cart total in step when the last item is removed

Changelog: fixed
By: jane.doe
```

**Which to choose.** The generators differ only in where the human writes: in the commit subject (semantic-release, release-please, the git one-liner), in a label (GitHub), in a trailer (GitLab), or in a fragment file (Changesets, Prettier, Terraform, Kubernetes). When the commit subject is written as a release-note line from the start, every one of them works. When it is not, none of them can repair it.

## The tools at a glance

| Project | Notes source | Sections | Credit in notes |
|---|---|---|---|
| UIkit | Hand-written | Keep a Changelog | None |
| Bootstrap | Generated + blog | Label categories | "by @user", first-timers |
| React | Curated | By package | Names per line |
| Angular | Generated | By scope | None |
| jQuery | Generated + blog gate | By module | Thanks section |
| Storybook | Generated | `Area: Summary` | "thanks @user!" |
| Playwright | Docs page + GitHub | Themed + browsers | None |
| Vitest | changelogithub | Emoji by scope | Authors and co-authors |
| ESLint | Generated + blog | Features/Fixes/Docs | Author per line |
| Composer | Hand-written | Flat, `Security:` | None |
| Git | Maintainer's RelNotes | Three fixed headings | Trailers in commits |
| Kubernetes | PR note blocks | By kind and SIG | Author and SIG |
| VS Code | Monthly page | Highlights, Thank you | Code and triage |
| Chrome | Releases blog | CVE lines | Reporter and bounty |
| Firefox | Page per version | New/Fixed/Changed | First-timers named |
| Spotify | None | None | None |

## What to take away

- Run two layers, a changelog for the record and a post for people, and make the post part of the release.
- Write each line for the user, with a number where there is one; never "bug fixes and performance improvements".
- Open with the kind of release and how fast to act, and give security its own line with its identifiers.
- Have the author write the note at pull request time; every generator works when the commit subject is already a release-note line.
- State the support window first, and say plainly when a promise changes or a feature is withdrawn.

## Further reading

- Kubernetes release notes guide. https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md
- Git SubmittingPatches: commit rules and trailers. https://git-scm.com/docs/SubmittingPatches
- Bad Release Notes. https://mjtsai.com/blog/2019/03/12/bad-release-notes/
- Google Play release notes. https://support.google.com/googleplay/android-developer/answer/9859348
- release-please. https://github.com/googleapis/release-please
- GitHub automatically generated release notes. https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes
