# Chapter 11: Testing Every Part

The ShopDemo 2.5.0 note says "Nothing to do" under Upgrading. Every unit test passed, and the pipeline was green. On Monday a site owner runs the update and the checkout page breaks. Nobody had tried an update from 2.4.0; the tests had only covered new installs. The note promised something no test had shown.

A release note can only promise what a test has shown. This chapter covers how every part of a release is tested, from a unit test of one function to a browser that installs a whole site from scratch and walks through it as a person would. It also covers the gates around the tests: lint jobs that really block, a runner time limit a long suite must fit inside, and a person who opens each change in a browser before merge. How to write functional tests is the subject of the companion book, *Automated Functional Testing Recipes*. Here the subject is the release: which tests gate it, how they run, and how the release reports them.

---

## Tests are part of the release

A new automated test is news for the people who depend on the product. It is a behaviour they can now count on. So list it in the release notes as a change of its own:

```text
Added the [ Feature: User Management ] automated functional testing feature.
```

Put the pipeline status near the top of the note or the README, as a badge or a link. A reader then sees three facts at a glance: the pipeline status, the version, and that the product has functional tests.

When a release comes out of a testing round, say so in the note:

```markdown
Found and fixed in a testing round that ran every feature in Chromium, Firefox
and WebKit, on Node 24 and 26.
```

### Tests are the exit criteria

When AI agents write much of the code, tests matter more. The post "TDD & BDD in the Age of AI" (November 2025) puts it this way:

```text
TDD provides deterministic exit criteria for AI agents. Instead of relying on
the AI's judgment about when code is 'done,' tests force agents to iterate
until all requirements pass.
```

Work test first. Turn the requirement into acceptance tests in Given-When-Then. Let people refine the tests. Let the agent work until every test passes. Then add unit, functional and visual tests, and end with a human sign-off. Tests that catch regressions at commit time keep the main branch always releasable, and a branch that is always releasable makes a weekly train (Chapter 10) possible.

## Each layer answers one question

No layer answers another layer's question:

| Layer | The question it answers | Where it runs |
|---|---|---|
| Unit | Does this function do what it says? | every push, every PR |
| Lint and static analysis | Does the code meet its own standards? | every push, every PR, the tag |
| Install from scratch | Does a new install work, in a real browser? | before merge, before release |
| Update path | Does an existing install move to this version? | per line, before release |
| Functional acceptance | Does the product behave as its features say? | every PR, parallel CI jobs |
| A person in the browser | Does it look and work as intended? | before every merge |
| Patch gate | Does every patch still apply? | every branch, before every tag |

## Unit tests

Unit tests are the fastest layer, and every ecosystem has a runner for them. Keep the command in the project, not in a person's memory:

```bash
node --test tests/unit/*.test.js     # Node.js
vendor/bin/phpunit                   # PHP
pytest -q                            # Python
go test ./...                        # Go
cargo test                           # Rust
mvn -B test                          # Java
ctest --output-on-failure            # C and C++ with CMake
```

A unit test must not touch the machine it runs on. Run it against a temporary directory, with any restart or deploy step switched off by an environment variable. A test that can damage the machine is not a unit test.

### Report tests with numbers

What a pull request reports about its tests is evidence, so it carries numbers:

```markdown
## Tests
- `cart.test.js` 14/14 (2 fail without the change)
- `smoke-test.sh` 120/120
```

"2 fail without the change" is the important half. A test that passes with and without the fix proves nothing about the fix.

The evidence rule for the Checkpoints (Chapter 15) is the same rule in a table. Each box an agent may tick needs named proof:

| Checkpoint | The proof it needs |
|---|---|
| Testing to ensure no regression | a named green workflow run |
| Automated unit testing coverage | test and assertion counts from the runner |
| Automated functional testing coverage | scenario and step counts |
| Readability | linter results (phpcs, eslint, ruff, clippy, cspell) |
| Accessibility | an axe run naming its ruleset |
| Release notes snippet | the drafted snippet in the issue |

Comment, then tick. Never tick from intent.

## Lint gates that really gate

A lint job that may fail is a suggestion. Many shared CI templates let a job run with `allow_failure`. Turn that off for the jobs that matter. In GitLab CI with the shared Drupal templates:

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
eslint:
  allow_failure: false
cspell:
  allow_failure: false
```

Pin the templates' ref, so an upstream change cannot alter the gate between two releases without a commit in the project.

On GitHub Actions the same rule is the absence of an escape:

```yaml
- run: npm run lint            # not: npm run lint || true
- run: ruff check .            # not: continue-on-error: true
```

Write the rule against cheating the gate down: never mask a failure, no `|| true`, no `allow_failure: true` to make a red job "pass". Run the pipeline locally before it runs on the server (for GitLab CI, `gitlab-ci-local`; for GitHub Actions, `act`), and never ask for a merge on a red pipeline.

A lint gate catches small things, and small things slip into a release at the last minute. When a release commit trips a check (a committed `version:` line, for example), add a narrow override for that rule rather than turning the check off.

## Install from scratch, in a real browser

A site template, a theme, a plugin or a whole application is tested the way a person meets it: a new project, the installer, the first page. Build the project in a container, run the installer in a real browser, then drop the database and do it again.

```bash
ddev drush sql-drop -y
# then open https://<project>.ddev.site/core/install.php in the browser again
```

One good install does not prove an installer fix. Run it five times. Five rounds catch what one does not: a cached file, a surviving session, an order that depended on timing.

When a package can sit on more than one base (plain Drupal and Drupal CMS, WordPress single site and multisite, Django on SQLite and PostgreSQL), prove it on each. A recipe or template package can get a CI job of its own that installs from it and checks its content.

## Update paths

New installs are half the users. The other half already run the previous version.

Give each maintained line an update document (`UPDATE.md`), and link it from every patch release note under "Updating \<A> to \<B>". Write the update steps so a person can follow them and a machine can later run them:

```gherkin
When we run drush "updb" or go to "/update.php"
Then we should see the steps of updates.
When we run drush "updb" or go to "/update.php" again
Then we will have the site updated to the new version
```

When a line exists only to carry old sites forward, its note says what to test: "Plan an upgrade and QA window, and regression-test the existing flows: sign-in, content authoring, media, blog, webforms, SEO."

Be honest when there is no path. Pre-releases state it at the top: "No update path from 2.x yet." Every release can carry an "Upgrading from \<previous>" section. It is often "Nothing to do." and sometimes a precise instruction. Either way, someone tried it.

## Functional acceptance tests

Functional tests drive the product as a user would, through a browser or an API. The tools differ by ecosystem: Behat and Codeception in PHP, Cypress and Playwright in JavaScript, Selenium and pytest-bdd in Python, Capybara in Ruby. Cucumber-style runners (Cucumber-js, Behat, behave, webship-js on Playwright) let the feature file read as the product's promise:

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

Give test users the same names as the manual testing users, so a failing scenario and a manual check talk about the same person. Ask for bug reports in the same Given / When / Then form, so the report becomes the regression test (Chapter 14, The Issue Body and Its Templates).

When a suite moves from one tool to another, remove the old suite only after every feature has been copied over, so the move loses no coverage.

### Fit the suite inside the runner limit

A full acceptance suite rarely fits in one CI job. Shared runners stop a job after a fixed time (30 minutes on git.drupalcode.org). Split the suite into parallel jobs and share the features out by scenario count, using the job's `CI_NODE_INDEX` and `CI_NODE_TOTAL`. Install the site once in an earlier stage and let each job restore the database dump.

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

Split by scenario count, not file count, so one long feature does not slow one job:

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

Playwright (`--shard=1/4`), pytest-xdist and Cypress Cloud offer the same split built in.

## One workflow for many plugins

A product with many plugins, each in its own repository, should not copy its test setup into each one. Keep one reusable workflow in the core repository and let every plugin call it. On GitHub Actions:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        node: ['24', '26']
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: ${{ matrix.node }}
      - run: npm ci
      - run: npm run lint
      - run: npm test

  browser:
    uses: <owner>/<core>/.github/workflows/plugin-browser-suite.yml@<branch>
```

The shared workflow checks out the core, packs the plugin the way the registry would receive it, installs it into a fresh core, and runs the plugin's own features against it. It can also refuse a plugin that ships no features. A change to how plugins are tested is then made once and applies to every plugin on its next run.

Testing the packed archive rather than the folder catches the classic packaging mistakes. Chapter 12 covers it.

## Testing rounds

A testing round is not a test suite. It is a person, or an agent under a person's direction, taking one area and trying everything in it on a real install, with the suites running alongside. Rounds find what nobody thought to test. Each finding becomes an issue, a fix and a new test. The release that carries the fixes says which round found them.

## A person in the browser before every merge

Automated tests check what someone thought to check. A person sees the rest: a misaligned button, a confusing message, a page that passes every assertion and is still wrong. The rule is that the maintainer opens each pull request in the browser before merging. Release pages and closed issues are checked in the browser too (Chapter 8 and Chapter 9).

This is also why two Checkpoints lines are never ticked by an agent: "Reviewed by human" and "Code review by maintainers". An agent can run every suite and attach every count. It cannot be the person.

## The patch gate

A project that carries patches against its dependencies needs a gate that proves every patch still applies. In Composer projects that use composer-patches, a workflow applies every patch on every branch and gates every tag. A red branch usually means a patch no longer applies, most often because an upstream release now includes the fix.

Make a stale patch fail the build instead of producing a site that silently lacks a fix:

```json
{
  "extra": {
    "composer-exit-on-patch-failure": true
  }
}
```

The fix is never to loosen the flag. Drop or re-roll the patch, release, and update the lock.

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

**SQLite** holds "100% branch test coverage in an as-deployed configuration", with 100% MC/DC from its TH3 harness, and follows a public release checklist.

**Rust's Crater** is "a tool for compiling and running tests for every crate on crates.io (and a few on GitHub)". It runs on every new beta.

**Debian's debci** "is an automated system that coordinates the execution of automated tests against packages in the Debian system". Regressions can block migration to testing. Ubuntu documents the same gate.

**Android's CTS** is "a free, commercial-grade test suite and tools" used to "ensure that your Android implementations remain compatible throughout the development process". CTS Verifier holds "Tests that must be run manually".

**KernelCI**'s mission is "to ensure the quality, stability and long-term maintenance of the Linux kernel". The Intel kernel test robot builds and tests branches, mails "BUILD REGRESSION" reports, and asks for `Reported-by: kernel test robot` on the fix.

**Chromium's Commit Queue** "runs a curated set of test suites across a curated set of platforms for a given CL". "If there are no new regressions introduced, the CL will be submitted into the repo."

**GCC** writes the gate into its release criteria: on primary platforms, the DejaGNU testsuite must show "no regressions" against the previous release. FFmpeg's release checklist asks to "Ensure that the FATE regression suite still passes".

The lesson: test your downstream users' code as well as your own. A framework can run its plugins' suites against the new core before tagging, as Crater does for Rust.

## The testing checklist you can copy

```markdown
## Tests for <change>

- [ ] Unit: <runner> <passed>/<total>; <n> fail without the change.
- [ ] Lint: every linter blocks; no allow_failure, no || true.
- [ ] Pipeline: run <id> green, job by job; run locally first.
- [ ] Install from scratch in a real browser: <n>/<n> rounds.
- [ ] Update path from <previous>: steps followed, result written down.
- [ ] Functional: <n> scenarios, <n> steps, <browsers>; each job under the runner limit.
- [ ] Accessibility: axe run, names read by hand where the tool cannot see.
- [ ] Patches: patch gate green; exit on patch failure on.
- [ ] A person opened the change in the browser before merge (human-only line).
```

## What to take away

- A release note can only promise what a test has shown, so list tests in the notes and report them with numbers.
- Each layer answers one question: unit, lint, install, update, functional, a person in the browser, patches.
- A test that passes with and without the fix proves nothing; say how many fail without it.
- Lint jobs block: no `allow_failure`, no `|| true`.
- Prove installs from scratch several times, and update paths from the previous version, before the release says "Nothing to do".
- The strongest gates also test downstream users' code.

## Further reading

- Automated Functional Testing Recipes, the companion book. https://github.com/webship/automated-functional-testing-recipes
- SQLite: how SQLite is tested. https://sqlite.org/testing.html
- Rust: Crater. https://rustc-dev-guide.rust-lang.org/tests/crater.html
- Debian: debci and autopkgtest. https://ci.debian.net/doc/
- GCC: release criteria for GCC 16. https://gcc.gnu.org/gcc-16/criteria.html
