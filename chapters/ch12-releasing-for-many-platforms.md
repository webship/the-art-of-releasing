# Chapter 12: Releasing for Many Platforms

Jane Doe maintains the ShopDemo connector for three platforms: a WordPress plugin, a Drupal module and a Home Assistant integration. A fix lands on Monday and is merged into all three. On Tuesday a user installs the WordPress plugin and it fails, because the packed archive left out a new file. Another user asks which ShopDemo version works with the WordPress release that came out last week. A third asks why the Drupal fix is merged but not released.

This chapter closes Part II with the work of releasing many packages, plugins or integrations for many platforms. It covers four habits: one version line per product a package depends on, proof on a real install, a test of the packed artefact, and a merged change that waits until someone decides to release it. Then it looks at what the platforms themselves teach by the way they release.

---

## Many packages, many hosts

A package that extends a platform has two release calendars: its own and the platform's. A WordPress plugin, a Terraform provider, a Home Assistant integration, a Drupal module and an npm plugin for a framework all live on a host that moves without them. When the host releases, the package must say whether it still works.

A small team can carry many such packages if every package follows the same rules. The rules of the earlier chapters still hold. What changes is scale: a mistake that is rare in one package happens every week across fifty.

## One version line per product it depends on

A version should tell the reader which product the package belongs with, before anything else.

The simplest way is to tie the major version to the host's major. Webship's step packs for webship-js sit on a `2.0.x` line because they peer against webship-js 2.0, and its Workspace plugins on `1.0.x` because they peer against the Workspace core 1.0. When the host moves to a new major, every package moves with it, and the version says so.

Other ecosystems put the host version in metadata instead of in the version number:

- **WordPress plugins** declare "Tested up to", "the version of WordPress that the plugin has been tested against", and a "Requires at least" header. The "Stable tag" is "the version of the plugin itself", not the version of WordPress.
- **Home Assistant custom integrations** must carry a `version` in their manifest ("required. A version that AwesomeVersion understands, like "1.2.0" (SemVer) or "2026.10.1" (CalVer)"). When they are distributed through HACS, the `homeassistant` key in `hacs.json` gives "The minimum required Home Assistant version."
- **Terraform providers** are released from git tags, and "The tag must be a valid Semantic Version preceded with a `v` (for example, `v1.2.3`)."

Whichever form you use, keep it true. A "Tested up to" field that nobody updated after the last host release is a claim without a test behind it.

### Monorepos: one line or many

When many packages live in one repository, decide whether they share one version line. Lerna names the two choices. "Fixed mode Lerna projects operate on a single version line": use it "if you want to automatically tie all package versions together". "Independent mode Lerna projects allows maintainers to increment package versions independently of each other."

Changesets takes the independent route with a record per change. It "lets contributors declare how their changes should be released", and then "it'll handle updating package versions, changelogs, and publishing based on the provided changesets", with a focus on "keeping packages that rely on each other up to date".

A single line is easier to read: every package at 4.2.0 works with every other at 4.2.0. Independent lines keep releases small: a fix in one package does not bump forty others. Write the choice down in the repository.

### Release the roots first

A package that depends on another cannot be released before it. A plugin that installs a library at 2.0.0 fails if the library is not on the registry yet. Release from the roots up and wait for the registry between steps (Chapter 10 shows how `tsort` computes the order).

## Prove each package on a real install

A plugin is not released because its code looks right. It is released because a real copy of the platform was installed, opened in a browser by a person, and walked through by the suite.

The order is fixed:

1. Install the platform locally: one project, the current stable version, the official install path, demo content.
2. Test each area by hand in a browser, with notes.
3. Only then write the tests, from the notes.
4. Run the suite.
5. On any failure, go back to the browser.

One rule carries the rest: no test is written for a screen that has not first been opened in a real browser.

The release gate is just as plain. The full suite is green against the real install, twice in a row. Every documented example matches the code. CI is green on the default branch. A set of assertions that must fail is confirmed to fail, with a helpful message. And the suite leaves the site as it found it:

```text
Content the suite creates, it removes.
```

Running twice is not superstition. A suite that passes once and fails the second time has changed the site it tests. A user who runs it on their own site would find that out the hard way.

### Build the real platform in CI

CI should build the real platform on the runner and run the package against it. Run one job per supported platform line, for example "the latest and the minor before", from the platform's official image pinned by digest:

```yaml
strategy:
  fail-fast: false
  matrix:
    platform: ['<latest>@sha256:<digest>', '<previous minor>@sha256:<digest>']
steps:
  - run: npm run test:examples      # every documented example matches the code
  - run: npm run test:secrets       # no password typed in plain text
  - run: ./build-demo.sh            # the real platform, passwords from openssl rand
  - run: npm test                   # the suite
  - run: npm test                   # again: the site was left as it was found
  - run: npm run test:must-fail     # the assertions that must fail do fail
```

When a package claims several container runtimes or databases, prove it on each, and keep the result as a table in the pull request.

A hosted service (Shopify, Webflow, HubSpot) cannot be installed. Prove the package against a local copy of the real markup, or ship a mock of the service's API, so the package's own suite runs with no account at all.

## Test the packed artefact

A package tested from its source folder can pass while the published archive misses a file. Test what the user installs: the archive the registry will receive.

```bash
npm pack                       # Node.js: builds <name>-<version>.tgz
python -m build                # Python: builds the sdist and wheel in dist/
cargo package                  # Rust: builds the .crate and checks that it builds
```

Then install that archive into a fresh project and run the suite there:

```bash
npm install --save-dev ../shopdemo-connector-2.0.0.tgz
npx cucumber-js tests/features/connector/
```

Testing the archive catches the classic packaging mistakes: a file left out of `files` or `MANIFEST.in`, a path that works only inside the repository, a build step that ran locally but not in the package.

Some registries check the artefact for you. Terraform's registry requires that "All provider releases are required to be signed", with a GPG signature of the checksums file, and GoReleaser builds the binaries "for multiple platforms, creating a checksums file, and signing the release." HACS reads the version from GitHub releases and says "Just publishing tags is not enough, you need to publish releases."

### Publish the artefact before the announcement

Put the package on the registry first, then publish the release page. When the forge release comes first, it announces a version that cannot be installed yet, even if only for a few minutes. Check after each release that the version in the repository, the latest forge release and the version on the registry are the same.

## Merged is not released

A merge says the code is ready. A release says someone decided users should have it now. Across many packages, that decision is the only thing that keeps a release from being an accident.

Keep a queue that shows the difference. A merged package that is held says so in its row:

```text
merged 2026-12-08, not released (held until the maintainer decides)
```

A held package is released on the maintainer's word, not because the branch moved. Chapter 7 makes this a gate for one project; across many it needs a written list.

## One change across all packages

Sometimes one change reaches every package: a new minimum runtime, a renamed CI action, a new licence line. Release it as a fleet: one patch per package, the same short note in each.

```markdown
- **Node.js 24 or later:** CI runs on Node.js 24, and `engines.node` asks for
  24 or later.
```

A fleet release is where a short note is right. The reader needs one fact, in the same words in every package, so one search finds them all.

## What the notes carry

Each package note should keep three facts: the platform versions it was proved on ("tested in CI against ShopDemo 3.4 and 3.3"), the floor of the product it depends on ("needs ShopDemo core 2.0.20 or later"), and the install command. A first release adds one sentence on what the package is, the proof in a line, and a trademark line where the platform's name is someone else's:

```text
ShopDemo is a trademark of its owner; this package is not affiliated with or
endorsed by it.
```

A patch release says what it follows, why it exists, what changed in the user's words, and what did not change:

```markdown
## What changed since 2.2.4

### Changed

- A feature named on the command line runs alone (#101).

No step phrase or result changed.

Install: `npm install --save-dev @acme/shopdemo-connector@2.2.5`
```

"No step phrase or result changed" is the most useful line. A user can upgrade without reading their own tests again.

### A pull request is not a release note

The easiest mistake at scale is to copy the pull request body into the release. Lines that belong to a review stay in: `Closes #3`, tables of local runs, sentences addressed to the reviewer, an `AI-Generated: Yes` disclosure. Nothing in them is false, but each line has the wrong reader. The pull request is written for the people who decide whether to merge. The release note is written for the people who decide whether to upgrade (Chapter 6 covers this at length).

Keep one line of proof, link the pull request for anyone who wants the tables, remove every line addressed to a reviewer, a bot or a tool, and end with the install command.

## How the platforms release themselves

Testing many platforms means reading as many ways of releasing. Trackers, help desks, self-hosted applications, shops and hosted services rarely appear in a book about releases, but most of the habits worth copying are there. Part IV covers the CMS, framework and UI library families.

### Several lines on one day

Moodle released four branches together on 2026-12-07: 5.3.2, 5.2.6, 5.1.10 and 4.5.17. Grafana released six lines on 2026-12-08, from 13.4.0 down to 12.4.17. Redmine released three series on 2026-12-02. One fix, every supported line, one day. It is the only honest way to keep a support promise.

### A calendar the user can read

Moodle publishes its minors for every other month and its majors for April and October, with a modest warning:

```text
These dates may vary slightly due to unforeseen circumstances.
```

Nextcloud publishes the freeze, beta, release candidate and final dates of its next major. WooCommerce works on a five-week cycle with a fixed weekday for betas. Home Assistant releases on the first Wednesday of every month. Jira Data Center publishes its bug-fix releases "between the first Tuesday and second Wednesday of each month". A user who can read the date plans an upgrade. A user who cannot gets a surprise.

### A record and a story

The projects with the best notes keep two layers. Home Assistant's GitHub release is a short card that links the full changelog, and its blog post tells the story in a fixed shape, with "Backward-incompatible changes" as a section of its own. Grafana pairs a changelog with a "What's new" page for each minor. Flutter publishes an announcement, release notes and a page of breaking changes and migrations.

### Breaking changes and upgrade paths first

Gitea's 28.0.0 notes open with "BREAKING" and "SECURITY" groups. Jellyfin's 12.0 notes open with "Notes on Updating". Keycloak puts "Upgrading" first. Metabase opens every release with one line:

```text
Before you upgrade, back up your Metabase application database!
```

The reader about to upgrade reads the first lines. Put there what can hurt them.

### Security in plain words

Kanboard explains each security fix as the risk it closes:

```text
Reject empty LDAP passwords. Active Directory accepts them as unauthenticated
binds, which allowed LDAP users without two-factor authentication to be
logged in through the API without a password.
```

Vaultwarden lists each advisory with its identifier, severity and score. Roundcube names the reporter of every security fix. Compare the plugin changelog that says only this:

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

Taiga titles its announcements by the gain ("You can now archive projects and issue voting is back"). Set those beside generated lists where dependency bumps and raw pull request titles sit among the fixes. Both are records. Only one is a note.

### Cadence and version schemes are choices

FreeScout releases every Saturday. Home Assistant, Discourse and Uptime Kuma are monthly; Keycloak's minors and Flutter's stables are quarterly; Odoo has one major a year.

The version schemes follow the cadence. Home Assistant (`2026.12.0`) and Discourse (`v2026.12.0`) use calendar versions; Phorge (`2026.27`) uses year and week. Shopware (`6.6.10.33`) uses four parts. Gitea dropped its leading `1.` and went from v1.27.3 to v28.0.0. None of these is wrong. What matters is that the scheme is written down, and the reader can tell from a version what kind of release it is.

### The strictest gate

Apache Superset releases by vote, as every Apache Software Foundation project does. The release candidate's announcement is the vote call itself:

```text
The vote will be left open until at least 72 hours have passed and the
necessary number of votes (3) have been reached.
```

The sources are signed and published on the foundation's distribution server. It is the slowest gate in this chapter and the one with the clearest record of who said yes.

### Hosted services

Shopify, Webflow and HubSpot deploy continuously and have no versions a user installs. Shopify's changelog gives each entry a date, a title, a type (New, Improvement, Changed, Removed) and an area, and lets the reader filter by area. HubSpot marks each developer change "Announced" or "Live" and flags breaking changes. A hosted service still releases. It just cannot hide behind a version number when it changes something under a customer's code.

## The ten habits

1. Release every supported line on the same day.
2. Publish a calendar, with the warning that dates can move.
3. Keep a record and a story, and link them.
4. Put breaking changes and upgrade steps first.
5. Write a security fix as the risk it closes.
6. Write each change as what the user will notice.
7. Name the people who made the release.
8. Choose a cadence and a version scheme, and write both down.
9. Publish the artefact before the announcement.
10. Write the note for the reader who upgrades, not for the reviewer who merged.

Chapter 30 gives the release methods behind many packages, and Chapter 31 the changelog that records them.

## What to take away

- Tie each package to the product it depends on, in the version line or in metadata such as "Tested up to", and keep that claim true.
- In a monorepo, choose one version line or independent lines, and write the choice down.
- Prove each package on a real install of the platform, twice in a row, leaving the site as it was found.
- Test the packed archive the registry will receive, not the source folder.
- Merged is not released: a held package waits for the maintainer's word.
- Publish to the registry first, then announce, and keep the pull request body out of the release note.

## Further reading

- Lerna: version and publish. https://lerna.js.org/docs/features/version-and-publish
- Changesets. https://github.com/changesets/changesets
- Terraform: publishing providers. https://developer.hashicorp.com/terraform/registry/providers/publishing
- Home Assistant: integration manifest. https://contributors.home-assistant.io/core/integrations/manifest/
- WordPress: how your readme.txt works. https://developer.wordpress.org/plugins/wordpress-org/how-your-readme-txt-works/
- HACS: publishing an integration. https://hacs.xyz/docs/publish/start/
