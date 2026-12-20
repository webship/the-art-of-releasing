# Chapter 13: Notifications and the Issue Title

It is Monday morning, and the maintainer of ShopDemo has forty new notifications. One mail subject reads "Small problem I noticed". Another reads "Checkout button stays disabled after a coupon is removed". The second is triaged in five seconds: it names the page, the defect and when it happens. The first has to be opened, read and understood, and everyone who follows the queue pays that cost again.

A release begins long before the tag. It begins when someone writes down that something is wrong or missing. Part III follows that piece of writing: the issue. This chapter is about the first thing anyone sees of it, the title, and where they see it, which is almost never the issue page. Chapter 14 covers the body and its templates, Chapter 15 the Checkpoints at the end of the body, Chapter 16 the commit messages, and Chapter 17 the standard that governs all of it.

---

## One change, three texts

Follow one small change through a project. An issue is filed:

```text
The web service has no restart policy on Docker Compose and Podman
```

The title names the thing, the defect and where it happens. It asks for nothing. Two hours later a pull request is opened:

```text
Issue #482: Start the web container again when its application stops on its own
```

The body opens with `Closes #482` and lists the tests with numbers. The pull request is merged, and seconds later the forge closes the issue by itself. Everyone following the issue gets a notification, with the same title they saw before. The release note then says it once more, for the user:

```markdown
- The web container starts again when its application stops on its own (#482).
```

One change was described three times, for three readers:

| Where | Text | Reader |
|---|---|---|
| Issue title | The web service has no restart policy on Docker Compose and Podman | Whoever triages |
| Pull request title | Issue #482: Start the web container again when its application stops on its own | The reviewer |
| Release note | The web container starts again when its application stops on its own | The user |

Each wording does its job, but they are three texts. The rule of Chapter 17 makes them one: `fix: #482 Start the web container again when its application stops on its own`, as the pull request title, the commit subject and the release-note line.

## What a maintainer sees first

The issue page is the last place an issue is read. Before anyone opens it, the title has passed through several other places, each showing less than the page:

| Where the title appears | What is usually shown | What the reader decides |
|---|---|---|
| Mail subject | Project, title, number | Open, file or delete |
| Notification list | Title, repository, reason | Read now or later |
| Phone notification | The first few words | Whether to look at all |
| Issue list | Title, labels, age | Pick it up or not |
| `git log --oneline` | Commit subject only | What this commit did |
| Release note | One line per change | Whether to upgrade |
| Search results | Title, maybe a snippet | Whether it is the same bug |

In all of these places the body is absent. The title carries the whole message, or the message does not arrive.

### Why the title must stand alone

A GitHub notification mail carries the repository and the issue title in its subject, and the same subject is reused for every later comment. A drupal.org issue mail does the same for every follower. So the title written on the first day is read every later day, often without the context its author had. "Fix the bug from yesterday" or "Follow-up to the meeting" loses its meaning within a week.

A title that stands alone names the thing in words the reader already knows, states the fact, gives the consequence when the fact alone does not explain it, and fits in one line.

Put the noun the reader recognises first. A phone may show only the first five or six words. "The web service has no restart policy" survives the cut. "Small problem I noticed while testing the plugin" does not.

### Every forge sends the title

On GitHub, people who watch a repository, take part in an issue or are mentioned in it receive notifications. A closing keyword such as `Closes #482` closes the issue at merge, and that close is a notification too. On GitLab (including git.drupalcode.org), the work item title heads each notification and each To-Do entry. On drupal.org, following an issue sends a mail for each new comment, and status changes travel with the title.

A title is not written once and read once. It is written once and read on every notification for the life of the issue.

### Mentions and mirrors

A mention is a notification aimed at one person. On GitHub, any `@name` in an issue, a pull request or a rendered commit can notify the account of that name.

Drupal's commit-message page warns about one trap. The `By:` trailers in Drupal commits must use drupal.org usernames, never the `@username` form, because mirrors such as GitHub may misparse it. A drupal.org username written as `@name` in a mirrored commit becomes a mention of whichever GitHub account has that name, which may be a stranger.

So write a bare `@name` only for a real account you mean to notify. Put roles, placeholders and code in backticks: `` `@reviewer` ``, `` `@types/node` ``. In commit trailers, use the plain username. A title never contains a mention: it is copied into commit subjects, release notes and mail subjects, and every copy can notify someone by accident.

## The title rules

### State the fact, not the request

Name what is broken or what changed, in plain engineering terms. Do not paraphrase the sentence in which someone asked for the change.

| Request (avoid) | Fact (use) |
|---|---|
| Please look at the installer | The browser installer lands on // after the last step |
| Can we support Drupal 11.5? | ShopDemo cannot install on Drupal 11.5 |
| Make the web container better | The web service has no restart policy on Docker Compose and Podman |
| Do what was asked in the meeting | The list of plugins shows old versions when the registry is offline |

A request tells the maintainer what someone wants. A fact tells them what is true, which is what they need to set priority and to spot a duplicate.

### Cause and effect in one sentence

When the fact alone does not explain why it matters, add the cause or the effect after a colon, or with "because" or "so". Three real titles from a large Drupal distribution:

```text
<Distribution> cannot install on Drupal 11.5: core reads the profile recipes key
as a flat list
Browser installer lands on // because the profile finish_url has a leading slash
Use caret constraints with ^11.4 || ^12.0 to allow Drupal 11.5 and Drupal 12
```

Each is one sentence a maintainer can act on without opening the issue. A good test: if the title could be the first line of the release note, the reader of the note will understand it too.

### Human-readable names, never machine names

Machine names are for code, configuration and paths. Titles are for people.

| Machine name (avoid) | Human-readable name (use) |
|---|---|
| `shopdemo_landing` | ShopDemo Landing Page |
| `landing_page` | The Landing page content type |
| `rt_compose_web` | The web service of a stack |

The machine name belongs in the body, where a developer needs it to find the code. Use the project's official title, never a nickname.

### Plan titles

A release has its own issue, the Plan issue (Chapter 5). Its title has one fixed form:

```text
Plan: Release <Project> <version>
```

The prefix sets the issue apart in any list, and the version makes the title unique, so a search for the version finds the plan.

### Patch titles copy the upstream title

A repository of patches against upstream projects gets a pull request for each patch. Its title copies the upstream issue title word for word, inside a fixed grammar:

```text
Add a patch for the <Module> module for <full upstream issue title> (#<id>),
for <Product> <x.y.x>
```

The verb is Add, Change, Update or Remove. The upstream title is not paraphrased or shortened. Anyone who meets the upstream issue can paste its title into the patch repository and find the pull request at once.

### The type prefix

On the GitLab work items of drupal.org projects, the title carries the commit type: `{type}: <Short summary>`. Once the work item has a number, the merge request and the commit use `{type}: #<id> <Short summary>`. The types are Drupal core's nine, adopted in November 2025: `fix`, `feat`, `ci`, `docs`, `perf`, `refactor`, `test`, `task` and `revert`. `task` takes the place that `chore` has in plain Conventional Commits. Chapter 16 covers the types in full.

### Length, case and punctuation

These small rules make titles look alike across a queue:

- One line, 72 characters or fewer, so it survives a mail client and `git log --oneline`.
- Sentence case: a capital at the start and on proper names only.
- No full stop at the end.
- No issue number in the issue title itself. The tracker adds it.
- No mention, no emoji, no URL.
- No vague verb on its own: "fix", "update", "improve" must say what.

## The title is an order

A report and a piece of work are two different titles. When someone finds a bug, the first title states the fact: "Login form rejects user@example.com addresses with a plus sign". When the work is agreed, the title becomes an order: "Fix the login form to accept email addresses with a plus sign". From then on it is an instruction to whoever picks the issue up.

Write that instruction as if ordering a robot. The robot is often real: an AI agent reads the issue, makes the change, writes the commit and opens the merge request. A person reads it the same way. If the title is an exact order, both do the same thing. If it is vague, both guess, and they guess differently.

The shape is always the same: the verb first, then the object, then the scope.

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
| Add | Something that did not exist now exists | `feat` (or `test`, `ci`) | Added |
| Change | Something that exists now behaves or is arranged differently | `refactor`, `perf` or `task` | Changed |
| Update | A dependency, version, patch or generated file moves to a newer state | `task` | Updated |
| Fix | Something that should work does not, and now does | `fix` | Fixed |

People miss the difference between Change and Update. Change is about the project's own behaviour: what a user or developer will notice. Update is about something the project depends on: a library, a core version, a lock file. "Update the payment library from 3.1.0 to 3.2.1" is an update. "Change the payment step to ask for the billing address first" is a change.

The same verbs cover the whole life of a patch: Add when a patch is needed, Change when it is replaced, Update when it is re-rolled after an upstream release, Remove when upstream has released the fix.

### The variants

Each core verb has a few variants. A variant is right when it is more exact than the core verb. It is wrong when it is only another word for the same thing, because two titles for the same kind of work then look different and nobody can search for them together.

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

A few verbs name work that is not a change to the product itself: Document (`docs`), Test (`test`), Release and Plan.

Some verbs never start a title: "Look into", "Investigate", "Check", "Work on", "Various", "Misc", and "Handle" or "Improve" alone. They do not say what will be different when the issue is closed, so neither a person nor an agent can tell when the work is done.

### Five rules for an order

1. **Present-tense imperative.** "Fix", not "Fixed", "Fixes" or "Fixing".
2. **One action per issue.** "Add a Wishlist page and fix the cart total" is two issues: two commit types, two release-note sections, two reverts if they go wrong.
3. **No trailing period.**
4. **A specific object.** "Fix the login" is not specific; "Fix the login redirect loop after a password reset" is.
5. **A measurable scope.** When the scope is a number, give it: "Update the payment library from 3.1.0 to 3.2.1".

A test for an order: give the title to someone who has never seen the project and ask what they would do. If they would ask a question first, the title is not finished.

### Good and bad orders

| Ecosystem | Weak title | Order |
|---|---|---|
| Any | Login broken!! | Fix the login redirect loop after a password reset |
| Any | Fixed the login | Fix the login redirect loop after a password reset |
| npm package | Dependencies | Update express from 4.21.2 to 5.1.0 |
| Python | Support new Python | Add support for Python 3.14 |
| Drupal module | D11 | Update the ShopDemo module to support Drupal ^11.4 |
| Rust crate | Refactoring | Refactor the parser into one module per token kind |
| Docker image | Make image smaller | Change the base image to the slim variant to cut the image from 1.2 GB to 300 MB |
| Mobile app | Crash | Fix the crash when a photo upload is cancelled on Android 16 |

### The life of one line

The words of the order do not stay in the issue. The commit subject repeats them with the type and the number, and the merge request carries the same title. When the release is cut, the same words move under a past-tense heading of the release note.

| The order (issue) | The record (release-note section) |
|---|---|
| Add, Create, Introduce, Enable, Allow, Support | Added |
| Change, Rename, Move, Replace, Refactor, Improve, Simplify, Split, Merge, Disable | Changed |
| Update, Upgrade, Bump, Sync, Re-roll, Refresh | Updated |
| Fix, Correct, Prevent, Handle | Fixed |
| Remove, Delete, Drop | Removed |
| Deprecate | Deprecated |

Projects differ in how far the tense moves. A Drupal release node can keep the commit subject word for word under a heading such as "Fixes since 2.3.1", so a reader can search the issue queue with the line. A Keep a Changelog file moves the line itself into the past.

```text
Issue #482           Fix the coupon total when a coupon is removed from the cart
Commit               fix: #482 Fix the coupon total when a coupon is removed
                     from the cart
CHANGELOG.md         ## [2.4.1] - 2026-12-09
                     ### Fixed
                     - The coupon total is correct again when a coupon is
                       removed from the cart (#482).
```

With news fragments (towncrier style), the fragment carries the past tense:

```text
Issue #91            Update the HTTP client from 0.27 to 0.28
Commit               task: #91 Update the HTTP client from 0.27 to 0.28
changes/91.updated   Updated the HTTP client from 0.27 to 0.28.
```

Nobody wrote the release-note line from scratch. It was written once, as an order, when the work was defined. The order tells the robot what to do; the past tense tells the reader what was done.

## How others title their work

Many projects have written down how a one-line summary should look. They agree on the essentials: name the area, state the change, keep it short.

**Go** asks for a first line prefixed by the affected package, written to complete the sentence "This change modifies Go to _____", as in `math: improve Sin, Cos and Tan precision for very large arguments`. Its security policy asks reporters for the mail subject `Vulnerability: {package name}: {one-line summary}`, a title designed for the inbox.

**MediaWiki** asks for `component: Short subject line`, under 80 characters, in the imperative, with no task IDs or URLs in the subject. Its good example is `rdbms: Avoid infinite loop on null input`; its bad one is `Fix crash`, which is true of thousands of commits.

**Deno**'s pull request template asks for `type(scope): message`, such as `feat(cli): add --env-file flag to deno run`, and names `fix #7123` as a bad title. A number is not a description.

**Projects with several branches** say which branch a change targets. Symfony puts the component in brackets (`[HttpClient] Add support for streaming large responses`) and the branch in a `Branch?` row of the template. Laravel and Joomla put the branch in the title (`[6.2] Deprecate CMS Crypt package`). Django puts it on backport commits only (`[1.3.x] Fixed #17028 -- ...`).

**Kubernetes** keeps the title and the note apart. Every pull request answers "Does this PR introduce a user-facing change?" with a release-note block written "in the past tense". A pull request without it gets the label `do-not-merge/release-note-label-needed`. The book's rule (Chapter 17) keeps one summary for all three places instead. Both avoid the real failure: a release note rebuilt from titles never written for users.

| Project | Title or subject form | Issue or branch in the subject |
|---|---|---|
| Drupal core | `type: #id Summary` | Issue number |
| Go | `pkg: lowercase change` | No, `Fixes #N` in the body |
| MediaWiki | `component: Subject` | No, `Bug: T123` footer |
| Deno | `type(scope): message` | No, never only a number |
| Symfony | `[Component] Imperative` | Branch in the template |
| Laravel, Joomla | `[branch] Summary` | Branch |
| Kubernetes | `area: summary` | No, note is separate |
| Linux kernel | `subsystem: summary phrase` | No, `Closes:` tags |

## Good and bad titles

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

### Commit and pull request titles

| Bad | Good |
|---|---|
| `fixed stuff` | `fix: #482 Keep alt text when a product is duplicated` |
| `chore: deps` | `task: #490 Update the payment library from 3.1.0 to 3.2.1` |
| `Update README.md` | `docs: #495 Explain the coupon settings in the README` |
| `WIP` | Not a title; open the pull request as a draft instead |
| `feat: new things` | `feat: #501 Add a Wishlist page for signed-in customers` |
| `Merge branch 'main' into fix` | Not a summary; rebase or let the forge write the merge |

Each good title can become the release-note line with no rewriting.

## What to take away

- People meet an issue as a notification, so the title must stand alone.
- State the fact, not the request, with cause and effect in one sentence when needed.
- Use human-readable names, never machine names, and never a mention.
- Once the work is agreed, the title is an order: verb first, then the object, then the scope.
- Add, Change, Update and Fix carry almost all the work, with Remove beside them.
- The order's words travel to the commit and the release note, where a past-tense heading says the work is done.

## Further reading

- Drupal: the format of the Git commit message. https://www.drupal.org/node/3586390
- Go: contribution guide. https://go.dev/doc/contribute
- MediaWiki: commit message guidelines. https://www.mediawiki.org/wiki/Gerrit/Commit_message_guidelines
- Kubernetes: release notes guide. https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md
- Linux kernel: submitting patches. https://www.kernel.org/doc/html/latest/process/submitting-patches.html
