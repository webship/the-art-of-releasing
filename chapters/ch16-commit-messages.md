# Chapter 16: Commit Messages

---

A commit message is the only release document that travels with the code. Release notes live on a web page, issues in a tracker, and both can move, be migrated or disappear. The commit stays in every clone and on every mirror for as long as the history exists. When someone runs `git blame` on a line five years from now, the commit message is what they read.

This chapter starts with my own commit history: nine years of drupal.org's `Issue #N by A, B: Summary`, the bookkeeping commits I make on every release, and the switch to typed subjects in November 2025. Then come Conventional Commits, Drupal's adoption of it, git trailers, AI disclosure, thirteen other projects' rules, and tooling you can copy.

---

## My own history

The history of the large Drupal distribution I have released since 2016 has 3,725 commits and 304 tags. My own commits in it, by year:

| Year | Commits | Year | Commits |
|---|---|---|---|
| 2016 | 383 | 2022 | 99 |
| 2017 | 691 | 2023 | 193 |
| 2018 | 605 | 2024 | 156 |
| 2019 | 199 | 2025 | 228 |
| 2020 | 216 | 2026 | 126 |
| 2021 | 405 | | |

Two forms of subject line cover almost all of them.

### 2016 to 2025: `Issue #N by A, B: Summary`

For about fifteen years, Drupal core commits read like this (real commits from the 10.1.x branch of the GitHub mirror):

```text
Issue #3412422 by dww, catch, longwave, jwilson3, smustgrave: Use 'present' for
end year in COPYRIGHT.txt
Issue #3421371 by Spokje: Security update composer/composer (CVE-2023-43655)
```

The pattern is `Issue #[number] by [usernames]: [summary]`. It put the credit in the first line, so `git log --oneline` read like a roll of honour. I used the same form from my first commits on the distribution, and 3,253 of its subjects follow it. Two of mine:

```text
Issue #2932881: Added the [ Feature: Pre-check important administrator and
development pages. ] automated functional test to to make sure that all admin
and development tools are working.

Issue #3253354 by Alaa Jwiehan, RajabNatshah: Have more Automated Functional
Testing features focused on the Layout Builder
```

The first (2017-12-26) shows a habit of that time: new automated tests were commits of their own, and a subject could run to three lines, doubled "to" included. The second (2021-12-23) names the people who did the work in the subject.

The form had two weaknesses. It said who and what, but not what kind of change: a reader could not tell a fix from a feature from a dependency bump without reading the summary. And a long list of names pushed the summary off the edge of every terminal.

### The release bookkeeping commits

Every release I make adds two commits that no feature work produces. The release commit pins the sibling packages in `composer.json` from the development constraint (`X.Y.x-dev`) to the released one (`~X.Y.0`). The tag is made on that commit. Minutes later a "Back to DEV" commit returns the branch to the development constraints. Chapters 8 and 9 describe the mechanics. Here is the history.

The first "Back to DEV" commit is from 2017-08-20:

```text
Issue #2902802: Back to DEV
```

There have been 171 in all. By year:

| Year | Back to DEV | Year | Back to DEV |
|---|---|---|---|
| 2017 | 8 | 2022 | 15 |
| 2018 | 35 | 2023 | 14 |
| 2019 | 16 | 2024 | 13 |
| 2020 | 16 | 2025 | 22 |
| 2021 | 13 | 2026 | 19 |

The most recent pair, from 2026-11-27, with the product name replaced:

```text
b1cfbf6  07:21  task: #3642043 Release <Distribution> 10.1.5
751aa08  07:27  chore: #3642043 Back to DEV.
```

The release commit carries one trailer, `By: rajab natshah`. Each commit changes 22 lines in `composer.json`. The tag keeps the pinned state, and the branch returns to development six minutes later. Both commits name the Plan issue (#3642043), so one search finds the release and its undo.

Older pairs show the form settling: `Issue #3401791: Release <Distribution> 10.0.0-rc1`, then `feat: #3562611 Release <Distribution> 10.1.0` and `#3562611 Back to DEV`, still without a type.

### Since 2025-11-19: `type: #id Summary` with `By:`

On 2025-11-19 the distribution's history switched to typed subjects, the form Drupal core had adopted that month. The first one:

```text
chore: #3558191 Release <Distribution> 10.0.8
```

The template I follow since:

```text
{type}: #{issue-id} Short summary

By: <drupal.org username>
AI-Generated: Yes
```

The merge request title is the same string as the subject. Since the switch, the typed subjects in that history break down as 59 `chore`, 40 `feat`, 37 `task`, 21 `fix`, 2 `docs` and 1 `ci`.

I have to be honest about the first number. Drupal's list of types has no `chore`: `task` takes its place. My written rules say `task`, and my practice used `chore` 59 times, mostly for updates and "Back to DEV". In this book `task` is the standard, and `chore` is the common Conventional Commits alias you will meet elsewhere. If your project already uses `chore`, keep it consistent. If you are starting, use `task`.

### On GitHub: the same summary, with trailers

The Webship repositories on GitHub merge one pull request per issue, with a merge commit. The commit inside pull request #1100, the case study of Chapter 13, reads in full:

```text
Issue #1095: Start the generic web container again when its application stops
on its own

The web service rt_compose_generic_web writes for Docker Compose and Podman
gets restart: on-failure, the policy the project's own services have
(rt_service_restart, #959), through rt_web_restart, which a plugin can look
for. start.sh runs again, waits for the database, then starts the server,
as on Kubernetes. A stop of the project stays a stop; the PHP stack's web
container, the database and the mail catcher keep no policy. The unit tests
of runtime-services and runtimes.md.

AI-Generated: Yes (written with Claude Code.)
Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

The subject still uses the legacy `Issue #N:` form. The body says what changed and what did not, and two trailers record that AI took part. Under this book's rule the subject would be `fix: #1095 Start the generic web container again when its application stops on its own`. The body and the trailers would stay as they are.

## Conventional Commits 1.0.0

Conventional Commits is a small specification for the shape of a commit message. Its structure:

```text
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

The rules that matter most:

- "The type `feat` MUST be used when a commit adds a new feature."
- "The type `fix` MUST be used when a commit represents a bug fix."
- "A scope MAY be provided after a type", in parentheses: `fix(cart): ...`.
- A breaking change is marked with `!` after the type or scope, or with a `BREAKING CHANGE:` footer.

Other types are recommended, not required: `build`, `chore`, `ci`, `docs`, `style`, `refactor`, `perf`, `test` and others, from the Angular convention through `@commitlint/config-conventional`.

The link to versioning is direct. Under Semantic Versioning a `fix` means a PATCH release, a `feat` a MINOR release, and any breaking change a MAJOR release. Tools can read the history since the last tag and compute the next version.

The specification calls itself "a lightweight convention on top of commit messages", and no standards body stands behind it. It spread from the JavaScript world (Angular, Vue, Vite, ESLint, Svelte, Playwright) to tools such as DDEV and to Drupal core. Chapter 17 explains why the book recommends it.

## Drupal's adoption: node/3586390

Drupal's page "The format of the Git commit message" (last updated 24 April 2026) records the change: "As of November 2025, the Drupal Core project adopted Git commit messages formatted to comply with the Conventional Commits specification."

The template:

```text
{commit type}: #{issue ID} One line summary of the change

By: user1
By: user2
```

Because "The Conventional Commits specification does not define what the commit type values should be for a project", Drupal chose its own list, from the conventional-changelog metahub, with `chore` replaced by `task`:

| Type | Drupal's definition |
|---|---|
| `fix` | "A bug fix" |
| `feat` | "A new feature" |
| `ci` | Changes to CI configuration files and scripts, such as `.gitlab-ci.yml` |
| `docs` | "Changes only to the documentation" |
| `perf` | "A code change that improves performance" |
| `refactor` | "A code change that neither fixes a bug nor adds a feature" |
| `test` | "Adding missing tests or correcting existing tests" |
| `task` | "A code change that does not easily fit into any other category" |
| `revert` | "Reverts a previous commit" |

The rules on the same page:

- The type helps maintainers decide whether the next release is a patch, minor or major.
- The issue ID is the last part of the issue URL. After a project moves its issues to GitLab, IDs are numbered per project.
- `By:` lines list contributors but "are not used for issue credit". Credit comes from the issue's contribution record on drupal.org.
- Use drupal.org usernames, not GitLab usernames, and never the `@username` form, because mirrors such as GitHub may misparse it.
- `Co-authored-by:`, `Reported-by:` and `Reviewed-by:` trailers are allowed.

Drupal's own examples:

```text
feat: #3582769 Add clickLink() to HttpKernelUiHelperTrait

By: joachim
By: smustgrave
By: dww
By: amateescu
```

```text
fix: #3354345 Pathologic breaks srcset when used with multipliers

Co-authored-by: prudloff
Co-authored-by: edwtorba
Co-authored-by: dww
Reported-by: dsnopek
```

The subject now says what kind of change, the trailers say who, and the credit of record stays on drupal.org. That separation is why I adopted the form the same month.

Chapter 29 shows the merge request method step by step, including where the commit subject and the trailers are checked.

## Git trailers

A trailer is a `Key: value` line at the end of the message, after a blank line. Git parses trailers with `git interpret-trailers`, and forges, changelog tools and statistics read them. The common ones:

| Trailer | Meaning | Where it comes from |
|---|---|---|
| `Signed-off-by:` | The author certifies the Developer Certificate of Origin | Linux kernel, Git, Node.js (required) |
| `Co-authored-by:` | Another author of the change | GitHub credits the account |
| `Reported-by:` | The person who found the bug | Linux kernel, Git, Drupal |
| `Reviewed-by:` | Reviewed and found acceptable | Linux kernel, OpenJDK, Drupal |
| `Tested-by:` | Tested by the named person | Linux kernel, TYPO3 |
| `Suggested-by:` | The idea came from this person | Linux kernel, Git |
| `Fixes:` | The commit that introduced the bug | Linux kernel |
| `By:` | A contributor, credit decided elsewhere | Drupal |
| `Assisted-by:` | AI assistance, naming the model | Node.js, MediaWiki |
| `Changelog:` | The changelog category of the commit | GitLab |

Git's own rules ask to "Only capitalize the very first letter of the trailer". The Linux kernel adds that `Co-developed-by:` must be followed by that co-author's `Signed-off-by:`. GitHub credits a `Co-authored-by:` only when the email belongs to a GitHub account or its no-reply address.

Trailers can be added by hand or by Git:

```bash
git interpret-trailers \
  --trailer "Reported-by: Jane Doe <jane@example.com>" \
  --trailer "Tested-by: John Doe <john@example.com>" \
  < message.txt > message-with-trailers.txt
```

Trailers are the cheapest credit there is: one line, in every clone. Tools turn them into release-note credits (Vitest names co-authors from `Co-authored-by`, AI co-authors included). Chapter 23 covers credit in full.

## Disclosing AI

AI now writes part of many changes. The question is where and how to say so. My rule has three parts:

- **In the commit:** one line, `AI-Generated: Yes`, optionally with what the AI did. Where a tool adds a `Co-Authored-By:` trailer for the model, keep it.
- **In the merge request or pull request description:** the same line.
- **Never in the release note.** The release note is for users, and the disclosure is for reviewers and maintainers. It belongs where the review happens.

Never add a sentence saying a human reviewed the change. At commit time nobody has, and the claim would sit above an unticked `Reviewed by a human` box (Chapter 15).

Other projects reached their own rules, and they differ:

| Project | Rule or practice |
|---|---|
| Node.js | Recent commits carry `Assisted-by: Claude Opus 5.5` beside `Signed-off-by:` |
| MediaWiki | A narrative note plus `Assisted-by:` (draft guidance) |
| TYPO3 | `Signed-off-by:` is recommended, but "AI tools must not add this line" |
| Drupal | AI output that does not state the AI used is usually not credited |
| Deno | "PRs will be rejected if there is suspicion of undisclosed AI usage" |
| Joomla | A Generative AI policy checkbox in the pull request template |
| Vitest | AI co-authors appear in release notes through `Co-authored-by` |

TYPO3's rule has a reason: `Signed-off-by:` certifies the right to submit the code, a statement only a person can make. The never-tick rule of Chapter 15 follows the same thinking.

## The world: how others write commit messages

Every mature project has written down its commit format, and they agree more than they differ.

### Linux kernel

The kernel asks for the imperative mood ("Describe your changes in imperative mood") and a subject of the form `subsystem: summary phrase`, of "no more than 70-75 characters". Credit and history live in trailers: `Reported-by:`, `Tested-by:`, `Reviewed-by:`, `Suggested-by:`, `Co-developed-by:` and `Fixes:`, which names the commit that introduced the bug and helps the stable team pick target versions. Fixes should carry `Closes:` tags pointing to every report. Even robots get credit: the kernel test robot asks to be named as `Reported-by: kernel test robot`.

### Git

Git's SubmittingPatches: "The first line of the commit message should be a short description (50 characters is the soft limit ...), and should skip the full stop. It is also conventional in most cases to prefix the first line with "area: "." The body "explains the problem the change tries to solve", "justifies the way the change solves the problem", and lists "alternate solutions considered but discarded". Those three questions are the best short guide to a commit body I know. `Signed-off-by:` is mandatory: "Without sign-off, we cannot accept your patches."

The same commit for a sample shop, before and after those three questions:

```text
Before:
fix: #488 Fix refund bug

After:
fix: #488 Show the cart total in the store currency after a refund

A refund recalculated the total with the default currency, so a shop
selling in EUR showed a USD total. Read the currency from the order, not
from the site settings. Converting at display time was discarded: it hid
the wrong value in the database.
```

### Go

The first line is prefixed by the main affected package and completes the sentence "This change modifies Go to _____":

```text
math: improve Sin, Cos and Tan precision for very large arguments
```

The body is plain text, no Markdown, wrapped at about 72 columns. `Fixes #12345` closes an issue; `Updates #12345` links without closing.

### Node.js

The first line is prefixed with the subsystem and starts with an imperative verb, "preferably 50 characters or fewer, never more than 72", lowercase except proper nouns and code. The landing tooling adds `PR-URL:` and `Reviewed-By:`. A real commit on main (mail addresses shortened here):

```text
tls: add tlsSocket.getNegotiatedGroup()
...
Assisted-by: Claude Opus 5.5
Signed-off-by: James M Snell <...>
PR-URL: https://github.com/nodejs/node/pull/67994
Reviewed-By: Filip Skokan <...>
Reviewed-By: Ethan Arrowood <...>
```

### Python (CPython)

Pull request titles "reference the issue number using `gh-NNNNN:` prefix". The repository only accepts squashes, and the squash commit is the pull request title plus its number:

```text
gh-163101: Reject NaN deadlines in asyncio.timeout (#163113)
```

"Always include the reason for reverting the commit."

### OpenJDK

The subject is the bug ID and the bug's exact title. Trailers record co-authors and reviewers:

```text
8396943: SIGSEGV in DefaultMethods::generate_default_methods while redefining
a default method

Co-authored-by: Markus Grönlund <mgronlun@openjdk.org>
Reviewed-by: egahlin, mgronlun, sspitsyn, jsjolen
```

`Reviewed-by:` is credit as much as audit: reviewers are named in the history for good.

### Django

A commit that closes a ticket starts with "Fixed #N --" and a sentence in the past tense; "Refs #N --" only comments on the ticket. Backports, made only by mergers, carry the branch:

```text
Fixed #18307 -- Added git workflow guidelines.
[1.3.x] Fixed #17028 -- Changed diveintopython.org -> diveintopython.net.
```

Credit goes in the body: "Thanks A for the report and B for review", with `Co-Authored-By` "as appropriate, including anyone whose earlier work the change builds on".

### TYPO3

TYPO3 uses bracketed types, `[BUGFIX]`, `[FEATURE]`, `[TASK]`, `[DOCS]` and `[SECURITY]`, with `[!!!]` in front for breaking changes. The subject stays "below 52 characters if possible, but below 72 in any case". The footers are rich:

```text
[BUGFIX] Refresh file storage tree after deleting folders

Resolves: #111447
Releases: main, 14.3
Change-Id: I2b54f66e...
Reviewed-on: https://review.typo3.org/c/Packages/TYPO3.CMS/+/97651
Tested-by: core-ci <typo3@b13.com>
Reviewed-by: Benni Mack <benni@typo3.org>
```

`Releases:` names the branches the change goes into. That one footer answers a question every backport raises.

### WordPress

WordPress commits use `Component: Brief summary.`, aiming for about 50 characters and stopping at 70, in the imperative. Then a description, `Developed in:` and `Discussed in:` links, the `Props` line, and `Fixes #N.` or `See #N.`:

```text
Formatting: Remove footnotes from excepts even when data-fn attribute is
mixed-case.
...
Props 3rkadir, dmsnell.
Fixes #66984. See #66668.
```

The Props line feeds the WordPress Credits API: every name in it is counted for the release.

### MediaWiki

`component: Short subject line`, imperative, no full stop, no task IDs or URLs in the subject. The bug goes in a footer, `Bug: T00000`, and a bot comments on the task. The co-author footer is `Co-Authored-by:`, because, in MediaWiki's words, "unlike other words in commit message footers, the word by is _not_ capitalised."

### Angular and ESLint

Angular's convention is the origin of Conventional Commits: `<type>(<scope>): <short summary>`, the summary "in present tense. Not capitalized. No period at the end." Its body rule is strict: "The `body` is mandatory for all commits except for those of type "docs". When the body is present it must be at least 20 characters long."

ESLint follows Conventional Commits without scopes, with a 72-character limit, and puts issues in the body as "Fixes #1234" or "Refs #1234".

### The GDS Way

The UK Government Digital Service publishes its own rules for commit messages. Verbatim:

- "A good commit message briefly summarises the "what" for scanning purposes, but also includes the "why"."
- "Commit messages should start with a one-line summary no longer than 50 characters... with a leading capital and no full stop."
- "A link to a ticket in an issue tracker should not be seen as an alternative to writing a commit message."

The last rule is the one most often broken. A ticket can move or be closed to the public. The commit message stays with the code.

### A comparison

| Project | Subject form | Issue reference | Credit |
|---|---|---|---|
| Webship (book standard) | `type: #id Summary` | In the subject | `By:`, `Co-authored-by:` |
| Drupal core | `type: #id Summary` | In the subject | `By:` lines |
| Linux kernel | `subsystem: summary` | `Closes:`, `Fixes:` | Trailers |
| Git | `area: summary` | Body | Trailers |
| Go | `pkg: lowercase change` | `Fixes #N` | None in the commit |
| Node.js | `subsystem: imperative` | `PR-URL:`, `Fixes:` | `Reviewed-By:` |
| Python | `gh-N: Title (#PR)` | In the subject | `Co-authored-by:` |
| OpenJDK | `bugid: Bug title` | In the subject | `Reviewed-by:` |
| Django | `Fixed #N -- Past tense.` | In the subject | Thanks in the body |
| TYPO3 | `[TYPE] Summary` | `Resolves:` | `Reviewed-by:`, `Tested-by:` |
| WordPress | `Component: Summary.` | `Fixes #N.` | `Props` |
| MediaWiki | `component: Subject` | `Bug: T123` | `Co-Authored-by:` |
| Angular | `type(scope): summary` | Footer | None |
| GDS Way | `Summary` (50 chars) | Not instead of text | Not set |

Almost every row has a short first line, a summary of what changed and a fixed place for the issue. They differ in the prefix and in where credit goes. The book's standard takes the type from Conventional Commits, the issue number from Drupal, and the credit from git trailers.

## Tooling you can copy

A format nobody checks drifts. These tools check it, and one drafts the release notes.

### commitlint

commitlint checks commit messages against a configuration, usually in a Git hook or in CI. A configuration for the nine Drupal types, saved as `commitlint.config.js`:

```javascript
// commitlint.config.js: Conventional Commits with Drupal's nine types.
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [2, 'always', [
      'fix', 'feat', 'ci', 'docs', 'perf',
      'refactor', 'test', 'task', 'revert',
    ]],
    // The subject starts with "#123 Summary", so case is checked by hand.
    'subject-case': [0],
    'header-max-length': [2, 'always', 72],
    'body-max-line-length': [2, 'always', 100],
  },
};
```

Run it on the last commit, or in CI on every commit of a pull request:

```bash
npx commitlint --from HEAD~1 --to HEAD --verbose
```

### A `commit-msg` hook in Bash

This hook needs only Bash. Save it as `.git/hooks/commit-msg` and make it executable:

```bash
#!/usr/bin/env bash
# commit-msg: check the subject against "type: #id Summary".
set -euo pipefail

msg_file="$1"
subject="$(head -n 1 "$msg_file")"

# Let Git's own subjects through.
case "$subject" in
  "Merge "*|"Revert \""*|"fixup! "*|"squash! "*) exit 0 ;;
esac

types='fix|feat|ci|docs|perf|refactor|test|task|revert'
pattern="^(${types})(\([a-z0-9._/-]+\))?!?: #[0-9]+ [A-Z0-9\`].*[^.]$"

fail() { printf 'commit-msg: %s\n  %s\n' "$1" "$subject" >&2; exit 1; }

[[ "$subject" =~ $pattern ]] ||
  fail "use 'type: #id Summary' with one of: ${types//|/ }"
(( ${#subject} <= 72 )) || fail "the subject is longer than 72 characters"

# A blank line must separate the subject from the body.
if [[ "$(wc -l < "$msg_file")" -gt 1 ]]; then
  [[ -z "$(sed -n 2p "$msg_file")" ]] || fail "line 2 must be blank"
fi

# Plain usernames in trailers; "@name" may notify a stranger on a mirror.
if grep -qE '^(By|Co-authored-by|Reported-by|Reviewed-by|Tested-by): @' \
  "$msg_file"; then
  fail "write trailers without '@'"
fi
```

If your project uses `chore`, add it to `types`. If it does not number issues, make the issue-number part optional. A message rejected before the commit exists is the cheapest mistake to fix.

### Drafting release notes from the history

Drupal's commit page gives "the most basic option" for release notes, "a UNIX one-liner":

```bash
git log --pretty=format:%s previousVersion..currentVersion | sort
```

It "will group all commits between 2 versions into the types of commits, and order them by issue ID within each type". For a sample shop, between 2.4.0 and 2.4.1:

```bash
git log --pretty=format:%s 2.4.0..2.4.1 | sort
```

```text
docs: #495 Explain the coupon settings in the README
feat: #501 Add a Wishlist page for signed-in customers
fix: #482 Keep alt text when a product is duplicated
fix: #488 Show the cart total in the store currency after a refund
task: #490 Update the payment library from 3.1.0 to 3.2.1
test: #497 Cover the coupon removal with a browser scenario
```

This is a draft, not a release note: Keep a Changelog warns that "Using commit log diffs as changelogs is a bad idea: they're full of noise". I still write each line for the reader (Chapter 6). A short script sorts the draft into sections:

```bash
#!/usr/bin/env bash
# draft-notes.sh PREV NEXT: group typed commit subjects into sections.
set -euo pipefail
range="$1..$2"

section() {
  local title="$1" re="$2" lines
  lines="$(git log --pretty=format:%s "$range" | grep -E "$re" | sort || true)"
  if [[ -n "$lines" ]]; then
    printf '### %s\n\n' "$title"
    sed 's/^/- /' <<< "$lines"
    printf '\n'
  fi
}

section "Added"   '^feat(\(.*\))?!?: '
section "Changed" '^(perf|refactor)(\(.*\))?!?: '
section "Updates" '^task(\(.*\))?!?: #[0-9]+ Update '
section "Fixed"   '^fix(\(.*\))?!?: '
section "Removed" '^revert(\(.*\))?!?: '
```

My notes have kept an "Updates" section since 2017 for version bumps of core and dependencies. In a distribution, dependency movement is most of the work, so it earns its own heading. Chapter 17 maps every type to a section.

### Generators, in brief

When a project wants the whole step automated, several tools read typed commits and write the notes:

- **semantic-release** computes the bump from the commits since the last tag (`fix` to a patch, `feat` to a minor, `BREAKING CHANGE:` to a major), writes the notes, tags and publishes.
- **release-please** keeps a standing release pull request; merging it updates `CHANGELOG.md`, tags and creates the GitHub release. The npm CLI uses it.
- **Changesets** asks each contributor for a small Markdown file with the bump and the summary, so the line is written by a person at pull request time. Svelte and webpack use it.
- **git-cliff** is another changelog generator in the same family, driven by a template and the commit types.
- **GitLab changelog trailers** (`Changelog: fixed`, `added`, `security` and others) let GitLab generate the changelog.

I use none of these to publish. I draft with the one-liner and write the notes myself, because the reader of a release note did not see the commits. Generators suit libraries with many small releases. A written note suits a reader who must decide whether to upgrade a production site.

## Examples in several languages

Seven commits in sample projects, one per language, each with `type: #id Summary`, a body that says what and why, and trailers for people.

PHP, in `acme/shopdemo`:

```text
fix: #482 Keep alt text when a product is duplicated

ProductDuplicator copied the image file but built a new media entity
without the alt field, so every copy lost its text alternative. Copy the
field with the entity, and add a kernel test that duplicates a product.

Reported-by: editor1
Co-authored-by: Jane Doe <jane@example.com>
```

Python, in `shopdemo-pricing`:

```text
perf: #77 Cache the tax rates per request in pricing.taxes

The checkout asked the database for the same rate once per line item.
A request-scoped cache cuts a 40-line cart from 41 queries to 2.

Tested-by: John Doe <john@example.com>
```

TypeScript, in `shopdemo-web`:

```text
feat: #501 Add a Wishlist page for signed-in customers

Customers can save products to a list from the product page and see it at
/wishlist. Anonymous visitors are sent to the sign-in page first.

AI-Generated: Yes
Co-authored-by: Jane Doe <jane@example.com>
```

Java, in `shopdemo-export`:

```text
fix: #212 Close the JDBC connection when the export job fails

A failed CSV write never returned the connection to the pool, so after 20
failed exports the shop stopped. Use try-with-resources for both.

Reported-by: John Doe <john@example.com>
```

Go, in `shopdemo-api`:

```text
fix: #93 Return 404, not 500, for an unknown product ID

The handler passed sql.ErrNoRows up as an internal error. Map it to
http.StatusNotFound and keep 500 for real database failures.
```

Rust, in `shopdemo-cli`:

```text
refactor: #41 Split the cart module into cart and checkout

No behaviour change; prepares #42 (saved carts). cargo test: 128 passed.
```

C, in `shopdemo-labels`:

```text
fix: #17 Check the length before copying the SKU into the label buffer

A SKU longer than 31 characters overflowed the 32-byte buffer. Reject such
SKUs with an error, and use snprintf for the copy.

Reported-by: Jane Doe <jane@example.com>
Reviewed-by: John Doe <john@example.com>
```

In a project with its own rules, follow its rules: a patch to the Linux kernel uses `subsystem: summary` and `Signed-off-by:`, a change to Go the package prefix, a change to CPython `gh-NNNNN:`. The book's rule is for your own repositories, where you choose.

## Chapter Summary

- The commit message is the release document that travels with the code. It outlives trackers and web pages.
- My own history: 3,253 subjects in drupal.org's legacy `Issue #N by A, B: Summary` form from 2016 to 2025; 171 "Back to DEV" commits since 2017-08-20, each paired with a release commit, such as `task: #3642043 Release <Distribution> 10.1.5` and "Back to DEV" six minutes later; typed subjects since 2025-11-19.
- Conventional Commits 1.0.0 gives the shape `type(scope): description`, maps `fix` and `feat` to SemVer, and marks breaking changes with `!` or `BREAKING CHANGE:`.
- Drupal's node/3586390 gives the book its form, `type: #id Summary`, its nine types (`task` in place of `chore`) and its `By:` trailers.
- Trailers carry credit and history: `Signed-off-by`, `Co-authored-by`, `Reported-by`, `Reviewed-by`, `Tested-by`, `Assisted-by`. Never write `@name` in a trailer.
- Disclose AI with `AI-Generated: Yes` in the commit and the merge request, never in the release note, and never claim a human review in the text.
- The kernel, Git, Go, Node.js, Python, OpenJDK, Django, TYPO3, WordPress, MediaWiki, Angular, ESLint and the GDS Way all ask for a short first line, a summary of what changed and a fixed place for the issue.
- Check the format with commitlint or a Bash `commit-msg` hook, and draft release notes with `git log --pretty=format:%s a..b | sort`. Then write the notes for people.

## Further reading

- Drupal, The format of the Git commit message: types, `By:` trailers, the one-liner. https://www.drupal.org/node/3586390
- Drupal, Core commits on the 11.x branch (GitHub mirror). https://github.com/drupal/drupal/commits/11.x
- Drupal, How credit is granted for Drupal core issues: undisclosed AI content. https://www.drupal.org/node/2888804
- Webship Workspace pull request #1100: a commit with AI trailers. https://github.com/webship/workspace/pull/1100
- Conventional Commits 1.0.0. https://www.conventionalcommits.org/en/v1.0.0/
- Semantic Versioning 2.0.0. https://semver.org/
- Keep a Changelog 1.1.0. https://keepachangelog.com/en/1.1.0/
- Git, SubmittingPatches: subject, body questions and trailers. https://git-scm.com/docs/SubmittingPatches
- Git, git-interpret-trailers. https://git-scm.com/docs/git-interpret-trailers
- Developer Certificate of Origin. https://developercertificate.org/
- GitHub, Creating a commit with multiple authors. https://docs.github.com/en/pull-requests/how-tos/commit-changes/creating-a-commit-with-multiple-authors
- Linux kernel, Submitting patches. https://www.kernel.org/doc/html/latest/process/submitting-patches.html
- Linux kernel, Handling regressions: `Closes:` tags. https://www.kernel.org/doc/html/latest/process/handling-regressions.html
- Go, Contribution guide. https://go.dev/doc/contribute
- Node.js, Pull requests: commit message guidelines. https://github.com/nodejs/node/blob/main/doc/contributing/pull-requests.md
- Python, Pull request lifecycle: the `gh-NNNNN:` prefix. https://devguide.python.org/getting-started/pull-request-lifecycle/
- Python, Committing: squash commits and reverts. https://devguide.python.org/core-team/committing/
- OpenJDK, Developers' Guide. https://openjdk.org/guide/
- OpenJDK, Commits on master. https://github.com/openjdk/jdk/commits/master
- Django, Committing code. https://docs.djangoproject.com/en/dev/internals/contributing/committing-code/
- TYPO3, Commit message format. https://docs.typo3.org/m/typo3/guide-contributionworkflow/main/en-us/Appendix/CommitMessage.html
- WordPress, Commit messages. https://make.wordpress.org/core/handbook/best-practices/commit-messages/
- MediaWiki, Commit message guidelines. https://www.mediawiki.org/wiki/Gerrit/Commit_message_guidelines
- Angular, Commit message guidelines. https://github.com/angular/angular/blob/main/contributing-docs/commit-message-guidelines.md
- ESLint, Pull requests: commit messages. https://eslint.org/docs/latest/contribute/pull-requests
- Deno, Pull request template: AI disclosure. https://github.com/denoland/deno/blob/main/.github/PULL_REQUEST_TEMPLATE.md
- Joomla, Pull request template: the Generative AI checkbox. https://github.com/joomla/joomla-cms/blob/6.2-dev/.github/PULL_REQUEST_TEMPLATE.md
- Vitest, Release 5.1.2: AI co-authors in release notes. https://github.com/vitest-dev/vitest/releases/tag/v5.1.2
- The GDS Way, Working with Git. https://gds-way.digital.cabinet-office.gov.uk/standards/source-code/working-with-git.html
- commitlint. https://commitlint.js.org/
- semantic-release. https://semantic-release.gitbook.io/semantic-release
- release-please. https://github.com/googleapis/release-please
- Changesets. https://changesets.dev/guide/getting-started
- GitLab, Changelogs from git trailers. https://docs.gitlab.com/user/project/changelogs/
