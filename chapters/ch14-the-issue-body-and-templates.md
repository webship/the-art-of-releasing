# Chapter 14: The Issue Body and Its Templates

An issue for ShopDemo says: "The cart is broken after the update. Please fix." The maintainer asks which update. The reporter answers two days later: 2.4.0. The maintainer asks for the steps. Another day passes. A week after filing, nobody has yet written a line of code, and the release that could have carried the fix has left without it.

The title decides whether an issue is opened. The body decides what happens next. A good body lets a maintainer reproduce the problem, judge the proposed fix, see what work remains and, at the end, lift a line straight into the release note. Templates exist so nobody has to remember all of that. This chapter walks through the drupal.org issue summary, templates per kind of change on GitLab, and the GitHub issue and pull request bodies. Then it sets them beside the templates of other projects and ends with templates you can copy.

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

The template serves two readers. Today's reviewer needs the problem, the steps and the proposal. The reader of the release note, months later, needs the interface, API and data model changes and the snippet.

The snippet is the strongest part. The release note is drafted while the change is fresh, by the people who made it, not rebuilt at release time by someone tired.

Drupal backs the template with issue tags that act as work orders. *Needs release note* means a contributor writes the snippet and removes the tag. *Needs change record* means a contributor drafts the change record. *Needs tests* points to the "write tests" task. The tag names the missing artefact, and the artefact is made in the issue before the commit.

### A shorter team version

A team can keep eight of the sections, in this order:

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

The Remaining tasks are the fifteen Checkpoints of Chapter 15, each marked ✅ done, ❌ not done or ➖ not applicable. The body is edited over the issue's life: a mark turns from ❌ to ✅ when the work behind it happens. Sections with nothing to say keep `N/A`, so a reader knows the question was asked and answered, not forgotten.

Keep each section short:

| Section | Length | Content |
|---|---|---|
| Problem/Motivation | 2 to 4 sentences | What is broken, for whom, with the exact error text |
| Steps to reproduce | 2 or 3 numbered steps | From a clean install, with versions |
| Proposed resolution | 1 or 2 sentences or bullets | The file, method or setting that changes |
| Remaining tasks | 15 marked lines | ✅ / ❌ / ➖ |
| UI, API, data model | One line each | `N/A` when nothing changes |
| Release notes snippet | One line | The sentence the release note will carry |

### A real example: the install bug

This issue comes from a large Drupal distribution, filed on 2026-11-25 when Drupal 11.5 changed how it reads an install profile. The product name is replaced. The title:

```text
<Distribution> cannot install on Drupal 11.5: core reads the profile recipes key
as a flat list
```

The body, as Markdown (drupal.org stores it as HTML), with the Remaining tasks cut to their first lines:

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
- ...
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

Why it works:

- **The problem is two sentences** and quotes the exact `TypeError` with the file and line. Anyone who meets the same error finds this issue by searching for it.
- **The reproduction is one step,** because one is enough, and it names the branch and the core release.
- **The resolution is two bullets** that name the file and the function. A reviewer can judge it before reading the diff.
- **Only the first Remaining task is ✅** on the day of filing. The rest wait for the work.
- **API and data model say `N/A`** in so many words.
- **The snippet is one line,** written for a site owner, not for a developer.
- **AI use is disclosed** with `AI-Generated: Yes`. The disclosure belongs in issues, commits and merge requests, never in the release note itself (Chapter 16).

The fix shipped in the distribution's 11.0.5 release, whose note carries the issue title as its line. The issue title and the release-note line are the same sentence: the rule of Chapter 17.

## One template per kind of change

On GitLab, including the work items of git.drupalcode.org, issues render Markdown, not HTML, so the drupal.org template cannot be pasted in. A project can ship one template per kind of change in `.gitlab/issue_templates/`:

| Template | Use it for | Title type |
|---|---|---|
| `update.md` | Third-party components, core bumps | `task` |
| `addition.md` | A new supported feature | `feat` |
| `change.md` | Code or configuration changes | `refactor` or `task` |
| `fix.md` | A bug | `fix` |
| `documentation.md` | Documentation | `docs` |

The kind of change is chosen once, with the template, and becomes the type in the title, the merge request and the commit. A reporter who picks `fix.md` has already written half of `fix: #<id> Summary`.

The templates share one shape: Problem/Motivation, Proposed resolution, the Checkpoints, API changes, Data model changes and Release notes snippet. A project can lengthen the Checkpoints, for example by splitting unit and functional coverage, or listing Performance and Security apart. A documentation template can use a shorter list with a copywriting review in place of code review. Chapter 15 explains how such lists relate to the fifteen-line standard.

### Steps to reproduce as Gherkin

Only the fix template needs Steps to reproduce. Make it a Gherkin skeleton:

```gherkin
  Given
   When
   Then
```

A bug report in Given / When / Then is already half of the automated test that will prove the fix. The skeleton filled in for a sample shop:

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

On GitHub a shorter body is common. The sections for interface, API, data model and snippet are left out, and the ✅ / ❌ / ➖ marks become task-list boxes:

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

The comments in the template are instructions to the reporter. They do not render, so they cost the reader nothing.

### The pull request body

A pull request body has five parts, in this order:

1. `Closes #<id>`, so the merge closes the issue and notifies its followers.
2. What changes, in two or three plain sentences, then detail by file when it helps.
3. The proof: what was run and what it gave, with numbers.
4. `AI-Generated: Yes`, when AI wrote part of the change.
5. The Checkpoints, always last.

The proof is where most pull requests are weakest. "Tests pass" is a claim. "`cart.test.js` 14/14 (2 fail without the change); smoke test 120/120" is evidence. It names the suites, gives the counts, and shows the new tests fail without the change, so they test something.

### Rules on every forge

The submission rules are the same on drupal.org, GitLab and GitHub:

- **Search first,** open and closed issues included. Comment on an existing issue instead of opening a duplicate.
- **One issue per problem,** each with its own merge request.
- **Never file a security vulnerability in a public queue.** Use the project's security contact (Chapter 24).
- **Reproduce on the latest development branch** before filing; the bug may already be fixed.
- **Name the environment:** the product version, the runtime, the database, and the browser when the problem is visual.
- **Quote the evidence:** the exact error, log line or stack trace in a code block, and a screenshot for anything visual.
- **Never rewrite someone else's issue.** Add a comment instead.

## How others shape the body

### Ubuntu: the risk paragraph

Every Ubuntu Stable Release Update (a fix to an already released version) carries a bug template with four sections:

- **[ Impact ]:** "An explanation of the effects of the bug on users and justification for backporting the fix to the stable release."
- **[ Test Plan ]:** "detailed instructions how to reproduce the bug", with automated tests preferred.
- **[ Where problems could occur ]:** "Think about what the upload changes in the software." The risk must never be written as "None" or "Low".
- **[ Other Info ].**

The third section makes the author imagine how the fix could break something, and forbids the easy answer. Most issue templates have no such section. When a change touches a stable line that many sites run, write the same thought into the Proposed resolution: what else this could affect, and how the team would see it.

### Fedora: the contingency plan

Fedora turns large features into change proposals, Self-Contained or System-Wide. A System-Wide change must state a test plan, a contingency plan and the upgrade impact. After approval, trackers are filed, including an issue in the Release Notes repository, so the release note starts at proposal time.

A contingency plan answers the question every release manager asks too late: if this is not ready on the day, what ships instead? Writing it at proposal time is cheap. Finding you have none in release week is expensive.

### Pull request templates: Joomla, Symfony, PrestaShop, Magento

| Project | Shape | Notable fields |
|---|---|---|
| Joomla | Headed sections | Generative AI policy checkbox, Testing Instructions, Actual result BEFORE, Expected result AFTER |
| Symfony | Question and answer table | Branch?, Bug fix?, New feature?, Deprecations?, Issues, License |
| PrestaShop | Question and answer table | Type, Category, BC breaks, How to test, Fixed issue, Sponsor company |
| Magento | Headed sections | Description, Related Pull Requests, Fixed Issues, Manual testing scenarios |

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

Each template holds what its maintainers learned to ask. Joomla's "Actual result BEFORE" and "Expected result AFTER" make the tester's job explicit. PrestaShop's "Sponsor company" field credits paid work to the company that paid for it. Symfony's table can be read in five seconds.

### Kubernetes: the release note inside the pull request

Kubernetes asks every pull request: "Does this PR introduce a user-facing change?" The answer is a fenced block whose info string is `release-note`, holding the note or the word `NONE`. Without it, a bot adds the label `do-not-merge/release-note-label-needed`. Notes are written "in the past tense" and kept "relevant to the end user":

```text
Fixed a bug that prevents dry-run from being honored for the pod/eviction
sub-resource.
```

The release team compiles these blocks into the changelog of each version and into relnotes.k8s.io. It is Drupal's Release notes snippet, enforced by a bot instead of a tag.

### Issue forms

GitHub can show a template as a form, written in YAML, with required fields. A form stops a reporter from deleting a section and can pre-fill text such as a Gherkin skeleton. The cost is flexibility: a form is harder to edit later, and its checkboxes are ticked once, at filing. A good split is a form for fixes, where the steps matter most, and Markdown for the rest.

### A comparison

| Project | Problem | Steps | Risk or contingency | Release note in the body |
|---|---|---|---|---|
| Drupal | Problem/Motivation | Yes, with versions | Data model changes | Release notes snippet |
| Ubuntu SRU | [ Impact ] | [ Test Plan ] | [ Where problems could occur ] | No |
| Fedora change | Proposal | Test plan | Contingency plan | Release Notes tracker |
| Kubernetes PR | Description | No | No | `release-note` block |
| Joomla PR | Summary of Changes | Testing Instructions | No | No |

## Templates you can copy

These templates use the fifteen Checkpoints that this book takes as the standard (Chapter 15). Replace ShopDemo and the sample names with your own. Chapter 27 collects all the templates of the book, and Appendix D holds them as files.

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
        problem here: use the contact in SECURITY.md.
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

### A pull request or merge request template

Save as `.github/PULL_REQUEST_TEMPLATE.md` on GitHub, or `.gitlab/merge_request_templates/default.md` on GitLab. On GitLab the merge request title is `type: #<id> Summary`, the same string as the commit subject.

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

For `update.md`, `addition.md`, `change.md` and `documentation.md`, drop the Steps to reproduce block and keep the rest. If you want the risk paragraph that Ubuntu asks for, add a section after Proposed resolution:

```markdown
### Where problems could occur

<!-- What else this change touches, and how we would notice if it broke.
"None" and "Low" are not answers. -->
```

Chapter 28 turns these templates into a step-by-step method.

## What to take away

- The body serves two readers: today's reviewer and the reader of the release note later.
- Quote the exact error, give the fewest steps that reproduce it, and name the file that will change.
- Write the release notes snippet in the issue, while the change is fresh.
- One template per kind of change sets the commit type before any code is written.
- Write steps to reproduce as Given / When / Then, so the report becomes the test.
- Borrow Ubuntu's "Where problems could occur" when a change touches a stable line.

## Further reading

- Drupal: issue summary template. https://www.drupal.org/node/1155816
- Drupal: write a release note for an issue. https://www.drupal.org/community/contributor-guide/task/write-a-release-note-for-an-issue
- Ubuntu: SRU bug template. https://ubuntu.com/project/docs/SRU/reference/bug-template/
- Fedora: changes rationale, the test plan and contingency plan. https://docs.fedoraproject.org/bg/operations/changes_rationale/
- Kubernetes: release notes guide. https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md
