# Chapter 15: Checkpoints

The release manager of ShopDemo is about to tag 2.4.1. Twelve issues are in the plan. For each one she has to know: was it tested, is the documentation done, did a person review it, is its line in the release notes? Without a list on each issue, that means twelve conversations. With one, she reads twelve pages for ten seconds each.

That list is called the Checkpoints. It ends every issue and every merge request, from filing the issue to "Release". On drupal.org it sits under Remaining tasks. It is not a form to fill in once. It is the life of the issue on one page, edited as the work moves. This chapter gives the fifteen lines, the marks, the evidence that earns each tick, the two lines no machine may tick, and the Release line that closes the loop. Then it sets the list beside the release checklists of Fedora, Debian, systemd, Google, Kubernetes and the OpenSSF.

---

## The fifteen lines

The book's standard wording, as it ships in GitHub issue and pull request templates. The drupal.org issue summary template has the same fifteen lines in shorter words:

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

The order is the order of the work. An issue is filed, a change is made, tested, documented, designed and made accessible. People review it. It is tested in full and approved. The people who helped are credited, the product owner agrees, the release note is written, and the release ships.

Nothing is dropped or reordered, even when a line does not apply. A line that does not apply is marked so, and that is information too.

## The three marks

| Mark | Meaning | When it is set |
|---|---|---|
| ✅ | Done | When the work behind the line has happened |
| ❌ | Not done yet | The default for every line except the first |
| ➖ | Not applicable | Once, when the line truly does not apply |

On drupal.org the marks are characters at the start of each list item, because the issue body is HTML and has no checkboxes. On GitLab and GitHub the list is a Markdown task list, and the forge renders real boxes. GitHub has no ➖, so a line that does not apply is struck through and stays in the list:

```markdown
- [x] File an issue about this project
- [x] Addition/Change/Update/Fix to this project
- [ ] ~UX/UI designer responsibilities~
- [ ] Reviewed by a human
```

The first line is ticked the moment the issue exists. Every other line starts as not done, or as not applicable when that is clear from the start. A change to a CI file has no user guide to update. A fix in a command-line script has no UX/UI work. By the end of the issue, every ❌ should have become ✅ or ➖.

## What each line means

The fifteen lines fall into four groups: the change, its quality, the people, and the release.

### The change: lines 1 and 2

Line 1, "File an issue", means the issue exists, with a title that states the fact and a body that follows the template. It enforces "issue before work".

Line 2 means the change is written and pushed to a merge request. It names the four kinds of change on purpose: an addition, a change to existing behaviour, an update of a dependency, a fix. The kind chosen here becomes the type of the commit (Chapter 16).

### The quality of the change: lines 3 to 8

| Line | Meaning |
|---|---|
| 3. Testing to ensure no regression | Everything that worked before still works |
| 4. Automated unit/functional testing coverage | New or changed behaviour is pinned by automated tests |
| 5. Developer Documentation support | Docs for developers say what changed and why |
| 6. User Guide Documentation support | Docs for users say how to use it |
| 7. UX/UI designer responsibilities | The design is right, as judged by a designer |
| 8. Accessibility and Readability | It works for everyone, and the code reads well |

Lines 3 and 4 ask different questions. Line 3 asks whether anything broke. Line 4 asks whether the new behaviour will stay right after the next change. A pull request can pass line 3 with an existing green suite and still fail line 4, because nothing tests the new code.

Line 8 joins two words that belong together. Accessibility is for the person using the product. Readability is for the person maintaining it: linters, coding standards, spelling, comments that say why.

### The people: lines 9 to 13

| Line | Meaning |
|---|---|
| 9. Reviewed by a human | A person has read the change and the issue |
| 10. Code review by maintainers | A maintainer of the project has reviewed the code |
| 11. Full testing and approval | Tested in full on a real site and approved |
| 12. Credit contributors | Everyone who helped is credited where the project credits people |
| 13. Review with the product owner | The person who owns the product agrees it should ship |

These lines are about judgement and responsibility, and they belong to people. Line 12 sends the maintainer to the place where credit is recorded. On drupal.org that is the issue's contribution record. Chapter 23 covers credit across ecosystems.

### The release: lines 14 and 15

Line 14 means the change has its line in the release notes, the changelog or the Plan issue. Line 15 means it has shipped in a tagged, published release. Line 15 is the last tick of an issue's life, and it carries a link.

## Earn every tick with evidence

A tick is a claim someone else relies on. A release manager reads the list and decides whether to tag. So each tick is earned, one line at a time, with evidence another person can check.

- **Comment, then tick.** Post the evidence as its own comment: workflow names and results, test and assertion counts, measured numbers, file paths. Then tick that one line.
- **Never tick from intent.** If the evidence contradicts the line, leave it unticked and say why. An honest unticked box with a reason beats a tick that has to be walked back.
- **One checkpoint at a time.** Never in a batch.
- **Green before evidence.** Evidence from a run that was not green, or not run, is not evidence.

What counts as evidence, line by line:

| Line | Evidence that earns the tick |
|---|---|
| Testing to ensure no regression | A named green workflow run with its job list, plus checks on a real site for what the suite cannot see |
| Automated unit coverage | The test runner green with test and assertion counts, and the new tests named with the defect each one pins |
| Automated functional coverage | Functional or BDD lanes green with scenario and step counts |
| Readability | Linter and static analysis results |
| Accessibility | An axe-core run naming the ruleset, plus the accessible names of new controls, read by hand where axe cannot see |
| Developer Documentation | The file and section that changed |
| User Guide Documentation | The user-facing text, in the order the interface asks for it |
| Performance | Every interval, observer and poll the change adds, each with its bound; queries and requests added per page |
| Security | Escaping, CSRF and access rules per route, permissions, and where secrets are not |
| Update Release Notes | The drafted snippet itself, in the issue |

Two traps deserve a warning. A green suite is not coverage: a suite can stay green through a real defect, and then the coverage line stays unticked. And an accessibility tool that reads only the light DOM will pass a control with no accessible name inside a shadow root.

### What an evidence comment looks like

Not this:

```markdown
Tests pass. Ticking lines 3 and 4.
```

This, for a sample shop, before ticking lines 3 and 4:

```markdown
Testing to ensure no regression: workflow "ci" green on 4c1e9a2,
jobs lint, unit, browser (run 812).
Automated unit/functional testing coverage:
- phpunit: 214 tests, 1,052 assertions, OK. New: CartLogoutTest pins the
  stale cart after logout (fails on 1.x without the change).
- Browser suite: 38 scenarios, 415 steps, all passed in Chromium and Firefox.
  New scenario: features/cart/logout.feature.
No container was run: the tests use stand-in docker and podman commands.
```

The last sentence matters as much as the counts. It says what the tests did not do, so a reviewer knows what still needs a real run.

The same discipline applies in any language. A Python project names its `pytest` counts, a Go project its `go test ./...` packages, a Rust project its `cargo test` totals, a Java project its JUnit report. The tool changes. The rule does not.

## Two lines no machine ticks

Two lines are never ticked by AI:

- **9. Reviewed by a human**
- **10. Code review by maintainers**

These lines claim that a person has read the change. An AI agent that ticks them makes a claim about a person, and the claim is false when it is made. Go one step further: never add a sentence saying a human reviewed the change. A review claim above an unticked review box is false on its face.

Agents can leave more lines to people, because those lines are judgements too:

| Line | Ticked by |
|---|---|
| UX/UI designer responsibilities | A designer |
| Reviewed by a human | A person who read it |
| Code review by maintainers | A maintainer |
| Full testing and approval | The person who tested and approves |
| Credit contributors | The maintainer who records credit |
| Review with the product owner | The product owner |
| Release | The person who released it |

When its lines are done, the agent posts one comment that lists the human lines still open, says what is ready for each, and asks the maintainer to follow up. It does not chase. Silence is not approval.

At release close, the human lines stay ❌ unless the maintainer says otherwise. ❌ beside "Reviewed by a human" on a released issue is an honest record that the review happened where the list cannot see, or did not happen, and the maintainer can say which.

This matters more as AI does more of the work. The disclosure line `AI-Generated: Yes` in the commit and the merge request says that AI took part (Chapter 16). The unticked review lines say that no machine vouched for a human review.

## The Release line closes the loop

When a release ships, every issue in it is closed the same way. It gets the release tag or label, its Release line is ticked and linked to the release, and a one-line comment says so with the link.

On a drupal.org node issue the Remaining tasks line becomes:

```text
✅ Release <project>-<version>
```

with the version linked to the release node. The comment is HTML, because a drupal.org issue is HTML:

```html
✅ Released <a href="https://www.drupal.org/project/<project>/releases/<version>"><project>-<version></a>
```

On a GitLab work item, the release adds the labels `<project>-<version>` and `state::fixed`, posts the comment in Markdown and closes the item:

```markdown
✅ Released [<project>-<version>](https://www.drupal.org/project/<project>/releases/<version>)
```

Chapter 9 gives the full close, with the status walk.

The link is the point. Anyone who finds the issue later, perhaps by searching for its error, sees which release fixed it and opens that release in one click. Anyone who reads the release note can follow the issue number back to the problem, the steps and the evidence. The release note and the issue queue become one record.

## One list, not three

Lists drift when people copy them by hand, and when agents written at different times copy them. A team can end up with a fifteen-line list in its GitHub templates, an eighteen-line list in its GitLab templates (unit and functional split, Performance and Security on lines of their own), and a nineteen-line list appended to merge requests. A pasted list can lose a line without anyone noticing.

The longer lists are not wrong. Performance and Security on their own lines ask two questions the fifteen lines fold into "Testing" and "Full testing and approval". But one list beats three, as one commit format beats three: people learn it once, tools can check it, and a reader compares two issues at a glance. The book standardises on the fifteen lines, for three reasons:

- They are the lines of the drupal.org template, so they are the ones most people see.
- Each line is a step of the work, not a sub-skill, so it fits every kind of project.
- The extra questions fit inside the evidence: a performance figure and a security note belong in the evidence comment for lines 3 and 11.

If a team keeps a longer list in one place, write down which list goes where (Chapter 27 and Appendix D hold the files).

## The life of one issue

One issue in a sample shop, in four snapshots. On the day of filing:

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

When the pull request is opened, with an evidence comment for each line, the agent's lines are ticked:

```markdown
- [x] Addition/Change/Update/Fix to this project
- [x] Testing to ensure no regression
- [x] Automated unit/functional testing coverage
- [x] Developer Documentation support on feature change/addition
- [x] Accessibility and Readability
```

Then people do their part. John Doe reviews, Jane Doe as maintainer reviews the code and records credit, and the product owner agrees:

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

## How others check before they ship

The Checkpoints are a per-change list. Most large projects keep their checklist at the level of the whole release. Both answer the same question: what must be true before users get this? Chapter 7 covers the release-level gates; here the comparison is about the lists.

**Fedora** decides each release at a Go/No-Go meeting: "Before each public release Development, QA, and Release Engineering meet to determine if the release criteria are met for a particular release." Blockers are judged against written release criteria, and a No-Go is a normal, announced outcome. For Fedora 44 Final the test-announce list said: "due to outstanding blocker bugs F44 Final was declared NO-GO in today's Go/No-GO meeting". The lesson for Checkpoints: tick a line against a written criterion, not a mood.

**Debian**'s release team keeps a public checklist for each release, with items such as "Ensure image builds work for all release architectures" and "Notify the Mirror team of an upcoming Release". Anyone can read it, and the next release team inherits it.

**systemd** keeps its numbered release checklist in the repository, with steps such as "Add all items to NEWS" and a signed tag. A change to the process is reviewed like a change to the code.

**Google**'s Site Reliability Engineering book describes a launch checklist that lets an engineer "assess the launch and provide the launching team with action items", with concrete questions such as "Are you storing persistent data?". It turns experience into questions a new team cannot forget to ask.

**Kubernetes** has a release-team role called Release Signal, whose job is to say whether CI is green. It is "Comment, then tick" as a role: the claim that tests pass is made by someone whose job is to check it.

**The OpenSSF Best Practices badge** has Passing, Silver and Gold levels, with criteria that include "release notes" and a "vulnerability report process". Lines 14 and 15 are where a project shows, every time, that it meets them.

| Checklist | Scope | Who ticks | Evidence |
|---|---|---|---|
| Checkpoints | One change | Agent for some lines, people for the rest | Comment with runs and counts, then tick |
| Fedora release criteria | One release | QA and release engineering at Go/No-Go | Blocker bugs against written criteria |
| Debian release checklist | One release | The release team | Public wiki items |
| systemd RELEASE | One release | The release manager | Numbered steps, versioned in the repository |
| Google launch checklist | One launch | Launch Coordination Engineering | Answers to fixed questions |
| Kubernetes Release Signal | One release cycle | A named role | CI status |
| OpenSSF Best Practices | The project | The maintainers, self-assessed | Criteria with links |

The Checkpoints are the only list in the table that lives on every change. That is their strength and their cost. The state of every change is visible where it is discussed, and the release checklist (Chapter 7) can be checked by reading the Checkpoints of the issues in the plan. The cost is fifteen lines on every issue, kept honest by hand or by an agent that follows the rules above.

## Templates you can copy

For a drupal.org issue (HTML), as an issue is filed:

```html
<h3 id="summary-remaining-tasks">Remaining tasks</h3>
<ul>
    <li>✅ File an issue</li>
    <li>❌ Addition/Change/Update/Fix</li>
    <li>❌ Testing to ensure no regression</li>
    <li>➖ Automated unit/functional testing coverage</li>
    <li>➖ Developer Documentation support</li>
    <li>➖ User Guide Documentation support</li>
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

The ➖ lines are defaults for a new issue. Change each to ❌ as soon as the work turns out to need it.

For GitHub and GitLab (Markdown), the standard list:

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

A longer variant for merge and pull requests, with the first two lines ticked because the issue and the change exist when the request opens:

```markdown
### Checkpoints:
- [x] File an issue
- [x] Addition/Change/Update/Fix
- [ ] Testing to ensure no regression
- [ ] Automated unit testing coverage
- [ ] Automated functional testing coverage
- [ ] UX/UI designer responsibilities
- [ ] Readability
- [ ] Accessibility
- [ ] Performance
- [ ] Security
- [ ] Developer Documentation
- [ ] User Guide Documentation
- [ ] Reviewed by human
- [ ] Code review by maintainers
- [ ] Full testing and approval
- [ ] Credit contributors
- [ ] Review with the product owner
- [ ] Release notes snippet
- [ ] Release
```

## What to take away

- The Checkpoints are fifteen lines, from "File an issue" to "Release", in the order of the work.
- Three marks: done, not done, not applicable; a line that does not apply stays in the list.
- Comment with evidence, then tick one line; never tick from intent.
- "Reviewed by a human" and "Code review by maintainers" are never ticked by AI.
- The Release line is ticked at close with a link, so the issue and the release note become one record.
- Keep one list; lists drift when they are copied by hand.

## Further reading

- Drupal: issue summary template, Remaining tasks. https://www.drupal.org/node/1155816
- Fedora: Go/No-Go meeting. https://www.fedoraproject.org/wiki/Go_No_Go_Meeting
- systemd: release checklist. https://systemd.io/RELEASE/
- Google SRE book: reliable product launches. https://sre.google/sre-book/reliable-product-launches/
- OpenSSF Best Practices badge. https://www.bestpractices.dev/
