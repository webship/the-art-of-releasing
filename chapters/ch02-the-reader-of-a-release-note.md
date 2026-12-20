# Chapter 2: The Reader of a Release Note

---

It is Friday afternoon. Jane Doe tags ShopDemo 2.4.0, and on Monday three users ask the same question: do I need to run the update script? The note did not say. It listed twelve merged pull requests, each in the words of the developer who wrote it. Every line was true, and none of them answered the question.

A release note is written once and read many times, by people the writer will never meet. Most read only the first lines. Each comes with one question: do I need to do something?

This chapter names those readers and shows how large projects write for several at once, in layers. It sets out one rule that serves them all: write for the next action. It ends with the most common way notes fail.

---

## Who reads a release note

The writer of a note usually pictures one reader: someone like themselves, who knows the code. That reader matters least. They can read the commits. The note is for everyone else.

| Reader | First question | What serves them |
|---|---|---|
| User | What is different for me? | the change in their words |
| Site owner | Must I update, and how soon? | urgency in one line |
| Administrator | What could break, and how do I roll out? | known issues, workarounds |
| Developer | Which API changed, and how do I migrate? | breaking changes, before and after |
| Packager | What moved underneath? | dependency and platform changes |
| Security team | Which advisory, which version fixes it? | IDs, severity, fixed versions |
| App-store user | Why should I install this? | a few plain sentences |

Projects that write well have a form for each of these readers.

### Users

Firefox writes for users in their own words: "Right-clicking on text on macOS now selects the word or link under the pointer, matching other macOS apps." There is no component name, no ticket and no pull request in that sentence.

### Site owners

A site owner needs to know whether to act today. Drupal's security release 11.4.14 says so in its second sentence: "Sites are urged to update immediately after reading the following security announcements and release notes". WordPress puts the same advice in bold in its security releases.

### Administrators

An administrator rolls a release out to many machines and needs to know what might break. Every Windows update article has a Known issues block with Symptoms, Workaround and Next steps. Android's platform notes add a sentence every tracker owner should copy: "These issues are already known, so there's no need to file additional reports."

### Developers

A developer needs the breaking changes and a path through them. PHP's announcement shows each headline feature as code, old version beside new. Python's "What's New" ends with a "Porting to" section. Rust gives breaking changes a fixed heading, "Compatibility Notes". Drupal links each API change to a change record written for developers.

### Packagers

A packager rebuilds the release for a distribution and cares what moved underneath. Terraform's 1.17.3 note says that and nothing more: "This patch release contains dependency bumps ([#39564]) and upgrades the version of Go used to build the Terraform binary to Go 1.26.11 ([#39540])."

### Security teams

A security team needs identifiers it can match against its inventory: the advisory ID, the CVE, the fixed versions. Apple's security pages give each entry an **Impact** in user terms and a one-sentence **Description** of the fix, with no exploit detail. Chapter 24 covers security releases.

### App-store users

The app-store reader has the least space and the least patience. Apple asks developers to list changes "in order of importance". Google Play allows 500 characters per language and says: "Do not use release notes for promotional purposes or to solicit user actions."

### The next maintainer

One more reader is easy to forget: the person who opens the note a year later to find when and why something changed. Often that person is the one who wrote it. A note that links its issues and names its versions serves that reader for the life of the project.

## Three layers for three distances

No single page serves all those readers. The strongest projects write three layers, each for a different distance from the code: a highlight post for everyone, a reference note for the person upgrading, and the full log for the record.

| Project | Highlight post | Reference note | Full log |
|---|---|---|---|
| Drupal core | blog post per minor | release node | change records, commit list |
| PHP | announcement page | migration guide | ChangeLog from `NEWS` |
| Python | release announcement | "What's New" | `NEWS.d` changelog |
| Rust | blog post | Compatibility Notes | `RELEASES.md` |
| Go | blog post | go.dev/doc/go1.NN | Release History |
| WordPress | release announcement | Field Guide | dev notes |

Each layer has its own voice. Rust's `RELEASES.md` is one linked line per pull request under fixed headings:

```markdown
Version 1.100.0 (2026-11-12)
==========================

Language
--------
- [Stabilize never type](https://github.com/rust-lang/rust/pull/155499)
```

The blog post for the same version tells the story the list cannot: "After 10 years and 5 failed stabilization attempts, **the never type is finally stable**!"

The full log is easiest to keep when it is written with the change. PHP developers edit the `NEWS` file in the same commit as the fix. Python asks for one small file per change and says that "A good `NEWS` entry is one or two sentences long". Its "What's New" page can then reuse the wording.

## Two layers at the least

A small project needs two layers, not three: a complete record, and a short post for people. Keep a Changelog states the first principle plainly: "Changelogs are _for humans_, not machines."

jQuery makes the second layer impossible to skip. Its release tool refuses to run without a blog post:

```javascript
if ( !blogURL || !blogURL.startsWith( "https://blog.jquery.com/" ) ) {
  throw new Error( "A valid BLOG_URL must be set in the environment" );
}
```

The post is a release gate, not a courtesy.

Put the record where readers look for it. A GitHub release that only links to another site is a known complaint. TypeScript issue #65844 says: "GitHub Releases doesn't contain what's new ... Just a link to npm". If readers look in a place, put the note there.

## Write for the next action

One rule serves every reader in the table. Drupal states it best in its guide to writing core release notes. Each snippet should "explain what changed, who is affected, and what (if anything) the affected users need to do as a result."

That is three questions:

1. **What changed?** In the reader's words, not the code's.
2. **Who is affected?** So everyone else can stop reading.
3. **What do they need to do?** Including "nothing", said plainly.

Other projects reach the same rule by other routes. Kubernetes asks every pull request, "Does this PR introduce a user-facing change?", and requires a release-note block or `NONE`. Its guide asks for the past tense and an "action required" marker when an upgrade needs action.

OpenJDK writes the note inside the bug tracker, before the fix is reviewed, and asks for a summary that describes "what has actually changed, not be the original bug title". It also warns that "the release notes are often copied verbatim (including typos)".

### From issue title to note line

That last rule is the one most often missed. An issue title describes a problem. A note line describes the result.

```text
Issue #318 (the problem):
  Coupon disappears when the cart is updated

Release note line in 2.4.1 (the result):
  Updating the cart keeps the applied coupon, instead of removing it
  without a message (#318).
```

The note keeps the subject of the title, so a reader can trace it. It replaces the complaint with what now happens. It names the old behaviour once, so a reader who saw it knows the line is for them.

A Kubernetes pull request carries its note in a fenced block of the description:

```text
release-note
Fixed a bug that prevents dry-run from being honored for the
pod/eviction sub-resource.
```

A Keep a Changelog entry groups the same kind of lines under fixed headings:

```markdown
## [2.4.1] - 2026-12-09

### Fixed

- Updating the cart keeps the applied coupon (#318).

### Security

- Escape the product title in the order e-mail (GHSA-xxxx-xxxx-xxxx).
```

## Say nothing, and the note fails

The most common release note in the world is "Bug fixes and performance improvements". A whole site, collected in Michael Tsai's post on bad release notes, was "Dedicated to shaming apps for their bad release notes".

The phrase fails for three reasons. It is true of every release, so it carries no information. It hides security fixes that users should hurry to install. And it wastes the one place where users read about the product.

Whimsy fails the same way. Slack's desktop note for 4.53.304 reads: "We tuned up the engine and gave the interiors a thorough clean." Slack's security releases, though, switch to plain words: "This release includes security improvements. Updating is recommended." Copy that second sentence.

A release with nothing visible to users can still be described precisely. When a release only moves dependencies, say which and to what:

```text
Before:  Bug fixes and performance improvements.
After:   Updated the payment library from 4.2.0 to 4.2.3 (security fix,
         GHSA-xxxx-xxxx-xxxx). Cart pages load in 0.8 s, down from 1.9 s,
         on a cart of 50 items (#123).
```

For a distribution, dependency movement is most of the work, which is why its notes often give "Updates" a section of its own (Chapter 4).

## Give the number

A number turns a claim into a fact the reader can check. Storybook writes: "Core: Cut the dev server's freeze after a file edit from 39 s to 2.2 s in large projects". Figma gives the limit: "up to 50 MB".

Before and after is the most useful pair. "Faster" asks the reader to believe. "From 39 s to 2.2 s" lets them measure.

## Open with the reader

A note becomes reader-first when it answers the reader's first question before anything else. Three short sections do most of the work.

**Who is this release for?** A release line that exists only to move old sites forward should say so first. A large Drupal distribution did:

```markdown
### Who is this release for?

The distribution 9.2.0 is for upgrading existing 9.1.x (Drupal ~10.6)
sites to Drupal ~11.4. It is not for starting new projects: start a new
project on the latest ~11.0.0.
```

A reader starting a new project stops after the second sentence. That is the point.

**At a glance.** Five or six plain sentences of consequence, such as "Plan an upgrade and QA window, and regression-test the existing flows."

**Upgrading from.** Right after the summary, say what the upgrader must do. Often the whole text is "Nothing to do." When there is something, name it.

```markdown
### Upgrading from 2.4.0

Run `bin/shopdemo update` once after the package update. The new
`coupon_rules` table is created there.
```

When a release changes how existing setups behave, give it a heading of its own, such as "Behaviour change for checkout totals". This is the same idea as Rust's "Compatibility Notes" and Kubernetes' "action required".

Reader-first does not mean long. A patch release with one change needs one bullet, not five empty sections. The rule is not "write more". The rule is "write what this reader needs, and stop".

## A form for each kind of package

Different packages have different readers, so give each package type its own written form, and keep it in the release checklist. Then every release of that type looks the same.

A small module may need one typed bullet per issue and nothing else. A site template needs one plain sentence for the site owner, then Added, Changed and Fixed. A patch package can be a bare list of patches added and removed, each with its upstream link. A tool used by developers needs the outcomes, "Upgrading from", then the lists.

One line belongs in none of these notes: an `AI-Generated: Yes` trailer. It belongs in commits and in pull requests, where reviewers need it. A release note describes the release, not how each change was written.

## What to take away

- A release note has many readers, and each arrives with the question "do I need to do something?".
- Large projects write three layers: a highlight post, a reference note and the full log; a small project needs at least two.
- Write for the next action: what changed, who is affected, and what they need to do.
- Rewrite the issue title into the result before it goes into the note.
- "Bug fixes and performance improvements" says nothing; name the change, or the dependencies that moved, with numbers.
- Open with the reader ("Who is this release for?", "Upgrading from"), and stop when the reader has what they need.

## Further reading

- Drupal: writing release notes for core releases. https://www.drupal.org/node/3306655
- Keep a Changelog 1.1.0. https://keepachangelog.com/en/1.1.0/
- Kubernetes release notes guide. https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md
- OpenJDK Developers' Guide (release notes). https://openjdk.org/guide/
- Rust RELEASES.md. https://github.com/rust-lang/rust/blob/main/RELEASES.md
- Bad release notes. https://mjtsai.com/blog/2019/03/12/bad-release-notes/
