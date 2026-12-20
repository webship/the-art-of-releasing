# Chapter 23: Credit Where It Is Due

---

A release is the work of more people than the one who tags it. Someone reported the bug. Someone reproduced it on a clean install. Someone wrote the fix, someone reviewed it, someone tested it in a browser, someone fixed the wording of the issue so the next reader understood it. When the release note names only the release, all that work disappears.

This chapter opens Part V, Credit and Community. It follows credit through one of my releases, from the first comment to the last. Then it looks at how the Drupal community built the most complete credit system in open source, and how WordPress, Rust, curl, PostgreSQL, the Linux kernel, Python, Django, Firefox, Bootstrap, VS Code, GitLab, Joomla, TYPO3, Chrome and Apple each say thank you. It ends with the courtesy rules I follow, and a new question for every project: how to disclose AI help without letting it take credit that belongs to people.

---

## Case study: following one name through a release

On 2026-11-27 I released three lines of the distribution on the same day: 11.0.5, 10.1.5 and 9.2.4. Each release carried one to three fixes. Here is how the credit for one fix travels, with a sample contributor, Jane Doe, in place of a real name.

**1. The issue.** Jane reports that the distribution cannot install on a new Drupal minor. She writes the issue in the drupal.org template: Problem/Motivation, Steps to reproduce, Proposed resolution, Remaining tasks. The Remaining tasks hold the fifteen Checkpoints. Line 12, "Credit contributors", starts as ❌. On drupal.org, "Whenever you comment on an issue, your contribution will automatically be credited to you as an individual." Jane's report is already on the record.

**2. The work.** John Doe reproduces the bug, a maintainer opens a merge request from the issue fork, and editor1 tests the fix with a fresh install in the browser. Each of them comments with what they did. Comments that move the issue forward are what credit is made from.

**3. The Contribution Record.** Before the merge, each person opens the issue's Contribution Record and says whom the work was for: an organisation, a customer, or "I'm volunteering my own time". A maintainer reviews the suggested credit and saves it. This step is human. My agents follow one rule: "Issue credit lives on www.drupal.org … If crediting there is not possible, report it; do not work around it." Then line 12 becomes ✅.

**4. The commit.** The commit subject is the issue title in the commit-type form, and the trailers list the people:

```text
fix: #123 Restore the install of the distribution on Drupal 11.5

By: jane-doe
By: john-doe
By: editor1
```

My own release commit that day reads `task: #3642043 Release <Distribution> 10.1.5`, with the body `By: rajab natshah`. Six minutes later, `chore: #3642043 Back to DEV.` returned the branch to development (`task` is the type the book recommends; `chore`, the Conventional Commits type, is the one I used then).

**5. The release-note line.** The bullet on the release node ends with the credit, linked to each profile:

```markdown
- fix: #123 Restore the install of the distribution on Drupal 11.5
  By: [jane-doe](https://www.drupal.org/u/jane-doe)
```

**6. The close.** The issue gets its release tags, line 15 of the Remaining tasks becomes "✅ Release" with a link to the release node, the issue is set to Fixed, and a comment closes the loop:

```text
✅ Released <distribution>-11.0.5
```

Jane gets a notification that her report shipped, with a link she can show to anyone.

**The count.** The distribution's 231 release notes carry 619 contributor-credit links. My own name carries 48 of them. The other 571 name some fifty other people, most of them colleagues who did the work the notes describe. That ratio is the point of this chapter.

## Why credit belongs in the release

Credit is not decoration. It does three jobs.

It tells the truth about who did the work. A release note that lists changes without people suggests that the release manager did everything. A generic before and after. Before:

```markdown
- Fixed the coupon bug.
```

After:

```markdown
- fix: #482 Re-enable the checkout button after a coupon is removed
  By: [jane-doe](https://example.com/u/jane-doe),
  [john-doe](https://example.com/u/john-doe)
```

It brings people back. Firefox, Bootstrap and Git name first-time contributors in the release itself. A newcomer who sees their name in a release note is more likely to send a second patch.

It records responsibility. The Linux kernel's `Reviewed-by:` and `Tested-by:` trailers say who looked at a change and how. When something breaks later, the record shows who to ask, and who already checked what.

Checkpoint 12, "Credit contributors", exists for these reasons (see Chapter 15, Checkpoints). It is one of the lines an AI agent does not tick on its own.

Credit sits inside a wider rule I have quoted on my blog since 2022, from the Drupal Code of Conduct:

```text
Our work should be done transparently and we should involve as many
interested parties as early as possible. If we decide to take a different
approach than others, we will let them know early, document our work and
inform others regularly of our progress.
```

Work done in the open, upstream and early gives the credit record something to record.

## The Drupal credit system

Drupal is the only project in the research for this book where contribution credit is a first-class, structured record that knows about organisations and feeds a public ranking.

### Credit starts with a comment

"Whenever you comment on an issue, your contribution will automatically be credited to you as an individual." The credit applies once the issue is resolved. Every issue has a Contribution record link, and maintainers use the Credit UI to save credit for contributors and their attributed organisations.

### The Contribution Record: organisations, customers, volunteers

On the record, each contributor attributes the work three ways:

- to one or more **organisations**, the employer that paid for the time;
- to one or more **customers**, the client the work was done for;
- or to "I'm volunteering my own time" for unpaid work.

In aggregate, organisation credit ranks companies in the Drupal Marketplace. The record now lives as its own entity on new.drupal.org, announced in "Ensuring a fair Drupal contribution credit system". Since November 2025, core commits carry `By:` trailers, but the commit format page is clear that they "are not used for issue credit". The record decides. Maintainers should complete it first, because it suggests the commit message.

### What counts, and what does not

For core, committers "ultimately decide how to grant credit on the basis of a review of user activity on the issue", and they "manually review the credit suggested by the Drupal.org user interface". The rule is one sentence: "Contributions must help to move the issue forward to receive credit."

Usually credited:

- useful bug reports;
- new patches or merge requests;
- substantial updates to the issue summary;
- thoughtful triage and non-trivial reviews;
- design, usability and accessibility work;
- mentoring;
- documented manual testing;
- resolving merge conflicts.

Usually not credited:

- "RTBC +1"-style comments;
- "Rerolling, rebasing, or merging HEAD when there are no merge conflicts";
- forks or merge requests without your own changes;
- reposted patches and unhelpful screenshots;
- "AI-generated comments or code that does not state the AI used and that has not been reviewed and/or tested locally."

The last item matters now. AI help is not banned. Undisclosed, untested AI output earns no credit.

### Abuse rules

Credit that ranks companies invites gaming, so Drupal wrote an abuse policy. It exists because "organizational credits are used to rank the Drupal.org marketplace", and it defines abuse as "any inauthentic contribution activity done for the purpose of farming credit": empty merge requests, needless rerolls, bulk trivial issues, undisclosed AI content, and ignoring maintainer feedback. Penalties escalate for organisations, from a warning to delisting. The tone is set in one line: "Our first goal is never to punish an organization or individual."

### The Novice tag and mentoring

Credit is also a way in for newcomers. "Issues tagged with the 'Novice' special issue tag have been identified by experienced contributors" as having "some aspect that should be easy for a new contributor to do". At mentored contribution events, "mentors will have located issues ahead of time that include tasks suitable for new contributors". Mentoring itself earns credit. Other tags name the missing release artefacts: *Needs tests*, *Needs change record*, *Needs release note*. Each is a work order that a newcomer can pick up and be credited for.

### Security advisories: three named roles

Every Drupal security advisory ends with three credit sections: **Reported By**, **Fixed By** and **Coordinated By**. Coordination is real work, and Drupal names it.

### Thank you, Drupal community

I have released software on drupal.org since 2013, more than five thousand release nodes. I learned much of what this book recommends there first.

Thank you for the issue summary template, whose "Release notes snippet" section asks for the note while the change is fresh, by the people who made it. Thank you for the credit system, which records a reviewer, a tester and a mentor as carefully as the person who wrote the patch, and which says plainly what does not count. Thank you for fifteen years of "Issue #NNN by …:" commit lines that made `git log` a roll of honour, and for the move in November 2025 to typed subjects with `By:` trailers, which this book adopts as its standard. Thank you for the Novice tag and the mentors who sit beside newcomers at contribution days. Thank you for advisories that name the reporter, the fixer and the coordinator. Every release note I write carries that inheritance.

## WordPress: props and the Credits API

"'Props' is short for 'proper respect'", and the practice began with changeset 1102. Props are collected by "a script on WordPress.org that parses commit logs". The results go into the About page, the release announcement and the Credits API, which lists contributors on the Credits page in the WordPress admin. Non-code contributions, such as props given in Slack, are added by the release squad by hand.

The rules are generous: "Err on the side of giving props liberally … props should also be given to the reporter of the bug. Check any tickets that were closed as duplicates." Comments such as "When will this be fixed?" do not earn props.

In SVN, the Props line has a strict form: no colon, no @, names separated by a comma and a space, ending with a period. A real commit from wordpress-develop:

```text
Formatting: Remove footnotes from excepts even when data-fn
attribute is mixed-case.

Developed in: https://github.com/WordPress/wordpress-develop/pull/16284
Discussed in: https://core.trac.wordpress.org/ticket/66967
Follow-up to r65560.
Props 3rkadir, dmsnell.
Fixes #66984. See #66668.
```

On GitHub, maintainers paste the list from the Props Bot GitHub Action into the merge commit as `Co-authored-by:` trailers. The Credits API for WordPress 7.2 returns 825 entries in its core props group.

## Rust: a thanks page per release

Every Rust release announcement ends the same way: "Many people came together to create Rust 1.100.0. We couldn't have done it without all of you. Thanks!" The link goes to thanks.rust-lang.org, which lists every contributor for that version. For Rust 1.100.0 (12 November 2026) the page lists 447 individuals, ranked by contribution count. The site also totals contributors across Rust, Rustup, crates.io and Docs.rs. Every release, every contributor, one permanent link.

## curl: every helper named

curl's release procedure has a step for credit: "Update `docs/THANKS`". Every `RELEASE-NOTES` file opens with counters, and the 8.24.0 counters include "Contributors: 3948". After the changes and bug fixes comes a section that begins "This release would not have looked like this without help…", which names every reporter and helper for that release.

The list includes bots (`dependabot[bot]`) and people known only by a handle ("geeknik on github"). In 2026 it also credits AI-assisted reporters, such as "Anthropic" and "Perfloop Agent". Each security advisory credits the reporter and the fixer. curl's rule is simple: if your help shaped the release, your name is in it.

## PostgreSQL: authors on every item

Each PostgreSQL major release note ends every item with the authors in parentheses and a `§` link to the commit. From PostgreSQL 19 (released 2026-11-19):

```text
Change JIT to be disabled by default (Jelte Fennema-Nio) §
```

The notes close with Acknowledgments: "The following individuals (in alphabetical order) have contributed to this release as patch authors, committers, reviewers, testers, or reporters of issues." Reviewers, testers and reporters stand in the same list as authors.

## Linux: trailers and shortlogs

The kernel puts credit where it cannot be lost, in the commit. `Reported-by:` "gives credit to people who find bugs and report them". `Tested-by:` "indicates that the patch has been successfully tested (in some environment) by the person named". `Reviewed-by:`, `Suggested-by:` and `Co-developed-by:` complete the set (Chapter 21 shows a full commit).

Robots are credited too. The Intel kernel test robot asks fixers to add `Reported-by: kernel test robot`. From the trailers, every later list can be generated: Linus' release mail prints a shortlog by author with a commit count per name, and LWN's statistics for 6.18 counted 13,710 commits from a record 2,134 developers, 333 of them first-time contributors.

## Python: Misc/ACKS

CPython's `Misc/ACKS` is the oldest thank-you file in the research for this book. Its header, verbatim:

```text
This list is not complete and not in any useful order, but I would
like to thank everybody who contributed in any way, with code, hints,
bug reports, ideas, moral support, endorsement, or even
complaints.... Without you, I would've stopped working on Python
long ago!

        --Guido
```

Beside it, every "What's New" entry ends "(Contributed by … in gh-NNNNN.)", and squash commits carry `Co-authored-by:` trailers.

## Django: AUTHORS and thanks in the commit

Django's `AUTHORS` file has 1,184 non-empty lines and opens: "Here is an inevitably incomplete list of MUCH-APPRECIATED CONTRIBUTORS -- people who have submitted patches, reported bugs, added translations, helped answer newbie questions…". Trivial changes such as typo fixes "don't warrant adding your name to the AUTHORS file".

The commit guide asks committers to "Credit the contributors in the commit message: 'Thanks A for the report and B for review.' Use git's Co-Authored-By as appropriate, including anyone whose earlier work the change builds on." A commit in that style, with sample names:

```text
Fixed #00000 -- Corrected the order total in the admin export.

Thanks Jane Doe for the report and John Doe for the review.
```

Security reporters are thanked per CVE in the security-release post.

## Firefox: first-time contributors

Firefox release notes have a section called Community Contributions. It names the people whose first code change shipped in that release, "brand new volunteers!", each with a Bugzilla link. Firefox 162 (December 2026) named 21 of them. Among applications, it is the best first-contributor practice I found. Wagtail does the same in its repository: a first-time contributor is added to `CONTRIBUTORS.md` under their preferred name, and "If in doubt … ask them how they want to be named."

## Bootstrap: Community appreciation

Every line of Bootstrap's generated GitHub release says "by @author". The blog post for each release ends with a section called "Community appreciation". For Bootstrap 6 Alpha 2 (23 November 2026): "A big welcome to the 26 people who made their first contribution to Bootstrap in Alpha 2. Thanks for helping us move v6 forward!" All 26 handles follow, then "Thanks to everyone who tried Alpha 1, reported bugs, and sent fixes." Testers of the previous pre-release are thanked as contributors.

## VS Code: thanking the issue triagers

Each monthly VS Code Updates page ends with "Thank you", in two lists. "Contributions to `vscode`:" gives handle, name, pull request and summary. "Contributions to our issue tracking:" names the people who triaged issues. Triage keeps a tracker usable, and VS Code thanks it in the same place as code.

## GitLab: the Notable Contributor

GitLab has released every month, on the third Thursday, for 172 months in a row. Each release post features a community contributor award, first called the MVP: "every release GitLab chooses a Most Valuable Person (MVP)", and the winner gets "a featured write-up in the release post and an MVP achievement badge". The award has since been renamed Notable Contributor. Nominations are public issues with emoji votes, so the community chooses.

## Joomla: testers with counts

Joomla's GitHub release has a section for test contributions: "Thank you to all the testers…", followed by each tester's handle and the number of tests they did, such as "(27)". The 6.2.0 release counted "31+ contributors" and "116+ Pull Requests". The user-facing announcement closes: "These releases are the work of dozens of volunteers who reported, fixed and tested issues. Thank you all." Testing is counted, not only coding.

## TYPO3: Tested-by in every commit

TYPO3's commits go through Gerrit, and the review trailers stay in history: `Reviewed-by:` and `Tested-by:`, including a CI bot (`Tested-by: core-ci`). On the release side, every line on get.typo3.org ends "(thanks to Name)". The 14.3.13 release (8 December 2026) carries 230 such credits on one page. A commit in that shape:

```text
[BUGFIX] Show parent folder after deleting the current folder

Resolves: #000000
Releases: main, 14.3
Reviewed-by: Jane Doe <jane@example.com>
Tested-by: John Doe <john@example.com>
```

TYPO3 also has an AI rule for trailers: `Signed-off-by:` is recommended as a sign-off, and "AI tools must not add this line."

## Chrome: the bounty line

Chrome credits each external security fix in one line: bounty, bug ID, severity, CVE, title, reporter and date (Chapter 21 quotes one). Internal finds are "Reported by Google". The amount paid next to the name makes the credit concrete and checkable.

## Apple: Additional recognition

Apple's security content pages credit each CVE to its finder. After the CVE entries, a section headed "Additional recognition" acknowledges people "for their assistance" when their help did not produce a CVE. Android does the same on a separate acknowledgements page, grouped by month, and Microsoft on the Security Update Guide's Acknowledgements page; those researchers also count toward its Researcher Recognition Program.

## Tools for credit

### all-contributors

The all-contributors specification exists "to recognize all of the different types of contributions", not only code: documentation, design, ideas, bug reports, reviews, translation, maintenance and more, each with its own key. A bot and a CLI add a contributors table with avatars to the README. It suits a project whose release notes do not name people, because the README carries the credit between releases.

### CITATION.cff

A `CITATION.cff` file holds "plain text files with human- and machine-readable citation information for software (and datasets)". GitHub shows it on the repository page with copyable APA and BibTeX citations. A minimal file for a sample project:

```yaml
cff-version: 1.2.0
message: "If you use this software, please cite it as below."
authors:
  - family-names: Doe
    given-names: Jane
title: "ShopDemo"
version: 2.4.0
date-released: 2026-12-09
```

`version` and `date-released` should move with every release, so the citation names the version the reader used.

### Generating the list from trailers

When credit lives in trailers, the list for a release note is one script away. A Python sketch that counts the people named between two tags:

```python
"""Count people named in credit trailers between two git tags."""
import collections
import subprocess

PEOPLE = {"by", "co-authored-by", "reported-by", "tested-by", "reviewed-by"}


def credits(since: str, until: str) -> collections.Counter:
    log = subprocess.run(
        ["git", "log", "--format=%B%x00", f"{since}..{until}"],
        capture_output=True, text=True, check=True,
    ).stdout
    names = collections.Counter()
    for message in log.split("\0"):
        for line in message.splitlines():
            key, _, value = line.partition(":")
            if key.strip().lower() in PEOPLE and value.strip():
                names[value.strip()] += 1
    return names


for name, count in credits("11.0.4", "11.0.5").most_common():
    print(f"{name} ({count})")
```

`Assisted-by:` is deliberately not in the set. It names a tool, not a person.

## Courtesy rules

Credit can be taken as well as given. The rules I and my agents follow are written down:

- **Search before creating.** An existing issue or merge request may already cover the change.
- **Never duplicate someone's merge request.** Test whether its diff already applies before "porting" it into a new one.
- **Never rewrite another person's title or body.** Comment instead.
- **"No thread summaries written just to collect contribution credit."** A summary must help the issue move; otherwise it is farming.
- **Do not re-credit a closed Plan issue.** Credit was settled when it closed.
- **Never claim a human reviewed something.** The two review lines of the Checkpoints, "Reviewed by a human" and "Code review by maintainers", are never ticked by AI. "A review claim sitting above an unticked review checkbox is false on its face."

These rules match Drupal's abuse policy from the other side. The policy says what a project will not reward. The rules say what a contributor will not do.

## AI disclosure trailers

AI assistance now shows up in commit history, and projects have started to write rules for it.

- **Node.js:** a recent commit on main carries `Assisted-by: Claude Opus 5.5` beside its `Signed-off-by:` and `Reviewed-By:` trailers.
- **MediaWiki:** draft guidance suggests a `Co-Authored-By: Claude …` footer or a narrative note; a real core commit ends "Claude was used to help with text messages and unit tests." and `Assisted-by: Claude Sonnet 4.6`.
- **TYPO3:** "AI tools must not add [Signed-off-by]", the line that certifies a human's right to submit.
- **Joomla:** a Generative AI policy checkbox in the pull-request template.
- **Drupal:** undisclosed, untested AI output earns no credit and counts as abuse.

Tools carry these trailers into release notes. Vitest generates its notes from Conventional Commits, and every line names its authors, including co-authors from `Co-authored-by:` trailers. Its 5.1.2 release has a line credited "by @jszumski and Claude Opus 5.5". The tool read the trailer and did what it was built to do.

My rule is different, on purpose. `AI-Generated: Yes` belongs in the commit and in the merge request or pull request. It never appears in a release note. A commit in my form:

```text
fix: #123 Keep the session token after the account step

By: jane-doe
AI-Generated: Yes
```

The commit and the merge request are the audit trail. They say how the change was made. The release note is for the reader who installs it, and its credit lines name people. If a project uses a generator that reads `Co-authored-by:` trailers, as Vitest does, it should decide on purpose whether tools appear in the notes, and configure the generator to match.

## Credit styles compared

Where the credit lives:

| Project | In the commit | In the release note | Standing list |
|---|---|---|---|
| Drupal | `By:` trailers | names per line | Contribution Record |
| WordPress | `Props` line | names in the post | Credits API |
| Rust | (not covered) | link to thanks page | thanks.rust-lang.org |
| curl | (not covered) | every helper named | `docs/THANKS` |
| PostgreSQL | (not covered) | (Author) per item | Acknowledgments |
| Linux | trailers | shortlog in the mail | LWN statistics |
| Python | `Co-authored-by:` | "(Contributed by …)" | `Misc/ACKS` |
| Django | "Thanks A for …" | none in features | `AUTHORS` |
| TYPO3 | `Tested-by:` | "(thanks to Name)" | (not covered) |
| The distribution | `By:` trailers | `By:` link per line | Contribution Record |
| Webship cores | `(#issue)` in PR title | `(#issue, #PR)` | (none yet) |

Who is credited besides authors:

| Project | Testers | Reviewers | Newcomers | Security finders |
|---|---|---|---|---|
| Drupal | manual testing | non-trivial reviews | Novice tag | Reported, Fixed, Coordinated By |
| Joomla | handle and count | (not covered) | New Contributors | (not covered) |
| Firefox | (not covered) | (not covered) | Community Contributions | Reporter per CVE |
| Bootstrap | alpha testers | (not covered) | Community appreciation | (not covered) |
| VS Code | (not covered) | issue triagers | (not covered) | (not covered) |
| GitLab | (not covered) | (not covered) | Notable Contributor | (not covered) |
| Chrome | (not covered) | (not covered) | (not covered) | bounty, name, date |
| Apple | (not covered) | (not covered) | (not covered) | CVE name; Additional recognition |
| curl | helpers | helpers | (not covered) | reporter and fixer |

Two observations follow.

On drupal.org, the distribution's credit chain is complete: the record, the trailer, the linked name on the release line and the closing comment. Its 619 links are the evidence.

On GitHub, the Webship cores are behind the best practice in these tables. The Workspace and webship-js notes link every issue and pull request, and every pull request carries the "Credit contributors" checkpoint. The notes do not yet name people or welcome first-time contributors the way Firefox and Bootstrap do. GitHub's generated "New Contributors" block, or a short thank-you section in the weekly release, would close that gap.

## Chapter Summary

- Credit tells the truth about who did the work, brings contributors back, and records who checked what.
- In my releases, credit travels from the issue comment to the drupal.org Contribution Record, the `By:` trailer, the linked name on the release-note line and the "✅ Released" comment. Across the distribution's notes there are 619 credit links; 48 carry my name.
- Drupal's system is the most complete: automatic credit for comments, a record that names organisations, customers and volunteers, published rules for what counts (undisclosed AI does not), an abuse policy, the Novice tag and mentoring, and three named roles on every security advisory.
- Other projects each offer a pattern: WordPress props and the Credits API, Rust's thanks page (447 names for 1.100.0), curl's THANKS (3,948 contributors), PostgreSQL's acknowledgments with reviewers and testers, kernel trailers and shortlogs, Python's ACKS, Django's AUTHORS, Firefox's first-time contributors, Bootstrap's Community appreciation, VS Code's thanks to triagers, GitLab's Notable Contributor, Joomla's tester counts, TYPO3's Tested-by, Chrome's bounty lines and Apple's Additional recognition.
- all-contributors and CITATION.cff carry credit outside the release note.
- Courtesy rules prevent credit farming: never duplicate a merge request, never rewrite another person's title, no summaries written to collect credit, never claim a human review.
- AI help is disclosed in commits and merge requests (`Assisted-by:`, `Co-authored-by:`, `AI-Generated: Yes`), never in my release notes. Generators that read trailers, like Vitest's, should be configured on purpose.

## Further reading

- Rajab Natshah, "Be Collaborative" (2022), quoting the Drupal Code of Conduct. https://natshah.com/blog/be-collaborative
- Drupal: getting credit for work on issues. https://www.drupal.org/docs/develop/issues/fields-and-other-parts-of-an-issue/getting-credit-for-work-on-issues
- Drupal: how credit is granted for core issues. https://www.drupal.org/node/2888804
- Drupal: abuse of the contribution credit system. https://www.drupal.org/drupalorg/docs/marketplace/abuse-of-the-contribution-credit-system
- Drupal: ensuring a fair contribution credit system. https://www.drupal.org/drupalorg/blog/ensuring-a-fair-drupal-contribution-credit-system
- Drupal: a contribution record. https://new.drupal.org/contribution-record/10101453
- Drupal: granting credit to issue contributors. https://www.drupal.org/node/52287
- Drupal: the format of the Git commit message. https://www.drupal.org/node/3586390
- Drupal: issue summary template. https://www.drupal.org/node/1155816
- Drupal: finding an issue to work on, the Novice tag. https://www.drupal.org/node/1319140
- Drupal: write a release note for an issue. https://www.drupal.org/community/contributor-guide/task/write-a-release-note-for-an-issue
- Drupal: security advisories. https://www.drupal.org/security
- Webship: webconfig 11.0.2 release node. https://www.drupal.org/project/webconfig/releases/11.0.2
- Webship: Workspace pull request with Checkpoints. https://github.com/webship/workspace/pull/1100
- WordPress: contributor attribution (props). https://make.wordpress.org/core/handbook/best-practices/contributor-attribution-props/
- WordPress: commit messages. https://make.wordpress.org/core/handbook/best-practices/commit-messages/
- WordPress: Props Bot action. https://github.com/WordPress/props-bot-action
- WordPress: Credits API for 7.2. https://api.wordpress.org/core/credits/1.1/?version=7.2
- Rust: announcing 1.100.0, 2026. https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/
- Rust: thanks for 1.100.0. https://thanks.rust-lang.org/rust/1.100.0/
- curl: thanks. https://curl.se/docs/thanks.html
- curl: release notes. https://github.com/curl/curl/blob/master/RELEASE-NOTES
- curl: release procedure. https://github.com/curl/curl/blob/master/docs/RELEASE-PROCEDURE.md
- PostgreSQL: release 19 notes, 2026. https://www.postgresql.org/docs/19/release-19.html
- Linux kernel: submitting patches and trailers. https://www.kernel.org/doc/html/latest/process/submitting-patches.html
- Linux 6.18 release mail and shortlog. https://lkml.iu.edu/2511.3/03963.html
- Linux: kernel test robot report. https://lkml.iu.edu/hypermail/linux/kernel/2512.2/03238.html
- LWN: 6.18 development statistics. https://lwn.net/SubscriberLink/1046966/f957408bbdd4d388/
- Python: Misc/ACKS. https://github.com/python/cpython/blob/main/Misc/ACKS
- Python: pull request lifecycle. https://devguide.python.org/getting-started/pull-request-lifecycle/
- Django: AUTHORS. https://github.com/django/django/blob/main/AUTHORS
- Django: committing code. https://docs.djangoproject.com/en/dev/internals/contributing/committing-code/
- Django: submitting patches. https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/submitting-patches/
- Firefox: release notes and Community Contributions. https://www.firefox.com/en-US/firefox/notes/
- Bootstrap: 6 Alpha 2 and Community appreciation, 2026. https://blog.getbootstrap.com/2026/11/23/bootstrap-6-alpha-2/
- Bootstrap: generated release notes. https://github.com/twbs/bootstrap/releases/tag/v5.3.9
- VS Code: monthly updates and Thank you. https://code.visualstudio.com/updates/v1_149
- GitLab: monthly releases. https://handbook.gitlab.com/handbook/engineering/releases/monthly-releases/
- GitLab: Notable Contributor process. https://handbook.gitlab.com/handbook/marketing/developer-relations/engineering/notable-contributor-process/
- Joomla: 6.2.0 release with test contributions. https://github.com/joomla/joomla-cms/releases/tag/6.2.0
- Joomla: 6.2.2 and 5.4.12 security release. https://www.joomla.org/announcements/release-news/joomla-6-2-2-5-4-12-security-release.html
- Joomla: pull request template. https://github.com/joomla/joomla-cms/blob/6.2-dev/.github/PULL_REQUEST_TEMPLATE.md
- TYPO3: 14.3.13 release notes, 2026. https://get.typo3.org/release-notes/14.3.13
- TYPO3: commit message rules. https://docs.typo3.org/m/typo3/guide-contributionworkflow/main/en-us/Appendix/CommitMessage.html
- Chrome: Releases blog. https://chromereleases.googleblog.com/
- Apple: iOS 26.6 security content. https://support.apple.com/en-us/128066
- Android: security acknowledgements. https://source.android.com/docs/security/overview/acknowledgements
- Microsoft: MSRC Researcher Recognition Program. https://www.microsoft.com/en-us/msrc/researcher-recognition-program
- all-contributors: specification. https://allcontributors.org/en/project/specification/requirements/
- all-contributors: emoji key. https://allcontributors.org/en/project/specification/emoji-key/
- Citation File Format. https://citation-file-format.github.io/
- GitHub: about citation files. https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-citation-files
- GitHub: commits with multiple authors. https://docs.github.com/en/pull-requests/how-tos/commit-changes/creating-a-commit-with-multiple-authors
- GitHub: automatically generated release notes. https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes
- Node.js: pull requests and commit trailers. https://github.com/nodejs/node/blob/main/doc/contributing/pull-requests.md
- MediaWiki: commit message guidelines. https://www.mediawiki.org/wiki/Gerrit/Commit_message_guidelines
- Vitest: 5.1.2 release. https://github.com/vitest-dev/vitest/releases/tag/v5.1.2
- Wagtail: CONTRIBUTORS.md. https://github.com/wagtail/wagtail/blob/main/CONTRIBUTORS.md
- Wagtail: committing, first-time contributors. https://github.com/wagtail/wagtail/blob/main/docs/contributing/committing.md
- Git: submitting patches and sign-off. https://git-scm.com/docs/SubmittingPatches
- Developer Certificate of Origin. https://developercertificate.org/
