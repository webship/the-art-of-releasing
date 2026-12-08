# Chapter 13: Notifications and the Issue Title

---

A release begins long before the tag. It begins the moment someone writes down that something is wrong or missing. Part III follows that piece of writing: the issue. This chapter is about the first thing anyone sees of it, the title, and the place where they see it, which is almost never the issue page itself. Chapter 14 covers the body and its templates, Chapter 15 the Checkpoints at the end of the body, Chapter 16 the commit messages that carry the change into history, and Chapter 17 the question of which standard should govern all of it.

The argument of the chapter is short. A maintainer meets an issue in a notification: a mail subject, a line in a list, a few words on a phone screen. The title is the only part of the issue that everyone reads. If the title can stand alone, the issue is triaged in seconds. If it cannot, someone has to open it, read it and decide, and that cost is paid again by every person who follows the queue.

---

## Case study: from issue #1095 to pull request #1100

This is one small change to the Webship Workspace core, walked from the first notification to the release that will carry it. Every time below is UTC, read from the public repository github.com/webship/workspace.

**2026-12-07, 20:50: the issue.** I filed issue #1095 with the title:

```text
The generic web service has no restart policy on Docker Compose and Podman
```

The title names the thing, the defect and where it happens. It asks for nothing. The body followed the repository template: Problem/Motivation, three numbered steps, three bullets of Proposed resolution, and the Checkpoints with only `File an issue about this project` ticked.

**22:50: the pull request.** Two hours later I opened pull request #1100 with the title:

```text
Issue #1095: Start the generic web container again when its application
stops on its own
```

The body opens with `Closes #1095`, says what changes by file and why an earlier decision (#959) no longer holds, and gives the tests with numbers: "`runtime-services.test.js` 14/14 (2 fail without the change); all `runtime-*.test.js` and `dashboard-runtime.test.js` 182/182; `cmd-smoke-test.sh` 308/308". The commit carried `AI-Generated: Yes` and a `Co-Authored-By:` trailer, because AI wrote part of it (Chapter 16).

The Checkpoints at the end of the pull request had five lines ticked: the issue, the change, the regression testing, the automated tests, and the developer documentation. Everything else stayed unticked, including `Reviewed by a human` and `Code review by maintainers`. Those two lines belong to people, not to the agent that drafted the change (Chapter 15).

**23:01: the merge.** I merged the pull request at 23:01:03. Four seconds later GitHub closed issue #1095 by itself, because the body said `Closes #1095`. Anyone following the issue received a notification that it was closed, with the same title they had seen two hours earlier.

**2026-12-08: the release note.** The weekly release draft for Workspace core 1.0.69 lists the change under Changed:

```markdown
- **The web container of a generic stack restarts on a failure** (#1095, #1100):
  on Docker Compose and Podman it gets `restart: on-failure`, the policy of the
  project's own services (#959), through the new `rt_web_restart`.
```

As of 2026-12-09 that release is drafted and not tagged. Workspace core and webship-js release once a week since 2026-12-07, and the next weekly release is due about 2026-12-13. Until then the last two Checkpoints, `Update Release Notes` and `Release`, stay open (Chapter 9 covers what happens after the tag).

**What the case shows.** One change was described three times, for three readers:

| Where | Text | Reader |
|---|---|---|
| Issue title | The generic web service has no restart policy on Docker Compose and Podman | Whoever triages |
| Pull request title | Issue #1095: Start the generic web container again when its application stops on its own | The reviewer |
| Release note | The web container of a generic stack restarts on a failure | The user |

Each wording does its job, but they are three texts. The rule of Chapter 17 makes them one: `fix: #1095 Start the generic web container again when its application stops on its own`, used as the pull request title, the commit subject and the release-note line. Our GitHub repositories still carry the older `Issue #N:` prefix in pull request titles, inherited from the drupal.org commit form of 2016 to 2025. I show it as it is, not as it will be.

One more honest detail: the Checkpoints on pull request #1100 have fourteen lines, not the template's fifteen; `UX/UI designer responsibilities` was lost in pasting (Chapter 15).

## What a maintainer sees first

The issue page is the last place an issue is read. Before anyone opens it, the title has already passed through several other places, each of which shows less than the page does:

| Where the title appears | What is usually shown | What the reader decides |
|---|---|---|
| Mail subject | Project, title, number | Open, file or delete |
| Notification list | Title, repository, reason | Read now or later |
| Phone notification | The first few words | Whether to look at all |
| Issue list | Title, labels, age | Pick it up or not |
| `git log --oneline` | Commit subject only | What this commit did |
| Release note | One line per change | Whether to upgrade |
| Search results | Title, maybe a snippet | Whether it is the same bug |

In every one of these places the body is absent. Labels, components and versions are often absent too. The title carries the whole message, or the message does not arrive.

### Why the title must stand alone

In my own inbox, a GitHub notification mail carries the repository and the issue title in its subject, and the same subject is reused for every comment that follows. A drupal.org issue mail does the same for every follower of the issue. So the title I write on the first day is read on every later day by everyone who follows the queue, often without the context I had when I wrote it. A title that depends on that context ("Fix the bug from yesterday", "Follow-up to the meeting") loses its meaning within a week.

A title that stands alone has four properties:

- **It names the thing** in words the reader already knows: the product, the page, the command, the setting.
- **It states the fact:** what is broken, or what changed.
- **It gives the consequence** when the fact alone does not explain why it matters.
- **It fits in one line**, so that it survives being cut in a list or on a phone.

Write the noun the reader recognises first. A phone screen may show only the first five or six words, and those words decide whether the notification is opened. "The generic web service has no restart policy" survives the cut. "Small problem I noticed while testing the plugin" does not.

### GitHub, GitLab and drupal.org

The three forges I work on every day differ in detail, but each sends the title as the headline of every notification:

- **GitHub.** People who watch a repository, take part in an issue or are mentioned in it receive notifications, by mail and in the web inbox. Closing keywords in a pull request body, such as `Closes #1095`, close the issue when the pull request is merged, and that closing is itself a notification. The case study above shows the four-second gap between the merge and the close.
- **GitLab** (including git.drupalcode.org, where the Webship drupal.org projects keep their work items). The work item title heads each notification and each entry of the To-Do list. The template body is Markdown, and task items in it can be ticked on the page (Chapter 14).
- **drupal.org node issues.** Following an issue sends a mail for each new comment. Status changes, such as Needs review to Fixed, are recorded on the comments, so the title travels with every step of the status walk described in Chapter 9.

The detail that matters for titles is the same on all three: a title is not written once and read once. It is written once and read on every notification for the life of the issue.

### @mentions and mirrors

A mention is a notification aimed at one person. On GitHub, any `@name` in an issue, a pull request or a commit that GitHub renders can notify the account of that name. That is useful when it is meant, and harmful when it is not.

Drupal's commit-message page warns about one trap directly. The `By:` trailers in Drupal commits must use drupal.org usernames, and never the `@username` form, because mirrors such as GitHub may misparse it. A drupal.org username written as `@name` in a commit that is mirrored to GitHub becomes a mention of whichever GitHub account has that name, which may be a stranger.

Webship repositories are mirrored in both directions, so the house rule is strict:

- Write a bare `@name` only for a real account you mean to notify.
- Put roles, placeholders and code in backticks: `` `@reviewer` ``, `` `@types/node` ``.
- In commit trailers, use the plain username, never `@`.

A title should never contain a mention at all. The title is copied into commit subjects, release notes and mail subjects, and every copy is a chance to notify someone by accident.

## The title rules

These rules come from my own practice and from the agents that file issues for Webship. Each one carries a short example. Real titles from the large Drupal distribution I have released since 2016 appear with the product name replaced by `<Distribution>`.

### State the fact, not the request

The rule, as the Webship issue agents carry it: "Titles and bodies state the fact, not the request." Name what is broken or what changed, in plain engineering terms. Do not paraphrase the sentence in which someone asked for the change.

| Request (avoid) | Fact (use) |
|---|---|
| Please look at the installer | The browser installer lands on // after the last step |
| Can we support Drupal 11.5? | \<Distribution> cannot install on Drupal 11.5 |
| Make the web container better | The generic web service has no restart policy on Docker Compose and Podman |
| Do what was asked in the meeting | The shipped list of step packs shows old versions when npm is offline |

A request tells the maintainer what someone wants. A fact tells the maintainer what is true, which is what they need to decide priority and to recognise a duplicate.

### Cause and effect in one sentence

When the fact alone does not explain why it matters, add the cause or the effect after a colon or with "because" or "so". Three real titles:

```text
<Distribution> cannot install on Drupal 11.5: core reads the profile recipes key
as a flat list
Browser installer lands on // because the profile finish_url has a leading slash
Use caret constraints with ^11.4 || ^12.0 to allow Drupal 11.5 and Drupal 12
```

The first states the effect, then the cause. The second states the effect and the cause in one clause. The third states the action and the reason. Each is a single sentence a maintainer can act on without opening the issue. The Webship issue skill describes the same form: titles "state cause and effect in one sentence", with an example of the shape "templates are not repointed to the theme, so the editor returns HTTP 500".

A good test: could the title, as it stands, be the first line of the release note? If yes, the reader of the release note will understand it too.

### Human-readable names, never machine names

Machine names are for code, configuration and paths. Titles are for people. The rule in the Webship agents: "PR/issue titles use human-readable names, never machine names", with the example "Webship Landing Page (Paragraphs)", not `webship_landing`, and "Landing page" content type, not `landing_page`.

| Machine name (avoid) | Human-readable name (use) |
|---|---|
| `webship_landing` | Webship Landing Page (Paragraphs) |
| `landing_page` | The Landing page content type |
| `rt_compose_generic_web` | The web service of a generic stack |
| `webconfig` | Web Config |

The machine name still belongs in the body, where a developer needs it to find the code. It does not belong in the line that every subscriber reads. Use the project's official title, never a nickname.

### Plan titles

A release has its own issue, the Plan issue (Chapter 5). Its title has one fixed form:

```text
Plan: Release <Project> <version>
```

Real examples: `Plan: Release Webship 11.0.0-rc1`, `Plan: Release Webship Project 11.0.0-rc1`, and `Plan: Release <Distribution> 11.0.5`. The prefix `Plan:` sets the issue apart in any list. The project and version make the title unique, so a search for the version finds the plan. The body of the smallest Plan issues is only the release-notes snippet, so the notes are written and reviewed before the tag exists.

### Patch pull request titles copy the upstream title

Webship keeps two patch packages on GitHub, webship/patches and webship/drupal-patches. A pull request there adds, changes or removes a patch for an upstream issue. Its title copies the upstream issue title verbatim, inside a fixed grammar:

```text
Add a patch for the <Module> module for <full upstream issue title> (#<id>),
for Webship <x.y.x>
```

The verb is one of Add, Change or Remove. The upstream title is copied as it is: not paraphrased, not shortened, and with no `fix:` or `task:` word carried over. The reason is search. Anyone who meets the upstream issue on drupal.org can paste its title into the patch repository and find the pull request at once.

### The type prefix

On drupal.org work items, the title carries the commit type: `{type}: <Short summary>`. Once the work item has a number, the merge request and the commit use `{type}: #<id> <Short summary>`. The types are Drupal core's nine, adopted in November 2025:

| Type | Use it for |
|---|---|
| `fix` | A bug fix |
| `feat` | A new feature |
| `ci` | CI configuration and scripts |
| `docs` | Documentation only |
| `perf` | A change that improves performance |
| `refactor` | Neither a fix nor a feature |
| `test` | Adding or correcting tests |
| `task` | Anything else, such as dependency bumps |
| `revert` | Reverting a previous commit |

`task` takes the place that `chore` has in plain Conventional Commits. The Webship history still shows `chore` in many titles, for example the work item behind `chore: #3591752 Update Web Config to support Drupal ~11.4.0`. In this book `task` is the standard and `chore` is the common alias you will meet in other projects. Chapter 16 covers the types in full.

### Length, case and punctuation

The last rules are small, and they make titles look alike across a queue:

- One line. Aim for 72 characters or fewer, so the title survives a mail client and `git log --oneline`.
- Sentence case: a capital at the start and on proper names only.
- No full stop at the end.
- No issue number in the issue title itself. The tracker adds it.
- No mention, no emoji, no URL.
- No vague verbs on their own: "fix", "update", "improve" must say what.

The next section turns the verb itself into a rule.

## The title is an order

A report and a piece of work are two different titles. When someone finds a bug, the first title states the fact, as the section above says: "Login form rejects user@example.com addresses with a plus sign". When the work is agreed, the title becomes an order: "Fix the login form to accept email addresses with a plus sign". From that moment the title is no longer a description of a problem. It is an instruction to whoever picks the issue up.

I write that instruction as if I were ordering a robot. Today the robot is often real: an AI agent reads the issue, makes the change, writes the commit and opens the merge request. A person who picks up the same issue reads it the same way. If the title is an exact order, both do the same thing. If the title is vague, both guess, and they guess differently.

The shape is always the same: the verb first, then the object, then the scope.

It was not always so. Two of my own titles from 2024, quoted on my blog, read, with the numbers left out, "Issue #N: Added Schema.org Blueprints module to the distribution core" and "Issue #N: Initialized the AI module with default requirements, and recipes" (product name replaced). They were written in the past tense, as records of what had been done. The order form came with the commit types and the agents. In a 2026 post about agents I put the difference in two sentences, comparing a long request with a short command: "The first is a request. The second invokes a skill that already knows" what to do. A title written as an order is the second kind.

```text
Fix        the checkout button     after a coupon is removed
Update     the payment library     from 3.1.0 to 3.2.1
Add        a Wishlist page         for signed-in customers
Change     the default sort order  of the product list to newest first
```

### The four core verbs

Four verbs carry almost all the work. Each has one meaning, one commit type and one section in the release notes:

| Verb | It means | Commit type | Release-note section |
|---|---|---|---|
| Add | Something that did not exist now exists: a feature, a page, a setting, a test, a CI job | `feat` (or `test`, `ci`) | Added |
| Change | Something that exists now behaves or is arranged differently | `refactor`, `perf` or `task` | Changed |
| Update | A dependency, a version, a patch or a generated file moves to a newer state; the project's own behaviour is not the point | `task` | Updated |
| Fix | Something that should work does not, and now does | `fix` | Fixed |

The difference between Change and Update is the one people miss. Change is about the project's own behaviour: what a user or a developer will notice. Update is about something the project depends on: a library, a core version, a lock file. "Update the payment library from 3.1.0 to 3.2.1" is an update even if the library's own fixes change behaviour; the release note names them in the same line. "Change the payment step to ask for the billing address first" is a change.

The patch packages I keep use the same grammar for their pull requests, with one more core verb for the end of a patch's life:

```text
Add a patch for the Redirect module on Drupal 11.4 compatibility (#3607821)
Change a patch for the Canvas module on feat: #3584713 Add an Edit Global
  Regions permission
Update patches for the Redirect module after Redirect 8.x-1.10 was released
Remove a patch for the Dashboards module on fix: #3542888 PHP 8.4 support
Remove all patches for the Gin Admin theme after Gin 5.0.12 was released
```

Add when a patch is needed, Change when it is re-rolled or replaced, Update when it is refreshed after an upstream release, Remove when upstream has released the fix. Five verbs cover the whole life of a patch, and anyone can read the history of a module's patches from the titles alone.

### The variants

Each core verb has a few variants. A variant is right when it is more exact than the core verb. It is wrong when it is only a different word for the same thing, because then two titles for the same kind of work look different, and nobody can search for them together.

| Core | Variant | Use it when | Avoid |
|---|---|---|---|
| Add | Create | A new file, entity, repository or page is made | "Make", "Build" for the same |
| Add | Introduce | A new concept or a new public API arrives | "Implement" without an object |
| Add | Enable | An existing feature is switched on | "Turn on", "Activate" |
| Add | Allow | Users gain a permission or a choice | "Let", "Make possible" |
| Add | Support | A new platform or version is supported | "Make compatible with" |
| Change | Rename | Only the name changes | "Change the name of" |
| Change | Move | Only the place changes | "Relocate" |
| Change | Replace | One thing takes the place of another | "Swap", "Switch to" |
| Change | Refactor | The code changes and the behaviour does not | "Clean up", "Tidy" |
| Change | Improve | Only with a measure: "Improve the listing from 4 s to 0.5 s" | "Improve" alone |
| Change | Simplify, Split, Merge | The structure gets smaller, divided or joined | "Rework", "Rewrite" |
| Update | Upgrade | A major version moves | "Migrate to" for a version |
| Update | Bump | A version number only, often in CI or a lock file | "Increase" |
| Update | Sync | A copy is brought level with its source | "Align" |
| Update | Re-roll | A patch is rebuilt for a newer upstream | "Redo the patch" |
| Update | Refresh | A generated file is regenerated | "Regenerate" is also fine |
| Fix | Correct | A text, value or label was wrong | "Fix typo" without the place |
| Fix | Prevent | A failure is stopped before it happens | "Avoid", "Stop" |
| Fix | Handle | A case that crashed is now dealt with | "Deal with" |
| Fix | Resolve, Repair | Rarely; "Fix" is almost always clearer | "Address", "Look into" |

One family stands beside the four, because the release note needs its own section for it:

| Verb | Use it when | Section |
|---|---|---|
| Remove (Delete, Drop) | A feature, file, dependency or patch goes away | Removed |
| Deprecate | A feature still works but will be removed; say when | Deprecated |
| Disable | A feature stays in the code but is switched off by default | Changed |
| Revert | A previous commit is undone; quote its title | Reverted, or the section of the original |

And a few verbs name work that is not a change to the product itself: Document (`docs`), Test (`test`), Release and Plan (the Plan issue of Chapter 5, titled `Plan: Release <Project> <version>`).

Some verbs never start a title. "Look into", "Investigate", "Check", "Handle" on its own, "Improve" on its own, "Work on", "Various", "Misc". They do not say what will be different when the issue is closed, so neither a person nor an agent can tell when the work is done.

### The rules

1. **Present-tense imperative.** "Fix", not "Fixed", "Fixes" or "Fixing". The title is the order; the past tense comes later.
2. **One action per issue.** "Add a Wishlist page and fix the cart total" is two issues. One action means one commit type, one release-note section and one revert if it goes wrong.
3. **No trailing period.** A title is a line, not a sentence in a paragraph.
4. **A specific object.** "Fix the login" is not specific; "Fix the login redirect loop after a password reset" is.
5. **A measurable scope.** When the scope is a number, give the number: the versions, the time, the count. "Update the payment library from 3.1.0 to 3.2.1", not "Update the payment library".

A good test for an order: give the title to someone who has never seen the project and ask what they would do. If they would ask a question first, the title is not finished.

### Good and bad orders

The same failures appear in every ecosystem. Five examples, each with a better order:

| Ecosystem | Weak title | Order |
|---|---|---|
| Any | Login broken!! | Fix the login redirect loop after a password reset |
| Any | Problem with login | Fix the login form to accept addresses with a plus sign |
| Any | Fixed the login | Fix the login redirect loop after a password reset |
| npm package | Dependencies | Update express from 4.21.2 to 5.1.0 |
| Python | Support new Python | Add support for Python 3.14 |
| Drupal module | D11 | Update the ShopDemo module to support Drupal ^11.4 |
| Rust crate | Refactoring | Refactor the parser into one module per token kind |
| Docker image | Make image smaller | Change the base image to the slim variant to cut the image from 1.2 GB to 300 MB |
| Mobile app | Crash | Fix the crash when a photo upload is cancelled on Android 16 |

### The life of one line

Here is why the grammar matters. The words of the order do not stay in the issue. They travel, and at the end of their journey they change tense.

The issue title is the order, in the imperative. The commit subject repeats it with the type and the number. The merge request carries the same title. When the release is cut, the same words move under a past-tense heading of the release note: Added, Changed, Updated, Fixed, Removed. The heading says the work is done; the line says what it was.

| The order (issue) | The record (release-note section) |
|---|---|
| Add, Create, Introduce, Enable, Allow, Support | Added |
| Change, Rename, Move, Replace, Refactor, Improve, Simplify, Split, Merge, Disable | Changed |
| Update, Upgrade, Bump, Sync, Re-roll, Refresh | Updated |
| Fix, Correct, Prevent, Handle | Fixed |
| Remove, Delete, Drop | Removed |
| Deprecate | Deprecated |
| Document, Test | Documentation, Tests (or left out of a user's note) |

Projects differ in how far the tense moves. On drupal.org, the distribution I release keeps the commit subject word for word under a past-tense heading, "Fixes since 11.0.4", so a reader can search the issue queue with the line. A Keep a Changelog file moves the line itself into the past or into a plain description under "### Fixed". Either way, the reader of the note sees what was done, and the maintainer can trace every line back to the order that started it.

The same line, followed through three ecosystems.

**A Drupal module on drupal.org and GitLab work items:**

```text
Work item #3601234   Fix the coupon total when a coupon is removed from the cart
Commit               fix: #3601234 Fix the coupon total when a coupon is removed
                     from the cart
Release node         ### Fixes since 2.3.1:
                     - fix: #3601234 Fix the coupon total when a coupon is
                       removed from the cart
```

**An npm package on GitHub, with a Keep a Changelog file:**

```text
Issue #482           Fix the coupon total when a coupon is removed from the cart
Commit               fix: #482 Fix the coupon total when a coupon is removed
                     from the cart
CHANGELOG.md         ## [2.4.1] - 2026-12-09
                     ### Fixed
                     - The coupon total is correct again when a coupon is
                       removed from the cart (#482).
```

**A Python package with news fragments (towncrier style):**

```text
Issue #91            Update the HTTP client from 0.27 to 0.28
Commit               task: #91 Update the HTTP client from 0.27 to 0.28
changes/91.updated   Updated the HTTP client from 0.27 to 0.28.
Release notes        Updated
                     - Updated the HTTP client from 0.27 to 0.28. (#91)
```

In each case nobody wrote the release-note line from scratch. It was written once, as an order, when the work was defined, and the release only changed its tense or put a past-tense heading over it. That is the saving: the note is as good as the titles were, and the titles were checked when the work began.

The order tells the robot what to do; the past tense tells the reader what was done.

## Beside: how others title their work

Many projects have written down how a one-line summary should look. They differ in detail, and they agree on the essentials: name the area, state the change, keep it short.

### Go: the subject completes a sentence

Go's contribution guide asks for a first line prefixed by the main affected package, written so it completes the sentence "This change modifies Go to _____". The example is `math: improve Sin, Cos and Tan precision for very large arguments`. There is no leading capital, because the line continues a sentence.

Go applies the same discipline to security reports. Its security policy asks reporters to use the mail subject:

```text
Vulnerability: {package name}: {one-line summary}
```

That subject is a title written for a notification. The security team can sort reports by package before opening a single mail. It is the clearest example I know of a project that designed the subject line for the inbox.

### MediaWiki: a good subject and a bad one

MediaWiki's commit message guidelines ask for `component: Short subject line`, under 80 characters (aiming for 50 to 70), in the imperative, with no full stop and no task IDs or URLs in the subject. They give a pair of examples:

| MediaWiki calls it | Subject |
|---|---|
| Good | `rdbms: Avoid infinite loop on null input` |
| Bad | `Fix crash` |

"Fix crash" is true of thousands of commits, so it says nothing about this one. The good subject names the component, the defect and the input that triggers it.

### Deno: a bad title named in the template

Deno's pull request template asks for titles in `type(scope): message` form, such as `fix(ext/net): fix race condition in TCP listener` or `feat(cli): add --env-file flag to deno run`. It names `fix #7123` as a bad title. A number is not a description: it forces the reader to open another page to learn what the change is.

### Symfony, Laravel, Joomla and Django: where the branch goes

Projects that maintain several branches at once must say which branch a change targets. They put it in different places:

| Project | Form | Example |
|---|---|---|
| Symfony | Component in brackets, branch in the template | `[HttpClient] Add support for streaming large responses` |
| Laravel | Target branch in brackets | `[13.x]` at the start of the PR title |
| Joomla | Target branch in brackets | `[6.2] Deprecate CMS Crypt package` |
| Django backports | Branch prefix on the commit | `[1.3.x] Fixed #17028 -- Changed ...` |

Symfony asks for "a capitalized, imperative sentence with no trailing period" after the component, and keeps the branch in a `Branch?` row of the pull request template. Laravel and Joomla put the branch in the title. Django puts the branch on backport commits only, which are made "exclusively by mergers".

The Webship way is closer to Symfony's: the branch goes in the issue fields and the pull request base, not in the title. A Webship Plan title carries a version instead, and the version implies the line.

### Kubernetes: the title and the note are separate texts

Kubernetes commits use `area: summary`. But Kubernetes does not reuse the title as the release note. Every pull request must answer "Does this PR introduce a user-facing change?" with a release-note block, written "in the past tense" and kept "relevant to the end user". The guide's example is "Fixed a bug that prevents dry-run from being honored for the pod/eviction sub-resource." A pull request without the block gets the bot label `do-not-merge/release-note-label-needed`.

Kubernetes therefore keeps two texts on purpose: a title for reviewers and a note for users. The book's rule (Chapter 17) keeps one summary for all three places, and lets the release note add a sentence when users need more. Both approaches avoid the real failure, which is a release note reconstructed from titles that were never written for users.

### A comparison

| Project | Title or subject form | Issue or branch in the subject |
|---|---|---|
| Webship (work items) | `type: Summary` | Number added by MR and commit |
| Drupal core | `type: #id Summary` | Issue number |
| Go | `pkg: lowercase change` | No, `Fixes #N` in the body |
| MediaWiki | `component: Subject` | No, `Bug: T123` footer |
| Deno | `type(scope): message` | No, never only a number |
| Symfony | `[Component] Imperative` | Branch in the template |
| Laravel, Joomla | `[branch] Summary` | Branch |
| Kubernetes | `area: summary` | No, note is separate |
| Linux kernel | `subsystem: summary phrase` | No, `Closes:` tags |

## Good and bad titles

The two tables below collect the rules into examples. They use generic sample names (ShopDemo, editor1) so that the pattern, not the project, is what you copy.

### Issue titles

| Bad | Why | Good |
|---|---|---|
| Bug | Says nothing | Checkout button stays disabled after a coupon is removed in ShopDemo |
| Please fix login | A request | Login form rejects user@example.com addresses with a plus sign |
| `shopdemo_cart` broken | Machine name, no fact | The Cart block shows the previous user's items after logout |
| Issue with the update | Vague | Update from 2.3.1 to 2.4.0 fails: the cart table already has the coupon column |
| fix #482 | Only a number | Product images lose their alt text when a product is duplicated |
| Performance improvements | True of every release | Product listing takes 4 s with 10,000 products: one query per product |
| URGENT!!! site down | Tone, no fact | Site returns HTTP 500 after enabling the Search module on PHP 8.5 |
| Follow-up to yesterday | Needs context | Editor1 cannot publish drafts after the permissions change in 2.4.0 |

### Commit and pull request titles in the recommended form

| Bad | Good |
|---|---|
| `fixed stuff` | `fix: #482 Keep alt text when a product is duplicated` |
| `chore: deps` | `task: #490 Update the payment library from 3.1.0 to 3.2.1` |
| `Update README.md` | `docs: #495 Explain the coupon settings in the README` |
| `WIP` | Not a title; open the pull request as a draft instead |
| `feat: new things` | `feat: #501 Add a Wishlist page for signed-in customers` |
| `Merge branch 'main' into fix` | Not a summary; rebase or let the forge write the merge |

Each good title can become the release-note line with no rewriting, which is the test from the rules above.

## Chapter Summary

- A maintainer meets an issue as a notification: a mail subject, a list line, a phone banner. The title is the only part everyone reads, so it must stand alone.
- Issue #1095 to pull request #1100 shows a complete path: an issue that states a fact, a pull request that states the action with test counts, a merge that closed the issue in four seconds, and a release note drafted for the weekly release due about 2026-12-13.
- State the fact, not the request. Give cause and effect in one sentence when the fact alone does not explain why it matters.
- Use human-readable names, never machine names, and never a mention.
- Once the work is agreed, the title is an order, as if to a robot or an AI agent: verb first, then the object, then the scope. Add, Change, Update and Fix carry almost all of it, with Remove beside them; a variant is right only when it is more exact.
- Imperative, one action, no trailing period, a specific object, a measurable scope.
- The order's words travel to the commit and the release note, where they sit under a past-tense heading: Added, Changed, Updated, Fixed, Removed. The order tells the robot what to do; the past tense tells the reader what was done.
- Plan issues use `Plan: Release <Project> <version>`. Patch pull requests copy the upstream title verbatim.
- Work items carry the type: `type: Summary`, and then `type: #id Summary` in the merge request and the commit. `task` is the standard; `chore` is the common alias.
- Go's `Vulnerability: {package}: {summary}`, MediaWiki's "Fix crash" as a bad subject, and Deno's bad title `fix #7123` show the same lesson from three directions: write for the person who reads only the line.

## Further reading

- Rajab Natshah, "Stop Teleprompter-ing Your AI Provider and Create Subagents, Skills & Commands" (2026). https://natshah.com/blog/stop-teleprompter-ing-your-ai-provider-and-create-subagents-skills-commands
- Rajab Natshah, "Employing the Use of AI with the Concept of Smart Neural Networks (SNN)" (2023, edited later): the older title form. https://natshah.com/blog/employing-use-artificial-intelligence-ai-concept-smart-neural-networks-snn
- Webship Workspace issue #1095: the issue in the case study. https://github.com/webship/workspace/issues/1095
- Webship Workspace pull request #1100: the pull request in the case study. https://github.com/webship/workspace/pull/1100
- Web Config 11.0.2: a Webship release node with a typed one-line entry. https://www.drupal.org/project/webconfig/releases/11.0.2
- Drupal, The format of the Git commit message: commit types, `By:` trailers and the `@username` warning. https://www.drupal.org/node/3586390
- Go, Contribution guide: the package prefix and "This change modifies Go to". https://go.dev/doc/contribute
- Go, Security policy: the "Vulnerability: {package name}: {one-line summary}" subject. https://go.dev/doc/security/policy
- MediaWiki, Commit message guidelines: good and bad subjects. https://www.mediawiki.org/wiki/Gerrit/Commit_message_guidelines
- Deno, Pull request template: `type(scope): message` and the bad title `fix #7123`. https://github.com/denoland/deno/blob/main/.github/PULL_REQUEST_TEMPLATE.md
- Symfony, Pull requests: the component prefix and the imperative sentence. https://symfony.com/doc/current/contributing/code/pull_requests.html
- Symfony, Pull request template: the `Branch?` row. https://raw.githubusercontent.com/symfony/symfony/8.2/.github/PULL_REQUEST_TEMPLATE.md
- Laravel, Contributions: which branch to target. https://laravel.com/docs/13.x/contributions#which-branch
- Joomla, Releases: branch-prefixed pull request titles in the generated notes. https://github.com/joomla/joomla-cms/releases/tag/6.2.0
- Django, Committing code: `Fixed #N --` and backport prefixes. https://docs.djangoproject.com/en/dev/internals/contributing/committing-code/
- Kubernetes, Release notes guide: the user-facing change block. https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md
- Linux kernel, Submitting patches: the subsystem prefix and summary length. https://www.kernel.org/doc/html/latest/process/submitting-patches.html
