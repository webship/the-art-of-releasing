# Chapter 15: Checkpoints

---

Every issue and every merge request I open ends with the same list. It starts with "File an issue about this project" and ends with "Release". In between are the steps a change has to pass through before a user can rely on it: the change itself, testing, documentation, design, accessibility, review, credit, the product owner, the release note.

The list is called the Checkpoints. On drupal.org it sits under Remaining tasks. It is not a form to fill in once. It is the life of the issue on one page, edited as the work moves, so that anyone who opens the issue can see in ten seconds what is done, what is waiting and what does not apply. This chapter gives the fifteen lines, the marks, the evidence that earns each tick, the two lines no machine may tick, and the Release line that closes the loop. Then it sets the list beside the release checklists of Fedora, Debian, systemd, Google, Kubernetes and the OpenSSF.

---

## The fifteen lines

The book's standard wording, used on drupal.org issues and in the GitHub templates of the Webship repositories:

1. File an issue about this project
2. Addition/Change/Update/Fix to this project
3. Testing to ensure no regression
4. Automated unit/functional testing coverage
5. Developer Documentation support on feature change/addition
6. User Guide Documentation support on feature change/addition
7. UX/UI designer responsibilities
8. Accessibility and Readability
9. Reviewed by a human
10. Code review by maintainers
11. Full testing and approval
12. Credit contributors
13. Review with the product owner
14. Update Release Notes
15. Release

The order is the order of the work. An issue is filed, a change is made, it is tested, it is documented, it is designed and made accessible, people review it, it is tested in full and approved, the people who helped are credited, the product owner agrees, the release note is written, and the release ships. Nothing is dropped and nothing is reordered, even when a line does not apply. A line that does not apply is marked as such, which is itself information.

## The three marks

Each line carries one of three marks:

| Mark | Meaning | When it is set |
|---|---|---|
| ✅ | Done | When the work behind the line has happened |
| ❌ | Not done yet | The default for every line except the first |
| ➖ | Not applicable | Once, when the line genuinely does not apply |

On drupal.org the marks are characters at the start of each list item, because a drupal.org issue body is HTML and has no checkboxes. On GitLab and GitHub the list is a Markdown task list, `- [x]` for done and `- [ ]` for not done, and the forge renders real boxes. GitHub has no ➖. A line that does not apply is struck through instead, and stays in the list:

```markdown
- [x] File an issue about this project
- [x] Addition/Change/Update/Fix to this project
- [ ] ~UX/UI designer responsibilities~
- [ ] Reviewed by a human
```

The first line is ticked the moment the issue exists. Every other line starts as ❌ or `- [ ]`, or as ➖ when it is clear from the start that it does not apply. A change to a CI file has no user guide to update. A fix in a command-line script has no UX/UI work.

## What each line means

The fifteen lines fall into four groups: the change, the quality of the change, the people, and the release.

### The change: lines 1 and 2

| Line | Meaning |
|---|---|
| 1. File an issue about this project | The issue exists, with a title that states the fact and a body that follows the template |
| 2. Addition/Change/Update/Fix to this project | The change is written and pushed to a merge request |

Line 1 enforces the rule "issue before work". Line 2 names the four kinds of change on purpose: an addition, a change to existing behaviour, an update of a dependency, a fix. The kind chosen here becomes the type of the commit (Chapter 16).

### The quality of the change: lines 3 to 8

| Line | Meaning |
|---|---|
| 3. Testing to ensure no regression | Everything that worked before still works |
| 4. Automated unit/functional testing coverage | New or changed behaviour is pinned by automated tests |
| 5. Developer Documentation support | Docs for developers say what changed and why |
| 6. User Guide Documentation support | Docs for site builders and users say how to use it |
| 7. UX/UI designer responsibilities | The design is right, as judged by a designer |
| 8. Accessibility and Readability | It works for everyone, and the code reads well |

Line 3 and line 4 are different questions. Line 3 asks whether anything broke. Line 4 asks whether the new behaviour will stay right after the next change. A pull request can pass line 3 with an existing green suite and still fail line 4 because nothing tests the new code.

Line 8 joins two words that belong together. Accessibility is for the person using the product. Readability is for the person maintaining it: linters, coding standards, spelling, comments that say why.

### The people: lines 9 to 13

| Line | Meaning |
|---|---|
| 9. Reviewed by a human | A person has read the change and the issue |
| 10. Code review by maintainers | A maintainer of the project has reviewed the code |
| 11. Full testing and approval | Tested in full on a real site and approved |
| 12. Credit contributors | Everyone who helped is credited where the project credits people |
| 13. Review with the product owner | The person who owns the product agrees it should ship |

These lines are about judgement and responsibility, and they belong to people. Lines 9 and 10 in particular are never ticked by AI, as explained below.

Line 12 sends the maintainer to the place where credit is recorded. On drupal.org that is the issue's contribution record, and the commit `By:` lines do not decide it. Chapter 23 covers credit across ecosystems.

### The release: lines 14 and 15

| Line | Meaning |
|---|---|
| 14. Update Release Notes | The change has its line in the release notes, the changelog or the Plan issue |
| 15. Release | The change has shipped in a tagged, published release |

Line 15 is the last tick of an issue's life, and it carries a link. That is covered in its own section below.

## The evidence that earns a tick

A tick is a claim that someone else relies on. A release manager reads the list and decides whether to tag. So a tick must be earned, one line at a time, with evidence another person can check. The rules the Webship agents follow are short:

- **"Comment, then tick."** Post the evidence as its own comment: workflow names and results, test and assertion counts, measured numbers, file paths. Then tick that one line.
- **"Never tick from intent."** If the evidence contradicts the line, leave it unticked and say why. An honest unticked box with a reason beats a tick that has to be walked back.
- **One checkpoint at a time.** Never in a batch.
- **Green before evidence.** Evidence from a run that was not green, or not run, is not evidence.

What counts as evidence, line by line:

| Line | Evidence that earns the tick |
|---|---|
| Testing to ensure no regression | A named green workflow run with its job list, plus checks on a real site for what the suite cannot see |
| Automated unit coverage | `phpunit` (or the language's runner) green with test and assertion counts, and the new tests named with the defect each one pins |
| Automated functional coverage | Functional or BDD lanes green with scenario and step counts |
| Readability | Results of `phpcs`, `phpstan`, `eslint`, `stylelint`, `cspell` or the equivalents |
| Accessibility | An axe-core run naming the ruleset, plus the accessible names of new controls, read by hand where axe cannot see (inside a shadow DOM) |
| Developer Documentation | The file and section that changed |
| User Guide Documentation | The user-facing text, in the order the interface asks for it |
| Update Release Notes | The drafted snippet itself, in the issue |

Two traps are written into the rules because they happened. First, a green suite is not coverage: a suite can stay green through a real defect, and then the coverage line stays unticked. Second, an accessibility tool that only reads the light DOM will pass a control that has no accessible name inside a shadow root.

### What an evidence comment looks like

An evidence comment is short and specific. This one is for a sample shop, before ticking lines 3 and 4:

```markdown
Testing to ensure no regression: workflow "ci" green on 4c1e9a2,
jobs lint, unit, browser (run 812).
Automated unit/functional testing coverage:
- phpunit: 214 tests, 1,052 assertions, OK. New: CartLogoutTest pins the
  stale cart after logout (fails on 1.x without the change).
- Browser suite: 38 scenarios, 415 steps, all passed in Chromium and Firefox.
  New scenario: features/cart/logout.feature.
```

The same discipline applies in any language. A Python project names its `pytest` counts, a Go project its `go test ./...` packages, a Rust project its `cargo test` totals, a Java project its JUnit report. The tool changes; the rule does not.

### Evidence from a real pull request

Pull request #1100 on github.com/webship/workspace (the case study of Chapter 13) ticked five lines. Its Tests section is the evidence behind lines 3 and 4:

```text
runtime-services.test.js 14/14 (2 fail without the change);
all runtime-*.test.js and dashboard-runtime.test.js 182/182;
cmd-smoke-test.sh 308/308. No container was run: the tests use stand-in
docker, podman and ddev.
```

The last sentence matters as much as the counts. It says what the tests did not do, so a reviewer knows what still needs a real run. "Accessibility and Readability" and "User Guide Documentation" stayed unticked on that pull request. The change touched developer documentation only, and no evidence was posted for the other two lines, so they were not ticked.

## The never-tick rule

Two lines are never ticked by AI:

- **9. Reviewed by a human**
- **10. Code review by maintainers**

The reason is simple. These lines claim that a person has read the change. An AI agent that ticks them is making a claim about a person, and the claim is false at the moment it is made. The Webship rules go one step further: never add a sentence saying a human reviewed the change. In the words of the house rules, "a review claim sitting above an unticked review checkbox is false on its face."

On GitHub the agents leave a wider set of lines to people, because those lines are judgements too:

| Line | Ticked by |
|---|---|
| UX/UI designer responsibilities | A designer |
| Reviewed by a human | A person who read it |
| Code review by maintainers | A maintainer |
| Full testing and approval | The person who tested and approves |
| Credit contributors | The maintainer who records credit |
| Review with the product owner | The product owner |
| Release | The person who released it |

When the agent-owned lines are done, the agent posts one comment that lists the human-owned lines still open, says what is ready for each, and asks the maintainer to follow up. It does not chase. Silence is not approval.

At release close, the human lines stay ❌ unless the maintainer says otherwise. A list that shows ❌ beside Reviewed by a human on a released issue is not a failure of process. It is an honest record that the review happened somewhere the list cannot see, or did not happen, and the maintainer can say which.

This matters more each year. As of December 2026, AI agents draft many of the changes in the Webship repositories, and the people who rely on a release need to know which judgements a person made. The disclosure line `AI-Generated: Yes` in the commit and the merge request says that AI took part (Chapter 16). The unticked review lines say that no machine vouched for a human review.

## The Release line

The last line closes the loop between the issue and the release. When a release ships, every issue in it is closed in the same way:

1. The issue gets the release tag or label, such as `webconfig-11.0.2`.
2. The Release line is ticked and linked to the release node.
3. A comment says so, in one line, with the link.

On drupal.org the Remaining tasks line becomes, for example:

```text
✅ Release webconfig-11.0.2
```

with the version linked to the release node, and the comment reads:

```markdown
✅ Released [webconfig-11.0.2](https://www.drupal.org/project/webconfig/releases/11.0.2)
```

On a GitLab work item the same release adds the labels `webconfig-11.0.2` and `state::fixed`, posts the same comment and closes the item. On a drupal.org node issue the status moves to Fixed through the walk described in Chapter 9.

The link is the point. Anyone who finds the issue later, perhaps through a search for the error it describes, can see which release fixed it and open that release in one click. And anyone who reads the release note can follow the issue number back to the problem, the steps and the evidence. The release note and the issue queue become one record.

## Where the list came from

The list was not designed in one sitting. It grew, and I wrote down one of its steps in public. In October 2023 I added a line for design, in a post titled, as an issue would be, "Add UX/UI designer responsibilities to Checkpoints in Checklists". The rule in that post:

```text
When an issue or a task needs any kind of help with UI/UX to check with the
design system and designers first. Have that in the Checkpoints in Checklist
next to Readability and Accessibility
```

The post quotes my old list, thirteen lines marked only ✅ or ❌, and gives the new one with the design line added. It also gives the legend in the form I still use:

```text
Checkpoints guide: ✅ Done · ➖ Do when needed for the issue · ❌ Not done yet
By the end of an issue, to make sure that all ❌ are ✅
```

Three things in that list have not moved since. The first line is "File an issue" and the last is "Release", so the list is the life of the issue from filing to release. "Credit contributors" and "Update Release Notes" are lines of their own, not afterthoughts for the night of the release. And ➖ is a third state, so a line that does not apply is still answered. For some projects the post gives a finer list, with Performance, Security and a "Release notes snippet" line of their own; that finer list is the ancestor of the longer `.gitlab` lists in the table below. Line 9 of the book's list, "Reviewed by a human", came later, with the AI agents.

## One list, three wordings

The fifteen lines are the standard in this book. In practice, I have to say honestly, the wording still differs by place:

| Where | Lines | How it differs |
|---|---|---|
| drupal.org issues, the Webship skill, the GitHub repository templates | 15 | The standard wording above |
| Webship `.gitlab` issue templates | 18 | Unit and functional split; Readability, Accessibility, Performance and Security separate; one Documentation line; "Reviewed by human" |
| The GitHub pull request list in the PR agent | 19 | As the `.gitlab` list, with Developer and User Guide Documentation split and "Release notes snippet" |

And one pull request in practice, #1100, used fourteen lines: the UX/UI line was lost when the list was pasted. Lists drift when they are copied by hand, and by agents that were each written at a different time.

The longer lists are not wrong. Splitting Performance and Security into their own lines asks two questions the fifteen-line list folds into "Testing" and "Full testing and approval". But one list is better than three, for the same reason that one commit format is better than three: people learn it once, tools can check it, and a reader can compare two issues at a glance. So the book standardises on the fifteen lines, for three reasons:

- It is the list that ships in the drupal.org template and in the Webship GitHub repository templates, so it is the one most people see.
- Each line is a step of the work, not a sub-skill, so it fits every kind of project.
- The extra questions of the longer lists fit inside the evidence: a performance figure and a security note belong in the evidence comment for lines 3 and 11.

I intend to bring the `.gitlab` templates and the pull request agent to the same fifteen lines. Until that is done, this table is the honest map.

## A Checkpoints life

Here is the life of one issue in a sample shop, in four snapshots. On the day of filing:

```markdown
- [x] File an issue about this project
- [ ] Addition/Change/Update/Fix to this project
- [ ] Testing to ensure no regression
- [ ] Automated unit/functional testing coverage
- [ ] Developer Documentation support on feature change/addition
- [ ] ~User Guide Documentation support on feature change/addition~
- [ ] ~UX/UI designer responsibilities~
- [ ] Accessibility and Readability
- [ ] Reviewed by a human
- [ ] Code review by maintainers
- [ ] Full testing and approval
- [ ] Credit contributors
- [ ] Review with the product owner
- [ ] Update Release Notes
- [ ] Release
```

When the pull request is opened, with evidence comments posted for each line, the agent-owned lines are ticked:

```markdown
- [x] Addition/Change/Update/Fix to this project
- [x] Testing to ensure no regression
- [x] Automated unit/functional testing coverage
- [x] Developer Documentation support on feature change/addition
- [x] Accessibility and Readability
```

When people have done their part, John Doe reviews, Jane Doe as maintainer reviews the code and records credit, and the product owner agrees:

```markdown
- [x] Reviewed by a human
- [x] Code review by maintainers
- [x] Full testing and approval
- [x] Credit contributors
- [x] Review with the product owner
```

At release, the snippet is in the notes and the Release line is linked:

```markdown
- [x] Update Release Notes
- [x] Release [shopdemo-2.4.1](https://example.com/shopdemo/releases/2.4.1)
```

Fifteen lines, four moments, one page. Anyone can read where the change stands without asking.

## Beside: how others check before they ship

The Checkpoints are a per-change list. Most large projects keep their checklist at the level of the whole release instead. Both kinds answer the same question: what must be true before users get this? Chapter 7 covers the release-level gates I use; here the comparison is about the lists themselves.

### Fedora: written release criteria and Go/No-Go

Fedora decides each release at a Go/No-Go meeting: "Before each public release Development, QA, and Release Engineering meet to determine if the release criteria are met for a particular release." Blockers are tracker bugs judged against written release criteria. A No-Go is a normal, announced outcome. For Fedora 44 Final the test-announce list said: "due to outstanding blocker bugs F44 Final was declared NO-GO in today's Go/No-GO meeting", with a new target of 28 April 2026.

The lesson for Checkpoints: a line is ticked against a written criterion, not a mood. "Testing to ensure no regression" means a named green run, written down, not "it seemed fine".

### Debian: a public release checklist

Debian's release team keeps a public wiki checklist for each release. It opens "The following things need to be done for a release:" and includes items such as "Ensure that updates to the release-notes appear on the website", "Ensure image builds work for all release architectures" and "Notify the Mirror team of an upcoming Release". Anyone can read it, and the next release team inherits it.

### systemd: a 27-step checklist in the repository

systemd keeps its release checklist on systemd.io/RELEASE. It has 27 steps, among them "Add all items to NEWS", "Update the contributors list in NEWS (ninja -C build git-contrib)", a signed tag and a GitHub draft release. The checklist is versioned with the code, so a change to the process is reviewed like a change to the code.

### Google: the launch checklist

Google's Site Reliability Engineering book describes Launch Coordination Engineering, which uses a launch checklist so that an engineer can "assess the launch and provide the launching team with action items". Its example questions are concrete: "Do you need a new domain name?", "Are you storing persistent data?". The checklist turns experience into questions that a new team cannot forget to ask.

### Kubernetes: a role whose job is the signal

The Kubernetes release team has a role called Release Signal, formerly CI Signal plus Bug Triage. Its only job is to say whether CI is green. The idea is the same as "Comment, then tick": the claim that tests pass is made by someone whose job is to check it, with evidence, not by the author of the change.

### OpenSSF: best practices for the project as a whole

The OpenSSF Best Practices badge (bestpractices.dev) has Passing, Silver and Gold levels, and its criteria include "release notes" and a "vulnerability report process". The OSPS Baseline adds control levels that cover releases, such as signed releases and a published changelog. These are checklists for a project, not for a change or a release, but two of the fifteen lines (Update Release Notes and Release) are where a project shows that it meets them every time.

### A comparison

| Checklist | Scope | Who ticks | Evidence |
|---|---|---|---|
| Webship Checkpoints | One change | Agent for some lines, people for the rest | Comment with runs and counts, then tick |
| Fedora release criteria | One release | QA and release engineering at Go/No-Go | Blocker bugs against written criteria |
| Debian release checklist | One release | The release team | Public wiki items |
| systemd RELEASE | One release | The release manager | 27 steps, versioned in the repository |
| Google launch checklist | One launch | Launch Coordination Engineering | Answers to fixed questions |
| Kubernetes Release Signal | One release cycle | A named role | CI status |
| OpenSSF Best Practices | The project | The maintainers, self-assessed | Criteria with links |

The Webship list is the only one in the table that lives on every issue. That is its strength and its cost. Its strength: the state of every change is visible where the change is discussed, and the release checklist (Chapter 7) can be checked by reading the Checkpoints of the issues in the Plan. Its cost: fifteen lines on every issue, kept honest by hand or by an agent that follows the rules above.

## Templates you can copy

For a drupal.org issue (HTML), as it is filed:

```html
<h3 id="summary-remaining-tasks">Remaining tasks</h3>
<ul>
  <li>✅ File an issue about this project</li>
  <li>❌ Addition/Change/Update/Fix to this project</li>
  <li>❌ Testing to ensure no regression</li>
  <li>➖ Automated unit/functional testing coverage</li>
  <li>➖ Developer Documentation support on feature change/addition</li>
  <li>➖ User Guide Documentation support on feature change/addition</li>
  <li>➖ UX/UI designer responsibilities</li>
  <li>➖ Accessibility and Readability</li>
  <li>❌ Reviewed by a human</li>
  <li>❌ Code review by maintainers</li>
  <li>❌ Full testing and approval</li>
  <li>❌ Credit contributors</li>
  <li>❌ Review with the product owner</li>
  <li>❌ Update Release Notes</li>
  <li>❌ Release</li>
</ul>
```

The ➖ lines above are the defaults of the Webship skill for a new issue. Change each one to ❌ as soon as the work turns out to need it.

For GitHub and GitLab (Markdown), the list from Chapter 14, ending every issue and every merge request:

```markdown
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

## Chapter Summary

- The Checkpoints are fifteen lines, from "File an issue about this project" to "Release", in the order of the work. They end every issue and every merge request.
- Three marks: ✅ done, ❌ not done, ➖ not applicable. On GitHub and GitLab they are task-list boxes, with a struck-through line for "not applicable".
- A tick needs evidence: a named green run, test and assertion counts, scenario and step counts, lint results, an axe run, the drafted snippet. "Comment, then tick." "Never tick from intent."
- "Reviewed by a human" and "Code review by maintainers" are never ticked by AI, and no text may claim a review that the boxes do not show.
- The Release line is ticked at close and linked to the release node, with a one-line "✅ Released" comment. The issue and the release note become one record.
- The wording still differs by place (15 lines on drupal.org and in the GitHub templates, 18 in the Webship `.gitlab` templates, 19 in the GitHub pull request agent). The book standardises on 15.
- Fedora, Debian, systemd, Google, Kubernetes and the OpenSSF keep their checklists at the release, launch or project level. The Webship list lives on every change, and feeds the release-level gates of Chapter 7.

## Further reading

- Rajab Natshah, "Add UX/UI designer responsibilities to Checkpoints in Checklists" (2023). https://natshah.com/blog/add-uxui-designer-responsibilities-checkpoints-checklists
- Webship Workspace pull request #1100: Checkpoints with evidence and the two review lines unticked. https://github.com/webship/workspace/pull/1100
- Webship Workspace repository: the `.github` templates with the fifteen lines. https://github.com/webship/workspace
- Web Config 11.0.2: the release node a Release line links to. https://www.drupal.org/project/webconfig/releases/11.0.2
- Drupal, Issue summary template: Remaining tasks. https://www.drupal.org/node/1155816
- Drupal, How credit is granted for Drupal core issues. https://www.drupal.org/node/2888804
- Fedora, Go/No-Go meeting. https://www.fedoraproject.org/wiki/Go_No_Go_Meeting
- Fedora, Blocker bug process. https://www.fedoraproject.org/wiki/QA:SOP_blocker_bug_process
- Fedora, test-announce archive: the F44 No-Go. https://lists.fedoraproject.org/archives/list/test-announce@lists.fedoraproject.org/latest
- Debian, Trixie release checklist. https://wiki.debian.org/Teams/ReleaseTeam/ReleaseCheckList/TrixieCheckList
- systemd, Release checklist. https://systemd.io/RELEASE/
- Google SRE book, Reliable product launches: the launch checklist. https://sre.google/sre-book/reliable-product-launches/
- Kubernetes, Release team roles: Release Signal. https://github.com/kubernetes/sig-release/blob/master/release-team/README.md
- OpenSSF Best Practices badge. https://www.bestpractices.dev/
- OpenSSF, OSPS Baseline. https://baseline.openssf.org/
