# Chapter 16: Commit Messages

Five years after ShopDemo 2.4.1, a developer runs `git blame` on a strange line in the cart code. The commit says "fix stuff". The issue tracker it pointed to was migrated twice and the link is dead. The developer cannot tell whether the line fixed a bug, worked around one, or was a mistake, so nobody dares to change it.

A commit message is the only release document that travels with the code. Release notes live on a web page and issues in a tracker, and both can move, be migrated or disappear. The commit stays in every clone and on every mirror for as long as the history exists. This chapter covers how commit subjects changed in one large project, Conventional Commits and Drupal's adoption of it, git trailers, AI disclosure, the rules of other projects, and tooling you can copy.

---

## How one distribution's subjects changed

The history of a large Drupal distribution shows how commit subjects change over the life of a project.

Until November 2025, Drupal commits read `Issue #[number] by [usernames]: [summary]`, as in these from Drupal core's 10.1.x branch:

```text
Issue #3412422 by dww, catch, longwave, jwilson3, smustgrave: Use 'present' for
end year in COPYRIGHT.txt
Issue #3421371 by Spokje: Security update composer/composer (CVE-2023-43655)
```

The form put credit in the first line, so `git log --oneline` read like a roll of honour. It had two weaknesses. It did not say what kind of change it was: a reader could not tell a fix from a feature from a dependency bump without reading the summary. And a long list of names pushed the summary off the edge of every terminal.

On 2025-11-19 the distribution switched to typed subjects, the form Drupal core had adopted that month:

```text
{type}: #{issue-id} Short summary

By: <drupal.org username>
AI-Generated: Yes
```

The merge request title is the same string as the subject. Every release also adds a pair of bookkeeping commits, the release commit and "Back to DEV", both naming the Plan issue so one search finds the release and its undo (Chapter 9).

`chore` often appears in such histories, mostly for updates and "Back to DEV". Drupal's list of types has no `chore`: `task` takes its place. In this book `task` is the standard; `chore` is the Conventional Commits type you will meet elsewhere. If your project already uses `chore`, keep it consistent. If you are starting, use `task`.

## Conventional Commits 1.0.0

Conventional Commits is a small specification for the shape of a commit message:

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

## Drupal's adoption

Drupal's page "The format of the Git commit message" records the change: "As of November 2025, the Drupal Core project adopted Git commit messages formatted to comply with the Conventional Commits specification."

```text
{commit type}: #{issue ID} One line summary of the change

By: user1
By: user2
```

Because "The Conventional Commits specification does not define what the commit type values should be for a project", Drupal chose its own list, with `chore` replaced by `task`:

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
- Use drupal.org usernames, never the `@username` form, because mirrors such as GitHub may misparse it.
- `Co-authored-by:`, `Reported-by:` and `Reviewed-by:` trailers are allowed.

One of Drupal's own examples:

```text
fix: #3354345 Pathologic breaks srcset when used with multipliers

Co-authored-by: prudloff
Co-authored-by: edwtorba
Co-authored-by: dww
Reported-by: dsnopek
```

The subject says what kind of change, the trailers say who, and the credit of record stays on drupal.org. Chapter 29 shows the merge request method step by step.

## Write a body that answers three questions

Git's SubmittingPatches says the body "explains the problem the change tries to solve", "justifies the way the change solves the problem", and lists "alternate solutions considered but discarded". Those three questions make a good short guide.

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

Say what did not change too, when a reviewer might wonder. "A stop of the project stays a stop" is one sentence that saves a review question.

The UK Government Digital Service adds the rule most often broken: "A link to a ticket in an issue tracker should not be seen as an alternative to writing a commit message." A ticket can move or close. The commit message stays with the code.

## Git trailers

A trailer is a `Key: value` line at the end of the message, after a blank line. Git parses trailers with `git interpret-trailers`, and forges, changelog tools and statistics read them.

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

Git asks to "Only capitalize the very first letter of the trailer". The Linux kernel adds that `Co-developed-by:` must be followed by that co-author's `Signed-off-by:`. GitHub credits a `Co-authored-by:` only when the email belongs to a GitHub account or its no-reply address.

Trailers can be added by hand or by Git:

```bash
git interpret-trailers \
  --trailer "Reported-by: Jane Doe <jane@example.com>" \
  --trailer "Tested-by: John Doe <john@example.com>" \
  < message.txt > message-with-trailers.txt
```

Trailers are the cheapest credit there is: one line, in every clone. Tools turn them into release-note credits. Chapter 23 covers credit in full.

## Disclose AI in the commit, not the note

AI now writes part of many changes. The rule has three parts:

- **In the commit:** one line, `AI-Generated: Yes`, optionally with what the AI did. Where a tool adds a `Co-Authored-By:` trailer for the model, keep it.
- **In the merge request or pull request description:** the same line.
- **Never in the release note.** The release note is for users, and the disclosure is for reviewers and maintainers. It belongs where the review happens.

A commit with both trailers:

```text
fix: #482 Start the web container again when its application stops on its own

The web service for Docker Compose and Podman gets restart: on-failure, the
policy the project's other services already have. A stop of the project
stays a stop.

AI-Generated: Yes
Co-Authored-By: <model name> <noreply@example.com>
```

Never add a sentence saying a human reviewed the change. At commit time nobody has, and the claim would sit above an unticked "Reviewed by a human" box (Chapter 15).

Other projects reached their own rules:

| Project | Rule or practice |
|---|---|
| Node.js | Commits carry `Assisted-by:` naming the model, beside `Signed-off-by:` |
| MediaWiki | A narrative note plus `Assisted-by:` (draft guidance) |
| TYPO3 | `Signed-off-by:` is recommended, but "AI tools must not add this line" |
| Drupal | AI output that does not state the AI used is usually not credited |
| Deno | "PRs will be rejected if there is suspicion of undisclosed AI usage" |
| Joomla | A Generative AI policy checkbox in the pull request template |

TYPO3's rule has a reason: `Signed-off-by:` certifies the right to submit the code, a statement only a person can make.

## How others write commit messages

Every mature project has written down its commit format, and they agree more than they differ.

**The Linux kernel** asks for the imperative mood and a subject of the form `subsystem: summary phrase`, of "no more than 70-75 characters". Credit and history live in trailers, and `Fixes:` names the commit that introduced the bug, which helps the stable team pick target versions.

**Git** asks for a first line of about 50 characters, with no full stop, usually prefixed with "area: ". `Signed-off-by:` is mandatory: "Without sign-off, we cannot accept your patches."

**Go** prefixes the first line with the affected package and makes it complete the sentence "This change modifies Go to _____". The body is plain text. `Fixes #12345` closes an issue; `Updates #12345` links without closing.

**Node.js** prefixes the subsystem and starts with an imperative verb, "preferably 50 characters or fewer, never more than 72". The landing tooling adds `PR-URL:` and `Reviewed-By:`.

**CPython** squashes every pull request; the commit is the title with a `gh-NNNNN:` prefix and the pull request number: `gh-163101: Reject NaN deadlines in asyncio.timeout (#163113)`.

**OpenJDK** uses the bug ID and the bug's exact title as the subject, and names reviewers in a `Reviewed-by:` trailer for good.

**Django** starts a commit that closes a ticket with "Fixed #N --" and a sentence in the past tense, and thanks reporters and reviewers in the body.

**TYPO3** uses bracketed types (`[BUGFIX]`, `[FEATURE]`, `[TASK]`, `[SECURITY]`, with `[!!!]` for breaking changes) and rich footers. Its `Releases: main, 14.3` footer names the branches a change goes into, which answers a question every backport raises.

**WordPress** uses `Component: Brief summary.` and a `Props` line. The Props line feeds the WordPress Credits API: every name in it is counted for the release.

**MediaWiki** uses `component: Short subject line`, with the bug in a `Bug: T00000` footer.

**Angular**, the origin of Conventional Commits, writes the summary "in present tense. Not capitalized. No period at the end." Its body rule is strict: "The `body` is mandatory for all commits except for those of type "docs"."

| Project | Subject form | Issue reference | Credit |
|---|---|---|---|
| Book standard | `type: #id Summary` | In the subject | `By:`, `Co-authored-by:` |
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
| Angular | `type(scope): summary` | Footer | None |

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

### Draft release notes from the history

Drupal's commit page gives "the most basic option" for release notes, "a UNIX one-liner":

```bash
git log --pretty=format:%s previousVersion..currentVersion | sort
```

It "will group all commits between 2 versions into the types of commits, and order them by issue ID within each type". For a sample shop, between 2.4.0 and 2.4.1:

```text
docs: #495 Explain the coupon settings in the README
feat: #501 Add a Wishlist page for signed-in customers
fix: #482 Keep alt text when a product is duplicated
fix: #488 Show the cart total in the store currency after a refund
task: #490 Update the payment library from 3.1.0 to 3.2.1
test: #497 Cover the coupon removal with a browser scenario
```

This is a draft, not a release note. Keep a Changelog warns that "Using commit log diffs as changelogs is a bad idea: they're full of noise". Write each line for the reader (Chapter 6). A short script sorts the draft into sections:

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

In a distribution, dependency movement is most of the work, so "Updates" earns its own heading. Chapter 17 maps every type to a section.

### Generators

When a project wants the whole step automated, several tools read typed commits and write the notes. **semantic-release** computes the bump from the commits since the last tag, writes the notes, tags and publishes. **release-please** keeps a standing release pull request; merging it updates `CHANGELOG.md`, tags and creates the GitHub release. **Changesets** asks each contributor for a small Markdown file with the bump and the summary, so a person writes the line at pull request time. **git-cliff** generates a changelog from a template and the commit types. **GitLab changelog trailers** (`Changelog: fixed`, `added`, `security`) let GitLab generate the changelog.

Generators suit libraries with many small releases. A written note suits a reader who must decide whether to upgrade a production site, because that reader did not see the commits. The method in this book drafts with the one-liner, then writes the notes by hand.

## Examples in several languages

Each sample has `type: #id Summary`, a body that says what and why, and trailers for people.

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

Go, in `shopdemo-api`:

```text
fix: #93 Return 404, not 500, for an unknown product ID

The handler passed sql.ErrNoRows up as an internal error. Map it to
http.StatusNotFound and keep 500 for real database failures.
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

## What to take away

- The commit message is the release document that travels with the code and outlives trackers.
- Use `type: #id Summary`: the type from Conventional Commits, the issue number from Drupal, `task` in place of `chore`.
- The body says the problem, why this fix, and what was discarded.
- Trailers carry credit (`Co-authored-by`, `Reported-by`, `Reviewed-by`); never write `@name` in one.
- Disclose AI with `AI-Generated: Yes` in the commit and the merge request, never in the release note.
- Check the format with commitlint or a hook, draft notes from `git log`, then write them for people.

## Further reading

- Drupal: the format of the Git commit message. https://www.drupal.org/node/3586390
- Conventional Commits 1.0.0. https://www.conventionalcommits.org/en/v1.0.0/
- Git: SubmittingPatches. https://git-scm.com/docs/SubmittingPatches
- Linux kernel: submitting patches. https://www.kernel.org/doc/html/latest/process/submitting-patches.html
- The GDS Way: working with Git. https://gds-way.digital.cabinet-office.gov.uk/standards/source-code/working-with-git.html
- commitlint. https://commitlint.js.org/
