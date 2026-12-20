# Chapter 12: The Platforms We Test

---

The method of this part was learned on one distribution. It has to work on more than one. Since November 2026 Webship has released a steps pack, a Workspace plugin or both for more than a hundred platforms: content management systems, shops, trackers, help desks, frameworks, UI libraries, self-hosted applications and hosted services. Each of those platforms has its own way of releasing, and each Webship package that tests it has to be released too.

This chapter closes Part II with that work. It shows how a small team releases more than 300 packages without losing the rules of the earlier chapters, and what more than a hundred upstream projects taught me about releasing by the way they release themselves. Every number here was read on 2026-12-09 with `gh`, `npm view` and the platforms' own pages, and will move.

---

## The inventory

Two kinds of package carry the platforms:

- A **steps pack** is an npm package of webship-js step definitions for one platform: `@webship-js/<platform>-steps`, in the repository `github.com/webship/<platform>-steps`. It lets a test say "the shop" or "the tracker" in plain Gherkin and drive the real screens.
- A **Workspace plugin** is an npm package that adds the platform to Webship Workspace: `@webship.co/workspace-<platform>`, in `github.com/webship/workspace-<platform>`. It builds a local site of the platform, gives it a menu in the dashboard and runs the pack's features against it.

On 2026-12-09, when this chapter was first written, the webship organisation on GitHub held 103 pack repositories and 163 plugin repositories, for 103 platforms. By 2026-12-20 the numbers had grown:

| Kind | Repositories | Released | Not released |
|---|---|---|---|
| Steps packs | 134 | 133 | 1 |
| Workspace plugins | 193 | 184 | 9 |
| Total | 327 | 317 | 10 |

Together they carry 1,674 GitHub releases, up from 887 eleven days earlier. Many first releases came on 2026-12-19 and 2026-12-20: on those two days 21 packs released `2.0.0` and 25 plugins released `1.0.0`. The first was `diffy-steps` 2.0.0 on 2026-08-01; most came after 2026-11-09. Of the 103 platforms, 97 have both a pack and a plugin. Five hosted services have a pack only, because there is nothing to install locally: Diffy, Shopify, Squarespace, Webflow and HubSpot CMS. Drupal core has both, but its plugin is called `workspace-drupal`.

The other 60 or so plugins add no platform. They add a container runtime (Docker, Lando, Docksal, Podman, Kubernetes), a database engine (MariaDB, MySQL, PostgreSQL, SQLite), a hosting provider, a Git forge, a tracker, a workspace folder or a feature such as screens or the IDE. They are released the same way as the platform plugins, so the rest of this chapter treats them together.

The unreleased repositories are worth a sentence. On 2026-12-09, five platforms had empty repositories created ahead of the work: CakePHP, Contao, Open Journal Systems, Shopware and Umbraco. Five more were merged on 2026-12-08 and held: DokuWiki, Hugo, Matomo, Statamic and the Rust edition of Laravel. Their queue rows said it in the owner's words:

```text
merged 2026-12-08, not released (owner: no release for now)
```

Merged is not released. A merge says the code is ready; a release says someone decided users should have it now. All ten were released between 2026-12-17 and 2026-12-19, each when its owner said so. Chapter 7 made that a gate for one project. With more than 300 packages it is the only thing that keeps a release from being an accident.

## Where every platform sits

The platforms fall into ten families. The list below names each one with its pack, so the reader can find the repository from the name:

- **Content management:** Drupal core, Drupal CMS, WordPress, Joomla, Backdrop CMS, TYPO3, Craft CMS, Ghost, django CMS, Wagtail, Strapi, Payload, Statamic, Contao, Umbraco.
- **Static sites and site frameworks:** Astro, Gatsby, Hugo, Jekyll, Docusaurus.
- **Hosted services:** HubSpot CMS, Shopify, Squarespace, Webflow, Diffy.
- **Shops:** Magento Open Source, PrestaShop, WooCommerce, OpenCart, Shopware.
- **Business and marketing:** Odoo, EspoCRM, SuiteCRM, Mautic.
- **Learning, publishing and communities:** Moodle, LearnPress, Open Journal Systems, MediaWiki, DokuWiki, Discourse, phpBB, bbPress, BuddyPress.
- **Trackers, project management and forges:** Jira, Redmine, MantisBT, Bugzilla, OpenProject, Plane, Taiga, Leantime, Kanboard, Vikunja, WeKan, Gitea, Phorge.
- **Help desks and mail:** osTicket, FreeScout, Request Tracker, Roundcube.
- **Self-hosted applications:** Nextcloud, Home Assistant, Immich, Jellyfin, Paperless-ngx, Vaultwarden, Huginn, Uptime Kuma, Penpot, Keycloak, Grafana, Matomo, Umami, Meilisearch, Metabase, Apache Superset.
- **Frameworks and UI libraries:** Laravel (with its Go and Rust editions), Symfony, CodeIgniter, CakePHP, Filament, Django, Flask, FastAPI, Ruby on Rails, Express, NestJS, Next.js, Spring Boot, ASP.NET Core, Angular, Vue, Svelte, Flutter, Bootstrap, UIkit, Bulma, daisyUI, Material UI, Headless UI, AdminLTE.

Appendix A gives the two repository links for every one of them, and the links to each platform's own release notes and security policy.

The order in which they were built was not a matter of taste. It was written in the queue file before the first one started:

```text
W3Techs share of all websites where it can see the platform,
otherwise GitHub stars
```

A rule written down before the work starts is a promise to the reader of the list. When someone asks why their platform is not there yet, the answer is a number, not an opinion.

## How Webship releases a pack and a plugin

### Two version lines, one reason each

Every pack is on a `2.0.x` branch and every plugin on a `1.0.x` branch. Neither number is arbitrary. The first release note of the first pack gives the reason:

```text
Version starts at 2.0.0 to track the webship-js 2.0.x line this plugin peers
against
```

A pack peers against webship-js 2.0; a plugin peers against the Workspace core 1.0. The major number tells the reader which product the package belongs with, before they read anything else. When webship-js moves to 3.0, every pack moves with it, and the version says so.

The first packs climbed a ladder. `drupal-core-steps` went from `v2.0.0-beta1` at 01:51 UTC on 2026-11-09 to `v2.0.0-rc1` at 05:03 and `v2.0.0` at 06:16, all in one night, and then to 2.2.7 by 2026-11-24: 17 releases in 15 days. From the framework round on 2026-11-19, a new pack went straight to 2.0.0 and a new plugin to 1.0.0, released the same day as their proof. The ladder of Chapter 10 is for users who might be hurt by a change. A first release that nobody depends on yet has no one to warn.

### The fleet patch

Between 2026-11-24 and 2026-11-28 almost every pack and plugin got one patch release for the same change: Node.js 24 or later, and CI on Node.js 24 and 26 for the plugins. That is why so many packages show a release on those two days. Each of those notes was one bold line, for example the Astro pack 2.1.4:

```markdown
- **Node.js 24 or later:** CI runs on Node.js 24, and `engines.node` asks for
  24 or later.
```

A fleet release is the moment a short note is right. The reader needs one fact, the new floor, and needs it in the same words in every package so a search finds all of them.

### npm and GitHub, minutes apart

The npm tarball is the artefact. No pack or plugin release attaches a file on GitHub, and every package is published by hand after the merge, not by a CI job. In all 246 repositories that carry a `package.json`, the version in the repository, the latest GitHub release and the version on npm were the same on the day I checked. The ten packages missing from npm are exactly the ten held ones.

The order of the two changed, and the change is a lesson. In November the GitHub release came first. `drupal-core-steps` 2.0.0 was released on GitHub at 06:16:34 UTC on 2026-11-09 and reached npm at 06:17:29. In December npm came first. `metabase-steps` 2.0.0 reached npm at 20:56:35 UTC on 2026-12-07 and GitHub at 21:00:22, and the plugin followed it to npm at 21:02:05. When npm goes first, the GitHub release never announces a version that cannot be installed yet. For four minutes in November it could.

The order between packages matters as well. A plugin that installs a pack cannot go before it:

```text
Next after merge: publish @webship-js/statamic-steps 2.0.0, then
@webship.co/workspace-statamic 1.0.0 (its testing hook 404s until the pack
is on npm)
```

One more npm habit came from a surprise. The first publish of a new package name waits for review on npm: it shows as `0.0.0-stage`, and `npm view` answers 404 until npm releases it. The rule I keep is simple: never publish again while it waits.

Two things are missing, and the book should say so. Tags are annotated but not signed, and no package carries npm provenance attestations. Chapter 22 shows what signing and provenance give a reader. For Webship they are open work.

## The proof before the release

A pack is not released because its code looks right. It is released because a real copy of the platform was installed, opened in a browser by a person, and walked through by the suite. The brief every pack is built from fixes the order:

1. Install the platform locally: one project, the current stable version, the official install path, demo content.
2. Test each area by hand in a browser, with notes.
3. Only then write the steps, from the notes.
4. Run the suite.
5. On any failure, go back to the browser.

One sentence of that brief carries the rest:

```text
A step for a screen you did not open in the MCP browser is not allowed.
```

The release gate is written just as plainly: the full suite green against the real install, twice in a row; a dry run with no undefined and no ambiguous steps; every documented example matching a step; CI green on the default branch; and a set of assertions that must fail, confirmed to fail with a helpful message. The suite must also leave the site as it found it:

```text
Content the suite creates, it removes.
```

Running twice is not superstition. A suite that passes once and fails the second time has changed the site it tests, and a user who runs it on their own site would find that out the hard way.

### What CI does for a pack

The CI of a pack builds the real platform on the runner and runs the pack against it. The Metabase pack runs one job per platform line, "the latest and the minor before", from the official image pinned by digest:

1. `npm run test:examples`: every documented example matches a step.
2. `npm run test:secrets`: no step types a password through an action.
3. `npm run test:paths`: a feature named on the command line runs alone.
4. `npx cucumber-js --dry-run`: no undefined or ambiguous step.
5. Build the demo, with passwords from `openssl rand` written to files.
6. Run the suite, then run it again.
7. `npm run test:must-fail`: the assertions that must fail do fail.
8. Record memory peaks and the demo's logs, and upload reports and failure screenshots.

Hosted platforms cannot be installed, so their packs are proved against a local demo of the real markup, with the real sites read only. The Diffy pack ships a mock of the Diffy API, so its own suite runs with no account at all.

### What CI does for a plugin

Every plugin runs unit tests and lint on Node.js 24 and 26, parses every shell script with `bash -n`, and then calls one reusable workflow from the Workspace core repository. Its header says what it proves:

```text
a workspace from this repository, the calling plugin added from the pull
request's own code, packed the way npm would publish it, with the plugins it
needs (from npm), the dashboard started with node, and the plugin's
webship-js features run against it. No DDEV, no account, nothing outside the
runner. A plugin that ships no webship-js feature fails here: every plugin
carries its tests.
```

The words "packed the way npm would publish it" matter most. A plugin tested from its source folder can pass while the published tarball is missing a file. Testing the tarball tests what the user will install.

Plugins that claim several runtimes are proved on each. The Meilisearch plugin's first patch shows a table of four runtimes (DDEV, Docker Compose, Podman and Kubernetes), each with the memory limit read back from the running container. Later packs add the host's limits to the proof as well: a memory cap for the application, the peak it reached, and a check that the kernel killed nothing.

## What the notes carry

The release notes of the packs and plugins went through four styles in five weeks. Seeing them side by side is the quickest lesson in this book about who a note is for.

**GitHub's generated notes** came first, from 2026-11-09 to 2026-11-12: "What's Changed", one line per pull request, "New Contributors" and "Full Changelog". They are fast and they are complete, but they are written for the person who merged the pull requests. On a new repository they also list the maintainer himself as a "New Contributor", which tells the reader nothing.

**Written notes** followed from 2026-11-18. The Drupal core pack 2.2.5 is the model I would keep:

```markdown
## What changed since 2.2.4

Found by testing every step pack together (round 8 of the Webship-js
testing rounds).

### Changed

- No platform name in made-up data: a site-structure check and the README's
  example address are neutral (#99).
- A feature named on the command line runs alone, and CI checks it with
  `npm run test:paths` (#101).

No step phrase or result changed.

Install: `npm install --save-dev @webship-js/drupal-core-steps@2.2.5`
```

It says what it follows, why the release exists, what changed in the user's words, what did not change, and how to install it. "No step phrase or result changed" is the most useful line in it: it tells a user they can upgrade without reading their own tests again.

**One bold line per change** is the style of the fleet patches and most plugin patches. It suits a release with one or two changes. The Jira plugin 1.0.17 shows how much a single line can hold when it names the symptom, the cause and the fix:

```markdown
- **The work-items list filters again (#51, #52):** with htmx 4 the live
  filter and the Scope select sent no request, because their triggers used
  `from:find`. The triggers now sit on the form: typing, choosing a Scope and
  pressing Enter each reload the list.
```

**A first-release description** opens every new pack and plugin: one sentence on what it is, what it covers, how it was proved, the platform versions it was proved on, the licence and trademark lines, and the install commands. The Jira pack 2.0.0 states its proof in two sentences:

```text
Proven on a local Jira Software Data Center 11.3.13 (the long term support
release) run with Docker Compose by the pack's own site build: 11 features,
74 scenarios and 550 steps, green twice in a row, and the site left exactly
as it was found. CI builds the same site on the runner and runs the suite
twice.
```

and ends with the line every pack carries:

```text
Jira is a trademark of its owner; this pack is not affiliated with or
endorsed by it.
```

Across all four styles the notes keep three facts: the platform versions proved ("tested in CI against Metabase 0.65.8 and 0.64.10"), the floor of the product they peer against ("Needs webship-js 2.0.20 or later"), and, for a family of plugins, the order in which the family arrives ("The first engine plugin is MariaDB; MySQL, PostgreSQL and SQLite follow").

### The drift: a pull request is not a release note

A few of the newest releases went wrong in a way worth showing, because it is easy to repeat. Their notes were copied from the pull request body. Lines that belong to a review stayed in: `Closes #3`, a proof section with tables of local runs, sentences addressed to the reviewer, and the line `AI-Generated: Yes`. One of them ran to about sixty lines. The SuiteCRM pack 2.0.1, the Paperless-ngx pack 2.0.0 and the Meilisearch plugin 1.0.1 are the three I found.

Nothing in those notes is false. The proof is good proof. But each line has the wrong reader. `Closes #3` is an instruction to GitHub. A sentence to the reviewer is a message to one person. `AI-Generated: Yes` is a disclosure that belongs in the commit and the pull request, where the review happens, not in the note a user reads before upgrading. The pull request is written for the people who decide whether to merge. The release note is written for the people who decide whether to upgrade. Chapter 6 says it at length; here is the short form for a pack:

- Keep one line of proof: the platform versions and the counts, "green twice in a row".
- Link the pull request for anyone who wants the tables.
- Remove every line addressed to a reviewer, a bot or a tool.
- End with the install command.

## How the platforms release themselves

Testing more than a hundred platforms means reading as many ways of releasing. The CMS, framework and UI library families are covered in Part IV. This section is about the long tail: the trackers, help desks, self-hosted applications, shops and hosted services that rarely appear in a book about releases. They are where I found most of the habits I would copy.

### Several lines on one day

Moodle released four branches together on 2026-12-07: 5.3.2, 5.2.6, 5.1.10 and 4.5.17. Grafana released six lines on 2026-12-08, from 13.4.0 down to 12.4.17. Redmine released three series on 2026-12-02, Open Journal Systems three on 2026-12-04, Metabase three on 2026-12-08. Roundcube, Mautic, Filament, Shopware and BuddyPress do the same. One fix, every supported line, one day. The distribution I released for thirteen years did this up to three lines at a time, and it is the only honest way to keep a support promise.

### A calendar the user can read

Moodle publishes its minors for every other month and its majors for April and October, and dates the next four releases months ahead, with a modest warning:

```text
These dates may vary slightly due to unforeseen circumstances.
```

Nextcloud publishes the freeze, beta, release candidate and final dates of its next major: API freeze 2027-01-08, beta and feature freeze 2027-01-12, release candidate and string freeze 2027-01-26, final 2027-02-17. WooCommerce works on a five-week cycle with a fixed weekday for betas. Home Assistant releases on the first Wednesday of every month, and all twelve of its 2026 release posts carry that date. Jira Data Center publishes its bug-fix releases "between the first Tuesday and second Wednesday of each month". A user who can read the date plans an upgrade. A user who cannot gets a surprise.

### A record and a story

The projects with the best notes keep two layers. Home Assistant's GitHub release is a short card:

```markdown
Home Assistant 2026.12 is here!
- 15 new integrations
- 5,111 pull requests by 626 people
- [Full changelog](https://www.home-assistant.io/changelogs/core-2026.12)
```

and its blog post tells the story in a fixed shape: features, integrations, other changes, patch releases, "Backward-incompatible changes" and the full list. Grafana pairs a changelog with a "What's new" page for each minor. Flutter publishes an announcement, release notes and a page of breaking changes and migrations. Vikunja and Matomo keep the GitHub release short and point to the post.

Webship's packs and plugins have the record (the GitHub release) and the reference page on webship.co, but not yet a story for each release. For now that is a choice: no blog post per pack or plugin.

### Breaking changes and upgrade paths first

Gitea's 28.0.0 notes open with "BREAKING" and "SECURITY" groups, and mark breaking commits with `!`. Jellyfin's 12.0 notes open with "Notes on Updating" and the supported upgrade paths. Keycloak puts "Upgrading" first. Metabase opens every release with one line:

```text
Before you upgrade, back up your Metabase application database!
```

The reader who is about to upgrade reads the first lines. Put there what can hurt them.

### Security in plain words

Kanboard explains each security fix as the risk it closes:

```text
Reject empty LDAP passwords. Active Directory accepts them as unauthenticated
binds, which allowed LDAP users without two-factor authentication to be
logged in through the API without a password.
```

Huginn does the same in prose: who was affected, and with which settings. Vaultwarden lists each advisory with its identifier, severity and score, and says why the details are still private. Roundcube names the reporter of every security fix. MantisBT announces a security release before it ships. Compare the plugin changelog that says only this:

```text
* Fix: security.
```

A site owner cannot judge a risk from that line. They can only guess.

### Plain language over commit titles

Plane writes each fix as what the user will notice:

```text
Fixed accepted project invitations not adding the user to the project on
sign-in.
```

Leantime writes its highlights as short human sentences, and Taiga titles its announcements by the gain ("You can now archive projects and issue voting is back"). Set those beside the generated lists of some other projects, where Dependabot bumps and raw pull request titles sit in the same list as the fixes. Both are records. Only one is a note.

### Credit with numbers and names

Home Assistant counts "5,111 pull requests by 626 people" on the first line. Material UI opens with "A big thanks to the 37 contributors". Astro thanks the author on every entry, and Uptime Kuma adds "(Thanks @handle)" to each line. Others name nobody. Chapter 23 is about credit; the long tail shows that it costs one line.

### Cadence is a choice

FreeScout releases every Saturday. Meilisearch released a minor every Monday through the end of 2026. Home Assistant, Discourse and Uptime Kuma are monthly; Keycloak's minors and Flutter's stables are quarterly; Odoo has one major a year. WeKan often releases several times a day. Jekyll released nothing in the last year.

The version schemes follow the cadence. Home Assistant (`2026.12.0`), Huginn (`v2026.11.30`), Discourse (`v2026.12.0`) and Phorge (`2026.27`, year and week) use calendar versions. Shopware (`6.6.10.33`) and Open Journal Systems (`3.5.0-7`) use four parts. Gitea dropped its leading `1.` and went from v1.27.3 to v28.0.0; Jellyfin went from 10.11 to 12.0. None of these is wrong. What matters is that the scheme is written down and the reader can tell from a version what kind of release it is.

### The strictest gate

Apache Superset releases by vote, as every Apache Software Foundation project does. The GitHub release of a release candidate is the vote call itself:

```text
The vote will be left open until at least 72 hours have passed and the
necessary number of votes (3) have been reached.
```

The sources are signed and published on the foundation's distribution server. It is the slowest gate in this chapter and the one with the clearest record of who said yes.

### Hosted services

Shopify, Webflow, HubSpot, Squarespace and Diffy deploy continuously and have no versions a user installs. They show the other end of the scale. Shopify's changelog gives each entry a date, a title, a type (New, Improvement, Changed, Removed) and an area, and lets the reader filter by area. HubSpot marks each developer change "Announced" or "Live", flags breaking changes, and publishes a monthly roll-up. Webflow labels each card Feature or Update. Diffy publishes no changelog at all, though customers script against its API. A hosted service still releases; it just cannot hide behind a version number when it changes something under a customer's tests.

## What Webship does that the long tail does not

One habit of the Webship notes is rare in this company. The pack notes state the platform versions proved, the scenario and step counts, "green twice in a row", the assertions that must fail and the memory caps. No upstream project I sampled publishes its own end-to-end proof in the release note. It is the practice I would keep, and it is the one most at risk from the drift above: proof in a release note should be one line and a link, not the pull request pasted whole.

The long tail does several things Webship does not yet do. It signs its sources (Apache), publishes a calendar (Moodle, Nextcloud, WooCommerce), tells the story in a second layer (Home Assistant, Grafana), and counts its contributors on the first line (Home Assistant, Material UI). Each of those is on the list for the next releases of the packs and plugins.

## The ten habits

1. Release every supported line on the same day.
2. Publish a calendar, with the warning that dates can move.
3. Keep a record and a story, and link them.
4. Put breaking changes and upgrade steps first.
5. Write a security fix as the risk it closes.
6. Write each change as what the user will notice.
7. Count and name the people who made the release.
8. Choose a cadence and a version scheme, and write both down.
9. Publish the artefact before the announcement.
10. Write the note for the reader who upgrades, not for the reviewer who merged.

Chapter 30 gives the release methods behind these packages, and Chapter 31 the changelog that records them.

## Chapter Summary

- On 2026-12-20 Webship had 134 pack repositories and 193 plugin repositories: 317 released, 1,674 GitHub releases (887 on 2026-12-09).
- Packs are on 2.0.x because they peer against webship-js 2.0; plugins are on 1.0.x because they peer against the Workspace core 1.0. The version says which product a package belongs with.
- Merged is not released: ten packages were merged and held by the owner's word.
- A pack is released only after the platform was installed, walked by hand in a browser, and run by the suite twice in a row against the real install, with assertions that must fail confirmed to fail.
- A plugin's CI tests the tarball the way npm would publish it, inside a real Workspace, with the plugin's own webship-js features.
- npm before GitHub: a release note should never announce a version that cannot be installed yet.
- A pull request body is not a release note. Keep one line of proof and a link; remove what was written for the reviewer.
- The long tail of platforms shows ten habits worth copying, from same-day releases of every line to security fixes written as the risk they close.

## Further reading

- webship.co: External Webship-js steps. https://webship.co/docs/webship-js/2.0.x/extra-steps
- webship.co: a pack's step definitions (Odoo). https://webship.co/docs/webship-js/2.0.x/odoo-step-definitions
- webship.co: Webship Workspace plugins. https://webship.co/docs/webship-workspace/1.0.x/plugins
- Webship Workspace: the reusable plugin browser suite. https://github.com/webship/workspace/blob/1.0.x/.github/workflows/plugin-browser-suite.yml
- metabase-steps: a pack's CI. https://github.com/webship/metabase-steps/blob/2.0.x/.github/workflows/test.yml
- drupal-core-steps: the release ladder. https://github.com/webship/drupal-core-steps/releases
- drupal-core-steps 2.2.5: a written note. https://github.com/webship/drupal-core-steps/releases/tag/v2.2.5
- jira-steps 2.0.0: a first-release description. https://github.com/webship/jira-steps/releases/tag/v2.0.0
- workspace-jira 1.0.17: one bold line per change. https://github.com/webship/workspace-jira/releases/tag/v1.0.17
- Moodle: releases and calendar. https://moodledev.io/general/releases
- Nextcloud: maintenance and release schedule. https://github.com/nextcloud/server/wiki/Maintenance-and-Release-Schedule
- WooCommerce: release calendar. https://developer.woocommerce.com/release-calendar/
- Home Assistant: release notes. https://www.home-assistant.io/blog/categories/release-notes/
- Grafana: what's new. https://grafana.com/docs/grafana/latest/whatsnew/
- Gitea 28.4.0 release. https://github.com/go-gitea/gitea/releases/tag/v28.4.0
- Kanboard 1.2.58 release. https://github.com/kanboard/kanboard/releases/tag/v1.2.58
- Vaultwarden 1.37.5 release. https://github.com/dani-garcia/vaultwarden/releases/tag/1.37.5
- Plane 1.5.1 release. https://github.com/makeplane/plane/releases/tag/v1.5.1
- Apache Superset: the releasing guide. https://github.com/apache/superset/blob/master/RELEASING/README.md
- Shopify changelog. https://changelog.shopify.com/
- HubSpot developer changelog. https://developers.hubspot.com/changelog
- Jira Data Center release notes. https://confluence.atlassian.com/jirasoftware/jira-software-release-notes-776821069.html
