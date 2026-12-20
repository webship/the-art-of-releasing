# Chapter 23: Credit Where It Is Due

---

John Doe found the bug on a Sunday evening. He wrote a careful report, with exact steps and the error message, and tested the fix twice in a fresh install. Two weeks later the release went out. Its note said "Fixed the install on Drupal 11.5." No name, no link, nothing to show anyone. John did not report the next bug he found.

A release is the work of more people than the one who tags it. Someone reported the bug. Someone reproduced it. Someone wrote the fix, someone reviewed it, someone tested it, someone fixed the wording of the issue so the next reader understood it. When the release note names only the release, all that work disappears.

This chapter opens Part V, Credit and Community. It explains why credit belongs in the release, follows one name through a release, and then groups what many projects do into patterns. It ends with courtesy rules and with how to disclose AI help without letting it take credit that belongs to people.

---

## Why credit belongs in the release

Credit is not decoration. It does three jobs.

**It tells the truth about who did the work.** A note that lists changes without people suggests that the release manager did everything. Before:

```markdown
- Fixed the coupon bug.
```

After:

```markdown
- fix: #482 Re-enable the checkout button after a coupon is removed
  By: [jane-doe](https://example.com/u/jane-doe),
  [john-doe](https://example.com/u/john-doe)
```

**It brings people back.** Firefox, Bootstrap and Git name first-time contributors in the release itself. A newcomer who sees their name in a release note is more likely to send a second patch.

**It records responsibility.** The Linux kernel's `Reviewed-by:` and `Tested-by:` trailers say who looked at a change and how. When something breaks later, the record shows who to ask, and who already checked what.

Checkpoint 12, "Credit contributors", exists for these reasons (Chapter 15). It is one of the lines an AI agent does not tick on its own.

## Follow one name through a release

On drupal.org, credit travels with the change from the first comment to the last. Here is the path for one fix, with sample names.

**The issue.** Jane Doe reports that a module cannot install on a new Drupal minor. She uses the issue template, and the Checkpoints line "Credit contributors" starts as ❌. On drupal.org, "Whenever you comment on an issue, your contribution will automatically be credited to you as an individual." Her report is already on the record.

**The work.** John Doe reproduces the bug, a maintainer opens a merge request, and editor1 tests the fix with a fresh install. Each comments with what they did. Comments that move the issue forward are what credit is made from.

**The Contribution Record.** Before the merge, each person says whom the work was for: an organisation, a customer, or "I'm volunteering my own time". A maintainer reviews the suggested credit and saves it. This step is human. An agent that cannot save credit reports the gap instead of working around it. Then the Checkpoints line becomes ✅.

**The commit.** The subject is the issue title in the commit-type form, and the trailers list the people:

```text
fix: #123 Restore the install of the module on Drupal 11.5

By: jane-doe
By: john-doe
By: editor1
```

**The release-note line.** The bullet on the release node ends with the credit, linked to each profile:

```markdown
- fix: #123 Restore the install of the module on Drupal 11.5
  By: [jane-doe](https://www.drupal.org/u/jane-doe)
```

**The close.** The issue gets its release tag, the Release line links to the release node, the issue is set to Fixed, and a comment closes the loop:

```text
✅ Released shopdemo-2.4.1
```

Jane gets a notification that her report shipped, with a link she can show to anyone.

## Drupal: a credit record with written rules

Drupal stands out because its credit is a structured record that knows about organisations and feeds a public ranking.

On the Contribution Record, each contributor attributes the work to one or more **organisations** (the employer that paid for the time), to one or more **customers** (the client the work was for), or to unpaid volunteer time. Organisation credit ranks companies in the Drupal Marketplace. Core commits carry `By:` trailers, but the commit format page is clear that they "are not used for issue credit". The record decides.

The rule for what counts is one sentence: "Contributions must help to move the issue forward to receive credit." Useful bug reports, merge requests, substantial issue-summary updates, thoughtful triage and reviews, design, usability and accessibility work, mentoring, documented manual testing and resolving merge conflicts usually earn credit.

"RTBC +1" comments, "Rerolling, rebasing, or merging HEAD when there are no merge conflicts", forks without your own changes and reposted patches usually do not. Neither does "AI-generated comments or code that does not state the AI used and that has not been reviewed and/or tested locally." AI help is not banned. Undisclosed, untested AI output earns no credit.

Credit that ranks companies invites gaming, so Drupal wrote an abuse policy. It defines abuse as "any inauthentic contribution activity done for the purpose of farming credit", and penalties for organisations escalate from a warning to delisting. The tone is set in one line: "Our first goal is never to punish an organization or individual."

Credit is also a way in. "Issues tagged with the 'Novice' special issue tag have been identified by experienced contributors" as having "some aspect that should be easy for a new contributor to do". Tags such as *Needs tests*, *Needs change record* and *Needs release note* are work orders a newcomer can pick up and be credited for. Mentoring itself earns credit.

Much of what this book recommends was first practised there: the issue summary's "Release notes snippet", credit that records a reviewer and a tester as carefully as an author, and the November 2025 move to typed commit subjects with `By:` trailers.

## Put credit in the commit

Credit in the commit cannot be lost, and every later list can be built from it.

The Linux kernel defines the trailers much of the world reuses. "The Reported-by tag gives credit to people who find bugs and report them." "A Tested-by: tag indicates that the patch has been successfully tested (in some environment) by the person named." `Reviewed-by:`, `Suggested-by:` and `Co-developed-by:` complete the set (Chapter 21 shows a full commit). Robots are credited too: the Intel kernel test robot asks fixers to add `Reported-by: kernel test robot`.

Django asks committers to "Credit the contributors in the commit message: 'Thanks A for the report and B for review.' Use git's Co-Authored-By as appropriate, including anyone whose earlier work the change builds on." With sample names:

```text
Fixed #00000 -- Corrected the order total in the admin export.

Thanks Jane Doe for the report and John Doe for the review.
```

TYPO3's review trailers stay in history, including a CI bot (`Tested-by: core-ci`):

```text
[BUGFIX] Show parent folder after deleting the current folder

Resolves: #000000
Releases: main, 14.3
Reviewed-by: Jane Doe <jane@example.com>
Tested-by: John Doe <john@example.com>
```

WordPress has its `Props` line. "'Props' is short for 'proper respect'", and a script parses the commit logs into the release post and the Credits screen in every WordPress admin. The rule is generous: "Err on the side of giving props liberally … props should also be given to the reporter of the bug. Check any tickets that were closed as duplicates." Chapter 19 shows a WordPress commit.

## Name people on every line of the note

Some projects put the names where the reader already is: on the line that describes the change.

PostgreSQL ends every item in its major release notes with the authors and a `§` link to the commit:

```text
Change JIT to be disabled by default (Jelte Fennema-Nio) §
```

Python's What's New ends each entry with "(Contributed by … in gh-NNNNN.)". TYPO3's release pages end every line with "(thanks to Name)". Bootstrap's generated release lines say "by @author".

## Keep one list per release, and one for all time

A per-line name helps the reader of one release. A standing list helps the contributor years later.

Every Rust release announcement ends the same way: "Many people came together to create Rust 1.100.0. We couldn't have done it without all of you. Thanks!" The link goes to a permanent page that lists every contributor for that version.

curl's release procedure has a step for it: "Update `docs/THANKS`". Each `RELEASE-NOTES` file has a section that begins "This release would not have looked like this without help…", naming every reporter and helper. The list includes bots (`dependabot[bot]`), people known only by a handle ("geeknik on github"), and AI-assisted reporters. If your help shaped the release, your name is in it.

CPython's `Misc/ACKS` is the oldest thank-you file of all. Its header, verbatim:

```text
This list is not complete and not in any useful order, but I would
like to thank everybody who contributed in any way, with code, hints,
bug reports, ideas, moral support, endorsement, or even
complaints.... Without you, I would've stopped working on Python
long ago!

        --Guido
```

Django's `AUTHORS` file opens: "Here is an inevitably incomplete list of MUCH-APPRECIATED CONTRIBUTORS". Trivial changes such as typo fixes "don't warrant adding your name to the AUTHORS file". A clear rule about what qualifies keeps the list meaningful.

## Thank more than the authors

Code is the easiest work to see. The best projects make the rest visible too.

**Testers.** Joomla's GitHub release thanks each tester by handle with the number of tests they did, such as "(27)". Bootstrap's 6 Alpha 2 post thanked "everyone who tried Alpha 1, reported bugs, and sent fixes": testers of the last pre-release count as contributors.

**Reviewers and triagers.** PostgreSQL's acknowledgments name "patch authors, committers, reviewers, testers, or reporters of issues" in one list. VS Code's monthly page has a second thank-you list, "Contributions to our issue tracking". Triage keeps a tracker usable, and VS Code thanks it beside code.

**Newcomers.** Firefox's release notes name the people whose first code change shipped, "brand new volunteers!", each with a Bugzilla link. Bootstrap welcomed "the 26 people who made their first contribution to Bootstrap in Alpha 2". Wagtail adds first-time contributors to `CONTRIBUTORS.md` and says: "If in doubt … ask them how they want to be named."

**The community's choice.** GitLab features a Notable Contributor in each monthly release post, chosen through public nomination issues with emoji votes.

## Name security finders, and the people around them

Security work is often invisible by design. Credit it anyway.

Every Drupal security advisory ends with three sections: **Reported By**, **Fixed By** and **Coordinated By**. Coordination is real work, and Drupal names it. Chrome credits each external finder with the bounty paid, the date and the CVE (Chapter 20 quotes a line). Apple adds "Additional recognition" after its CVE entries for people whose help produced no CVE. Android keeps an acknowledgements page grouped by month, and Microsoft credits researchers on its Security Update Guide.

## Tools that carry credit

**all-contributors** exists "to recognize all of the different types of contributions", not only code: documentation, design, ideas, bug reports, reviews, translation and more, each with its own key. A bot adds a contributors table to the README. It suits a project whose release notes do not name people, because the README carries the credit between releases.

**CITATION.cff** holds "plain text files with human- and machine-readable citation information for software (and datasets)". GitHub shows it with copyable citations. A minimal file:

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

`version` and `date-released` should move with every release.

**A trailer script.** When credit lives in trailers, the list for a release note is one script away:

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


for name, count in credits("2.4.0", "2.4.1").most_common():
    print(f"{name} ({count})")
```

`Assisted-by:` is deliberately not in the set. It names a tool, not a person.

## Courtesy rules

Credit can be taken as well as given. These rules hold for contributors and their agents alike.

Search before creating: an existing issue or merge request may already cover the change. Never duplicate someone's merge request; test whether its diff already applies before "porting" it into a new one. Never rewrite another person's title or body; comment instead. Do not write a thread summary just to collect credit: a summary must help the issue move. Do not re-credit a closed Plan issue, because credit was settled when it closed.

Never claim a human reviewed something. The two review lines of the Checkpoints, "Reviewed by a human" and "Code review by maintainers", are never ticked by AI. A review claim above an unticked review checkbox is false on its face.

These rules match Drupal's abuse policy from the other side. The policy says what a project will not reward. The rules say what a contributor will not do.

## Disclose AI help without giving it the credit

AI assistance now shows up in commit history, and projects have started to write rules for it. A Node.js commit carries `Assisted-by: Claude Opus 5.5` beside its `Signed-off-by:` and `Reviewed-By:` trailers. A MediaWiki core commit ends "Claude was used to help with text messages and unit tests." and `Assisted-by: Claude Sonnet 4.6`. TYPO3 rules that "AI tools must not add [Signed-off-by]", the line that certifies a human's right to submit. Joomla has a Generative AI policy checkbox in its pull-request template. Drupal gives undisclosed, untested AI output no credit.

Tools carry these trailers into release notes. Vitest generates its notes from commits, including co-authors from `Co-authored-by:` trailers, and one line was credited "by @jszumski and Claude Opus 5.5". The tool did what it was built to do.

The rule in this book is different, on purpose. `AI-Generated: Yes` belongs in the commit and in the merge request or pull request. It never appears in a release note:

```text
fix: #123 Keep the session token after the account step

By: jane-doe
AI-Generated: Yes
```

The commit and the merge request are the audit trail: they say how the change was made. The release note is for the reader who installs it, and its credit lines name people. If a generator reads `Co-authored-by:` trailers, decide on purpose whether tools appear in the notes, and configure it to match.

## Credit styles at a glance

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

## What to take away

- Credit tells the truth about who did the work, brings contributors back, and records who checked what.
- Record credit at the source, in the issue record and the commit trailers, and build every list from there.
- Thank testers, reviewers, triagers, newcomers and security finders, not only authors.
- Write down what earns credit and what does not, so nobody can farm it.
- Disclose AI help in commits and merge requests; credit lines in release notes name people.

## Further reading

- Drupal: getting credit for work on issues. https://www.drupal.org/docs/develop/issues/fields-and-other-parts-of-an-issue/getting-credit-for-work-on-issues
- Drupal: abuse of the contribution credit system. https://www.drupal.org/drupalorg/docs/marketplace/abuse-of-the-contribution-credit-system
- WordPress: contributor attribution (props). https://make.wordpress.org/core/handbook/best-practices/contributor-attribution-props/
- Linux kernel: submitting patches and trailers. https://www.kernel.org/doc/html/latest/process/submitting-patches.html
- all-contributors: specification. https://allcontributors.org/en/project/specification/requirements/
- Citation File Format. https://citation-file-format.github.io/
