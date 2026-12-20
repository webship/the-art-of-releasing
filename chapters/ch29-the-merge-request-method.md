# Chapter 29: The Merge Request Method

---

An issue is an order. The merge request answers it: the change, the proof that it works, and the list of what is still open, offered to the people who decide whether it belongs in the product. GitHub calls it a pull request, GitLab a merge request, and drupal.org builds it from an issue fork. The method is the same on all three. This chapter gives it as twelve steps, then walks a real GitHub pull request, a GitLab merge request and a drupal.org issue-fork merge request through them, with their commands.

Chapter 7 explained why the gates exist, Chapter 15 what the Checkpoints mean and Chapter 16 how a commit message is built. This chapter joins them in one procedure. Like the issue methods of Chapter 28, it is written twice: here for a person, and as AI agents in the public repository github.com/webship/ai-agents. A contributor and a robot open, describe, flip and hand over a merge request the same way.

---

## The method in twelve steps

The steps, in order:

1. **Issue first.** No merge request without an issue to answer.
2. **The vehicle:** a fork, an issue fork, or a feature branch.
3. **Sync** the base before branching.
4. **Name the branch** after the issue.
5. **Commit** with the typed subject and the trailers.
6. **Green before every push,** locally first.
7. **Title** the merge request with the commit subject.
8. **Describe** it in a fixed shape, Checkpoints last.
9. **Open** it, as a draft when it is not ready.
10. **Flip the Checkpoints honestly,** one line at a time, never the human ones.
11. **Review in a browser** before the merge.
12. **Merge** what was reviewed, by a person, in a style that keeps the subject.

Each step exists because someone made a real mistake. The reasons follow, briefly, with each step.

## Step 1: issue first

A merge request with no issue has no order behind it. Nobody can tell whether it was wanted, which release it belongs to, or what "done" means. So the sequence is fixed: the issue (Chapter 28), then the branch, then the merge request. When an agent must open a merge request and there is no issue, it files the issue first, or hands that to the issue agent, and waits for the number.

Before creating anything, search the open and merged merge requests for the same change and target branch. The reuse rule decides what comes next:

| You find | You do |
|---|---|
| An open merge request you can push to, and a small change | Commit to that merge request |
| An open merge request, and a substantially different approach | Open a new merge request on the same issue |
| Someone else's merge request you cannot push to | Open your own; never take over theirs |
| A merge request on a closed or fixed issue | File a new issue, a new fork and a new merge request |

One issue, one merge request. A merge request that mixes two fixes tells two stories in one review thread; close it and split it.

## Step 2: the vehicle

Nobody pushes to a release branch. The change travels on a branch the reviewer can see, discuss and reject:

| Forge | Vehicle | Who can push |
|---|---|---|
| GitHub | A fork, or a feature branch in a repository you maintain | You |
| GitLab | A fork, or a feature branch with protected targets | You |
| drupal.org | The issue fork, `issue/<project>-<nid>` on git.drupalcode.org | Everyone granted push access |

On a GitHub repository the contributor maintains, a feature branch in the same repository is enough; pull request #1094 below is one. On a repository they do not maintain, they fork. The agents always fork, because they work for whoever runs them and that person may not maintain the repository.

The drupal.org issue fork is created from a button on the issue page, **Create issue fork**. It is an AJAX submit, so an agent uses a real click, not a script. When someone else created the fork, your account is not yet a member, and every push answers 403. The fix is the **Get push access** button beside the fork; once the page shows "You have push access", the push works. A fork made out of band in the `issue` group is wrong even when it works: drupal.org does not know about it.

## Step 3: sync the base

An issue fork made days ago still points at the target branch as it was then. A commit based on it silently reverts everything merged since. The same happens on any fork. So the base is the live target branch, fetched now:

```bash
git fetch upstream 2.4.x
git switch -c 482-keep-alt-text upstream/2.4.x
```

When an agent commits through a forge's API instead of `git`, the trap is worse: the API replaces a whole file with what was staged, so a stale local copy deletes whatever landed upstream since. The GitLab Commits API takes `start_project` and `start_branch` for this reason; set them to the canonical project and branch, then confirm the new commit's parent is the canonical head. Before the push, grep the file for a line you know must survive.

## Step 4: name the branch

The branch name starts with the issue number, then a short slug of the order:

| Forge | Example |
|---|---|
| GitHub (Workspace #1093) | `1093-refresh-step-pack-versions` |
| GitLab | `482-keep-alt-text` |
| drupal.org issue fork | `3600001-coupon-total` |
| A security fix | `2.4.x-security` |

The number makes the branch findable from the issue and the issue findable from the branch. On the forge the branch name is public, so it carries the forge's issue number only, never an internal tracker key (Chapter 28).

## Step 5: commit

The subject is the issue title with its type and number, the form Chapter 16 defines and Drupal core adopted in November 2025:

```text
fix: #482 Keep alt text when a product is duplicated

Duplicating a product copied the image file but not its alt text, so the
copy failed the accessibility check. The duplicate now carries the alt
text of every image.

By: janedoe
AI-Generated: Yes (drafted the fix and its test with an AI assistant)
Co-authored-by: John Doe <john@example.com>
```

Three rules sit around the message:

- **The author is read, never assumed.** The commit is authored as the person who runs the work: `git config user.name` and `user.email`, or the identity the caller gives. An agent never reuses the identity of whoever wrote the agent.
- **`By:` lines use drupal.org usernames,** plain, never `@name`: a mirror may turn `@name` into a mention of a stranger.
- **The AI line goes in the commit and the merge request,** and never in the release note.

Keep the commit to the issue. A refactor that rides along doubles the review and hides the fix.

## Step 6: green before every push

A red pipeline after a push costs a full CI run, a notification to everyone watching and a second push. Drupal's AI policy names "posting an MR whose automated checks fail and leaving others to fix it" as a contribution that does not meet its standard. So the pipeline runs locally first. Push only when every job passes:

```bash
# GitLab CI, run locally (drupal.org projects and any GitLab project)
npx gitlab-ci-local@4.73.0 --list
npx gitlab-ci-local@4.73.0

# A GitHub project: its own suites, the same ones CI runs
node --test core/workspace-app/tests/unit/*.test.js
bash core/scripts/tests/cmd-smoke-test.sh
```

Two rules make the gate real. Every job stays `allow_failure: false`; nobody checks a lint job that may fail. And no command is masked with `|| true`. Chapter 7 gives the full gate and the variables `gitlab-ci-local` needs for the drupal.org templates.

After the push, read the result per job, not from the badge. A pipeline can show green while a lint job marked as allowed to fail is red.

## Step 7: the title

The merge request title is the commit subject. One string, used three times:

| Forge | Merge request title |
|---|---|
| drupal.org issue fork | `fix: #3600001 Fix the checkout total when a coupon is removed` |
| GitLab | `fix: #482 Keep alt text when a product is duplicated` |
| GitHub, recommended form | `task: #1093 Refresh the shipped list's step pack versions` |
| GitHub, Webship history | `Issue #1093: Refresh the shipped list's step pack versions` |

The last row is history: the Webship GitHub repositories still carry the `Issue #N:` prefix from the drupal.org commit form of 2016 to 2025 (Chapter 13). The recommended form is the third row. The GitHub agent writes a third variant, the imperative title with a `(#<issue>)` suffix; Chapter 15 records the same kind of drift for the Checkpoints, and the fix is the same: one form.

Use human-readable names in the title, never machine names. A merge request that ports a change to several branches keeps one title and adds the branch as a suffix, the same on each.

## Step 8: the description

A reviewer should know in ten seconds whether to merge. The shape is fixed:

1. **The summary:** what changes and why, in one paragraph.
2. **The issue link:** `Closes #482` on GitHub and GitLab, so the issue closes at the merge; the issue URL on drupal.org.
3. **Notes:** the files or behaviours that change, one line each, and what deliberately does not change.
4. **Tests:** the commands and the numbers, including how many tests fail without the change.
5. **The AI line:** `AI-Generated: Yes`, optionally naming what the AI did.
6. **The Checkpoints,** always last.

The description stays under about fifteen lines above the Checkpoints. No measurement tables, no story of how the bug was found, no "this MR aims to". One sentence of evidence beats a pasted log.

Before and after, on the sample project:

```text
Before:
This MR aims to address the issue where alt text is lost. I looked into the
duplicator and, after a lot of testing, it seems to work well now. Reviewed by
a human before submission.

After:
Duplicating a product now copies the alt text with each image.

Closes #482

**Tests:** DuplicatorTest 6/6 (2 fail without the change).
```

Two things never appear. The first is any claim of review, such as "reviewed by a human before submission". Nothing is reviewed when a merge request opens, and that sentence would sit above an unticked `Reviewed by human` box: false in public, and contradicted by the page itself. The second is any secret: no token, no password, no internal host name, no forge plumbing such as a numeric project id.

Write literal characters. A GitLab or GitHub description is Markdown and never interprets an HTML entity, so `&gt;` is shown as `&gt;`. And never HTML in a merge request: HTML belongs only in a drupal.org issue node (Chapter 28).

## Step 9: open it

Open the merge request from the vehicle into the target branch, with the title of step 7 and the description of step 8 in a file:

```bash
# GitHub
gh pr create --repo acme/shopdemo --base 2.4.x --head janedoe:482-keep-alt-text \
  --title "fix: #482 Keep alt text when a product is duplicated" \
  --body-file mr.md --draft

# GitLab
glab mr create --repo acme/shopdemo --head janedoe/shopdemo \
  --source-branch 482-keep-alt-text --target-branch 2.4.x \
  --title "fix: #482 Keep alt text when a product is duplicated" \
  --description "$(cat mr.md)" --draft
```

A draft says "not ready for review"; mark it ready when the pipeline is green and the agent-owned Checkpoints are earned. Then read the merge request back from the forge: the target project, the target branch, the title, the last line of the description. Report its full URL.

## Step 10: flip the Checkpoints honestly

A tick is a claim someone else will rely on. Earn it one line at a time, with named evidence, never from intent and never in a batch:

| Line | Evidence that earns the tick |
|---|---|
| Testing to ensure no regression | A named green pipeline with its job list, and a check on a real site for what the suite cannot see |
| Automated unit testing coverage | Test and assertion counts; the new tests named |
| Automated functional testing coverage | Scenario and step counts from the functional lanes |
| Readability | phpcs, phpstan, eslint, stylelint, cspell results |
| Accessibility | An axe-core run with its ruleset, and the accessible names of the new controls |
| Developer Documentation | The file and section changed |
| Release notes snippet | The drafted snippet itself, in the issue |

Two traps from real work. A green suite is not coverage: a suite can stay green through a real defect, and then the coverage line stays unticked, with a sentence saying why. And an accessibility tool that reads only the light DOM passes a control that has no accessible name inside a shadow root; read those by hand.

The agents post the evidence as a comment of its own, then tick the line. In a maintainer's own merge requests the evidence goes in the Tests line of the description, and a separate comment only when the maintainer wants one, because a comment notifies every follower.

Two lines are never ticked by an AI agent, on any forge, for any reason: `Reviewed by human` (`Reviewed by a human` on drupal.org) and `Code review by maintainers`. The agents leave every other sign-off to people too: the UX/UI line, `Full testing and approval`, `Credit contributors`, `Review with the product owner` and `Release`. When the agent-owned lines are done, it lists the human-owned ones still open, says what is ready for each, and stops. Silence is not approval, and it does not chase.

## Step 11: review in a browser

A diff in a terminal is not the merge request the maintainer sees. The rule: a person checks each pull request in the browser before merging. In order:

1. Open the merge request page and read the title and the description as a stranger would.
2. Read the diff in the forge's view, every file, including the ones that "only" change configuration.
3. Open the pipeline and read each job, not the badge.
4. Open the running application where the change shows, and use it.
5. Compare the head commit on the page with the commit that passed locally.

An agent can open the page, but it cannot do this step for the person. The step is the reason `Reviewed by human` exists.

## Step 12: merge

Agents never merge. Green CI, maintainer rights on a token and an obviously correct diff are not permission. The merge is a separate act that cannot be undone. One instruction authorises one merge, on the one merge request named.

Merge exactly what was reviewed. Both command-line tools can refuse a merge if the branch moved after the review:

```bash
gh pr merge 483 --repo acme/shopdemo --merge --delete-branch \
  --match-head-commit 4f2c9e1
glab mr merge 17 --repo acme/shopdemo --sha 4f2c9e1 --remove-source-branch
```

The merge style is the one that keeps the typed subject in history:

| Style | Keeps the subject | When to use it |
|---|---|---|
| Merge commit | Yes, the commit itself, plus a merge commit naming the request | The Webship GitHub repositories |
| Squash | Only if the squash message is set to the subject and trailers | A branch with many small commits |
| Rebase | Yes, every commit | Rarely; it rewrites the commit hashes |

After the merge, `Closes #482` closes the issue by itself on GitHub and GitLab. On drupal.org the issue walks to Fixed by hand. Then Chapter 9 takes over: the release, the `✅ Released` comment and Back to DEV.

## Worked example: a GitHub pull request

Pull request #1094 on github.com/webship/workspace answers issue #1093, the worked example of Chapter 28. Times are UTC, on 2026-12-07.

**The branch.** `1093-refresh-step-pack-versions`, a feature branch in the repository, off the default branch `1.0.x`.

**The commit.** A body of four lines that says what changed and what did not ("Only the version fields change, and no pack moves to another minor line"), then the trailers:

```text
AI-Generated: Yes (written with Claude Code.)
Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

**The gate.** Before the push: `node --test` on `step-packs.test.js` and `plugin-catalog.test.mts`, 33 of 33, and a script that compared the old and new files pack by pack: "only `version` differs, in 53 packs, all within their minor line".

**20:28:00, the pull request.** The description opens with `Closes #1093`, gives one paragraph of what and why, two bullets of notes (the file, and where the change shows), one **Tests** line with the numbers, and the Checkpoints last. Three lines are ticked: the issue, the change and the regression testing. The review lines are not.

**20:54:21, the merge.** The maintainer read it in the browser and merged it with a merge commit, whose message is `Merge pull request #1094 from webship/1093-refresh-step-pack-versions` followed by the pull request title. The branch was deleted on merge, a repository setting. Four seconds later GitHub closed #1093.

The commands for this flow:

```bash
git switch -c 1093-refresh-step-pack-versions origin/1.0.x
node --test core/workspace-app/tests/unit/step-packs.test.js
git commit -F commit-msg.txt
git push -u origin 1093-refresh-step-pack-versions
gh pr create --repo webship/workspace --base 1.0.x \
  --title "Issue #1093: Refresh the shipped list's step pack versions" \
  --body-file pr-body.md
gh pr checks 1094 --repo webship/workspace --watch
gh pr view 1094 --repo webship/workspace --web
gh pr merge 1094 --repo webship/workspace --merge
```

Twenty-six minutes from the pull request to the merge, and nothing was skipped: the issue existed first, the gate ran before the push, the Checkpoints claimed three lines with evidence and left eleven open, and a person read it in a browser and merged it.

## Worked example: a GitLab merge request

The sample project acme/shopdemo on a GitLab instance. Issue #482 is titled `fix: Keep alt text when a product is duplicated`. Jane Doe does not maintain the project, so she forks:

```bash
glab repo fork acme/shopdemo --clone
cd shopdemo
git remote add upstream https://gitlab.example.com/acme/shopdemo.git
git fetch upstream 2.4.x
git switch -c 482-keep-alt-text upstream/2.4.x
# ... the change and its test ...
npx gitlab-ci-local@4.73.0
git commit -F commit-msg.txt
git push -u origin 482-keep-alt-text
glab mr create --repo acme/shopdemo --head janedoe/shopdemo \
  --source-branch 482-keep-alt-text --target-branch 2.4.x \
  --title "fix: #482 Keep alt text when a product is duplicated" \
  --description "$(cat mr.md)" --draft
```

The description, `mr.md`:

```markdown
Duplicating a product copied each image file but not its alt text, so the
copy failed the accessibility check. The duplicate now carries the alt text.

Closes #482

- `src/Product/Duplicator.php`: copy the `alt` value with each image.
- Unchanged: products that have no images.

**Tests:** gitlab-ci-local, all 9 jobs green. `DuplicatorTest` 6/6 (2 fail
without the change). axe-core on the product page: 0 violations.

AI-Generated: Yes (drafted the fix and its test)

### Checkpoints:
- [x] File an issue
- [x] Addition/Change/Update/Fix
- [x] Testing to ensure no regression
- [x] Automated unit testing coverage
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

`Accessibility` stays open although axe-core passed: the evidence names no ruleset and no accessible names yet. `Readability` waits for the linters. An open line with a reason beats a tick that must be taken back.

When the pipeline on the merge request is green, she marks it ready with `glab mr update 17 --ready`, and a maintainer reviews it in the browser and merges it.

## Worked example: a drupal.org issue-fork merge request

The illustrative module ShopDemo Coupons on drupal.org, issue 3600001, titled `Fix the checkout total when a coupon is removed in ShopDemo`. The issue is a drupal.org node, so its half is browser work (Chapter 28). The merge request half is GitLab, on git.drupalcode.org, and runs over `git` and the GitLab API.

**On the issue page:** click **Create issue fork** (or **Get push access** if the fork exists), and wait for the page to show the fork and its remote.

**In the terminal:**

```bash
git clone https://git.drupalcode.org/project/shopdemo_coupons.git
cd shopdemo_coupons
git remote add fork git@git.drupal.org:issue/shopdemo_coupons-3600001.git
git fetch origin 2.4.x
git switch -c 3600001-coupon-total origin/2.4.x
# ... the change and its test ...
npx gitlab-ci-local@4.73.0
git commit -F commit-msg.txt
git push fork 3600001-coupon-total
```

**Open the merge request through the API.** Never with git push options: drupal.org's hooks reject push options that contain newlines, so `-o merge_request.create` fails. The call:

```bash
TOKEN="$(tr -d '\r\n' < ~/.config/gitlab/token)"   # never echo it
API="https://git.drupalcode.org/api/v4"
TARGET="$(curl -s --header "Authorization: Bearer $TOKEN" \
  "$API/projects/project%2Fshopdemo_coupons" | jq .id)"
TITLE="fix: #3600001 Fix the checkout total when a coupon is removed"
curl -s --request POST --header "Authorization: Bearer $TOKEN" \
  --data-urlencode "source_branch=3600001-coupon-total" \
  --data-urlencode "target_branch=2.4.x" \
  --data-urlencode "target_project_id=$TARGET" \
  --data-urlencode "title=$TITLE" \
  --data-urlencode "description@mr.md" \
  "$API/projects/issue%2Fshopdemo_coupons-3600001/merge_requests" \
  | jq '{iid, web_url, target_project_id}'
```

The merge request is created on the fork, but its target must be the canonical project. With the fork as the target, GitLab opens a merge request into the fork's own copy of the branch. It looks real, cannot usefully merge, and clutters someone else's queue. Read `target_project_id` from the answer and check it.

**Back on the issue page:** flip the issue's Remaining tasks to match the merge request (✅ for the change and the testing), and set the status to Needs review. On drupal.org the issue, not the merge request, is where the community watches the work, and the maintainer's merge later moves it to Fixed.

## The agent form

The method above is also two agents and two skills in github.com/webship/ai-agents:

| File | Owns |
|---|---|
| `skills/drupal-mr-manager` | The gateway: detects the forge, then applies the rules |
| `agents/github-pr-manager.md` | Issues and pull requests on github.com |
| `agents/drupalcode-mr-manager.md` | Issue forks and merge requests on git.drupalcode.org |
| `skills/webship-issue-templates` | The Checkpoints and the templates both load |

Each agent follows the twelve steps: confirm the host, ensure the issue, fork and branch, green-gate before the push, compose the description, open, maintain the Checkpoints, return the URL and the lines still open. Each also carries the list of what it never does:

- merge, approve or dismiss a review;
- push to a canonical or protected branch;
- force-push, rebase or reset a branch someone else owns;
- rewrite the title or description of a merge request it did not open;
- open a merge request without an issue, or on a closed issue;
- tick `Reviewed by human` or `Code review by maintainers`;
- claim a review that has not happened.

Here the titles of Chapter 28 pay off. The issue title is an order in the imperative. The agent turns it into a branch slug, a commit subject and a merge request title with the type and the number added, and the maintainer reads the same words at each step. Nothing is rewritten, so nothing is rewritten wrongly.

## Beside the world

Every large project has its own path from a change to the main branch. The pieces differ; the shape is the same:

| Project | Vehicle | What the project adds at merge |
|---|---|---|
| Linux kernel | Patches by mail | Trailers such as `Reviewed-by:`, `Fixes:` and `Closes:` |
| Node.js | Pull request | Landing tooling adds `PR-URL:` and `Reviewed-By:` |
| Kubernetes | Pull request | A `release-note` block, or a `do-not-merge` label |
| Deno | Pull request | A `type(scope): message` title; undisclosed AI is rejected |
| Django | Pull request | Backport commits made "exclusively by mergers" |
| Webship | Fork or issue fork | Checkpoints; a local green gate; a person merges after a browser check |

Deno's template states the AI rule most plainly: "PRs will be rejected if there is suspicion of undisclosed AI usage." The Webship method reaches the same place from the other side: the AI line is always there when AI wrote part of the change, so there is nothing to suspect.

## Chapter Summary

- The merge request answers an issue. Twelve steps: issue first, vehicle, sync, branch name, commit, green before push, title, description, open, honest Checkpoints, browser review, merge.
- The vehicle is a fork, an issue fork or a feature branch; never a push to a release branch. On drupal.org, Create issue fork or Get push access.
- The base is the live target branch; a stale fork silently reverts upstream work.
- One string serves as the commit subject and the merge request title: `type: #id Summary`.
- The description: summary, issue link, notes, tests with numbers, `AI-Generated: Yes`, Checkpoints last, about fifteen lines, no claim of review.
- Ticks are earned one at a time with evidence; the two review lines are never ticked by AI.
- A person reviews in the browser and merges exactly the reviewed commit, in a style that keeps the subject.
- The same steps are written as agents in github.com/webship/ai-agents, with an explicit list of what they never do.

## Further reading

- Webship AI agents, drupal-mr-manager skill: the gateway for merge and pull requests. https://github.com/webship/ai-agents/blob/main/.claude/skills/drupal-mr-manager/SKILL.md
- Webship AI agents, github-pr-manager: the GitHub pull request method. https://github.com/webship/ai-agents/blob/main/.claude/agents/github-pr-manager.md
- Webship AI agents, drupalcode-mr-manager: the issue-fork merge request method. https://github.com/webship/ai-agents/blob/main/.claude/agents/drupalcode-mr-manager.md
- Webship AI agents, webship-issue-templates: the Checkpoints and repository templates. https://github.com/webship/ai-agents/blob/main/.claude/skills/webship-issue-templates/SKILL.md
- Webship AI agents, saved summary of the Drupal AI contribution policy. https://github.com/webship/ai-agents/blob/main/.claude/skills/webship-issue-templates/references/drupal-ai-policy.md
- Webship Workspace issue #1093: the issue the worked example answers. https://github.com/webship/workspace/issues/1093
- Webship Workspace pull request #1100: another pull request in this shape (Chapter 13). https://github.com/webship/workspace/pull/1100
- Drupal, The format of the Git commit message: types and `By:` lines. https://www.drupal.org/node/3586390
- Conventional Commits 1.0.0. https://www.conventionalcommits.org/en/v1.0.0/
- Git, git-interpret-trailers. https://git-scm.com/docs/git-interpret-trailers
- GitHub, Creating a commit with multiple authors. https://docs.github.com/en/pull-requests/how-tos/commit-changes/creating-a-commit-with-multiple-authors
- Linux kernel, Submitting patches: the trailers. https://www.kernel.org/doc/html/latest/process/submitting-patches.html
- Node.js, Pull requests: the landing metadata. https://github.com/nodejs/node/blob/main/doc/contributing/pull-requests.md
- Kubernetes, Release notes guide: the release-note block. https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md
- Deno, Pull request template: titles and AI disclosure. https://github.com/denoland/deno/blob/main/.github/PULL_REQUEST_TEMPLATE.md
- Django, Committing code: backports by mergers. https://docs.djangoproject.com/en/dev/internals/contributing/committing-code/
