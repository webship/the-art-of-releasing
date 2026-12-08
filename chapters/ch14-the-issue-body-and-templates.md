# Chapter 14: The Issue Body and Its Templates

---

The title decides whether an issue is opened. The body decides what happens after that. A good body lets a maintainer reproduce the problem, judge the proposed fix, see what work remains and, at the end, lift a line straight into the release note. A poor body starts a conversation of questions that could have been answered on the first day.

Templates exist so that nobody has to remember all of that. This chapter walks through the templates I use on three forges: the drupal.org issue summary, the five Webship `.gitlab` work-item templates, and the GitHub issue and pull request bodies of the Webship repositories. Then it sets them beside the templates of other projects (Ubuntu, Fedora, Joomla, Symfony, PrestaShop, Magento and Kubernetes) and ends with templates you can copy, as GitHub issue forms and as GitLab Markdown.

---

## The drupal.org issue summary template

Drupal has used a fixed issue summary template for many years. Its sections, in order, from the drupal.org documentation page:

1. **Problem/Motivation:** "Why the issue was filed, steps to reproduce the problem, etc."
2. **Steps to reproduce:** with "exact versions used".
3. **Proposed resolution:** "a summary should explain why a change is needed".
4. **Remaining tasks:** "reviews needed, tests to be written or run, documentation to be written, etc."
5. **User interface changes.**
6. **Introduced terminology.**
7. **API changes.**
8. **Data model changes:** changes that "would make stored data on an existing site incompatible".
9. **Release notes snippet:** "Major and critical issues should have a snippet that can be pulled into the release notes."
10. **Original report by [username]:** "Use rarely."

The template is written for two readers at once. The first is the reviewer of today, who needs the problem, the steps and the proposal. The second is the reader of the release note months later, who needs the user interface, API and data model changes and the snippet. The snippet is the detail I admire most. It means the release note is drafted while the change is fresh, by the people who made it, and not reconstructed at release time by someone tired.

Drupal backs the template with issue tags that act as work orders. *Needs release note* means a contributor writes the snippet in the summary and removes the tag. *Needs change record* means a contributor drafts the change record. *Needs tests* points to the "write tests" task. A tag names the missing release artefact, and the artefact is produced in the issue before the commit.

### The house version

On drupal.org I file every issue with the same eight sections, in this order:

```text
Problem/Motivation
  Steps to reproduce
Proposed resolution
Remaining tasks
User interface changes
API changes
Data model changes
Release notes snippet
```

The Remaining tasks are the fifteen Checkpoints of Chapter 15, each line marked ✅ done, ❌ not done or ➖ not applicable. The issue body is edited over its lifetime: a mark turns from ❌ to ✅ when the work behind it happens, and the Release line ends with a link to the release node. Sections with nothing to say keep `N/A`, so a reader knows the question was asked and answered, not forgotten.

The house style for each section is short:

| Section | Length | Content |
|---|---|---|
| Problem/Motivation | 2 to 4 sentences | What is broken, for whom, with the exact error text |
| Steps to reproduce | 2 or 3 numbered steps | From a clean install, with versions |
| Proposed resolution | 1 or 2 sentences or bullets | The file, method or setting that changes |
| Remaining tasks | 15 marked lines | ✅ / ❌ / ➖ |
| UI, API, data model | One line each | `N/A` when nothing changes |
| Release notes snippet | One line | The sentence the release note will carry |

### A real example: the install bug

Below is a real issue from the large Drupal distribution I have released since 2016, filed on 2026-11-25 when Drupal 11.5 changed how it reads an install profile. The product name is replaced by `<distribution>`. The title:

```text
<Distribution> cannot install on Drupal 11.5: core reads the profile recipes key
as a flat list
```

The body, as Markdown (drupal.org stores it as HTML):

```markdown
### Problem/Motivation

`<distribution>.info.yml` declares
`recipes: {required: [], default: [drupal/<distribution>_starter]}` for Recipe
Installer Kit. Drupal 11.5 reads a profile's `recipes:` key itself, as a flat
list it applies in `install_profile_modules()`, so the install dies with
`TypeError: Recipe::createFromDirectory(): Argument #1 ($path) must be of type
string, array given`, called from `recipe_installer_kit/src/Hooks.php:341`.

#### Steps to reproduce

1. Install <Distribution> from the `11.0.x` branch on Drupal 11.5.0-beta1.

### Proposed resolution

- Drop the `recipes:` key from `<distribution>.info.yml`, as the Drupal CMS
  installer does.
- Apply the site template through a wrapper around RecipeKit's
  `applyRecipes()` that falls back to the starter template when no template
  was chosen.

### Remaining tasks

- ✅ File an issue about this project
- ❌ Addition/Change/Update/Fix to this project
- ❌ Testing to ensure no regression
- ❌ Automated unit/functional testing coverage
- ❌ Developer Documentation support on feature change/addition
- ❌ User Guide Documentation support on feature change/addition
- ❌ UX/UI designer responsibilities
- ❌ Accessibility and Readability
- ❌ Reviewed by a human
- ❌ Code review by maintainers
- ❌ Full testing and approval
- ❌ Credit contributors
- ❌ Review with the product owner
- ❌ Update Release Notes
- ❌ Release

### API changes

- N/A

### Data model changes

- N/A

### Release notes snippet

- Install on Drupal 11.5: the profile no longer declares `recipes:` in its
  info file.

AI-Generated: Yes
```

What makes it work:

- **The problem is two sentences** and quotes the exact `TypeError` with the file and line that raised it. Anyone who meets the same error can find this issue by searching for it.
- **The reproduction is one step,** because one step is enough. Nobody is asked to guess the version: the branch and the core release are named.
- **The resolution is two bullets** that name the file and the function. A reviewer can judge it before reading the diff.
- **Every Remaining task is present.** Only the first is ✅ on the day of filing. The rest wait for the work.
- **API and data model say `N/A`** in so many words.
- **The release notes snippet is one line,** written for a site owner, not for a developer.
- **AI use is disclosed** with `AI-Generated: Yes`. The disclosure belongs in issues, commits and merge requests, never in the release note itself (Chapter 16).

The fix shipped in the distribution's 11.0.5 release, whose note carries the line `fix: #3641667 <Distribution> cannot install on Drupal 11.5: core reads the profile recipes key as a flat list; the browser installer keeps its session token after the account step.` The issue title and the release-note line are the same sentence, which is the rule of Chapter 17.

## The Webship `.gitlab` templates: five files

The Webship modules and themes on drupal.org keep their issue queue as GitLab work items on git.drupalcode.org, not as drupal.org nodes. Work items render Markdown, not HTML, so the drupal.org template cannot be pasted there. Each Webship project ships five issue templates in `.gitlab/issue_templates/`, one per kind of change:

| Template | Use it for | Second Checkpoint line | Title type |
|---|---|---|---|
| `update.md` | Third-party components, core bumps | Update for used third party components | `task` (often `chore`) |
| `addition.md` | A new supported feature | Addition for a new supported feature | `feat` |
| `change.md` | Code or configuration changes | Change to current code or configurations | `refactor` or `task` |
| `fix.md` | A bug | Fix bugs in code | `fix` |
| `documentation.md` | Documentation | Add/Change/Fix Documentation | `docs` |

The kind of change is chosen once, when the template is picked, and the same kind becomes the type in the title, in the merge request and in the commit. A reporter who picks `fix.md` has already written half of `fix: #<id> Summary`.

### What the four main templates hold

The `update`, `addition`, `change` and `fix` templates share one shape:

```markdown
### Problem/Motivation

### Proposed resolution


### Checkpoints
- [x] File an issue
- [ ] Update for used third party components
- [ ] Testing to ensure no regression
- [ ] Automated unit testing coverage
- [ ] Automated functional testing coverage
- [ ] UX/UI designer responsibilities
- [ ] Readability
- [ ] Accessibility
- [ ] Performance
- [ ] Security
- [ ] Documentation
- [ ] Reviewed by human
- [ ] Code review by maintainers
- [ ] Full testing and approval
- [ ] Credit contributors
- [ ] Review with the product owner
- [ ] Release Notes
- [ ] Release

### API changes


### Data model changes


### Release notes snippet
```

This Checkpoints list has eighteen lines, not fifteen. It splits unit and functional coverage, and lists Readability, Accessibility, Performance and Security separately. The `documentation.md` template has a shorter list of ten lines, with `Copywriting Review by maintainers` in place of code review. Chapter 15 explains how these lists relate to the fifteen-line standard.

### Only the fix template has steps, and they are Gherkin

Only `fix.md` carries a Steps to reproduce block, under Problem/Motivation. It is a code block with a Gherkin skeleton:

```gherkin
  Given
   When
   Then
```

This is not decoration. I have written behaviour-driven tests since 2016, and update instructions in Gherkin since 2017. A bug report written as Given/When/Then is already half of the automated test that will prove the fix. Here is the skeleton filled in for a sample shop:

```gherkin
Given I am logged in as "editor1"
  And the "ShopDemo Cart" block is placed in the sidebar
 When I add the product "Blue Mug" to the cart
  And I log out
  And I log in as "user@example.com"
 Then I should not see "Blue Mug" in the "ShopDemo Cart" block
```

The reporter writes what they did and what they expected. The developer copies the scenario into the functional suite, watches it fail, fixes the code and watches it pass. Chapter 11 covers that loop.

## GitHub issue and pull request bodies

On GitHub the Webship repositories use a shorter body. The drupal.org sections for user interface, API, data model and release notes snippet do not appear, and the ✅ / ❌ / ➖ marks become GitHub task-list boxes. This is the issue template that ships in github.com/webship/workspace today:

```markdown
---
name: Issue
about: Report a problem, or propose an addition, change, update or fix
---

### Problem/Motivation

<!-- What is wrong or missing: the page, command or setting, and the exact
error text or value. -->

#### Steps to reproduce

<!-- 1. ...
2. ...
3. ... -->

### Proposed resolution

<!-- What should change, naming the file, command or setting. -->

### Checkpoints
- [ ] File an issue about this project
- [ ] Addition/Change/Update/Fix to this project
- [ ] Testing to ensure no regression
- [ ] Automated unit/functional testing coverage
- [ ] Developer Documentation support on feature change/addition
- [ ] User Guide Documentation support on feature change/addition
- [ ] UX/UI designer responsibilities
- [ ] Accessibility and Readability
- [ ] Reviewed by a human
- [ ] Code review by maintainers
- [ ] Full testing and approval
- [ ] Credit contributors
- [ ] Review with the product owner
- [ ] Update Release Notes
- [ ] Release
```

The comments inside the template are instructions to the reporter. They disappear from the rendered issue, so they cost the reader nothing.

### The pull request body

A Webship pull request body has four parts, always in this order:

1. `Closes #<id>`, so the merge closes the issue and notifies its followers.
2. What changes, in two or three plain sentences, then the detail by file when it helps.
3. The proof: what was run and what it gave, with numbers.
4. The Checkpoints, as the last section.

The repository template says it in one comment:

```markdown
Closes #

<!-- What changes, in two or three plain sentences, and one line of proof:
what was run, and what it gave. -->

### Checkpoints
- [ ] File an issue about this project
- [ ] Addition/Change/Update/Fix to this project
...
- [ ] Release
```

The proof is where most pull requests in the world are weakest. "Tests pass" is a claim. "`runtime-services.test.js` 14/14 (2 fail without the change); all `runtime-*.test.js` and `dashboard-runtime.test.js` 182/182; `cmd-smoke-test.sh` 308/308" is evidence: it names the suites, gives the counts, and shows that the new tests fail without the change, so they test something. That line comes from pull request #1100, the case study of Chapter 13.

### Rules that apply on every forge

The submission guidelines the Webship issue agents follow are the same on drupal.org, GitLab and GitHub:

- **Search first,** open and closed issues included. Comment on an existing issue instead of opening a duplicate.
- **One issue per problem,** each with its own merge request.
- **Never file a security vulnerability in a public queue.** Use the project's private channel (Chapter 24).
- **Reproduce on the latest development branch** before filing; the bug may already be fixed.
- **Name the environment:** the product version, the language runtime, the database, and the browser when the problem is visual.
- **Quote the evidence:** the exact error, log line or stack trace in a code block, and a screenshot for anything visual.
- **Never rewrite someone else's issue.** Add a comment instead.

## Beside: how others shape the body

Other projects have arrived at templates with the same purpose and different emphasis. Four of them are worth studying closely.

### Ubuntu: the risk paragraph

Every Ubuntu Stable Release Update (a fix to an already released version) carries a bug template with four sections:

- **[ Impact ]:** "An explanation of the effects of the bug on users and justification for backporting the fix to the stable release."
- **[ Test Plan ]:** "detailed instructions how to reproduce the bug", with automated tests preferred.
- **[ Where problems could occur ]:** "Think about what the upload changes in the software." The risk must never be written as "None" or "Low".
- **[ Other Info ].**

The third section is the best risk paragraph I know. It forces the author to imagine how the fix could break something, and it forbids the easy answer. A Webship issue has no such section. When a change touches a stable line that many sites run, I now write the same thought into the Proposed resolution: what else this could affect, and how we would see it.

### Fedora: the contingency plan

Fedora turns large features into change proposals, either Self-Contained or System-Wide. A System-Wide change must state a test plan, a contingency plan and the upgrade impact. The steering committee (FESCo) votes on it, and after approval the Program Manager files trackers, including an issue in the Release Notes repository. The release note starts at proposal time, not at release time.

A contingency plan answers the question every release manager asks too late: if this is not ready on the day, what do we ship instead? Writing it at proposal time is cheap. Discovering the lack of one in the week of the release is expensive.

### Pull request templates: Joomla, Symfony, PrestaShop, Magento

Four PHP projects show four shapes of pull request template:

| Project | Shape | Notable fields |
|---|---|---|
| Joomla | Headed sections | "Pull Request resolves # .", Generative AI policy checkbox, Testing Instructions, Actual result BEFORE, Expected result AFTER |
| Symfony | Question and answer table | Branch?, Bug fix?, New feature?, Deprecations?, Issues, License |
| PrestaShop | Question and answer table | Type, Category, BC breaks, Deprecations, How to test, UI Tests, Fixed issue, Sponsor company |
| Magento | Headed sections | Description (*), Related Pull Requests, Fixed Issues, Manual testing scenarios (*) |

Symfony's table, verbatim:

```markdown
| Q             | A
| ------------- | ---
| Branch?       | 8.3 for features / 7.4, 8.1, 8.2 for bug fixes
| Bug fix?      | yes/no
| New feature?  | yes/no
| Deprecations? | yes/no
| Issues        | Fix #...
| License       | MIT
```

Each template encodes what its maintainers have learned to ask. Joomla's "Actual result BEFORE" and "Expected result AFTER" make the tester's job explicit. Joomla also asks the author to tick a Generative AI policy checkbox. PrestaShop's opens with a warning to send security problems by mail instead, and carries a "Sponsor company" field so that paid work is credited to the company that paid for it. Magento's "Fixes magento/magento2#\<issue_number>" links the issue in a form the forge understands. Symfony's table can be read in five seconds.

The Webship pull request template is shorter than all four. It relies on the issue for the problem and the steps, and on the Checkpoints for the questions the others ask in their tables: tests, documentation, accessibility, review.

### Kubernetes: the release note inside the pull request

Kubernetes asks every pull request one question: "Does this PR introduce a user-facing change?" The answer is a fenced block in the pull request body whose info string is `release-note`, holding either the note or the word `NONE`. Without it, a bot adds the label `do-not-merge/release-note-label-needed`. The guide asks for notes "in the past tense", "relevant to the end user", and with "action required" for upgrade steps. The content of the block looks like this:

```text
Fixed a bug that prevents dry-run from being honored for the pod/eviction
sub-resource.
```

The release team then compiles these blocks into the changelog of each version and into relnotes.k8s.io, a searchable site of every note. This is the same idea as Drupal's Release notes snippet, enforced by a bot instead of by a tag.

### Issue forms

GitHub can also show a template as a form, written in YAML, with fields that can be marked required. Joomla, for example, ships `bug.yml` and `a11y_issue.yml` beside a Markdown feature request. A form stops a reporter from deleting a section, and it can pre-fill text such as a Gherkin skeleton. The cost is flexibility: a form is harder to edit later, and the Checkpoints in it are ticked once, at filing. I give a form below for the fix template, because the steps matter most there, and keep Markdown for the others.

### A comparison

| Project | Problem | Steps | Risk or contingency | Release note in the body |
|---|---|---|---|---|
| Drupal | Problem/Motivation | Yes, with versions | Data model changes | Release notes snippet |
| Webship (drupal.org) | Problem/Motivation | Yes | API and data model | Release notes snippet |
| Webship (GitHub) | Problem/Motivation | Yes | In the resolution | Drafted with the release |
| Ubuntu SRU | [ Impact ] | [ Test Plan ] | [ Where problems could occur ] | No |
| Fedora change | Proposal | Test plan | Contingency plan | Release Notes tracker |
| Kubernetes PR | Description | No | No | `release-note` block |
| Joomla PR | Summary of Changes | Testing Instructions | No | No |

## Templates you can copy

The templates below use the fifteen Checkpoints that this book takes as the standard (Chapter 15). Replace ShopDemo and the sample names with your own. Chapter 27 collects these and the other templates of the book in one place.

### A GitHub issue form for fixes

Save as `.github/ISSUE_TEMPLATE/fix.yml`:

```yaml
name: Fix
description: Report a defect, with the steps to reproduce it
title: "fix: "
labels: ["bug"]
body:
  - type: markdown
    attributes:
      value: >
        Search open and closed issues first. Never report a security
        problem here: use the private channel in SECURITY.md.
  - type: textarea
    id: problem
    attributes:
      label: Problem/Motivation
      description: >
        What is wrong, for whom, and the exact error text or value.
        Two to four sentences.
    validations:
      required: true
  - type: textarea
    id: steps
    attributes:
      label: Steps to reproduce
      description: From a clean install, with the versions used.
      render: gherkin
      value: |
        Given
         When
         Then
    validations:
      required: true
  - type: input
    id: version
    attributes:
      label: Version
      placeholder: "ShopDemo 2.4.0, PHP 8.5, PostgreSQL 18"
    validations:
      required: true
  - type: textarea
    id: resolution
    attributes:
      label: Proposed resolution
      description: What should change, naming the file, command or setting.
  - type: textarea
    id: snippet
    attributes:
      label: Release notes snippet
      description: One line, written for the user. Leave empty if unsure.
  - type: checkboxes
    id: checkpoints
    attributes:
      label: Checkpoints
      options:
        - label: File an issue about this project
        - label: Addition/Change/Update/Fix to this project
        - label: Testing to ensure no regression
        - label: Automated unit/functional testing coverage
        - label: Developer Documentation support on feature change/addition
        - label: User Guide Documentation support on feature change/addition
        - label: UX/UI designer responsibilities
        - label: Accessibility and Readability
        - label: Reviewed by a human
        - label: Code review by maintainers
        - label: Full testing and approval
        - label: Credit contributors
        - label: Review with the product owner
        - label: Update Release Notes
        - label: Release
```

### A GitHub pull request template

Save as `.github/PULL_REQUEST_TEMPLATE.md`:

```markdown
Closes #

<!-- What changes, in two or three plain sentences. -->

### Tests

<!-- What was run, and what it gave, with counts. Say which new tests fail
without the change. Example: "unit 14/14 (2 fail without the change);
browser suite 37 scenarios, 412 steps, all passed". -->

<!-- If AI wrote part of the change, add the line: AI-Generated: Yes -->

### Checkpoints
- [x] File an issue about this project
- [ ] Addition/Change/Update/Fix to this project
- [ ] Testing to ensure no regression
- [ ] Automated unit/functional testing coverage
- [ ] Developer Documentation support on feature change/addition
- [ ] User Guide Documentation support on feature change/addition
- [ ] UX/UI designer responsibilities
- [ ] Accessibility and Readability
- [ ] Reviewed by a human
- [ ] Code review by maintainers
- [ ] Full testing and approval
- [ ] Credit contributors
- [ ] Review with the product owner
- [ ] Update Release Notes
- [ ] Release
```

### A GitLab issue template for fixes

Save as `.gitlab/issue_templates/fix.md`. GitLab and GitHub both accept tilde fences, which keeps the Gherkin block readable inside the template:

```markdown
### Problem/Motivation

<!-- What is wrong, for whom, and the exact error text or value. -->

#### Steps to reproduce

~~~gherkin
Given
 When
 Then
~~~

<!-- Versions: product, runtime, database, browser. -->

### Proposed resolution

<!-- What should change, naming the file, command or setting. -->

### Checkpoints
- [x] File an issue about this project
- [ ] Addition/Change/Update/Fix to this project
- [ ] Testing to ensure no regression
- [ ] Automated unit/functional testing coverage
- [ ] Developer Documentation support on feature change/addition
- [ ] User Guide Documentation support on feature change/addition
- [ ] UX/UI designer responsibilities
- [ ] Accessibility and Readability
- [ ] Reviewed by a human
- [ ] Code review by maintainers
- [ ] Full testing and approval
- [ ] Credit contributors
- [ ] Review with the product owner
- [ ] Update Release Notes
- [ ] Release

### User interface changes

N/A

### API changes

N/A

### Data model changes

N/A

### Release notes snippet

<!-- One line, written for the user. -->
```

For `update.md`, `addition.md`, `change.md` and `documentation.md`, drop the Steps to reproduce block and keep the rest. If your project wants the risk paragraph that Ubuntu asks for, add a section after Proposed resolution:

```markdown
### Where problems could occur

<!-- What else this change touches, and how we would notice if it broke.
"None" and "Low" are not answers. -->
```

### A GitLab merge request template

Save as `.gitlab/merge_request_templates/default.md`. The title of the merge request is `type: #<id> Summary`, the same string as the commit subject:

```markdown
Closes #

<!-- What changes, in two or three plain sentences. -->

### Tests

<!-- The pipeline URL, and the counts from each job that matters. -->

<!-- AI-Generated: Yes, if AI wrote part of the change. -->

### Checkpoints
- [x] File an issue about this project
- [ ] Addition/Change/Update/Fix to this project
- [ ] Testing to ensure no regression
- [ ] Automated unit/functional testing coverage
- [ ] Developer Documentation support on feature change/addition
- [ ] User Guide Documentation support on feature change/addition
- [ ] UX/UI designer responsibilities
- [ ] Accessibility and Readability
- [ ] Reviewed by a human
- [ ] Code review by maintainers
- [ ] Full testing and approval
- [ ] Credit contributors
- [ ] Review with the product owner
- [ ] Update Release Notes
- [ ] Release
```

Chapter 28 turns these templates into a step-by-step method, and Appendix D holds them as files you can copy.

## Chapter Summary

- The body of an issue serves two readers: the reviewer of today and the reader of the release note later. Drupal's issue summary template serves both, and its Release notes snippet section drafts the note while the change is fresh.
- On drupal.org I use eight sections, the fifteen Remaining tasks marked ✅ / ❌ / ➖, `N/A` for sections with nothing to say, and `AI-Generated: Yes` where AI took part.
- The real install-bug issue shows the house style: two sentences with the exact error, one step, two bullets, a one-line snippet that became the release-note line.
- Webship work items on GitLab use five templates (update, addition, change, fix, documentation). The template picks the commit type, and only the fix template asks for steps, as Gherkin.
- GitHub issues use Problem/Motivation, Steps, Proposed resolution and Checkpoints. Pull requests use `Closes #`, what changes, tests with counts, and Checkpoints last.
- Ubuntu's [Where problems could occur] and Fedora's contingency plan add the risk thinking that most issue templates lack. Kubernetes puts the release note inside the pull request and blocks the merge until it is there.
- Copy the issue form, the pull request template and the GitLab templates above, and adjust the fields to what your maintainers need to ask.

## Further reading

- Drupal, Issue summary template: the ten sections. https://www.drupal.org/node/1155816
- Drupal, Write a release note for an issue: the *Needs release note* task. https://www.drupal.org/community/contributor-guide/task/write-a-release-note-for-an-issue
- Drupal, Draft a change record: the *Needs change record* task. https://drupal.org/contributor-tasks/draft-change-record
- Drupal, Write tests: the *Needs tests* task. https://drupal.org/contributor-tasks/write-tests
- Webship Workspace issue #1095 and pull request #1100: the GitHub body in practice. https://github.com/webship/workspace/pull/1100
- Webship Workspace repository: the `.github` issue and pull request templates. https://github.com/webship/workspace
- Ubuntu, SRU bug template: Impact, Test Plan, Where problems could occur. https://ubuntu.com/project/docs/SRU/reference/bug-template/
- Fedora, Changes policy: Self-Contained and System-Wide changes. https://docs.fedoraproject.org/lt/operations/changes_policy/
- Fedora, Changes rationale: the test plan and contingency plan. https://docs.fedoraproject.org/bg/operations/changes_rationale/
- Joomla, Pull request template. https://github.com/joomla/joomla-cms/blob/6.2-dev/.github/PULL_REQUEST_TEMPLATE.md
- Joomla, Repository with its issue templates. https://github.com/joomla/joomla-cms
- Symfony, Pull request template. https://raw.githubusercontent.com/symfony/symfony/8.2/.github/PULL_REQUEST_TEMPLATE.md
- PrestaShop, Pull request template. https://github.com/PrestaShop/PrestaShop/blob/develop/.github/PULL_REQUEST_TEMPLATE.md
- Magento, Pull request template. https://github.com/magento/magento2/blob/2.4-develop/.github/PULL_REQUEST_TEMPLATE.md
- Kubernetes, Release notes guide: the release-note block. https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md
- Kubernetes, Release notes site. https://relnotes.k8s.io/
