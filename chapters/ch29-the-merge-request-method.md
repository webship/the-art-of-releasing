# Chapter 29: The Merge Request Method

Jane Doe opens a pull request against ShopDemo late on a Thursday. The description says "This PR aims to fix the alt text issue. Reviewed by a human before submission." Twenty minutes later the pipeline is red, a lint job she never ran locally. The maintainer cannot tell which issue it answers, the review box below the description is unticked although the text claims a review, and the branch was cut from a fork that is two weeks stale. The fix itself is three lines and correct.

An issue is an order. The merge request answers it: the change, the proof that it works, and the list of what is still open, offered to the people who decide whether it belongs in the product. GitHub calls it a pull request, GitLab a merge request, and drupal.org builds it from an issue fork. The method is the same on all three. This chapter gives it as twelve steps, then walks a GitLab merge request and a drupal.org issue-fork merge request through them.

Chapter 7 explained why the gates exist, Chapter 15 what the Checkpoints mean and Chapter 16 how a commit message is built. This chapter joins them in one procedure. Like the issue methods of Chapter 28, it is written for a person and for an AI agent alike.

---

## The method in twelve steps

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

A merge request with no issue has no order behind it. Nobody can tell whether it was wanted, which release it belongs to, or what "done" means. So the sequence is fixed: the issue (Chapter 28), then the branch, then the merge request.

Before creating anything, search the open and merged merge requests for the same change and target branch:

| You find | You do |
|---|---|
| An open merge request you can push to, and a small change | Commit to that merge request |
| An open merge request, and a substantially different approach | Open a new merge request on the same issue |
| Someone else's merge request you cannot push to | Open your own; never take over theirs |
| A merge request on a closed or fixed issue | File a new issue, a new fork and a new merge request |

One issue, one merge request. A merge request that mixes two fixes tells two stories in one review thread; split it.

## Step 2: choose the vehicle

Nobody pushes to a release branch. The change travels on a branch the reviewer can see, discuss and reject:

| Forge | Vehicle | Who can push |
|---|---|---|
| GitHub | A fork, or a feature branch in a repository you maintain | You |
| GitLab | A fork, or a feature branch with protected targets | You |
| drupal.org | The issue fork, `issue/<project>-<nid>` on git.drupalcode.org | Everyone granted push access |

On a repository you maintain, a feature branch is enough. On one you do not, fork. An AI agent always forks, because the person running it may not maintain the repository.

The drupal.org issue fork comes from a button on the issue page, **Create issue fork**. When someone else created the fork, every push answers 403 until you press **Get push access** beside it.

## Step 3: sync the base

A fork made days ago still points at the target branch as it was then. A commit based on it silently reverts everything merged since. So the base is the live target branch, fetched now:

```bash
git fetch upstream 2.4.x
git switch -c 482-keep-alt-text upstream/2.4.x
```

The trap is worse when an agent commits through a forge's API: the API replaces a whole file with what was staged, so a stale copy deletes whatever landed upstream since. The GitLab Commits API takes `start_project` and `start_branch` for this reason. Set them to the canonical project and branch, then confirm the new commit's parent is the canonical head.

## Step 4: name the branch

The branch name starts with the issue number, then a short slug of the order:

| Forge | Example |
|---|---|
| GitHub or GitLab | `482-keep-alt-text` |
| drupal.org issue fork | `3600001-coupon-total` |
| A security fix | `2.4.x-security` |

The number makes the branch findable from the issue and the issue findable from the branch. The branch name is public, so it carries the forge's issue number only, never an internal tracker key (Chapter 28).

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

Three rules sit around the message. The author is the person who runs the work, read from `git config`, never assumed. `By:` lines use plain usernames, never `@name`, because a mirror may turn `@name` into a mention of a stranger. And the AI line goes in the commit and the merge request, never in the release note.

Keep the commit to the issue. A refactor that rides along doubles the review and hides the fix.

## Step 6: green before every push

A red pipeline after a push costs a full CI run, a notification to everyone watching and a second push. Drupal's AI policy names "posting an MR whose automated checks fail and leaving others to fix it" as a contribution that does not meet its standard. So run the pipeline locally first, and push only when every job passes:

```bash
# GitLab CI, run locally (any GitLab project, drupal.org included)
npx gitlab-ci-local@4.73.0 --list
npx gitlab-ci-local@4.73.0

# A GitHub project: the same suites CI runs
npm ci && npm test
```

Two rules make the gate real. Every job stays `allow_failure: false`, because nobody checks a lint job that may fail. And no command is masked with `|| true`. Chapter 7 gives the full gate.

After the push, read the result per job, not from the badge.

## Step 7: title it with the commit subject

The merge request title is the commit subject. One string, used three times:

| Forge | Merge request title |
|---|---|
| drupal.org issue fork | `fix: #3600001 Fix the checkout total when a coupon is removed` |
| GitLab or GitHub | `fix: #482 Keep alt text when a product is duplicated` |

Some repositories still carry an older form, `Issue #N: Summary`, from the drupal.org commit format used before November 2025 (Chapter 13). Pick one form and keep it.

Use human-readable names in the title. A merge request that ports a change to several branches keeps one title and adds the branch as a suffix.

## Step 8: write the description

A reviewer should know in ten seconds whether to merge. The shape is fixed:

1. **The summary:** what changes and why, in one paragraph.
2. **The issue link:** `Closes #482` on GitHub and GitLab, so the issue closes at the merge; the issue URL on drupal.org.
3. **Notes:** the files or behaviours that change, one line each, and what deliberately does not change.
4. **Tests:** the commands and the numbers, including how many tests fail without the change.
5. **The AI line:** `AI-Generated: Yes`, optionally naming what the AI did.
6. **The Checkpoints,** always last.

Keep it under about fifteen lines above the Checkpoints. One sentence of evidence beats a pasted log.

Before and after:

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

Two things never appear. The first is a claim of review. Nothing is reviewed when a merge request opens, and that sentence would sit above an unticked `Reviewed by human` box. The second is a secret: no token, no password, no internal host name.

Write literal characters. A GitLab or GitHub description is Markdown and never interprets an HTML entity, so `&gt;` is shown as `&gt;`. HTML belongs only in a drupal.org issue node (Chapter 28).

## Step 9: open it

Open the merge request from the vehicle into the target branch, with the description in a file:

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

A draft says "not ready for review". Mark it ready when the pipeline is green and the earned Checkpoints are ticked. Then read the merge request back from the forge (target project, target branch, title, last line of the description) and report its full URL.

## Step 10: flip the Checkpoints honestly

A tick is a claim someone else will rely on. Earn it one line at a time, with named evidence, never from intent and never in a batch:

| Line | Evidence that earns the tick |
|---|---|
| Testing to ensure no regression | A named green pipeline with its job list, and a check on a real site for what the suite cannot see |
| Automated unit testing coverage | Test and assertion counts; the new tests named |
| Automated functional testing coverage | Scenario and step counts from the functional lanes |
| Readability | The linter results |
| Accessibility | An axe-core run with its ruleset, and the accessible names of the new controls |
| Developer Documentation | The file and section changed |
| Release notes snippet | The drafted snippet itself, in the issue |

A green suite is not coverage. A suite can stay green through a real defect, and then the coverage line stays open, with a sentence saying why. An accessibility tool that reads only the light DOM passes a control with no accessible name inside a shadow root; check those by hand.

Two lines are never ticked by an AI agent, on any forge, for any reason: `Reviewed by human` and `Code review by maintainers`. The other sign-offs (UX/UI, full testing, credit, product owner, release) belong to people too. When the agent-owned lines are done, the agent lists the open human lines, says what is ready for each, and stops. Silence is not approval.

## Step 11: review in a browser

A diff in a terminal is not the merge request the maintainer sees. A person checks each pull request in the browser before merging:

1. Read the title and the description as a stranger would.
2. Read the diff in the forge's view, every file, including the ones that "only" change configuration.
3. Open the pipeline and read each job, not the badge.
4. Open the running application where the change shows, and use it.
5. Compare the head commit on the page with the commit that passed locally.

An agent can open the page, but it cannot do this step for the person. The step is the reason `Reviewed by human` exists.

## Step 12: merge what was reviewed

Agents never merge. Green CI, maintainer rights on a token and an obviously correct diff are not permission. One instruction from a person authorises one merge, on the one merge request named.

Both command-line tools can refuse a merge if the branch moved after the review:

```bash
gh pr merge 483 --repo acme/shopdemo --merge --delete-branch \
  --match-head-commit 4f2c9e1
glab mr merge 17 --repo acme/shopdemo --sha 4f2c9e1 --remove-source-branch
```

Choose the merge style that keeps the typed subject in history:

| Style | Keeps the subject | When to use it |
|---|---|---|
| Merge commit | Yes, the commit itself, plus a merge commit naming the request | Most repositories |
| Squash | Only if the squash message is set to the subject and trailers | A branch with many small commits |
| Rebase | Yes, every commit | Rarely; it rewrites the commit hashes |

After the merge, `Closes #482` closes the issue on GitHub and GitLab. On drupal.org the issue walks to Fixed by hand. Then Chapter 9 takes over: the release, the `✅ Released` comment and Back to DEV.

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

`Accessibility` stays open although axe-core passed: the evidence names no ruleset and no accessible names yet. An open line with a reason beats a tick that must be taken back.

When the pipeline is green, she marks it ready with `glab mr update 17 --ready`. A maintainer reviews it in the browser and merges it.

## Worked example: a drupal.org issue-fork merge request

The example module ShopDemo Coupons on drupal.org, issue 3600001, `Fix the checkout total when a coupon is removed in ShopDemo`. The issue half is browser work (Chapter 28). The merge request half is GitLab, on git.drupalcode.org.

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

**Open the merge request through the API.** drupal.org's hooks reject push options that contain newlines, so `-o merge_request.create` fails. The call:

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

The merge request is created on the fork, but its target must be the canonical project. With the fork as the target, GitLab opens a merge request into the fork's own copy of the branch: it looks real and cannot usefully merge. Read `target_project_id` from the answer and check it.

**Back on the issue page:** flip the Remaining tasks to match the merge request, and set the status to Needs review. On drupal.org the issue, not the merge request, is where the community watches the work.

## What an agent never does

The same twelve steps run as AI agents; the Webship projects publish theirs in github.com/webship/ai-agents. Whatever agent you use, give it an explicit list of what it never does:

- merge, approve or dismiss a review;
- push to a canonical or protected branch;
- force-push, rebase or reset a branch someone else owns;
- rewrite the title or description of a merge request it did not open;
- open a merge request without an issue, or on a closed issue;
- tick `Reviewed by human` or `Code review by maintainers`;
- claim a review that has not happened.

Here the titles of Chapter 28 pay off. The issue title is an order. The agent turns it into a branch slug, a commit subject and a merge request title, and the maintainer reads the same words at each step. Nothing is rewritten, so nothing is rewritten wrongly.

## How other projects do it

Every large project has its own path from a change to the main branch. The pieces differ; the shape is the same:

| Project | Vehicle | What the project adds at merge |
|---|---|---|
| Linux kernel | Patches by mail | Trailers such as `Reviewed-by:`, `Fixes:` and `Closes:` |
| Node.js | Pull request | Landing tooling adds `PR-URL:` and `Reviewed-By:` |
| Kubernetes | Pull request | A `release-note` block, or a `do-not-merge` label |
| Deno | Pull request | A `type(scope): message` title; undisclosed AI is rejected |
| Django | Pull request | Backport commits made "exclusively by mergers" |

Deno's template states the AI rule most plainly: "PRs will be rejected if there is suspicion of undisclosed AI usage." This method reaches the same place from the other side: the AI line is always there when AI wrote part of the change, so there is nothing to suspect.

## What to take away

- A merge request answers an issue: issue first, then the branch, then the merge request.
- Branch from the live target branch; a stale fork silently reverts upstream work.
- One string serves as the issue order, the commit subject and the merge request title.
- Keep the description short, with the tests' numbers, the AI line, and the Checkpoints last.
- Earn each tick with evidence; an AI agent never ticks the two review lines.
- A person reviews in the browser and merges exactly the reviewed commit.

## Further reading

- Drupal, The format of the Git commit message: types and `By:` lines. https://www.drupal.org/node/3586390
- Conventional Commits 1.0.0. https://www.conventionalcommits.org/en/v1.0.0/
- Git, git-interpret-trailers. https://git-scm.com/docs/git-interpret-trailers
- Linux kernel, Submitting patches: the trailers. https://www.kernel.org/doc/html/latest/process/submitting-patches.html
- Deno, Pull request template: titles and AI disclosure. https://github.com/denoland/deno/blob/main/.github/PULL_REQUEST_TEMPLATE.md
