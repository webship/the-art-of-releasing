# Chapter 11: Testing Every Part

---

A release note can only promise what a test has shown. Every other chapter of this part rests on that sentence: the green pipeline of Chapter 8 is green because tests ran, the "Nothing to do" of an upgrade section is true because an update was tried, and the "✅ Released" comment of Chapter 9 closes an issue whose fix was proven before it merged.

This chapter is about how every part of what I release is tested, from a unit test of one function to a browser that installs a whole site from scratch and walks through it as a person would. It is also about the gates around the tests: lint jobs that really block, a 30-minute runner limit that a long suite must fit inside, and a human who opens each pull request in a browser before it is merged. The detail of writing the functional tests themselves belongs to my first book, *Automated Functional Testing Recipes*, which is this book's companion. Here the subject is the release: which tests gate it, how they are run, and how the release itself reports them.

---

## Testing is a release item

In the distribution I have released since 2016, tests were never a private matter of the developers. From the first 8.x-4 alphas, a new automated test was listed in the release notes as a change in its own right:

```text
Added the [ Feature: User Management - ... ] automated functional testing feature.
```

From 2017 every major note carried two fixed footer links, one to the automated functional testing README and one to the Gherkin features. 127 of the 231 release notes link them. The CI run appears at the top of the note: a Travis CI build link in 2017, a CircleCI badge from 8.x-5.0 to 10.0.0, and from 11.0 a git.drupalcode.org pipeline badge. The README badges of a release carry the same three facts: pipeline status, the version, and "Automated Functional Testing".

Webship release notes keep the habit and add numbers. webship-js 2.0.11 opens with the round that found its fixes:

```markdown
Found and fixed in a testing round that took every one of the 425 built-in steps
through a feature, in Chromium, Firefox and WebKit, on Node 20, 22 and 24.
```

A test that shipped is news for the people who depend on the product: it is a behaviour they can now count on.

### Tests are the exit criteria

AI agents now write much of the code in the projects I release, and that makes tests more important, not less. I wrote it down in November 2025, in "TDD & BDD in the Age of AI":

```text
TDD provides deterministic exit criteria for AI agents. Instead of relying on
the AI's judgment about when code is 'done,' tests force agents to iterate
until all requirements pass.
```

The order I follow is test first: turn the requirement into acceptance tests in Given-When-Then, let people refine the tests, let the agent work until every test passes, then add unit, functional and visual tests, and end with a human sign-off. The same post names the release reason for all of it: tests that catch regressions at commit time keep "main branches reliably releasable". A branch that is always releasable is what makes a weekly train (Chapter 10) possible.

## The layers

Each layer answers a different question, and none of them answers the others':

| Layer | The question it answers | Where it runs |
|---|---|---|
| Unit | Does this function do what it says? | every push, every PR |
| Lint and static analysis | Does the code meet its own standards? | every push, every PR, the tag |
| Install from scratch | Does a new site install, in a real browser? | before merge, before release |
| Update path | Does an existing site move to this version? | per line, before release |
| Functional acceptance | Does the product behave as its features say? | every PR, parallel CI jobs |
| A human in the browser | Does it look and work as intended? | before every merge |
| Patch gate | Does every patch still apply? | every branch, before every tag |

## Unit tests

Unit tests are the fastest layer and the one every ecosystem already has a runner for. The command is part of the project, never part of a person's memory:

```bash
node --test core/workspace-app/tests/unit/*.test.js   # Node.js, the Workspace core
vendor/bin/phpunit                                     # PHP
pytest -q                                              # Python
go test ./...                                          # Go
cargo test                                             # Rust
mvn -B test                                            # Java
ctest --output-on-failure                              # C and C++ with CMake
```

The Workspace core runs Node's own runner. Its plugin system has its own test file, which drives the plugin script against a temporary tree with `WORKSPACE_PLUGINS_NO_RESTART=1`, "so a test never restarts the dashboard that serves this machine". A test that can damage the machine it runs on is not a unit test.

What a pull request reports about its tests is evidence, so it carries numbers. Workspace pull request #1100 lists them in its Tests section: "`runtime-services.test.js` 14/14 (2 fail without the change); ... `cmd-smoke-test.sh` 308/308". "2 fail without the change" is the important half: a test that passes with and without the fix proves nothing about the fix.

The evidence rule my agents follow for the Checkpoints (Chapter 15) is the same rule in a table. Each box an agent may tick needs named proof:

| Checkpoint | The proof it needs |
|---|---|
| Testing to ensure no regression | a named green workflow run |
| Automated unit coverage | phpunit (or runner) counts |
| Automated functional coverage | scenario and step counts |
| Accessibility and Readability | phpcs, phpstan, eslint, stylelint, cspell results; an axe run |
| Update Release Notes | the drafted snippet in the issue |

"Comment, then tick." "Never tick from intent."

## Lint gates that really gate

A lint job that is allowed to fail is a suggestion. The shared Drupal GitLab CI templates provide phpcs, phpstan, cspell, eslint and stylelint jobs, and some can be set to `allow_failure`. In every project I release they are real gates:

```yaml
include:
  - project: $_GITLAB_TEMPLATES_REPO
    ref: $_GITLAB_TEMPLATES_REF
    file:
      - '/includes/include.drupalci.main.yml'
      - '/includes/include.drupalci.variables.yml'
      - '/includes/include.drupalci.workflows.yml'

phpcs:
  allow_failure: false
phpstan:
  allow_failure: false
cspell:
  allow_failure: false
eslint:
  allow_failure: false
stylelint:
  allow_failure: false
```

The templates' ref is pinned, so a change upstream cannot change the gate between two releases without a commit of mine. The rule against cheating the gate is written in the agents: "Never mask a failure. No `|| true` ... no `allow_failure: true` to make a red job 'pass'."

The same rule on GitHub Actions is simply the absence of an escape:

```yaml
- run: npm run lint            # not: npm run lint || true
- run: npx cspell "**/*.md"    # not: continue-on-error: true
```

The pipeline is run locally before it is run on the server. For drupalcode projects that means `npx gitlab-ci-local@4.73.0` with a slim `.gitlab-ci-local.yml`, and one rule: "Never ask for a merge on a red pipeline."

A lint gate catches small things, and small things are what slip into a release at the last minute. Where a committed `version:` line would trip phpcs (`Drupal.InfoFiles.AutoAddedKeys`), the release-prep merge request adds a `phpcs.xml.dist` override rather than turning the check off.

## Install from scratch, in a real browser

A site template, a profile or a distribution is tested the way a person meets it: a new project, the browser installer, the first page. The Webship Workspace builds the project (it is container-based: DDEV by default, with Docker Compose, Lando, Docksal, Podman and Kubernetes through its plugins), the installer runs in a real browser, and the round is repeated on a clean database. On Drupal:

```bash
ddev drush sql-drop -y
# then open https://<project>.ddev.site/core/install.php in the browser again
```

A fix to the installer is not done after one good install. The `symfony/runtime` fix was recorded as "Validated by 5/5 browser installs". Five rounds catch what one round does not: a cached file, a session that survived, an order that depended on timing.

Every change to a Webship site template is proven twice: on a plain Drupal base and on a Drupal CMS base. A recipe package goes further and gets a CI job of its own that installs Drupal from the recipe and asserts its content (the cucumber_starter `recipe` job).

## Update paths

New installs are half the users. The other half already run the previous version.

**An update document per line.** Each maintained line of the distribution has an UPDATE.md, and every patch release note links it under "Updating \<A> to \<B>" (90 occurrences).

**Update instructions in Gherkin.** From 8.x-4.05 (2017-07-09), the update steps in the release notes were written as scenarios a person could follow and a machine could later run:

```gherkin
When we run drush "updb" or go to "/update.php"
Then we should see the steps of updates.
When we run drush "updb" or go to "/update.php" again
Then we will have the site update with the new 8.4.05 version
```

**A dedicated upgrade line.** The 9.2.x line exists only to carry old sites from Drupal ~10.6 to ~11.4, and its "At a glance" section tells the reader what to test: "Plan an upgrade and QA window, and regression-test the existing flows: sign-in, content authoring, media, Layout Builder, blog, webforms, SEO."

**Honesty when there is no path.** Pre-releases state it: "No Update/Upgrade path at this time yet!".

The Workspace and webship-js write the same promise as a section of every release, "Upgrading from \<previous>", which is often "Nothing to do." and sometimes a precise instruction. The Workspace's own `update` command is itself tested: it must keep every settings file and the machine's own values.

## Automated functional acceptance testing: Behat since 2016, webship-js today

### Behat, 2016 to 2025

The distribution's acceptance tests began in 2016 as a Behat suite in the profile: Gherkin features, a context class, a `behat.yml`, run on Travis CI and later CircleCI. Commits added features the way they added code:

```text
Issue #2932881: Added the [ Feature: Pre-check important administrator and
development pages. ] automated functional test ...
```

Test users were given the same names as the manual testing users, so a failing scenario and a manual check talk about the same person.

### webship-js, 2025 to today

In 2025 and 2026 the suite moved to the project template and runs as webship-js: Playwright with Cucumber-js, on GitLab CI. The old Behat suite and its CircleCI configuration were removed from the profile only after "all 44 .feature files ... have been copied verbatim ... so removing them from the profile loses no test coverage". The Webship profile made the same move in its own history: `feat: #3582189 Migrate automated testing from NightwatchJS to Playwright with CucumberJS` (2026-04-01).

webship-js is now a product of its own, with 71 GitHub releases from 1.0.0 (2022-05-21) to 2.0.21 (2026-12-12), and more than a hundred platforms with step packs and Workspace plugins, each proved on a real install and tested in CI (Chapter 12, The Platforms We Test).

A feature reads as the product's promise. A sample in webship-js steps:

```gherkin
@shopdemo @checkout
Feature: Checkout as a returning customer
  As a returning customer of ShopDemo
  I want to pay for the products in my cart
  So that my order is placed

  Background:
    Given I am on "/user/login"
     When I fill in "Username" with "editor1"
      And I fill in "Password" with "CHANGE_ME"
      And I press "Log in"
     Then I should see "Log out"

  Scenario: Place an order with one product
    Given I am on "/product/coffee-mug"
     When I press "Add to cart"
      And I am on "/cart"
     Then I should see "Coffee mug"
     When I press "Checkout"
      And I fill in "Email" with "user@example.com"
      And I press "Place order"
     Then I should see "Your order is complete"
```

The Webship `fix` issue template asks for its Steps to reproduce in the same form, a "Given / When / Then" skeleton, so the bug report becomes the regression test (Chapter 14, The Issue Body and Its Templates).

### Parallel jobs inside the 30-minute limit

A full acceptance suite does not fit in one CI job. The shared runners on git.drupalcode.org stop a job at 30 minutes, so the suite is split with `parallel: N` and the features are shared out by scenario count, using the job's `CI_NODE_INDEX` and `CI_NODE_TOTAL`. The distribution's project template runs one parallel job per feature folder, 15 in all, each restoring a database dump that a pre-test stage installed once.

A generic job:

```yaml
functional:
  stage: test
  image: node:24
  needs: [install-site]
  parallel: 4
  timeout: 30m
  script:
    - npm ci
    - npx playwright install --with-deps chromium
    - node scripts/split-features.js "$CI_NODE_INDEX" "$CI_NODE_TOTAL" > shard.txt
    - npx cucumber-js $(cat shard.txt)
  artifacts:
    when: always
    paths:
      - tests/reports/
```

The split, by scenario count rather than by file count, so that one long feature does not make one job slow:

```javascript
// Share the feature files between CI_NODE_TOTAL jobs by scenario count.
const fs = require('fs');
const path = require('path');
const [index, total] = process.argv.slice(2).map(Number);

const files = [];
(function walk(dir) {
  for (const name of fs.readdirSync(dir)) {
    const p = path.join(dir, name);
    if (fs.statSync(p).isDirectory()) walk(p);
    else if (p.endsWith('.feature')) files.push(p);
  }
})('tests/features');

const weight = (f) =>
  (fs.readFileSync(f, 'utf8').match(/^\s*Scenario/gm) || []).length;
const shards = Array.from({ length: total }, () => ({ load: 0, files: [] }));
for (const f of files.sort((a, b) => weight(b) - weight(a))) {
  const s = shards.reduce((m, x) => (x.load < m.load ? x : m));
  s.load += weight(f);
  s.files.push(f);
}
console.log(shards[index - 1].files.join('\n'));
```

## The plugin browser suite: one reusable workflow

The Workspace has a core and many plugins, each in its own repository. A plugin is tested twice in its CI. First on a Node.js 24 and 26 matrix: install, lint, unit tests, and a parse of every shell script. This is the real `ci.yml` of the Umami plugin, shortened:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    strategy:
      fail-fast: false
      matrix:
        # 24: the lowest Node.js this plugin's engines field accepts (">=24").
        # 26: the latest LTS release, which the Workspace builds on.
        node: ['24', '26']
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: actions/setup-node@v7
        with:
          node-version: ${{ matrix.node }}
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm test
      - name: every shell script parses
        run: |
          git ls-files -z '*.sh' | xargs -0 -r -n1 bash -n
          echo "$(git ls-files '*.sh' | wc -l) shell script(s) parse"

  browser:
    name: webship-js features
    uses: webship/workspace/.github/workflows/plugin-browser-suite.yml@1.0.x
```

Second, through that reusable workflow, which lives once in the core repository. It checks out the core, packs the plugin "the way npm would publish it", installs it into a fresh workspace with the plugins it needs, starts the dashboard in the job, and runs the plugin's own webship-js features against it. Its header says what it refuses:

```yaml
# A plugin that ships no webship-js feature fails here: every plugin carries
# its tests.
```

One workflow, called by every plugin, means a change to how plugins are tested is made once and applies everywhere on the next run. The core's own CI does the same for the base: its `browser` job starts the dashboard with node and runs the base features on every pull request. On a developer's machine, `ddev test-dashboard browser` runs the base features and every installed plugin's features against the live dashboard. "A change lands through an issue and a pull request ... and is reviewed once the browser suite passes on a dashboard with the plugins installed from npm."

## Step packs, proven from their tarball

A webship-js step pack is proven on a real project before it is published, from the exact archive npm would receive:

```bash
npm pack                                          # in the pack's folder
bash cmd-tools-testing.sh mysite --add-steps ../webship-js-x-steps-2.0.0.tgz
bash cmd-tools-testing.sh mysite --examples x
bash cmd-tools-testing.sh mysite --run --path tests/features/x-steps/login.feature
```

Testing the tarball, not the folder, catches the classic packaging mistakes: a file left out of `files`, a path that works only inside the repository. Then webship-js itself checks the packs together: the 2.0.20 pack check "loads 65 step packs ... each resolving alone and beside the visual comparison pack with no undefined or ambiguous step".

## Ten testing rounds

Before Workspace core 1.0.21, ten testing rounds ran between 2026-11-16 and 2026-11-18. Each round's findings became issues, pull requests and releases, and the release index says so in its own words: 1.0.16 brought "fixes from the first testing rounds of the plugin lifecycle and the pages", 1.0.17 "fixes from the rounds on the platform plugins and the AI items", and 1.0.18 "fixes from the round on tests, lint and CI".

A round is not a test suite. It is a person, or an agent under a person's direction, taking one area and trying everything in it on a real install, with the suites running alongside. Rounds find what nobody thought to write a test for; the fix then adds the test.

## A human in the browser before every merge

Automated tests check what someone thought to check. A person sees the rest: a misaligned button, a confusing message, a page that passes every assertion and is still wrong. The owner's rule since 2026-11-22: "I check each PR in the MCP browser myself before merging." Release nodes and closed issues are shown in the browser too (Chapter 8 and Chapter 9).

This is also why two Checkpoints lines are never ticked by an agent: "Reviewed by a human" and "Code review by maintainers". An agent can run every suite and attach every count. It cannot be the human.

## Patch packages: the Test patches gate

webship/patches and webship/drupal-patches carry curated patches for Drupal core and contributed modules. Their gate is a GitHub Actions workflow called `Test patches`: the patch files exist, and the patches apply with composer-patches ~2.0. It gates every tag. "A red branch usually means a patch no longer applies", most often because an upstream release now includes the fix.

The project templates set `composer-exit-on-patch-failure: true`, so a stale patch fails the build instead of producing a site that silently lacks a fix:

```json
{
  "extra": {
    "composer-exit-on-patch-failure": true
  }
}
```

The fix is never to loosen the flag. It is a new webship/patches tag that drops or re-rolls the patch, then a lock regeneration in the template.

## How the world tests before release

The strongest gates in the world test more than the project's own code.

| Project | The gate | What it proves |
|---|---|---|
| SQLite | 100% branch coverage, 100% MC/DC | every branch, as deployed |
| Rust | Crater, on every new beta | every crate on crates.io still builds |
| Debian | autopkgtest with debci and britney | reverse dependencies before migration |
| Android | CTS and CTS Verifier | every device maker's build |
| Linux | KernelCI and the 0-day robot | many boards and configurations |
| Chromium | the Commit Queue | no new regressions, per change |
| GCC | DejaGNU on primary platforms | no regressions against the last release |

**SQLite** holds "100% branch test coverage in an as-deployed configuration", with 100% MC/DC from its TH3 harness. Its test code is "590 times as much test code and test scripts" as library code, and "A soak test prior to release does about 248.5 million tests." It also follows a public release checklist.

**Rust's Crater** is "a tool for compiling and running tests for every crate on crates.io (and a few on GitHub)". It runs on every new beta, on the Tuesday of release week.

**Debian's debci** "is an automated system that coordinates the execution of automated tests against packages in the Debian system". Britney can request test runs, and regressions can block migration to testing. In the hard freeze, packages without autopkgtest are treated more strictly. Ubuntu documents the same gate: autopkgtest regressions block proposed-migration.

**Android's CTS** is "a free, commercial-grade test suite and tools" used to "ensure that your Android implementations remain compatible throughout the development process". CTS Verifier holds "Tests that must be run manually". Beta builds say plainly that they "aren't Compatibility Test Suite (CTS)-approved".

**KernelCI**'s mission is "to ensure the quality, stability and long-term maintenance of the Linux kernel"; labs and CI systems send their results to a common database. The Intel kernel test robot builds and tests branches and mails "BUILD REGRESSION" reports, and asks for `Reported-by: kernel test robot` on the fix.

**Chromium's Commit Queue** "runs a curated set of test suites across a curated set of platforms for a given CL". "If there are no new regressions introduced, the CL will be submitted into the repo."

**GCC** writes the gate into its release criteria: on primary platforms, "All regressions open in Bugzilla have been analyzed", and the DejaGNU testsuite must show "no regressions" against the previous release. FFmpeg's release checklist asks to "Ensure that the FATE regression suite still passes".

The lesson I take is the one the research on these gates states directly: test downstream users' code, not only your own. For webship-js, the equivalent of Crater is running each step pack's feature files against the new core before tagging. The pack check already loads all 65 packs together against each core release; running every pack's features on its platform is the next step, and the reusable plugin workflow above already does it for every Workspace plugin.

## The testing checklist you can copy

```markdown
## Tests for <change>

- [ ] Unit: <runner> <passed>/<total>; <n> fail without the change.
- [ ] Lint: phpcs, phpstan, eslint, stylelint, cspell; no allow_failure, no || true.
- [ ] Pipeline: run <id> green, job by job; run locally first.
- [ ] Install from scratch in a real browser: <n>/<n> rounds.
- [ ] Update path from <previous>: steps followed, result written down.
- [ ] Functional: <n> scenarios, <n> steps, <browsers>; each job under 30 min.
- [ ] Accessibility: axe run, names read by hand where the tool cannot see.
- [ ] Patches: Test patches green; composer-exit-on-patch-failure on.
- [ ] A human opened the change in the browser before merge (human-only line).
```

## Chapter Summary

- Testing is a release item: new tests are listed in the notes, 127 notes link the functional tests and their Gherkin features, and releases report the rounds that found their fixes.
- Each layer answers its own question: unit, lint, install from scratch, update path, functional acceptance, a human in the browser, and the patch gate.
- Unit tests report numbers, including how many fail without the change.
- Lint jobs are real gates: `allow_failure: false`, never `|| true`, the pipeline run locally first.
- Installs are proven from scratch in a real browser, five out of five, on a plain Drupal and a Drupal CMS base.
- Update paths are written down per line, in Gherkin in the early notes, with a dedicated upgrade line and honest "no update path" statements for pre-releases.
- Acceptance testing ran on Behat from 2016 and runs on webship-js (Playwright and Cucumber-js) today, in parallel jobs inside the 30-minute limit.
- Every Workspace plugin runs its own webship-js features through one reusable workflow; step packs are proven from their tarball; ten testing rounds preceded core 1.0.21.
- The world's strongest gates (SQLite, Crater, autopkgtest, CTS, KernelCI, the Chromium CQ, GCC's DejaGNU) test downstream users' code. That is the next step for webship-js.
- How to write the functional tests themselves is the subject of the companion book, *Automated Functional Testing Recipes*.

## Further reading

- Rajab Natshah, "TDD & BDD in the Age of AI" (2025). https://natshah.com/blog/tdd-bdd-age-ai-why-ai-agents-demand-100-more-test-first-development
- Automated Functional Testing Recipes, the companion book. https://github.com/webship/automated-functional-testing-recipes
- webship-js: the testing framework and its releases. https://github.com/webship/webship-js/releases
- webship-js 2.0.11 release (the 425-step round). https://github.com/webship/webship-js/releases/tag/2.0.11
- Webship Workspace pull request #1100 (tests with numbers). https://github.com/webship/workspace/pull/1100
- Webship Workspace releases. https://github.com/webship/workspace/releases
- Webship patches. https://github.com/webship/patches
- Webship Drupal core patches 11.4.1 release. https://github.com/webship/drupal-patches/releases/tag/11.4.1
- Playwright release notes. https://playwright.dev/docs/release-notes
- Cucumber-js releases. https://github.com/cucumber/cucumber-js/releases
- Behat releases. https://github.com/Behat/Behat/releases
- SQLite: how SQLite is tested. https://sqlite.org/testing.html
- SQLite: release checklist. https://sqlite.org/src/ext/checklist/index
- Rust: Crater. https://rustc-dev-guide.rust-lang.org/tests/crater.html
- Debian: debci and autopkgtest. https://ci.debian.net/doc/
- Debian: freeze policy. https://release.debian.org/testing/freeze_policy.html
- Ubuntu: autopkgtest regressions in proposed-migration. https://documentation.ubuntu.com/project/how-ubuntu-is-made/processes/proposed-migration/autopkgtest-regressions
- Android: the Compatibility Test Suite. https://source.android.com/docs/compatibility/cts
- KernelCI: documentation. https://docs.kernelci.org/
- Linux kernel: handling regressions. https://www.kernel.org/doc/html/latest/process/handling-regressions.html
- Chromium: the Commit Queue. https://chromium.googlesource.com/chromium/src/+/main/docs/infra/cq.md
- GCC: release criteria for GCC 16. https://gcc.gnu.org/gcc-16/criteria.html
- FFmpeg: developer documentation and release process. https://ffmpeg.org/developer.html
