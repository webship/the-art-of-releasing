# Chapter 26: Rollbacks, Staged Rollouts and Release Metrics

It is Tuesday morning. Jane Doe tagged ShopDemo 2.0.6 an hour ago, and the first report arrives: checkout fails for stores with a custom tax plugin. Her first thought is to delete the tag and push it again with the fix. But the package registry has already served 2.0.6, and lock files around the world already point at its commit. The only way out is forward.

Every release plan needs a second page: what happens when the release is wrong. A library cannot be removed from every machine that installed it. An app cannot be pulled back from every phone. So recovery is mostly design done before the release: small changes, staged exposure, a switch that turns one change off, a plain known-issues block, and a review that produces a rule. This chapter covers those parts and ends with five numbers, computed from git tags and CI, that show whether releases are getting better.

---

## A tag cannot be taken back

The rule fits in one line: a re-release is a new tag, never `git tag -f`. Packagist rejects moved tags. A moved tag also breaks every lock file that recorded the old commit, every mirror that fetched it, and every reader who compared what they installed with the note.

The rule reaches further than tags. Anything a released version points to is part of that release. When a patch file must be re-rolled, the new file goes in under a new name, and the old one stays, because older releases still point at it.

The standards agree. Semantic Versioning says that if a breaking change ships in a minor by mistake, release a new minor that restores compatibility, never modify the released version, and document it. Keep a Changelog keeps a withdrawn version in the history with a mark:

```markdown
## [0.0.5] - 2014-12-13 [YANKED]
```

So recovery is always a new release. The only questions are which release, and how fast.

## Fix forward or roll back

There are two ways out of a bad release. Rolling back returns users to the last good state. Fixing forward ships a new release that repairs the bad one. Where the software runs decides which one you have.

| Where it runs | Roll back | Fix forward | Usual choice |
|---|---|---|---|
| Your own servers | router switch, redeploy previous build | new build through the pipeline | roll back first, then fix |
| Windows updates | Known Issue Rollback for one change | next monthly update | roll back the change, keep the rest |
| App stores | not possible for installed users | new version, after pausing | pause, then fix forward |
| Libraries and packages | users pin the previous version | new patch release | fix forward, say how to pin |
| Distributions and templates | users stay on the previous tag | new patch release, same day | fix forward |

Microsoft's Known Issue Rollback is the most precise rollback of all: "A KIR rolls back a specific change that was applied as part of a nonsecurity Windows Update release. All other changes that were made as a part of that release remain intact." It works only because the change shipped behind a switch.

On mobile there is no rollback. When you halt a staged rollout on Google Play, "no additional users will receive the app version in your existing staged rollout", but nobody who already updated goes back. Staging is a pause button, not an undo button.

For distributions, modules, Composer packages, npm packages and books, fixing forward is the only honest option. The note says how to hold back until the fix lands: pin the previous version, or wait for the next tag.

## Blue/green and canary releases

These two techniques belong to services. A release manager should still know them, because they shape what "small" means.

**Blue/green.** Martin Fowler describes "two production environments, as identical as possible." One serves traffic while the other receives the new release; then the router switches. If anything goes wrong, the router switches back.

**Canary.** Fowler again: "Canary release is a technique to reduce the risk of introducing a new software version in production by slowly rolling out the change to a small subset of users". Google's SRE workbook adds a rule that is easy to break under pressure: "We strongly advise running only one canary deployment at a time." The canary and a control group are compared on a few user-facing metrics, such as error rate and latency. Tools such as Netflix's Kayenta make that comparison statistical, so a test decides whether to widen a rollout.

Both teach what trains teach in Chapter 25: the smaller the change, the cheaper the recovery.

## Staged rollouts

A staged rollout exposes a release to a growing share of users and stops when something looks wrong.

| Who | Stages | Stop and recover |
|---|---|---|
| Apple App Store | 1%, 2%, 5%, 10%, 20%, 50%, 100% over 7 days | pause up to 30 days, any number of times |
| Google Play | a percentage you raise by hand | halt; no rollback for updated users |
| Chrome | early stable for a small share, then stable | fix before it reaches all users |
| AWS | alpha, beta, gamma, one-box, waves by region | bake time; automatic rollback on alarms |
| Azure | canary, pilot, then region by region | bake time; automatic rollback |
| Meta | employees, a small percentage, everyone | feature flags (Gatekeeper) |

One detail matters. Apple warns that "apps and app updates in phased release can be manually downloaded from the App Store by anyone at any time". A phased release limits exposure, not access.

Bake time is the part people skip. It is the wait after each stage, long enough for slow problems (a memory leak, a nightly job, a weekly report) to show before the next stage.

### Staging a library release

A package maintainer has no percentage dial. The same idea still applies, in three forms.

The pre-release ladder is a rollout by audience. `-dev`, alpha, beta, rc, stable: each step reaches readers who chose more risk.

Publish one package at a time, and let the registry serve it before a dependant goes out. For npm, wait until `npm view <pkg>@<ver> version` answers; for Packagist, read the metadata, not the CDN.

Test the downstream before tagging. Rust's Crater builds every crate on crates.io for each new beta, and Debian's autopkgtest runs reverse dependencies. A framework with plugins can load every plugin against the new core before the tag.

## Feature flags and their cost

A feature flag separates deploying code from releasing a behaviour. The code deploys; the feature stays off until someone turns it on. Google's SRE book describes flag frameworks that can "independently revert each such change immediately".

Flags are not free. Fowler's sentence: "Savvy teams view their Feature Toggles as inventory which comes with a carrying cost." Every flag is a branch in the code, a test matrix, and a question in a bug report ("which flags were on?"). Give every flag an owner and a removal issue on the day it is added, and remove release flags once the feature is out.

Flags also do not excuse silence. When a music app stopped publishing release notes because features "are rolled out and changed/improved often", its users answered: "Surely as paying customers we have a right to know what software is being installed on our devices." A rollout is a reason to describe the rollout, not to say nothing.

## Say plainly what is broken

The cheapest recovery tool is a sentence that admits what is broken. Windows puts a Known issues block in every KB article, each with Symptoms, Workaround and Next steps. Apple's developer notes pair each known issue with a "**Workaround:**" line. Android's notes save their own tracker from duplicates: "These issues are already known, so there's no need to file additional reports".

Honesty also covers what a release is not, and when it is late. Debian's point releases say: "Please note that the point release does not constitute a new version of Debian 13 but only updates some of the packages included." Fedora treats a delay as a normal, announced outcome: "due to outstanding blocker bugs F44 Final was declared NO-GO in today's Go/No-GO meeting".

It covers taking something back, too. When a feature is pulled after it was announced, say so in the release notes, where the announcement was. That is how trust survives a mistake.

The block to add when a release has a known issue:

```markdown
### Known issues

- **Symptom:** the media library shows an empty grid after the update on sites with
  more than 10,000 files.
  **Workaround:** run `drush cache:rebuild` once after `drush updb`.
  **Next step:** a fix is tracked in #1234567 and ships in the next patch release.
```

## Write down why a release is held

A release that does not happen also needs a note, where the next person will look. Prepare the draft, write at the top that nothing is tagged yet, and list the merged changes with the `git log` range behind the list. On release day, check the range again: anything merged since the draft must be added. A later session can then check the list instead of trusting it.

When a release goes out with a limitation, the note names it. A large Drupal distribution's 11.0.0 note explained why it still needed `minimum-stability: dev`: some upstream packages had no stable release. It named each package, its newest release and the upstream issue that asks for a stable. Its pre-releases were just as direct:

```text
### Only for testing!. Do not use in production or live sites yet!.
```

A reader who knows the limits plans around them. A reader who finds them alone stops trusting the next note.

## Keep each rule next to its reason

Most release rules began as an incident. Keep the incident next to the rule, because a rule without its reason is the first to be dropped when time is short.

| Rule | Its origin |
|---|---|
| "A redirect is not a saved node." | a release page that looked saved and was not |
| "Re-running one failed job proves nothing; trigger a genuinely new pipeline." | a green re-run on an old lock |
| "An overall-green pipeline is not a green build." | lint jobs marked `allow_failure` hid red results |
| "A 404 from the metadata endpoint proves nothing; ask for the release archive." | packaging judged from the wrong endpoint |
| "Never move a released tag." | a re-release attempted by moving a tag |

One more example shows the full cycle. A project released its core and its plugins together, all at 1.0.0. The round left the plugins' lock files uncommitted and published some packages before the registry served the ones they depended on. Every plugin's CI went red. The repair release came the next morning, and its note told readers exactly what had changed in the procedure: each package released one at a time, the lock regenerated and committed, and the registry allowed to serve each package before a dependant was pushed. The rule became a gate in the release checklist (Chapter 8, The Release: Tag, Package, Publish).

## Review the release without blame

Google's SRE book defines a postmortem as "a written record of an incident, its impact, the actions taken to mitigate or resolve it, the root cause(s), and the follow-up actions to prevent the incident from recurring." It must be blameless: "A blamelessly written postmortem assumes that everyone involved in an incident had good intentions". A rollback is one of its triggers, so a rollback always earns a review.

Keep a release review short and end it with the rule, so the next release can use it:

```markdown
# Release review: ShopDemo 2.0.6

## Summary
2.0.6 broke checkout for stores with a custom tax plugin. Fixed forward in 2.0.7,
41 hours later.

## Impact
Stores on 2.0.6 with a custom tax plugin could not complete an order.

## Timeline (UTC)
- 2026-12-01 09:10: 2.0.6 tagged and published
- 2026-12-01 14:32: first report (#1240)
- 2026-12-01 15:05: known issue added to the 2.0.6 note, with the pin workaround
- 2026-12-03 02:20: 2.0.7 tagged and published

## Root causes
- The tax interface gained a required argument in a patch release.
- No test covered a third-party tax plugin.

## What went well
- The report had exact steps; the known-issues block went up within an hour.

## Action items
- [ ] Add a contract test for third-party tax plugins (#1242)
- [ ] Add "interface changes" to the pre-release checklist (#1243)

## The rule this produced
"An interface change is never a patch release." Origin: this review.
```

## Five numbers worth watching

DORA defines five software delivery performance metrics in two groups. In its own words:

| Group | Metric | Definition |
|---|---|---|
| Throughput | Change lead time | "The amount of time it takes for a change to go from committed to version control to deployed in production." |
| Throughput | Deployment frequency | "The number of deployments over a given period or the time between deployments." |
| Throughput | Failed deployment recovery time | "The time it takes to recover from a deployment that fails and requires immediate intervention." |
| Instability | Change fail rate | "The ratio of deployments that require immediate intervention following a deployment." |
| Instability | Deployment rework rate | "The ratio of deployments that are unplanned but happen as a result of an incident in production." |

### Translating them for a project that releases

DORA speaks of deployments. A library, a distribution or a book has releases. So a deployment is a release tag, and lead time runs from each commit's date to the date of the first tag that contains it.

A repair release is a tag whose commits are all `fix:` or `revert:` and that comes within a short window (two days here) of the tag before it. The commit format of Chapter 16 lets a script detect it. The release before a repair counts as failed, and the gap between them is the recovery time. The rework rate is the share of releases that are repairs.

### A small script

This Python script needs only git and the tags. Run it in a clone with all tags fetched.

```python
#!/usr/bin/env python3
"""DORA-style release metrics from git tags.

Usage: python3 release_metrics.py [days]   (default: 90)
A release is a tag. A repair release is a tag whose commits are all fix:
or revert: and that follows the previous tag within REPAIR_WINDOW.
"""
import statistics
import subprocess
import sys
from datetime import datetime, timedelta, timezone

REPAIR_WINDOW = timedelta(days=2)
REPAIR_TYPES = ("fix:", "fix(", "revert:", "revert(")


def git(*args):
    done = subprocess.run(["git", *args], capture_output=True,
                          text=True, check=True)
    return done.stdout.strip()


def all_tags():
    fmt = "%(refname:short)|%(creatordate:iso-strict)"
    out = git("for-each-ref", "--sort=creatordate", f"--format={fmt}",
              "refs/tags")
    return [(name, datetime.fromisoformat(date))
            for name, date in (line.split("|") for line in out.splitlines())]


def commits(prev_tag, tag):
    out = git("log", "--no-merges", "--format=%cI|%s", f"{prev_tag}..{tag}")
    rows = [line.split("|", 1) for line in out.splitlines() if line]
    return [(datetime.fromisoformat(date), subject) for date, subject in rows]


def hours(delta):
    return f"{delta.total_seconds() / 3600:.1f} h"


def main():
    days = int(sys.argv[1]) if len(sys.argv) > 1 else 90
    since = datetime.now(timezone.utc) - timedelta(days=days)
    tags = all_tags()
    lead, failed, recovery, repairs, count = [], set(), [], 0, 0

    for i in range(1, len(tags)):
        (prev, prev_date), (tag, date) = tags[i - 1], tags[i]
        if date < since:
            continue
        count += 1
        changes = commits(prev, tag)
        lead += [date - when for when, _ in changes if when <= date]
        repair = changes and all(s.startswith(REPAIR_TYPES) for _, s in changes)
        if repair and date - prev_date <= REPAIR_WINDOW:
            repairs += 1
            failed.add(prev)
            recovery.append(date - prev_date)

    if count == 0:
        sys.exit(f"No release tags in the last {days} days.")
    print(f"Releases in the last {days} days: {count}")
    print(f"Deployment frequency: {count / (days / 7):.2f} per week")
    if lead:
        print(f"Change lead time (median): {hours(statistics.median(lead))}")
    print(f"Change fail rate: {len(failed)}/{count} = {len(failed) / count:.0%}")
    if recovery:
        mid = statistics.median(recovery)
        print(f"Failed deployment recovery time (median): {hours(mid)}")
    print(f"Deployment rework rate: {repairs}/{count} = {repairs / count:.0%}")


if __name__ == "__main__":
    main()
```

The script is simple on purpose. State its limits with its numbers: it cannot see a failure fixed inside a larger release, and a held release (never tagged) does not appear at all.

### Adding CI to the picture

The tag pipeline shows how often a release candidate failed its gate before it reached users. That is the cheapest failure there is. With the GitHub CLI:

```bash
gh run list --repo acme/shopdemo --event push --limit 200 \
  --json headBranch,conclusion,createdAt \
  --jq '.[] | select(.headBranch | test("^v?[0-9]"))
        | [.createdAt, .headBranch, .conclusion] | @tsv'
```

A branch pipeline that turns red between releases, because an upstream package moved, is the early warning. The next release will be a repair, and you know before any user does.

### Read the two groups together

Throughput is easy to show and easy to inflate. A high release count with a high rework rate is noise. A weekly train may lower the release count on purpose, and that is a good sign: readers get a rhythm, and a repair release outside the train stands out. Publish throughput only beside the instability numbers and the reviews that explain them, and let each review add a rule.

## What to take away

- A released tag, and anything it points to, never changes; recovery is always a new release.
- Roll back where you control the runtime; fix forward where you do not, and tell readers how to hold back.
- Stage exposure with bake time; for a library, the pre-release ladder and one-package-at-a-time publishing are the staged rollout.
- Feature flags carry a cost: give each one an owner and a removal date.
- Say plainly what is broken, what is held and what was taken back.
- Keep each rule next to the incident that produced it, and measure throughput and instability together.

## Further reading

- Microsoft Known Issue Rollback. https://learn.microsoft.com/troubleshoot/windows-server/installing-updates-features-roles/known-issue-rollback
- Martin Fowler, CanaryRelease. https://martinfowler.com/bliki/CanaryRelease.html
- Martin Fowler, Feature Toggles. https://martinfowler.com/articles/feature-toggles.html
- Google SRE workbook: canarying releases. https://sre.google/workbook/canarying-releases/
- Google SRE book: postmortem culture. https://sre.google/sre-book/postmortem-culture/
- DORA metrics. https://dora.dev/guides/dora-metrics/
