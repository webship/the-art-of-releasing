# Appendix A: Links: Release Notes, Processes and Security by Ecosystem

---

This appendix collects the pages the book draws on: where each project publishes its release notes, how it describes its release process and support windows, where its security advisories live, and where its changelog and repository sit. All links were checked on 2026-12-09. A page that refused automated checks (a bot wall, a JavaScript-only page or a login) is marked "(browser only)"; it opened in a browser or was confirmed through a search the same day. Links change: when one breaks, start again from the project's home page.

Each category opens with a short table of release methods, then one block per project with up to four lines: release notes, process and support, security, and changelog and repository. A line is left out when the research found no such page.

## Webship

| Project | Release method in one line |
|---|---|
| webship-js | Weekly releases; outcome summary, upgrade note, Added/Changed/Fixed |
| Webship Workspace | Weekly core releases; same note shape plus a webship.co page |
| webship/patches | Tags `11.0.N` and `12.0.N`, last segment only; body is one bullet per merged PR |
| webship/drupal-patches | One branch per core minor, SemVer within it; one bullet per PR |
| The first book | GitHub release with summary, bullets, page count and epubcheck result |
| Commit format | `type: #issue Summary`, as Drupal core adopted it in November 2025 |

### webship-js

- Release notes: https://github.com/webship/webship-js/releases

### Webship Workspace

- Release notes: https://github.com/webship/workspace/releases

### webship/patches

- Release notes: https://github.com/webship/patches/releases

### webship/drupal-patches

- Release notes: https://github.com/webship/drupal-patches/releases

### Automated Functional Testing Recipes

- Release notes: https://github.com/webship/automated-functional-testing-recipes/releases

### webship.co

- Release notes: https://webship.co

### Commit format

- Process and support: https://www.drupal.org/node/3586390

## Languages and runtimes

| Project | Release method in one line |
|---|---|
| PHP | Annual (late November); 2 years active plus 2 years security; "(Name)" on every NEWS line |
| Python | Annual (October, PEP 602); What's New, NEWS fragments, signed announcement |
| Java / OpenJDK | Every 6 months (March, September); notes written as sub-tasks in the bug tracker |
| Rust | Every 6 weeks on Thursdays; blog post, RELEASES.md, a thanks page per release |
| Go | Every 6 months (February, August); hand-written notes, 3-month freeze |
| Node.js | One major a year; every line LTS; generated notes with the author per line |
| Deno | Frequent minors and patches; GitHub release plus blog post |
| Bun | Frequent releases; blog post per release, canary and stable channels |
| Ruby | Annual on 25 December; NEWS.md and a news post |
| .NET | Annual (November); even versions LTS 3 years, odd STS 2 years |
| Kotlin | Language every 6 months, tooling 3 months later; What's New pages |
| Swift | Around March and September; release branch with named release managers |
| TypeScript | About quarterly; explicitly not SemVer; Beta and RC before each x.y |
| C and C++ standards | Three-year train for C++; papers, Editors' Reports, ISO ballots |
| GCC | One major a year (April or May) plus point releases; Caveats first |
| LLVM and Clang | Major every 6 months; bug-fix releases every two weeks; in-tree notes |
| CMake | Feature release about every 4 months; release-note fragments |
| Meson | Feature release every 3 to 4 months; snippet fragments merged at release |

### PHP

- Release notes: https://www.php.net/releases/8.6/en.php ; https://www.php.net/ChangeLog-8.php ; https://www.php.net/releases/
- Process and support: https://github.com/php/policies/blob/main/release-process.rst ; https://www.php.net/supported-versions.php ; https://github.com/php/policies/blob/main/feature-proposals.rst ; https://wiki.php.net/rfc
- Security: https://github.com/php/php-src/security/advisories ; https://github.com/php/policies/blob/main/security-classification.rst ; https://www.php.net/security-note.php
- Changelog and repository: https://github.com/php/php-src/blob/master/NEWS ; https://github.com/php/php-src/blob/master/CONTRIBUTING.md

### Python

- Release notes: https://docs.python.org/3/whatsnew/3.15.html ; https://www.python.org/downloads/release/python-3150/ ; https://discuss.python.org/t/python-3-15-0-final-is-here/109415 ; https://www.python.org/downloads/
- Process and support: https://peps.python.org/pep-0602/ ; https://devguide.python.org/versions/ ; https://peps.python.org/pep-0790/ ; https://peps.python.org/pep-0001/ ; https://peps.python.org/pep-0013/ ; https://peps.python.org/pep-0101/
- Security: https://www.python.org/dev/security/ ; https://github.com/psf/advisory-database ; https://mail.python.org/archives/list/security-announce@python.org/latest
- Changelog and repository: https://github.com/python/cpython/tree/main/Misc/NEWS.d ; https://github.com/python/cpython/blob/main/Misc/ACKS ; https://devguide.python.org/getting-started/pull-request-lifecycle/

### Java / OpenJDK

- Release notes: https://jdk.java.net/27/release-notes ; https://www.oracle.com/java/technologies/javase/27-relnote-issues.html ; https://openjdk.org/projects/jdk/27/
- Process and support: https://openjdk.org/jeps/3 ; https://openjdk.org/jeps/1 ; https://openjdk.org/jeps/0 ; https://openjdk.org/jeps/12 ; https://www.oracle.com/java/technologies/java-se-support-roadmap.html ; https://mreinhold.org/blog/forward-faster
- Security: https://openjdk.org/groups/vulnerability/advisories/ ; https://www.oracle.com/security-alerts/
- Changelog and repository: https://github.com/openjdk/jdk ; https://openjdk.org/guide/ ; https://openjdk.org/census

### Rust

- Release notes: https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/ ; https://blog.rust-lang.org/2026/11/27/Rust-1.100.1/ ; https://blog.rust-lang.org/releases/latest/ ; https://blog.rust-lang.org/releases/ ; https://github.com/rust-lang/rust/blob/main/RELEASES.md ; https://thanks.rust-lang.org/rust/1.100.0/ ; https://thanks.rust-lang.org/
- Process and support: https://doc.rust-lang.org/book/appendix-07-nightly-rust.html ; https://forge.rust-lang.org/release/process.html ; https://forge.rust-lang.org/release/release-notes.html ; https://github.com/rust-lang/rfcs ; https://doc.rust-lang.org/edition-guide/ ; https://rustc-dev-guide.rust-lang.org/tests/crater.html
- Security: https://www.rust-lang.org/policies/security ; https://blog.rust-lang.org/ ; https://rustsec.org/
- Changelog and repository: https://github.com/rust-lang/rust ; https://github.com/rust-lang/rust/releases

### Go

- Release notes: https://go.dev/doc/go1.27 ; https://go.dev/blog/go1.27
- Process and support: https://go.dev/s/release ; https://go.dev/wiki/Go-Release-Cycle ; https://go.dev/doc/devel/release
- Security: https://go.dev/doc/security/policy ; https://groups.google.com/g/golang-announce ; https://pkg.go.dev/vuln/ ; https://vuln.go.dev/
- Changelog and repository: https://go.dev/doc/contribute

### Node.js

- Release notes: https://github.com/nodejs/node/releases/tag/v24.23.0 ; https://nodejs.org/en/blog/release/v24.23.0
- Process and support: https://github.com/nodejs/Release ; https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule ; https://github.com/nodejs/node/blob/main/doc/contributing/releases.md
- Security: https://nodejs.org/en/blog/vulnerability ; https://github.com/nodejs/node/blob/main/SECURITY.md ; https://hackerone.com/nodejs
- Changelog and repository: https://github.com/nodejs/node/blob/main/CHANGELOG.md ; https://github.com/nodejs/node/blob/main/doc/contributing/pull-requests.md

### Deno

- Release notes: https://github.com/denoland/deno/releases/tag/v2.9.8 ; https://deno.com/blog/v2.9
- Process and support: https://docs.deno.com/runtime/fundamentals/stability_and_releases/
- Security: https://github.com/denoland/deno/security/advisories ; https://github.com/denoland/deno/blob/main/.github/SECURITY.md
- Changelog and repository: https://github.com/denoland/deno/blob/main/Releases.md ; https://github.com/denoland/deno/blob/main/.github/PULL_REQUEST_TEMPLATE.md

### Bun

- Release notes: https://bun.com/blog/bun-v1.4.5 ; https://bun.com/blog/bun-v1.4 ; https://github.com/oven-sh/bun/releases/tag/bun-v1.4.5
- Process and support: https://bun.com/docs/installation
- Security: https://github.com/oven-sh/bun/security/advisories ; https://github.com/oven-sh/bun/blob/main/SECURITY.md
- Changelog and repository: https://github.com/oven-sh/bun

### Ruby

- Release notes: https://www.ruby-lang.org/en/news/2025/12/25/ruby-4-0-0-released/ ; https://github.com/ruby/ruby/releases/tag/v4.0.10
- Process and support: https://www.ruby-lang.org/en/downloads/branches/
- Security: https://www.ruby-lang.org/en/security/ ; https://www.ruby-lang.org/en/news/2026/11/18/multiple-vulnerabilities-in-regexp-and-string/ ; https://hackerone.com/ibb
- Changelog and repository: https://github.com/ruby/ruby/blob/master/NEWS.md ; https://github.com/ruby/ruby/blob/master/doc/contributing/making_changes_to_ruby.md ; https://bugs.ruby-lang.org/

### .NET

- Release notes: https://github.com/dotnet/core/tree/main/release-notes/11.0/11.0.0 ; https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/overview ; https://devblogs.microsoft.com/dotnet/announcing-dotnet-11/ ; https://devblogs.microsoft.com/dotnet/
- Process and support: https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core ; https://github.com/dotnet/core/blob/main/releases.md ; https://github.com/dotnet/core/blob/main/release-policies.md
- Security: https://github.com/dotnet/announcements ; https://github.com/dotnet/runtime/blob/main/SECURITY.md ; https://msrc.microsoft.com/report/vulnerability/new
- Changelog and repository: https://github.com/dotnet/core/tree/main/release-notes ; https://github.com/dotnet/core/blob/main/release-notes/10.0/10.0.15/10.0.15.md

### Kotlin

- Release notes: https://kotlinlang.org/docs/whatsnew25.html ; https://github.com/JetBrains/kotlin/releases/tag/v2.5.0
- Process and support: https://kotlinlang.org/docs/releases.html ; https://kotlinlang.org/docs/kotlin-evolution-principles.html
- Security: https://kotlinlang.org/docs/security.html ; https://github.com/JetBrains/kotlin/blob/master/SECURITY.md
- Changelog and repository: https://github.com/JetBrains/kotlin/blob/master/ChangeLog.md ; https://github.com/JetBrains/kotlin/blob/master/docs/contributing.md

### Swift

- Release notes: https://www.swift.org/blog/swift-6.4-released/ ; https://www.swift.org/blog/
- Process and support: https://forums.swift.org/t/swift-6-5-release-process/90442 ; https://www.swift.org/swift-evolution/
- Security: https://www.swift.org/security/
- Changelog and repository: https://github.com/swiftlang/swift/blob/main/CHANGELOG.md ; https://www.swift.org/contributing/

### TypeScript

- Release notes: https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/ ; https://github.com/microsoft/TypeScript/releases/tag/v6.0.2
- Process and support: https://github.com/microsoft/TypeScript/wiki/TypeScript's-Release-Process ; https://github.com/microsoft/TypeScript/issues/63703 ; https://github.com/microsoft/TypeScript/issues/14116
- Security: https://github.com/microsoft/TypeScript/blob/main/SECURITY.md
- Changelog and repository: https://github.com/microsoft/TypeScript ; https://github.com/microsoft/typescript-go/blob/main/CONTRIBUTING.md

### C and C++ standards

- Release notes: https://www.open-std.org/jtc1/sc22/wg21/docs/papers/ ; https://github.com/cplusplus/draft ; https://www.open-std.org/jtc1/sc22/wg14/www/wg14_document_log ; https://herbsutter.com/2026/03/
- Process and support: https://isocpp.org/std/the-committee ; https://isocpp.org/std/status ; https://www.open-std.org/jtc1/sc22/wg21/ ; https://www.open-std.org/jtc1/sc22/wg14/www/projects ; https://www.iso.org/committee/45020.html (browser only)
- Changelog and repository: https://github.com/cplusplus/papers ; ISO C23: https://www.iso.org/standard/82075.html (browser only) ; ISO C++23: https://www.iso.org/standard/83626.html (browser only)

### GCC

- Release notes: https://gcc.gnu.org/releases.html ; https://gcc.gnu.org/gcc-16/changes.html
- Process and support: https://gcc.gnu.org/develop.html ; https://gcc.gnu.org/gcc-16/criteria.html ; https://gcc.gnu.org/releasing.html
- Security: https://gcc.gnu.org/git/?p=gcc.git;a=blob_plain;f=SECURITY.txt

### LLVM and Clang

- Release notes: https://releases.llvm.org/ ; https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html ; https://github.com/llvm/llvm-project/releases
- Process and support: https://llvm.org/docs/HowToReleaseLLVM.html ; https://llvm.org/docs/DeveloperPolicy.html
- Security: https://llvm.org/docs/Security.html

### CMake

- Release notes: https://cmake.org/cmake/help/latest/release/index.html ; https://discourse.cmake.org/c/announcements/8
- Process and support: https://gitlab.kitware.com/cmake/cmake/-/blob/master/Help/dev/maint.rst (browser only) ; mirror: https://github.com/Kitware/CMake/blob/master/Help/dev/maint.rst

### Meson

- Release notes: https://mesonbuild.com/Release-notes.html ; https://github.com/mesonbuild/meson/releases
- Process and support: https://mesonbuild.com/Release-procedure.html
- Security: https://github.com/mesonbuild/meson/security

## Libraries and servers

| Project | Release method in one line |
|---|---|
| Boost | Three times a year (April, August, December); per-library notes and an All Contributors list |
| Qt | Minor releases in April and October; selected minors are LTS |
| curl | Every 8 weeks on Wednesdays; counters, changes, bugfixes and every helper named |
| OpenSSL | April and October; an LTS every 2 years; NEWS.md and CHANGES.md with authors |
| SQLite | When ready; 100% branch coverage gate and a release checklist |
| nginx | Frequent mainline, yearly stable; `*) Bugfix:` lines with inline thanks |
| Apache httpd | When ready; three binding +1 votes over 72 hours; SECURITY first in CHANGES |
| PostgreSQL | Yearly major, quarterly minor; migration notes first, author per item |
| MySQL | Quarterly with Oracle's patch updates; calendar versions since 2026 |
| MariaDB | Long-term and rolling quarterly releases; notes with a contributor list |
| Redis | As needed; every note opens with an "Update urgency" line |
| Valkey | Independent releases of the Linux Foundation fork |
| Git | Feature release every 8 to 12 weeks through rc0 to rc2; past-tense notes |
| FFmpeg | Major releases named after scientists, point releases from release branches |
| systemd | About two a year; a numbered checklist; removals announced a release ahead |
| Mesa | Feature release every 3 months, stable every 2 weeks; rotating managers |

### Boost

- Release notes: https://www.boost.org/releases/latest/
- Process and support: https://github.com/boostorg/release-tools ; https://www.boost.org/community/policy/
- Security: https://lists.boost.org/

### Qt

- Release notes: https://github.com/qt/qtreleasenotes ; https://www.qt.io/blog/tag/releases
- Process and support: https://wiki.qt.io/QtReleasing
- Security: https://wiki.qt.io/List_of_known_vulnerabilities_in_Qt_products

### curl

- Release notes: https://curl.se/changes.html ; https://github.com/curl/curl/blob/master/RELEASE-NOTES ; credits: https://curl.se/docs/thanks.html
- Process and support: https://github.com/curl/curl/blob/master/docs/RELEASE-PROCEDURE.md ; https://curl.se/docs/releases.html ; https://curl.se/docs/versions.html
- Security: https://curl.se/docs/security.html ; https://curl.se/docs/vulnerabilities.html

### OpenSSL

- Release notes: https://openssl-library.org/news/changelog/ ; https://openssl-library.org/news/newslog/
- Process and support: https://openssl-library.org/policies/releasestrat/ ; https://openssl-library.org/policies/general/versioning-policy/ ; https://openssl-library.org/policies/general/release-policy/
- Security: https://openssl-library.org/news/vulnerabilities/ ; https://openssl-library.org/policies/general/security-policy/
- Changelog and repository: https://github.com/openssl/openssl/blob/master/CHANGES.md

### SQLite

- Release notes: https://sqlite.org/changes.html ; https://sqlite.org/chronology.html
- Process and support: https://sqlite.org/src/ext/checklist/index ; https://sqlite.org/testing.html ; https://sqlite.org/lts.html ; https://sqlite.org/versionnumbers.html
- Security: https://sqlite.org/cves.html
- Changelog and repository: https://sqlite.org/src/timeline

### nginx

- Release notes: https://nginx.org/en/CHANGES ; https://github.com/nginx/nginx/releases
- Process and support: https://nginx.org/en/download.html ; https://nginx.org/en/docs/contributing_changes.html
- Security: https://nginx.org/en/security_advisories.html

### Apache httpd

- Release notes: https://downloads.apache.org/httpd/CHANGES_2.4
- Process and support: https://httpd.apache.org/dev/release.html ; https://httpd.apache.org/dev/voting.html ; KEYS: https://downloads.apache.org/httpd/KEYS
- Security: https://httpd.apache.org/security/vulnerabilities_24.html ; https://httpd.apache.org/security_report.html

### PostgreSQL

- Release notes: https://www.postgresql.org/docs/release/ ; https://www.postgresql.org/docs/19/release-19.html
- Process and support: https://www.postgresql.org/support/versioning/ ; https://www.postgresql.org/developer/roadmap/ ; https://wiki.postgresql.org/wiki/Release_Management_Team
- Security: https://www.postgresql.org/support/security/

### MySQL

- Release notes: https://dev.mysql.com/doc/relnotes/mysql/8.4/en/ (browser only)
- Process and support: https://dev.mysql.com/doc/refman/26.10/en/mysql-releases.html (browser only) ; https://blogs.oracle.com/mysql/a-more-predictable-mysql-release-model-calendar-versions-lts-and-innovation (browser only)
- Security: https://www.oracle.com/security-alerts/

### MariaDB

- Release notes: https://mariadb.com/docs/release-notes ; https://mariadb.org/mariadb/all-releases/
- Process and support: https://mariadb.org/about/#maintenance-policy
- Security: https://mariadb.org/about/security-policy/

### Redis

- Release notes: https://github.com/redis/redis/releases ; https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/
- Security: https://github.com/redis/redis/blob/unstable/SECURITY.md

### Valkey

- Release notes: https://github.com/valkey-io/valkey/releases
- Security: https://github.com/valkey-io/valkey/security

### Git

- Release notes: https://github.com/git/git/tree/master/Documentation/RelNotes
- Process and support: https://git-scm.com/docs/howto/maintain-git ; https://github.com/git/git/blob/master/Documentation/howto/maintain-git.adoc ; https://git-scm.com/docs/SubmittingPatches ; https://git-scm.com/docs/git-interpret-trailers
- Security: https://github.com/git/git/security/advisories ; https://git-scm.com/community
- Changelog and repository: https://github.com/git/git

### FFmpeg

- Release notes: https://ffmpeg.org/download.html
- Process and support: https://ffmpeg.org/developer.html
- Security: https://ffmpeg.org/security.html
- Changelog and repository: https://git.ffmpeg.org/gitweb/ffmpeg.git/blob/HEAD:/Changelog

### systemd

- Release notes: https://github.com/systemd/systemd/releases
- Process and support: https://systemd.io/RELEASE/
- Security: https://systemd.io/SECURITY/
- Changelog and repository: https://github.com/systemd/systemd/blob/main/NEWS

### Mesa

- Release notes: https://docs.mesa3d.org/relnotes.html
- Process and support: https://docs.mesa3d.org/releasing.html ; https://docs.mesa3d.org/release-calendar.html
- Security: https://lists.freedesktop.org/archives/mesa-announce/

## CMSs

| Project | Release method in one line |
|---|---|
| Drupal | Minors in June and December, monthly patch and security windows on Wednesdays |
| WordPress | Three majors a year (2026 goal); a named release squad; props in every commit |
| Joomla | SemVer minors per roadmap; testers listed with counts |
| Backdrop CMS | Minor every 4 months (15 January, May, September) |
| TYPO3 | About 18-month major cycle ending in an LTS; "(thanks to Name)" on every line |
| Craft CMS | GitHub releases and a hand-kept CHANGELOG; published supported versions |
| Ghost | Frequent GitHub releases plus a public changelog page |
| Strapi | GitHub releases; support table in SECURITY.md |
| Umbraco | GitHub releases and a releases portal with LTS dates |
| Magento / Adobe Commerce | Annual full patch in May, quarterly patch releases `2.4.x-pN` |
| PrestaShop | GitHub releases; a documented minor-release lifecycle |
| Grav | GitHub releases and CHANGELOG; supported versions in SECURITY.md |
| Concrete CMS | GitHub releases and version history; SemVer and supported versions |
| Wagtail | Feature release every 3 months; LTS every fourth release |
| Directus | GitHub releases; no published policy found |
| Payload | GitHub releases; SECURITY.md |
| Statamic | GitHub releases; no published policy found |
| DokuWiki | Named releases with a changes page |
| MediaWiki | Major every 6 months, LTS every 2 years; RELEASE-NOTES file |
| Plone | Towncrier fragments into CHANGES.md; published release schedule |

### Drupal

- Release notes: https://www.drupal.org/project/drupal/releases ; https://www.drupal.org/project/drupal/releases/11.4.0 ; https://www.drupal.org/blog/drupal-11-4-0 ; https://www.drupal.org/node/3306655
- Process and support: https://www.drupal.org/about/core/policies/core-release-cycles ; https://www.drupal.org/about/core/policies/core-release-cycles/schedule ; https://www.drupal.org/about/core/policies/core-release-cycles/release-process-overview ; https://www.drupal.org/node/1015226
- Security: https://www.drupal.org/security ; https://www.drupal.org/security/core ; https://www.drupal.org/drupal-security-team/security-risk-levels-defined ; https://www.drupal.org/security-advisory-policy ; https://www.drupal.org/drupal-security-team/security-advisory-process-and-permissions-policy ; https://lists.drupal.org/pipermail/security-news/2025-November/001736.html ; https://lists.drupal.org/pipermail/security-news/2025-November/001735.html (browser only)
- Changelog and repository: https://git.drupalcode.org/project/drupal ; https://github.com/drupal/drupal ; commit format: https://www.drupal.org/node/3586390 ; credit: https://www.drupal.org/node/2888804 ; https://drupal-mrn.dev/

### WordPress

- Release notes: https://wordpress.org/news/category/releases/ ; https://wordpress.org/news/2026/12/vince/
- Process and support: https://make.wordpress.org/core/handbook/about/how-the-release-cycle-works/ ; https://make.wordpress.org/core/handbook/about/how-the-release-cycle-works/wordpress-release-team-and-focus-leads/
- Security: https://make.wordpress.org/core/handbook/testing/reporting-security-vulnerabilities/ ; https://hackerone.com/wordpress
- Changelog and repository: https://github.com/WordPress/wordpress-develop ; https://core.trac.wordpress.org/ (browser only)

### Joomla

- Release notes: https://github.com/joomla/joomla-cms/releases ; https://www.joomla.org/announcements/release-news/joomla-6-2-2-5-4-12-security-release.html
- Process and support: https://developer.joomla.org/development-strategy.html ; https://developer.joomla.org/roadmap.html
- Security: https://developer.joomla.org/security-centre.html
- Changelog and repository: https://github.com/joomla/joomla-cms

### Backdrop CMS

- Release notes: https://github.com/backdrop/backdrop/releases
- Process and support: https://backdropcms.org/releases (browser only)
- Security: https://backdropcms.org/security (browser only)
- Changelog and repository: https://github.com/backdrop/backdrop ; https://github.com/backdrop/backdrop-issues

### TYPO3

- Release notes: https://get.typo3.org/release-notes/14.3.13 ; https://docs.typo3.org/c/typo3/cms-core/main/en-us/Changelog/14.3/Index.html
- Process and support: https://typo3.org/cms/roadmap ; https://get.typo3.org/api/v1/major/
- Security: https://typo3.org/help/security-advisories
- Changelog and repository: https://github.com/TYPO3/typo3

### Craft CMS

- Release notes: https://github.com/craftcms/cms/releases
- Process and support: https://craftcms.com/knowledge-base/supported-versions
- Security: https://github.com/craftcms/cms/security/policy
- Changelog and repository: https://github.com/craftcms/cms/blob/5.x/CHANGELOG.md

### Ghost

- Release notes: https://github.com/TryGhost/Ghost/releases ; https://ghost.org/changelog/
- Security: https://docs.ghost.org/security/ ; https://github.com/TryGhost/Ghost/security/advisories
- Changelog and repository: https://github.com/TryGhost/Ghost

### Strapi

- Release notes: https://github.com/strapi/strapi/releases
- Process and support: https://github.com/strapi/strapi/blob/develop/SECURITY.md
- Security: https://github.com/strapi/strapi/security/advisories
- Changelog and repository: https://github.com/strapi/strapi

### Umbraco

- Release notes: https://github.com/umbraco/Umbraco-CMS/releases ; https://releases.umbraco.com/
- Process and support: https://umbraco.com/products/knowledge-center/long-term-support-and-end-of-life/ (browser only)
- Security: https://github.com/umbraco/Umbraco-CMS/security/advisories
- Changelog and repository: https://github.com/umbraco/Umbraco-CMS

### Magento Open Source / Adobe Commerce

- Release notes: https://experienceleague.adobe.com/en/docs/commerce-operations/release/notes/magento-open-source/2-4-9 ; https://experienceleague.adobe.com/en/docs/commerce-operations/release/notes/overview
- Process and support: https://experienceleague.adobe.com/en/docs/commerce-operations/release/planning/schedule ; https://experienceleague.adobe.com/en/docs/commerce-operations/release/planning/lifecycle-policy
- Security: https://helpx.adobe.com/security/products/magento.html (browser only)
- Changelog and repository: https://github.com/magento/magento2

### PrestaShop

- Release notes: https://github.com/PrestaShop/PrestaShop/releases ; https://build.prestashop-project.org/
- Process and support: https://devdocs.prestashop-project.org/9/project/release/minor-release-lifecycle/
- Security: https://github.com/PrestaShop/PrestaShop/security/advisories
- Changelog and repository: https://github.com/PrestaShop/PrestaShop

### Grav

- Release notes: https://github.com/getgrav/grav/releases
- Process and support: https://github.com/getgrav/grav/blob/develop/SECURITY.md
- Security: https://github.com/getgrav/grav/security/advisories
- Changelog and repository: https://github.com/getgrav/grav/blob/develop/CHANGELOG.md

### Concrete CMS

- Release notes: https://github.com/concretecms/concretecms/releases ; https://documentation.concretecms.org/developers/introduction/version-history
- Process and support: https://www.concretecms.org/security
- Changelog and repository: https://github.com/concretecms/concretecms

### Wagtail

- Release notes: https://github.com/wagtail/wagtail/tree/main/docs/releases ; https://github.com/wagtail/wagtail/releases
- Process and support: https://github.com/wagtail/wagtail/blob/main/docs/releases/release_process.md ; https://github.com/wagtail/wagtail/wiki/Release-schedule
- Security: https://github.com/wagtail/wagtail/security/advisories ; https://docs.wagtail.org/en/latest/contributing/security.html
- Changelog and repository: https://github.com/wagtail/wagtail/blob/main/CHANGELOG.txt

### Directus

- Release notes: https://github.com/directus/directus/releases
- Security: https://github.com/directus/directus/security/advisories
- Changelog and repository: https://github.com/directus/directus

### Payload

- Release notes: https://github.com/payloadcms/payload/releases
- Security: https://github.com/payloadcms/payload/security/advisories ; https://github.com/payloadcms/payload/blob/main/SECURITY.md
- Changelog and repository: https://github.com/payloadcms/payload

### Statamic

- Release notes: https://github.com/statamic/cms/releases
- Security: https://github.com/statamic/cms/security/advisories
- Changelog and repository: https://github.com/statamic/cms

### DokuWiki

- Release notes: https://www.dokuwiki.org/changes (browser only) ; https://github.com/splitbrain/dokuwiki/releases
- Process and support: https://www.dokuwiki.org/devel:releases (browser only)
- Security: https://www.dokuwiki.org/security (browser only)
- Changelog and repository: https://github.com/splitbrain/dokuwiki

### MediaWiki

- Release notes: https://www.mediawiki.org/wiki/Release_notes ; https://github.com/wikimedia/mediawiki/blob/REL1_47/RELEASE-NOTES-1.47
- Process and support: https://www.mediawiki.org/wiki/Version_lifecycle
- Security: https://www.mediawiki.org/wiki/Reporting_security_bugs
- Changelog and repository: https://github.com/wikimedia/mediawiki ; credits: https://github.com/wikimedia/mediawiki/blob/master/CREDITS

### Plone

- Process and support: https://plone.org/download/release-schedule
- Security: https://plone.org/security/hotfixes
- Changelog and repository: https://github.com/plone/Products.CMFPlone/blob/master/CHANGES.md ; https://github.com/plone/Products.CMFPlone

## Web frameworks

| Project | Release method in one line |
|---|---|
| Django | About every 8 months, annual from 2028; "Backwards incompatible changes" heading |
| Symfony | Minors in May and November, major every 2 years; UPGRADE files |
| Laravel | Major yearly, weekly minor and patch; upgrade guide with impact likelihood |
| Ruby on Rails | Minor about every 6 months; per-gem CHANGELOGs with a name per entry |
| Spring Boot | Minors in May and November; wiki notes and a contributors list |
| CodeIgniter 4 | GitHub releases and CHANGELOG; no formal policy page found |
| CakePHP | Published release policy; release posts and GitHub releases |
| Yii | Published release cycle; framework CHANGELOG |
| Laminas | Per-package releases; end-of-life schedule posts |
| Flask (Pallets) | Changes page per project; published versions and releases pages |
| Express | GitHub releases and History.md; support page |
| NestJS | GitHub releases; Angular-style commits |
| Next.js | Blog post per minor; release channels documented; support policy |
| Nuxt | Blog post per minor; GitHub releases; public roadmap |
| ASP.NET Core | Ships with .NET each November; What's New pages |
| Phoenix | GitHub releases and CHANGELOG; supported versions in SECURITY.md |

### Django

- Release notes: https://docs.djangoproject.com/en/dev/releases/ ; https://www.djangoproject.com/weblog/2026/aug/05/django-61-released/
- Process and support: https://docs.djangoproject.com/en/dev/internals/release-process/ ; https://www.djangoproject.com/download/ ; https://docs.djangoproject.com/en/dev/internals/howto-release-django/
- Security: https://docs.djangoproject.com/en/dev/releases/security/ ; https://docs.djangoproject.com/en/dev/internals/security/
- Changelog and repository: https://github.com/django/django ; https://github.com/django/django/blob/main/AUTHORS

### Symfony

- Release notes: https://symfony.com/blog/category/releases ; https://github.com/symfony/symfony/releases
- Process and support: https://symfony.com/releases ; https://symfony.com/doc/current/contributing/community/releases.html
- Security: https://symfony.com/blog/category/security-advisories ; https://symfony.com/doc/current/contributing/code/security.html
- Changelog and repository: https://github.com/symfony/symfony ; https://symfony.com/contributors

### Laravel

- Release notes: https://laravel.com/docs/13.x/releases ; https://github.com/laravel/framework/releases ; https://laravel.com/blog
- Process and support: https://laravel.com/docs/13.x/releases#support-policy ; https://laravel.com/docs/13.x/upgrade
- Security: https://github.com/laravel/framework/security/advisories ; https://github.com/laravel/.github/blob/main/SECURITY.md
- Changelog and repository: https://github.com/laravel/framework/blob/13.x/CHANGELOG.md

### Ruby on Rails

- Release notes: https://rubyonrails.org/category/releases ; https://guides.rubyonrails.org/8_1_release_notes.html
- Process and support: https://guides.rubyonrails.org/maintenance_policy.html
- Security: https://rubyonrails.org/security ; https://github.com/rails/rails/security/advisories
- Changelog and repository: https://github.com/rails/rails ; https://contributors.rubyonrails.org/

### Spring Boot

- Release notes: https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes ; https://spring.io/blog/2026/11/19/spring-boot-4-2-0-available-now
- Process and support: https://github.com/spring-projects/spring-boot/wiki/Supported-Versions ; https://spring.io/support-policy ; https://spring.io/projects/spring-boot#support
- Security: https://spring.io/security ; https://spring.io/security-policy
- Changelog and repository: https://github.com/spring-projects/spring-boot/releases

### CodeIgniter 4

- Release notes: https://github.com/codeigniter4/CodeIgniter4/releases
- Process and support: https://github.com/codeigniter4/CodeIgniter4/blob/develop/contributing/workflow.md
- Security: https://github.com/codeigniter4/CodeIgniter4/security/advisories
- Changelog and repository: https://github.com/codeigniter4/CodeIgniter4/blob/develop/CHANGELOG.md

### CakePHP

- Release notes: https://bakery.cakephp.org/ ; https://github.com/cakephp/cakephp/releases
- Process and support: https://book.cakephp.org/5/en/release-policy.html
- Security: https://github.com/cakephp/cakephp/security/advisories ; https://cakephp.org/security
- Changelog and repository: https://github.com/cakephp/cakephp

### Yii

- Release notes: https://www.yiiframework.com/news ; https://github.com/yiisoft/yii2/releases
- Process and support: https://www.yiiframework.com/release-cycle
- Security: https://www.yiiframework.com/security
- Changelog and repository: https://github.com/yiisoft/yii2/blob/master/framework/CHANGELOG.md

### Laminas

- Release notes: https://github.com/laminas/laminas-mvc/releases ; https://getlaminas.org/blog/
- Process and support: https://getlaminas.org/blog/2026-03-06-laminas-mvc-eol-schedule.html
- Security: https://getlaminas.org/security/advisories ; https://getlaminas.org/security/
- Changelog and repository: https://github.com/laminas/laminas-mvc

### Flask (Pallets)

- Release notes: https://flask.palletsprojects.com/en/stable/changes/ ; https://github.com/pallets/flask/releases
- Process and support: https://palletsprojects.com/versions ; https://palletsprojects.com/releases
- Security: https://github.com/pallets/flask/security/advisories
- Changelog and repository: https://github.com/pallets/flask

### Express

- Release notes: https://github.com/expressjs/express/releases
- Process and support: https://expressjs.com/en/support/
- Security: https://expressjs.com/en/advanced/security-updates.html ; https://github.com/expressjs/express/security/advisories
- Changelog and repository: https://github.com/expressjs/express/blob/master/History.md

### NestJS

- Release notes: https://github.com/nestjs/nest/releases ; https://trilon.io/blog
- Security: https://github.com/nestjs/nest/security/advisories
- Changelog and repository: https://github.com/nestjs/nest/blob/master/CONTRIBUTING.md

### Next.js

- Release notes: https://nextjs.org/blog ; https://nextjs.org/blog/next-16-5 ; https://github.com/vercel/next.js/releases
- Process and support: https://nextjs.org/support-policy ; https://github.com/vercel/next.js/blob/canary/contributing/repository/release-channels-publishing.md
- Security: https://github.com/vercel/next.js/security/advisories
- Changelog and repository: https://github.com/vercel/next.js

### Nuxt

- Release notes: https://nuxt.com/blog/v4-7 ; https://github.com/nuxt/nuxt/releases
- Process and support: https://nuxt.com/docs/4.x/community/roadmap
- Security: https://github.com/nuxt/nuxt/security/advisories
- Changelog and repository: https://nuxt.com/docs/4.x/community/framework-contribution

### ASP.NET Core

- Release notes: https://learn.microsoft.com/en-us/aspnet/core/release-notes/aspnetcore-10.0 ; https://github.com/dotnet/core/blob/main/release-notes/10.0/10.0.15/10.0.15.md
- Process and support: https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core
- Security: https://github.com/dotnet/aspnetcore/blob/main/SECURITY.md ; https://github.com/dotnet/aspnetcore/security/advisories
- Changelog and repository: https://github.com/dotnet/aspnetcore/releases

### Phoenix

- Release notes: https://github.com/phoenixframework/phoenix/releases ; https://www.phoenixframework.org/blog
- Process and support: https://github.com/phoenixframework/phoenix/blob/main/SECURITY.md
- Security: https://github.com/phoenixframework/phoenix/security
- Changelog and repository: https://github.com/phoenixframework/phoenix/blob/main/CHANGELOG.md

## UI and front-end libraries

| Project | Release method in one line |
|---|---|
| UIkit | Frequent patches; hand-written Added/Changed/Removed/Fixed changelog |
| Bootstrap | Generated notes from labelled PRs plus a blog post with community thanks |
| Tailwind CSS | Keep a Changelog and SemVer; blog post for large versions |
| Foundation | Slow cadence; long editorial notes by the maintainer |
| Bulma | CHANGELOG with New Features and Bug Fixes, issue number first |
| React | SemVer with Canary channel; curated changelog with names per line |
| Vue | No fixed cycle; minors every 3 to 6 months; generated changelog |
| Angular | Major every 12 months, patch almost weekly; notes generated from commits |
| Svelte | Changesets per PR; monthly "What's new" blog post |
| jQuery | Generated changelog; the blog post is a hard release gate |
| Vite | Patches as needed (usually weekly); conventional-changelog |
| webpack | Changesets with the author on every line |
| Storybook | `Area: Summary - #PR, thanks @user!`; MIGRATION.md for breaking changes |

### UIkit

- Release notes: https://github.com/uikit/uikit/releases
- Process and support: https://github.com/uikit/uikit/tree/develop/.github/workflows
- Security: https://github.com/uikit/uikit/security
- Changelog and repository: https://getuikit.com/changelog ; https://github.com/uikit/uikit/blob/develop/CHANGELOG.md

### Bootstrap

- Release notes: https://blog.getbootstrap.com/ ; https://github.com/twbs/bootstrap/releases
- Process and support: https://github.com/twbs/bootstrap/blob/main/.github/release.yml ; https://github.com/twbs/bootstrap/blob/main/.github/CONTRIBUTING.md
- Security: https://github.com/twbs/bootstrap/blob/main/SECURITY.md
- Changelog and repository: https://github.com/twbs/bootstrap

### Tailwind CSS

- Release notes: https://tailwindcss.com/blog ; https://github.com/tailwindlabs/tailwindcss/releases
- Process and support: https://github.com/tailwindlabs/tailwindcss/blob/main/.github/workflows/release.yml
- Security: https://github.com/tailwindlabs/tailwindcss/security/policy
- Changelog and repository: https://github.com/tailwindlabs/tailwindcss/blob/main/CHANGELOG.md

### Foundation

- Release notes: https://github.com/foundation/yeti/releases
- Security: https://github.com/foundation/yeti/security
- Changelog and repository: https://get.foundation/sites/docs/ ; https://github.com/foundation/yeti

### Bulma

- Release notes: https://github.com/jgthms/bulma/releases
- Changelog and repository: https://github.com/jgthms/bulma/blob/main/CHANGELOG.md

### React

- Release notes: https://react.dev/blog ; https://github.com/react/react/releases ; https://react.dev/blog/2025/10/07/introducing-the-react-foundation
- Process and support: https://react.dev/community/versioning-policy ; https://github.com/reactjs/rfcs
- Security: https://github.com/react/react/blob/main/SECURITY.md ; https://bugbounty.meta.com/ (browser only)
- Changelog and repository: https://github.com/react/react/blob/main/CHANGELOG.md

### Vue

- Release notes: https://blog.vuejs.org/ ; https://github.com/vuejs/core/releases
- Process and support: https://vuejs.org/about/releases
- Security: https://github.com/vuejs/core/security/policy
- Changelog and repository: https://github.com/vuejs/core/blob/main/CHANGELOG.md

### Angular

- Release notes: https://blog.angular.dev/ (browser only) ; https://github.com/angular/angular/releases
- Process and support: https://angular.dev/reference/releases ; https://github.com/angular/angular/blob/main/contributing-docs/commit-message-guidelines.md
- Security: https://github.com/angular/angular/security/policy
- Changelog and repository: https://github.com/angular/angular/blob/main/CHANGELOG.md

### Svelte

- Release notes: https://svelte.dev/blog ; https://github.com/sveltejs/svelte/releases
- Process and support: https://github.com/sveltejs/svelte/blob/main/.changeset/config.json
- Security: https://github.com/sveltejs/svelte/security/policy
- Changelog and repository: https://github.com/sveltejs/svelte/blob/main/packages/svelte/CHANGELOG.md

### jQuery

- Release notes: https://blog.jquery.com/2026/11/17/jquery-4-1-0-and-3-8-0-released-passing-the-torch/ ; https://github.com/jquery/jquery/releases
- Process and support: https://github.com/jquery/jquery/blob/main/.release-it.cjs
- Security: https://github.com/jquery/jquery/security/policy
- Changelog and repository: https://github.com/jquery/jquery

### Vite

- Release notes: https://github.com/vitejs/vite/releases
- Process and support: https://vite.dev/releases
- Security: https://github.com/vitejs/vite/security/policy
- Changelog and repository: https://github.com/vitejs/vite/blob/main/packages/vite/CHANGELOG.md

### webpack

- Release notes: https://github.com/webpack/webpack/releases
- Process and support: https://github.com/webpack/webpack/blob/main/.changeset/config.json
- Security: https://github.com/webpack/webpack/security/policy
- Changelog and repository: https://github.com/webpack/webpack

### Storybook

- Release notes: https://github.com/storybookjs/storybook/releases
- Process and support: https://github.com/storybookjs/storybook/blob/next/MIGRATION.md
- Security: https://github.com/storybookjs/storybook/security/policy
- Changelog and repository: https://github.com/storybookjs/storybook/blob/next/CHANGELOG.md

## Test and developer tools

| Project | Release method in one line |
|---|---|
| Playwright | Docs release-notes page with themed sections and browser versions |
| Cucumber-js | Keep a Changelog; shared RELEASING.md for every Cucumber repository |
| Cypress | Docs changelog; the GitHub release is one link |
| Jest | Curated changelog plus GitHub's "New Contributors" block |
| Vitest | Generated notes that credit co-authors from trailers |
| Selenium | Generated notes from `.github/release.yml`; per-language changelogs |
| PHPUnit | Keep a Changelog per minor; published supported versions |
| Behat | Keep a Changelog and SemVer, "by @user" per line |
| ESLint | Generated from commit tags; blog post with highlights; rotating release manager |
| Prettier | Fragment file per PR, written by its author |
| npm CLI | release-please across a monorepo |
| Composer | Hand-written changelog with a `Security:` prefix |
| Docker | Desktop and Engine docs pages; Compose generated notes |
| Terraform | `.changes` fragments under upper-case headings |
| DDEV | GitHub release with install block and highlights, plus a blog post |
| VS Code | Monthly Updates page with a "Thank you" section |
| GitLab | Monthly release on the third Thursday; `Changelog:` trailers |

### Playwright

- Release notes: https://playwright.dev/docs/release-notes ; https://github.com/microsoft/playwright/releases
- Process and support: https://github.com/microsoft/playwright/blob/main/CONTRIBUTING.md
- Security: https://github.com/microsoft/playwright/blob/main/SECURITY.md
- Changelog and repository: https://github.com/microsoft/playwright

### Cucumber-js

- Release notes: https://github.com/cucumber/cucumber-js/releases
- Process and support: https://github.com/cucumber/.github/blob/main/RELEASING.md
- Security: https://github.com/cucumber/cucumber-js/security/policy
- Changelog and repository: https://github.com/cucumber/cucumber-js/blob/main/CHANGELOG.md

### Cypress

- Release notes: https://docs.cypress.io/app/references/changelog ; https://github.com/cypress-io/cypress/releases
- Security: https://github.com/cypress-io/cypress/security/policy
- Changelog and repository: https://github.com/cypress-io/cypress

### Jest

- Release notes: https://github.com/jestjs/jest/releases
- Security: https://github.com/jestjs/jest/security/policy
- Changelog and repository: https://github.com/jestjs/jest/blob/main/CHANGELOG.md

### Vitest

- Release notes: https://github.com/vitest-dev/vitest/releases
- Process and support: https://github.com/vitest-dev/vitest/blob/main/.github/workflows/publish.yml
- Security: https://github.com/vitest-dev/vitest/security/policy
- Changelog and repository: https://github.com/vitest-dev/vitest

### Selenium

- Release notes: https://www.selenium.dev/blog/ ; https://github.com/SeleniumHQ/selenium/releases
- Process and support: https://github.com/SeleniumHQ/selenium/blob/trunk/.github/release.yml
- Security: https://github.com/SeleniumHQ/selenium/security/policy
- Changelog and repository: https://github.com/SeleniumHQ/selenium

### PHPUnit

- Release notes: https://github.com/sebastianbergmann/phpunit/releases
- Process and support: https://phpunit.de/supported-versions.html
- Security: https://github.com/sebastianbergmann/phpunit/security/policy
- Changelog and repository: https://github.com/sebastianbergmann/phpunit

### Behat

- Release notes: https://github.com/Behat/Behat/releases
- Changelog and repository: https://github.com/Behat/Behat/blob/HEAD/CHANGELOG.md

### ESLint

- Release notes: https://eslint.org/blog/ ; https://github.com/eslint/eslint/releases
- Process and support: https://github.com/eslint/eslint/blob/main/docs/src/maintain/manage-releases.md ; https://eslint.org/docs/latest/contribute/pull-requests
- Security: https://eslint.org/docs/latest/contribute/report-security-vulnerability
- Changelog and repository: https://github.com/eslint/eslint

### Prettier

- Release notes: https://github.com/prettier/prettier/releases
- Process and support: https://github.com/prettier/prettier/blob/main/changelog_unreleased/TEMPLATE.md
- Security: https://github.com/prettier/prettier/security/policy
- Changelog and repository: https://github.com/prettier/prettier/blob/main/CHANGELOG.md

### npm CLI

- Release notes: https://github.com/npm/cli/releases
- Process and support: https://github.com/npm/cli/blob/latest/release-please-config.json
- Security: https://github.com/npm/cli/security/policy
- Changelog and repository: https://github.com/npm/cli/blob/latest/CHANGELOG.md

### Composer

- Release notes: https://github.com/composer/composer/releases
- Security: https://github.com/composer/composer/security/policy
- Changelog and repository: https://github.com/composer/composer/blob/main/CHANGELOG.md

### Docker

- Release notes: https://docs.docker.com/desktop/release-notes/ ; https://docs.docker.com/engine/release-notes/29/ ; https://github.com/docker/compose/releases
- Security: https://www.docker.com/trust/
- Changelog and repository: https://github.com/docker/compose

### Terraform

- Release notes: https://github.com/hashicorp/terraform/releases
- Process and support: https://github.com/hashicorp/terraform/tree/main/.changes
- Security: https://github.com/hashicorp/terraform/security/policy
- Changelog and repository: https://github.com/hashicorp/terraform/blob/main/CHANGELOG.md

### DDEV

- Release notes: https://ddev.com/blog/release-v1-25-6/ ; https://github.com/ddev/ddev/releases
- Process and support: https://github.com/ddev/ddev/blob/main/docs/content/developers/release-management.md
- Security: https://github.com/ddev/ddev/security/policy
- Changelog and repository: https://github.com/ddev/ddev

### VS Code

- Release notes: https://code.visualstudio.com/updates/v1_149 ; https://code.visualstudio.com/updates ; https://github.com/microsoft/vscode/releases
- Process and support: https://github.com/microsoft/vscode/wiki/Release-Process
- Security: https://github.com/microsoft/vscode/blob/main/SECURITY.md
- Changelog and repository: https://github.com/microsoft/vscode

### GitLab

- Release notes: https://docs.gitlab.com/releases/
- Process and support: https://handbook.gitlab.com/handbook/engineering/releases/ ; https://handbook.gitlab.com/handbook/engineering/releases/monthly-releases/ ; https://handbook.gitlab.com/handbook/marketing/developer-relations/engineering/notable-contributor-process/
- Security: https://about.gitlab.com/security/
- Changelog and repository: https://docs.gitlab.com/user/project/changelogs/

## Applications and app stores

| Project | Release method in one line |
|---|---|
| Slack | Desktop notes per version, mostly whimsical; plain words for security |
| Figma | Filterable feed: date, headline, tags, one concrete sentence |
| Notion | What's New page with a headline, media and bullets |
| Zoom | One long support article, one block per release date and platform |
| Discord | Monthly-ish Patch Notes posts by area |
| Spotify | No public release notes; the anti-example |
| Apple App Store | "What's New" up to 4,000 characters; phased release over 7 days |
| Google Play | Release notes up to 500 characters per language; staged rollouts |
| The anti-pattern | "Bug fixes and performance improvements", collected and shamed |

### Slack

- Release notes: https://slack.com/release-notes/windows
- Security: https://slack.com/trust/security ; https://hackerone.com/slack

### Figma

- Release notes: https://www.figma.com/release-notes/
- Security: https://www.figma.com/security/

### Notion

- Release notes: https://www.notion.com/releases
- Security: https://www.notion.com/security

### Zoom

- Release notes: https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0061222 ; https://www.zoom.com/en/products/whats-new/
- Security: https://www.zoom.com/en/trust/security-bulletin/
- Changelog and repository: https://releasebot.io/updates/zoom (third-party mirror)

### Discord

- Release notes: https://discord.com/blog/discord-patch-notes-november-9-2026 ; https://discord.com/blog
- Security: https://discord.com/security

### Spotify

- Release notes: https://newsroom.spotify.com/tag/app-update/ ; https://community.spotify.com/forum/en/discussion/comment/3001451#Comment_3001451
- Security: https://hackerone.com/spotify

### Apple App Store

- Release notes: https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information
- Process and support: https://developer.apple.com/app-store/product-page/ ; https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases

### Google Play

- Release notes: https://support.google.com/googleplay/android-developer/answer/9859348
- Process and support: https://support.google.com/googleplay/android-developer/answer/6346149

### The "bug fixes and performance improvements" anti-pattern

- Release notes: https://mjtsai.com/blog/2019/03/12/bad-release-notes/

## Operating systems

| Project | Release method in one line |
|---|---|
| Linux kernel | 9 to 10 weeks: 2-week merge window, then weekly rc; stable and LTS lines |
| Debian | About 2 years with time-based freezes; a release-notes book |
| Ubuntu | April and October; LTS every 2 years; SRU template for stable fixes |
| Fedora | About 6 months; change proposals and a Go/No-Go meeting |
| RHEL | Minor every 6 months, 10 years in 3 phases; RHSA, RHBA, RHEA errata |
| Arch Linux | Rolling; news only when manual action is needed |
| FreeBSD | Minors from stable branches; slush, freeze and release-engineering approval |
| OpenBSD | Every 6 months; one-line "What's New"; numbered errata |
| Windows | Monthly on the second Tuesday plus an annual feature update; KB articles |
| macOS | Annual major plus point releases; per-update notes and security pages |

### Linux kernel

- Release notes: https://lkml.iu.edu/2511.3/03963.html ; https://lwn.net/Articles/1007440 ; https://www.kernel.org/category/releases.html ; statistics: https://lwn.net/SubscriberLink/1046966/f957408bbdd4d388/ (browser only)
- Process and support: https://www.kernel.org/doc/html/latest/process/2.Process.html ; https://www.kernel.org/doc/html/latest/process/stable-kernel-rules.html ; https://www.kernel.org/doc/html/latest/process/submitting-patches.html ; https://www.kernel.org/doc/html/latest/process/handling-regressions.html
- Security: https://www.kernel.org/doc/html/latest/process/security-bugs.html

### Debian

- Release notes: https://www.debian.org/releases/trixie/release-notes/ ; https://www.debian.org/releases/trixie/release-notes/about.en.html ; https://www.debian.org/releases/trixie/release-notes/contributors.en.html ; https://www.debian.org/News/2026/20261121
- Process and support: https://release.debian.org/testing/freeze_policy.html ; https://release.debian.org/trixie/freeze_policy.html (browser only) ; https://wiki.debian.org/Teams/ReleaseTeam/ReleaseCheckList/TrixieCheckList ; https://www.debian.org/intro/organization ; https://debian.org/News/2009/20090729 (browser only)
- Security: https://www.debian.org/security/ ; https://lists.debian.org/debian-security-announce/2026/msg00616.html

### Ubuntu

- Release notes: https://documentation.ubuntu.com/release-notes/ ; https://documentation.ubuntu.com/release-notes/24.04/3/ ; https://discourse.ubuntu.com/t/ubuntu-24-04-3-lts-released/65764 (browser only) ; https://discourse.ubuntu.com/t/kernel-hwe-update-for-the-upcoming-noble-24-04-3-point-release/62259 (browser only)
- Process and support: https://ubuntu.com/about/release-cycle ; https://ubuntu.com/project/docs/SRU/ ; https://ubuntu.com/project/docs/SRU/reference/bug-template/ ; https://documentation.ubuntu.com/project/how-ubuntu-is-made/processes/proposed-migration/autopkgtest-regressions (browser only)
- Security: https://ubuntu.com/security/notices ; https://ubuntu.com/security/cves ; https://ubuntu.com/security/notices/USN-8095-2

### Fedora

- Process and support: https://docs.fedoraproject.org/en-US/releases/lifecycle/ (browser only) ; https://docs.fedoraproject.org/my/releases/lifecycle/ (browser only) ; https://docs.fedoraproject.org/lt/operations/changes_policy/ (browser only) ; https://docs.fedoraproject.org/bg/operations/changes_rationale/ (browser only) ; https://www.fedoraproject.org/wiki/Go_No_Go_Meeting (browser only) ; https://www.fedoraproject.org/wiki/QA:SOP_blocker_bug_process (browser only) ; https://lists.fedoraproject.org/archives/list/test-announce@lists.fedoraproject.org/latest (browser only)

### RHEL and Red Hat

- Release notes: https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/ (browser only)
- Process and support: https://access.redhat.com/support/policy/updates/errata ; https://access.redhat.com/product-life-cycles
- Security: https://access.redhat.com/security/security-updates/ ; https://access.redhat.com/errata-search/ ; https://access.redhat.com/security/updates/classification ; CSAF: https://security.access.redhat.com/data/csaf/v2/

### Arch Linux

- Release notes: https://archlinux.org/news/ (browser only)
- Process and support: https://wiki.archlinux.org/title/System_maintenance (browser only)

### FreeBSD

- Process and support: https://docs.freebsd.org/en/articles/freebsd-releng/ ; https://www.freebsd.org/security/unsupported/
- Security: https://www.freebsd.org/security/

### OpenBSD

- Release notes: https://www.openbsd.org/78.html
- Process and support: https://www.openbsd.org/faq/faq5.html
- Security: https://www.openbsd.org/errata78.html

### Windows

- Release notes: https://support.microsoft.com/help/5135566 ; https://learn.microsoft.com/en-us/windows/release-health/ ; https://learn.microsoft.com/en-us/windows/release-health/release-information
- Process and support: https://learn.microsoft.com/en-us/windows/deployment/update/release-cycle ; https://learn.microsoft.com/en-us/windows-insider/flighting ; https://learn.microsoft.com/troubleshoot/windows-server/installing-updates-features-roles/known-issue-rollback (browser only)
- Security: https://msrc.microsoft.com/update-guide/acknowledgement (browser only) ; https://www.microsoft.com/en-us/msrc/cvd (browser only) ; https://www.microsoft.com/en-us/msrc/faqs-security-update-guide (browser only)

### macOS

- Release notes: https://support.apple.com/en-us/109035
- Process and support: https://developer.apple.com/support/beta-software/
- Security: https://support.apple.com/en-us/100100

## Mobile

| Project | Release method in one line |
|---|---|
| Android | Quarterly platform releases, source twice a year; monthly security bulletin |
| iOS and iPadOS | Annual major plus point releases; New, Resolved, Known Issues, Deprecations |
| Firefox for iOS | A script that writes the store release notes |

### Android

- Release notes: https://developer.android.com/about/versions/16/release-notes ; https://developer.android.com/about/versions ; https://source.android.com/docs/whatsnew/release-notes
- Process and support: https://source.android.com/docs/setup/about/build-numbers ; https://androidauthority.com/aosp-source-code-schedule-3630018/ (browser only) ; https://heise.de/-11132493 (browser only) ; https://source.android.com/docs/whatsnew (browser only) ; https://source.android.com/docs/compatibility/cts
- Security: https://source.android.com/docs/security/bulletin ; https://source.android.com/docs/security/bulletin/asb-overview ; https://source.android.com/docs/security/bulletin/2025-12-01 ; https://source.android.com/docs/security/overview/acknowledgements

### iOS and iPadOS

- Release notes: https://developer.apple.com/documentation/ios-ipados-release-notes (browser only) ; https://developer.apple.com/tutorials/data/documentation/ios-ipados-release-notes/ios-ipados-26-release-notes.json
- Process and support: https://developer.apple.com/support/beta-software/
- Security: https://support.apple.com/en-us/128066 ; https://support.apple.com/en-us/149721 ; https://support.apple.com/en-kg/125108 (browser only)

### Firefox for iOS

- Process and support: https://searchfox.org/mozilla-mobile/source/firefox-ios/scripts/update_release_notes.py (browser only)

## Browsers and release trains

| Project | Release method in one line |
|---|---|
| Chrome | Two-week stable cycle since September 2026; Extended Stable every 8 weeks; CVE lines with bounty and reporter |
| Firefox | About every 2 weeks on a public calendar; ESR; first-time contributors named |

Rust's six-week train is listed under Languages and runtimes, and Kubernetes' release team under Foundations.

### Chrome

- Release notes: https://chromereleases.googleblog.com/ ; https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop.html ; https://chromereleases.googleblog.com/2026/09/stable-channel-update-for-desktop.html ; https://chromereleases.googleblog.com/2026/06/stable-channel-update-for-desktop_01962725236.html ; https://chromereleases.googleblog.com/2026/07/stable-channel-update-for-desktop_0887107924.html (browser only) ; https://chromereleases.googleblog.com/2020/04/stable-channel-update-for-desktop_7.html?hl=ru (browser only)
- Process and support: https://chromiumdash.appspot.com/schedule ; https://chromium.googlesource.com/chromium/src/+/main/docs/process/release_cycle.md ; https://developer.chrome.com/blog/chrome-two-week-release ; https://developer.chrome.com/blog/chrome-two-week-start (browser only) ; https://chromium.googlesource.com/chromium/src/+/main/docs/infra/cq.md ; https://www.chromium.org/developers/testing/commit-queue/
- Security: https://www.chromium.org/Home/chromium-security/ ; https://bughunters.google.com/
- Changelog and repository: https://developer.chrome.com/release-notes

### Firefox

- Release notes: https://www.firefox.com/en-US/firefox/162.0/releasenotes/ ; https://www.firefox.com/en-US/firefox/releasenotes/ ; https://www.firefox.com/en-US/firefox/notes/
- Process and support: https://wiki.mozilla.org/Release_Management ; https://wiki.mozilla.org/Release_Management/Calendar ; https://whattrainisitnow.com/ ; https://whattrainisitnow.com/calendar
- Security: https://www.mozilla.org/en-US/security/advisories/ ; https://www.mozilla.org/en-US/security/advisories/mfsa2026-141/

## Big companies

| Organisation | Release method in one line |
|---|---|
| Microsoft | Security updates on the second Tuesday monthly; acknowledgements per CVE |
| Google | Cloud release notes and bulletins; SRE canarying; open-source release rules |
| Apple | Annual September majors plus point releases; "Name of Org" per CVE |
| Meta | React Native release working group; Llama model releases with model cards |
| AWS | Continuous delivery in waves with bake times, alarms and automatic rollback |
| Netflix | Spinnaker calendar-style releases; Kayenta automated canary analysis |
| GitHub | Continuous; typed changelog posts; date-named API versions for 24 months |
| Atlassian | Continuous cloud delivery; Data Center LTS; time-bound security fix policy |
| Shopify | Quarterly API versions `YYYY-MM`; Editions twice a year |
| Stripe | Monthly non-breaking, twice a year breaking; dated API versions |
| Salesforce | Three seasonal releases a year; Where/When/Why/How per feature |
| SAP | Security Notes on the second Tuesday monthly; cloud on a quarterly or biweekly cadence |
| Oracle | Critical Patch Updates on the third Tuesday of January, April, July, October |
| IBM | Security bulletins and a published vulnerability-management process |
| JetBrains | Calendar versions, about three feature releases a year, Early Access first |
| Adobe | Security bulletins on Microsoft's second Tuesday; monthly AEM releases |

### Microsoft

- Release notes: https://msrc.microsoft.com/update-guide/releaseNote
- Process and support: https://learn.microsoft.com/en-us/lifecycle/ ; https://www.microsoft.com/en-us/securityengineering/sdl
- Security: https://msrc.microsoft.com/update-guide ; https://github.com/microsoft/MSRC-Microsoft-Security-Updates-API ; https://www.microsoft.com/en-us/msrc/blog

### Microsoft Azure and Microsoft 365

- Release notes: https://azure.microsoft.com/en-us/updates/ ; https://www.microsoft.com/en-us/microsoft-365/roadmap
- Process and support: https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments ; https://azure.microsoft.com/en-us/blog/advancing-safe-deployment-practices/

### Google Cloud and Google open source

- Release notes: https://docs.cloud.google.com/release-notes
- Process and support: https://opensource.google/documentation/reference/releasing ; https://abseil.io/about/philosophy
- Security: https://docs.cloud.google.com/support/bulletins

### Apple

- Release notes: https://developer.apple.com/documentation/updates ; https://developer.apple.com/news/releases/ (browser only) ; https://developer.apple.com/documentation/xcode-release-notes
- Security: https://support.apple.com/en-us/100100 ; https://security.apple.com/

### Meta

- Release notes: https://github.com/reactwg/react-native-releases ; https://github.com/meta-llama/llama-models ; https://github.com/meta-llama/llama-models/blob/main/models/llama4/MODEL_CARD.md ; https://engineering.fb.com/2017/08/31/web/rapid-release-at-massive-scale/
- Process and support: https://www.llama.com/ ; https://www.llama.com/llama4/license/
- Security: https://bugbounty.meta.com/ (browser only)

### AWS

- Release notes: https://aws.amazon.com/new/ ; https://aws.amazon.com/blogs/aws/
- Process and support: https://builder.aws.com/content/3ErTKQOTKc5NIw031UePBPxTQ6I/automating-safe-hands-off-deployments ; https://builder.aws.com/content/3F08Mhh186qOa4VhG19egs06NJa/going-faster-with-continuous-delivery
- Security: https://aws.amazon.com/security/security-bulletins/ ; https://health.aws.amazon.com/health/status
- Changelog and repository: https://github.com/boto/botocore/blob/develop/CHANGELOG.rst ; https://github.com/aws/aws-sdk-js-v3/blob/main/CHANGELOG.md ; https://github.com/aws/aws-cli/blob/v2/CHANGELOG.rst ; community: https://awsapichanges.com/

### Netflix and Spinnaker

- Release notes: https://github.com/spinnaker/spinnaker/releases ; https://spinnaker.io/docs/releases/ ; https://netflixtechblog.com/automated-canary-analysis-at-netflix-with-kayenta-3260bc7acc69 (browser only)
- Process and support: https://spinnaker.io/docs/releases/versions/ ; https://spinnaker.io/docs/community/contributing/code/releasing/
- Security: https://github.com/Netflix/security-bulletins
- Changelog and repository: https://github.com/spinnaker/kayenta

### GitHub

- Release notes: https://github.blog/changelog/ ; https://blog.github.com/changelog/ ; https://docs.github.com/en/enterprise-server@latest/admin/release-notes ; https://docs.github.com/en/enterprise-server@3.22/admin/release-notes
- Process and support: https://github.com/github/roadmap ; https://docs.github.com/en/rest/about-the-rest-api/api-versions ; https://docs.github.com/en/rest/about-the-rest-api/breaking-changes ; https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes
- Security: https://github.com/advisories ; https://bounty.github.com/ ; https://www.githubstatus.com/

### Atlassian

- Release notes: https://confluence.atlassian.com/cloud/blog ; https://developer.atlassian.com/changelog/
- Process and support: https://www.atlassian.com/roadmap/cloud ; https://confluence.atlassian.com/enterprise/long-term-support-releases-948227420.html
- Security: https://www.atlassian.com/trust/security/advisories ; https://www.atlassian.com/trust/security/bug-fix-policy ; https://www.atlassian.com/trust/security/security-severity-levels

### Shopify

- Release notes: https://shopify.dev/changelog ; https://changelog.shopify.com/ ; https://shopify.dev/docs/api/release-notes
- Process and support: https://shopify.dev/docs/api/usage/versioning ; https://www.shopify.com/editions ; https://github.com/Shopify/shipit-engine
- Security: https://hackerone.com/shopify

### Stripe

- Release notes: https://docs.stripe.com/changelog
- Process and support: https://docs.stripe.com/api/versioning ; https://docs.stripe.com/upgrades ; https://docs.stripe.com/sdks/versioning ; https://stripe.com/blog/api-versioning
- Security: https://docs.stripe.com/security

### Salesforce

- Release notes: https://help.salesforce.com/s/articleView?id=release-notes.salesforce_release_notes.htm&type=5
- Process and support: https://www.salesforce.com/products/innovation/releases/ ; https://status.salesforce.com/
- Security: https://trust.salesforce.com/

### SAP

- Release notes: https://help.sap.com/whats-new/
- Process and support: https://support.sap.com/en/release-upgrade-maintenance.html
- Security: https://support.sap.com/en/my-support/knowledge-base/security-notes-news.html

### Oracle

- Release notes: https://docs.oracle.com/en-us/iaas/releasenotes/
- Process and support: https://www.oracle.com/support/lifetime-support/
- Security: https://www.oracle.com/security-alerts/ ; https://www.oracle.com/security-alerts/cpuoct2026.html ; https://linux.oracle.com/security/

### IBM

- Process and support: https://www.ibm.com/trust/security-vulnerability-management
- Security: https://www.ibm.com/support/pages/bulletin/

### JetBrains

- Release notes: https://www.jetbrains.com/idea/whatsnew/ ; https://blog.jetbrains.com/idea/ ; https://blog.jetbrains.com/
- Process and support: https://www.jetbrains.com/resources/eap/
- Security: https://www.jetbrains.com/privacy-security/issues-fixed/

### Adobe

- Release notes: https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/release-notes/home
- Process and support: https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/release-notes/maintenance/latest
- Security: https://helpx.adobe.com/security.html (browser only) ; https://helpx.adobe.com/security/security-bulletin.html (browser only)

## Foundations

| Organisation | Release method in one line |
|---|---|
| Apache Software Foundation | A release is an act of the Foundation: three binding +1 votes, 72 hours, signed source |
| Eclipse Foundation | Quarterly Simultaneous Release (`YYYY-MM`) with release reviews |
| CNCF | Graduation asks for a public RELEASES.md and a history of regular releases |
| Kubernetes | Three minor releases a year; a volunteer release team; a note block on every PR |
| Prometheus | 6-week minors with a release shepherd; LTS releases |
| Envoy | Quarterly majors with a named release manager and fix lead |
| Linux Foundation | Umbrella for many projects, including Valkey and the OpenSSF |
| OpenJS Foundation | Hosts Node.js, whose Release working group runs the LTS schedule |
| Python Software Foundation | PEP 101 runbook; annual October releases; Sigstore signing |
| The PHP Foundation | Funds core developers; elected release managers per version |
| Rust Foundation | Funds infrastructure and security; the project ships every 6 weeks |
| OpenSSF | Best Practices badge, Baseline, Scorecard, SLSA, Sigstore, OSV |

### Apache Software Foundation

- Release notes: https://downloads.apache.org/
- Process and support: https://www.apache.org/legal/release-policy.html ; https://www.apache.org/foundation/voting.html ; https://infra.apache.org/release-publishing.html ; https://infra.apache.org/release-signing.html ; https://infra.apache.org/release-distribution.html ; https://incubator.apache.org/policy/incubation.html ; RAT: https://creadur.apache.org/rat/
- Security: https://www.apache.org/security/ ; https://www.apache.org/security/committers.html

### Eclipse Foundation

- Release notes: https://www.eclipse.org/lists/eclipse-news/
- Process and support: https://www.eclipse.org/projects/handbook/ ; https://www.eclipse.org/projects/dev_process/ ; https://github.com/eclipse-simrel ; https://github.com/eclipse-simrel/.github/blob/main/wiki/SimRel/Overview.md ; https://wiki.eclipse.org/Simultaneous_Release
- Security: https://www.eclipse.org/security/

### CNCF

- Release notes: https://www.cncf.io/projects/
- Process and support: https://github.com/cncf/toc/tree/main/process ; https://github.com/cncf/toc/blob/main/.github/ISSUE_TEMPLATE/template-graduation-application.md

### Kubernetes

- Release notes: https://relnotes.k8s.io/ ; https://github.com/kubernetes/kubernetes/releases ; https://kubernetes.io/releases/
- Process and support: https://kubernetes.io/releases/release/ ; https://www.kubernetes.io/releases/release/ (browser only) ; https://www.kubernetes.dev/resources/release/ (browser only) ; https://github.com/kubernetes/sig-release ; https://github.com/kubernetes/sig-release/blob/master/release-team/README.md ; https://github.com/kubernetes/community/blob/main/contributors/guide/release-notes.md ; https://github.com/kubernetes/enhancements
- Security: https://kubernetes.io/docs/reference/issues-security/security/ ; https://kubernetes.io/docs/reference/issues-security/official-cve-feed/ ; https://groups.google.com/g/kubernetes-security-announce
- Changelog and repository: https://github.com/kubernetes/kubernetes/tree/master/CHANGELOG

### Prometheus

- Process and support: https://github.com/prometheus/prometheus/blob/main/RELEASE.md ; https://prometheus.io/docs/introduction/release-cycle/
- Security: https://prometheus.io/docs/operating/security/
- Changelog and repository: https://github.com/prometheus/prometheus/blob/main/CHANGELOG.md

### Envoy

- Release notes: https://www.envoyproxy.io/docs/envoy/latest/version_history/version_history
- Process and support: https://github.com/envoyproxy/envoy/blob/main/RELEASES.md
- Security: https://github.com/envoyproxy/envoy/blob/main/SECURITY.md ; https://github.com/envoyproxy/envoy/security/advisories

### Linux Foundation

- Release notes: https://www.linuxfoundation.org/projects

### OpenJS Foundation

- Release notes: https://openjsf.org/blog
- Process and support: https://github.com/openjs-foundation/cross-project-council
- Security: https://openjsf.org/

### Python Software Foundation

- Process and support: https://peps.python.org/pep-0101/ ; https://devguide.python.org/versions/
- Security: https://www.python.org/dev/security/

### The PHP Foundation

- Release notes: https://thephp.foundation/blog/

### Rust Foundation

- Process and support: https://rustfoundation.org/

### OpenSSF

- Release notes: https://openssf.org/
- Process and support: https://www.bestpractices.dev/ ; https://baseline.openssf.org/ ; https://scorecard.dev/ ; https://slsa.dev/ ; https://www.sigstore.dev/
- Security: https://github.com/ossf/oss-vulnerability-guide ; https://ossf.github.io/osv-schema/ ; https://osv.dev/

## Public sector and the UN

| Body | Release method in one line |
|---|---|
| GOV.UK Service Standard | 14 points; open code, open standards, small frequent automated releases |
| GDS Way | A written commit-message standard: 50-character imperative summary plus the why |
| GOV.UK Design System | CHANGELOG written for users ("You can now...") with code samples |
| U.S. Web Design System | GitHub release notes |
| CISA and NIST | Known Exploited Vulnerabilities deadlines; the Secure Software Development Framework |
| European Union | Cyber Resilience Act duties for security updates and vulnerability reporting |
| Germany and France | National code platforms |
| Standard for Public Code | "All decisions MUST be documented in commit messages"; SHOULD keep a CHANGELOG |
| publiccode.yml | Metadata with version, release date and development status |
| UN Open Source Principles | Eight principles; no format for commits or release notes |
| Digital Public Goods Standard | Nine indicators including documentation; versioned on GitHub |
| UNICEF | Venture Fund start-ups release as open source |
| Principles for Digital Development, GovStack | Principles and versioned building-block specifications |

### GOV.UK Service Standard

- Release notes: https://www.gov.uk/service-manual/service-standard
- Process and support: https://www.gov.uk/service-manual/service-standard/point-12-make-new-source-code-open ; https://www.gov.uk/service-manual/technology/deploying-software-regularly ; https://www.gov.uk/guidance/the-technology-code-of-practice
- Security: https://www.ncsc.gov.uk/information/vulnerability-reporting

### GDS Way

- Process and support: https://gds-way.digital.cabinet-office.gov.uk/ ; https://gds-way.digital.cabinet-office.gov.uk/standards/source-code/working-with-git.html

### GOV.UK Design System

- Release notes: https://github.com/alphagov/govuk-frontend/releases
- Process and support: https://design-system.service.gov.uk/
- Changelog and repository: https://github.com/alphagov/govuk-frontend/blob/main/CHANGELOG.md

### U.S. Web Design System

- Release notes: https://github.com/uswds/uswds/releases
- Process and support: https://designsystem.digital.gov/

### CISA and NIST

- Process and support: https://www.cisa.gov/securebydesign (browser only) ; https://csrc.nist.gov/pubs/sp/800/218/final
- Security: https://www.cisa.gov/known-exploited-vulnerabilities-catalog (browser only)

### European Union

- Process and support: https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act
- Changelog and repository: https://code.europa.eu/ (browser only)

### Germany and France

- Changelog and repository: https://opencode.de/ ; https://code.gouv.fr/

### Standard for Public Code

- Process and support: https://standard.publiccode.net/ ; https://standard.publiccode.net/criteria/maintain-version-control.html ; https://standard.publiccode.net/criteria/document-codebase-maturity.html

### publiccode.yml

- Process and support: https://yml.publiccode.tools/

### UN Open Source Principles

- Process and support: https://opensource.un.org/en/news/united-nations-open-source-principles ; https://opensource.un.org/sites/default/files/2025-07/common_policy_framework.pdf ; https://unite.un.org/

### Digital Public Goods Standard

- Process and support: https://digitalpublicgoods.net/standard/ ; https://github.com/DPGAlliance/DPG-Standard

### UNICEF

- Process and support: https://www.unicef.org/innovation/ ; https://www.unicef.org/innovation/venturefund
- Changelog and repository: https://github.com/unicef

### Principles for Digital Development and GovStack

- Process and support: https://digitalprinciples.org/ ; https://www.govstack.global/

## Standards and formats

| Standard | What it sets, in one line |
|---|---|
| Keep a Changelog 1.1.0 | Added, Changed, Deprecated, Removed, Fixed, Security; newest first |
| Semantic Versioning 2.0.0 | MAJOR.MINOR.PATCH and what each number promises |
| Calendar Versioning | Versions built from dates, such as `YYYY.MINOR` |
| Conventional Commits 1.0.0 | `type(scope): summary`, the base of the Drupal format |
| Angular commit convention | The parent of Conventional Commits; mandatory body |
| Drupal commit types | `type: #issue Summary` with `By:` trailers since November 2025 |
| gitmoji | An emoji per change type |
| semantic-release, release-please | Version and notes generated from typed commits |
| Changesets | A markdown fragment per change, assembled at release |
| GitHub generated notes | Notes from merged PRs, grouped by `.github/release.yml` |
| GitLab changelog trailers | `Changelog:` trailer feeds the changelog |
| all-contributors, CITATION.cff | Contributor lists and citable versions |
| DCO and Co-authored-by | Sign-off and credit as git trailers |
| GNU Coding Standards | The Change Logs chapter and release announcements |
| ISO/IEC/IEEE 15289 and relatives | Information items such as change requests and release plans; no release-note format |
| ITIL 4 | Release management as a practice, separate from change enablement |
| ISO 8601, UN/CEFACT, UN Regulation No. 156 | Dates, trade documents and vehicle software updates; none sets commit formats |

### Keep a Changelog

- Process and support: https://keepachangelog.com/en/1.1.0/

### Semantic Versioning

- Process and support: https://semver.org/

### Calendar Versioning

- Process and support: https://calver.org/

### Conventional Commits

- Process and support: https://www.conventionalcommits.org/en/v1.0.0/ ; https://commitlint.js.org/

### Angular commit convention

- Process and support: https://github.com/angular/angular/blob/main/contributing-docs/commit-message-guidelines.md

### Drupal commit types

- Process and support: https://www.drupal.org/node/3586390

### gitmoji

- Process and support: https://gitmoji.dev/specification ; https://gitmoji.dev/

### semantic-release

- Process and support: https://semantic-release.gitbook.io/semantic-release
- Changelog and repository: https://github.com/semantic-release/semantic-release

### release-please

- Process and support: https://github.com/googleapis/release-please

### Changesets

- Process and support: https://changesets.dev/guide/getting-started
- Changelog and repository: https://github.com/changesets/changesets

### GitHub generated release notes

- Process and support: https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes

### GitLab changelog trailers

- Process and support: https://docs.gitlab.com/user/project/changelogs/

### all-contributors

- Process and support: https://allcontributors.org/en/project/specification/requirements/ ; https://allcontributors.org/en/project/specification/emoji-key/

### CITATION.cff

- Process and support: https://citation-file-format.github.io/ ; https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-citation-files

### DCO and Signed-off-by

- Process and support: https://developercertificate.org/ ; https://git-scm.com/docs/SubmittingPatches

### Co-authored-by

- Process and support: https://docs.github.com/en/pull-requests/how-tos/commit-changes/creating-a-commit-with-multiple-authors ; https://git-scm.com/docs/git-interpret-trailers

### GNU Coding Standards

- Process and support: https://www.gnu.org/prep/standards/html_node/Change-Logs.html ; https://www.gnu.org/prep/maintain/html_node/Announcements.html

### ISO/IEC/IEEE 15289

- Process and support: https://www.iso.org/standard/74909.html (browser only) ; free preview: https://cdn.standards.iteh.ai/samples/74909/24359dd8f7184f7dbec19eed52a9e9ad/ISO-IEC-IEEE-15289-2019.pdf

### ISO/IEC/IEEE 12207 and 24748-3

- Process and support: https://quality.arc42.org/standards/iso12207 ; https://www.iso.org/standard/63712.html (browser only) ; https://sebokwiki.org/wiki/Configuration_Management (browser only) ; https://standards.iteh.ai/catalog/standards/iso/71a606f9-9681-4ef6-b389-fe051c8a83a0/iso-iec-ieee-24748-3-2020 (browser only)

### ISO/IEC/IEEE 26514 and 26515

- Process and support: https://www.iso.org/standard/77451.html (browser only) ; https://www.iso.org/standard/70880.html (browser only) ; https://standards.ieee.org/standard/26515-2018.html (browser only)

### IEEE 828

- Process and support: https://standards.ieee.org/ieee/828/5367/

### ISO/IEC 20000-1 and 20000-2

- Process and support: https://www.iso.org/standard/70636.html (browser only) ; https://standards.iteh.ai/catalog/standards/iso/903ab242-c4e0-41ca-b2fb-a5cbac49ea20/iso-iec-20000-1-2018 (browser only) ; https://www.bsigroup.com/globalassets/localfiles/en-ca/Resources%20ca/IT%20service/iso-iec-20000-1-mapping-guide-standard-3yr.pdf (browser only) ; https://en.wikipedia.org/wiki/ISO/IEC_20000

### ITIL 4

- Process and support: https://www.oreilly.com/library/view/itil-4-create/9781787783393/xhtml/Chap10.html (browser only) ; https://www.axelos.com/resource-hub/blog/release-management-its-different-to-change-enablement ; https://axelos.com/resource-hub/blog/release-management-its-different-to-change-enablement (browser only) ; https://docs.aws.amazon.com/wellarchitected/latest/change-enablement-in-the-cloud/change-enablement-in-itil4.html (browser only)

### ISO 8601

- Process and support: https://www.iso.org/iso-8601-date-and-time-format.html (browser only)

### UN/CEFACT

- Process and support: https://en.wikipedia.org/wiki/UN/CEFACT ; https://unece.org/trade/uncefact (browser only)

### UN Regulation No. 156

- Process and support: https://eur-lex.europa.eu/eli/reg/2021/388/oj (browser only) ; https://www.ul.com/sis/insights/software-update-management-systems-according-unece-r156 (browser only) ; https://www.itemis.com/en/glossary/unece-r156/ (browser only)

## Release management and security process

| Topic | Practice in one line |
|---|---|
| Google SRE | Release engineering, launch checklists, canarying and blameless postmortems |
| Martin Fowler | Blue/green deployment, canary release and feature toggles |
| DORA | Five metrics that measure the release system |
| Change freezes | Wikimedia's freeze practice as a worked example |
| Incident communication | What counts as an incident and how to tell users |
| Coordinated disclosure | Embargoes on linux-distros; Project Zero's 90-day policy; CVE rules |
| Vulnerability standards | ISO/IEC 29147 for disclosure, ISO/IEC 30111 for handling |
| Advisory formats | SECURITY.md, CVE, GHSA, CVSS and CSAF |
| Supply chain | Scorecard, Sigstore, SLSA, SBOMs and reproducible builds |
| Testing gates | KernelCI, Debian CI and britney, the kernel test robot |

### Google SRE

- Process and support: https://sre.google/sre-book/release-engineering/ ; https://sre.google/sre-book/reliable-product-launches/ ; https://sre.google/workbook/canarying-releases/ ; https://sre.google/sre-book/postmortem-culture/

### Martin Fowler

- Process and support: https://martinfowler.com/bliki/BlueGreenDeployment.html ; https://martinfowler.com/bliki/CanaryRelease.html ; https://martinfowler.com/articles/feature-toggles.html

### DORA

- Process and support: https://dora.dev/guides/dora-metrics/

### Wikimedia change freezes

- Process and support: https://go.mail-archive.com/wikitech-l@lists.wikimedia.org/msg96390.html (browser only) ; https://www.mediawiki.org/wiki/Wikimedia_Release_Engineering_Team/Checkin_archive/20191211 (browser only)

### Incident communication

- Process and support: https://support.atlassian.com/statuspage/docs/what-is-an-incident/ ; https://www.atlassian.com/incident-management/incident-communication (browser only)

### Coordinated disclosure

- Process and support: https://oss-security.openwall.org/wiki/mailing-lists/distros ; https://projectzero.google/vulnerability-disclosure-policy.html ; https://www.cve.org/ResourcesSupport/AllResources/CNARules (browser only)
- Security: ISO/IEC 29147: https://www.iso.org/standard/72311.html (browser only) ; https://iso.org/standard/72311.html (browser only) ; ISO/IEC 30111: https://iso.org/standard/69725.html (browser only) ; NIST: https://csrc.nist.gov/projects/vulnerability-disclosure-guidelines/iso-pubs (browser only)

### SECURITY.md, CVE, GHSA, CVSS and CSAF

- Process and support: https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/add-security-policy ; https://docs.github.com/en/code-security/concepts/vulnerability-reporting-and-management/repository-security-advisories
- Security: https://www.cve.org/ ; https://github.com/advisories ; https://www.first.org/cvss/ ; https://oasis-open.github.io/csaf-documentation/

### OpenSSF Scorecard

- Process and support: https://github.com/ossf/scorecard/blob/main/docs/checks.md ; https://scorecard.dev/

### Sigstore and provenance

- Process and support: https://docs.sigstore.dev/about/overview/ ; https://docs.npmjs.com/generating-provenance-statements/
- Security: https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations

### SLSA

- Process and support: https://slsa.dev/spec/

### SBOM (SPDX and CycloneDX)

- Process and support: https://spdx.dev/ ; https://cyclonedx.org/ ; https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/establish-provenance-and-integrity/export-dependencies-as-sbom
- Security: ISO/IEC 5962:2021: https://www.linuxfoundation.org/press/featured/spdx-becomes-internationally-recognized-standard-for-software-bill-of-materials

### Reproducible builds

- Process and support: https://reproducible-builds.org/ ; https://reproducible-builds.org/docs/definition/

### Testing gates

- Process and support: https://docs.kernelci.org/ ; https://ci.debian.net/doc/ ; https://release.debian.org/doc/britney/solutions-to-common-policy-issues.html (browser only) ; https://lists.infradead.org/pipermail/linux-afs/2022-April/005107.html (browser only)

## The platforms Webship tests

Every platform below has a webship-js steps pack, a Webship Workspace plugin, or both. Repository names follow two patterns: `github.com/webship/<platform>-steps` for packs and `github.com/webship/workspace-<platform>` for plugins. The pages for each pack are under https://webship.co/docs/webship-js/2.0.x/extra-steps and the plugin catalogue is at https://webship.co/docs/webship-workspace/1.0.x/plugins. Links were checked on 2026-12-09.

### Webship packs and plugins, by platform

- AdminLTE: https://github.com/webship/adminlte-steps ; https://github.com/webship/workspace-adminlte
- Angular: https://github.com/webship/angular-steps ; https://github.com/webship/workspace-angular
- ASP.NET Core: https://github.com/webship/aspnet-core-steps ; https://github.com/webship/workspace-aspnet-core
- Astro: https://github.com/webship/astro-steps ; https://github.com/webship/workspace-astro
- Backdrop CMS: https://github.com/webship/backdrop-cms-steps ; https://github.com/webship/workspace-backdrop-cms
- bbPress: https://github.com/webship/bbpress-steps ; https://github.com/webship/workspace-bbpress
- Bootstrap: https://github.com/webship/bootstrap-steps ; https://github.com/webship/workspace-bootstrap
- BuddyPress: https://github.com/webship/buddypress-steps ; https://github.com/webship/workspace-buddypress
- Bugzilla: https://github.com/webship/bugzilla-steps ; https://github.com/webship/workspace-bugzilla
- Bulma: https://github.com/webship/bulma-steps ; https://github.com/webship/workspace-bulma
- CakePHP (queued): https://github.com/webship/cakephp-steps ; https://github.com/webship/workspace-cakephp
- CodeIgniter: https://github.com/webship/codeigniter-steps ; https://github.com/webship/workspace-codeigniter
- Contao (queued): https://github.com/webship/contao-steps ; https://github.com/webship/workspace-contao
- Craft CMS: https://github.com/webship/craft-cms-steps ; https://github.com/webship/workspace-craft-cms
- daisyUI: https://github.com/webship/daisyui-steps ; https://github.com/webship/workspace-daisyui
- Diffy: https://github.com/webship/diffy-steps
- Discourse: https://github.com/webship/discourse-steps ; https://github.com/webship/workspace-discourse
- django CMS: https://github.com/webship/django-cms-steps ; https://github.com/webship/workspace-django-cms
- Django: https://github.com/webship/django-steps ; https://github.com/webship/workspace-django
- Docusaurus: https://github.com/webship/docusaurus-steps ; https://github.com/webship/workspace-docusaurus
- DokuWiki (merged, not yet released): https://github.com/webship/dokuwiki-steps ; https://github.com/webship/workspace-dokuwiki
- Drupal CMS: https://github.com/webship/drupal-cms-steps ; https://github.com/webship/workspace-drupal-cms
- Drupal (core): https://github.com/webship/drupal-core-steps ; https://github.com/webship/workspace-drupal
- EspoCRM: https://github.com/webship/espocrm-steps ; https://github.com/webship/workspace-espocrm
- Express: https://github.com/webship/express-steps ; https://github.com/webship/workspace-express
- FastAPI: https://github.com/webship/fastapi-steps ; https://github.com/webship/workspace-fastapi
- Filament: https://github.com/webship/filament-steps ; https://github.com/webship/workspace-filament
- Flask: https://github.com/webship/flask-steps ; https://github.com/webship/workspace-flask
- Flutter (web): https://github.com/webship/flutter-steps ; https://github.com/webship/workspace-flutter
- FreeScout: https://github.com/webship/freescout-steps ; https://github.com/webship/workspace-freescout
- Gatsby: https://github.com/webship/gatsby-steps ; https://github.com/webship/workspace-gatsby
- Ghost: https://github.com/webship/ghost-steps ; https://github.com/webship/workspace-ghost
- Gitea: https://github.com/webship/gitea-steps ; https://github.com/webship/workspace-gitea
- Grafana: https://github.com/webship/grafana-steps ; https://github.com/webship/workspace-grafana
- Headless UI: https://github.com/webship/headless-ui-steps ; https://github.com/webship/workspace-headless-ui
- Home Assistant: https://github.com/webship/home-assistant-steps ; https://github.com/webship/workspace-home-assistant
- HubSpot CMS: https://github.com/webship/hubspot-cms-steps
- Huginn: https://github.com/webship/huginn-steps ; https://github.com/webship/workspace-huginn
- Hugo (merged, not yet released): https://github.com/webship/hugo-steps ; https://github.com/webship/workspace-hugo
- Immich: https://github.com/webship/immich-steps ; https://github.com/webship/workspace-immich
- Jekyll: https://github.com/webship/jekyll-steps ; https://github.com/webship/workspace-jekyll
- Jellyfin: https://github.com/webship/jellyfin-steps ; https://github.com/webship/workspace-jellyfin
- Jira: https://github.com/webship/jira-steps ; https://github.com/webship/workspace-jira
- Joomla: https://github.com/webship/joomla-steps ; https://github.com/webship/workspace-joomla
- Kanboard: https://github.com/webship/kanboard-steps ; https://github.com/webship/workspace-kanboard
- Keycloak: https://github.com/webship/keycloak-steps ; https://github.com/webship/workspace-keycloak
- Laravel (Go edition): https://github.com/webship/laravel-go-steps ; https://github.com/webship/workspace-laravel-go
- Laravel (Rust edition) (merged, not yet released): https://github.com/webship/laravel-rust-steps ; https://github.com/webship/workspace-laravel-rust
- Laravel: https://github.com/webship/laravel-steps ; https://github.com/webship/workspace-laravel
- Leantime: https://github.com/webship/leantime-steps ; https://github.com/webship/workspace-leantime
- LearnPress: https://github.com/webship/learnpress-steps ; https://github.com/webship/workspace-learnpress
- Magento Open Source: https://github.com/webship/magento-steps ; https://github.com/webship/workspace-magento
- MantisBT: https://github.com/webship/mantisbt-steps ; https://github.com/webship/workspace-mantisbt
- Material UI: https://github.com/webship/material-ui-steps ; https://github.com/webship/workspace-material-ui
- Matomo (merged, not yet released): https://github.com/webship/matomo-steps ; https://github.com/webship/workspace-matomo
- Mautic: https://github.com/webship/mautic-steps ; https://github.com/webship/workspace-mautic
- MediaWiki: https://github.com/webship/mediawiki-steps ; https://github.com/webship/workspace-mediawiki
- Meilisearch: https://github.com/webship/meilisearch-steps ; https://github.com/webship/workspace-meilisearch
- Metabase: https://github.com/webship/metabase-steps ; https://github.com/webship/workspace-metabase
- Moodle: https://github.com/webship/moodle-steps ; https://github.com/webship/workspace-moodle
- NestJS: https://github.com/webship/nestjs-steps ; https://github.com/webship/workspace-nestjs
- Nextcloud: https://github.com/webship/nextcloud-steps ; https://github.com/webship/workspace-nextcloud
- Next.js: https://github.com/webship/nextjs-steps ; https://github.com/webship/workspace-nextjs
- Odoo: https://github.com/webship/odoo-steps ; https://github.com/webship/workspace-odoo
- Open Journal Systems (queued): https://github.com/webship/ojs-steps ; https://github.com/webship/workspace-ojs
- OpenCart: https://github.com/webship/opencart-steps ; https://github.com/webship/workspace-opencart
- OpenProject: https://github.com/webship/openproject-steps ; https://github.com/webship/workspace-openproject
- osTicket: https://github.com/webship/osticket-steps ; https://github.com/webship/workspace-osticket
- Paperless-ngx: https://github.com/webship/paperless-ngx-steps ; https://github.com/webship/workspace-paperless-ngx
- Payload: https://github.com/webship/payload-steps ; https://github.com/webship/workspace-payload
- Penpot: https://github.com/webship/penpot-steps ; https://github.com/webship/workspace-penpot
- Phorge: https://github.com/webship/phorge-steps ; https://github.com/webship/workspace-phorge
- phpBB: https://github.com/webship/phpbb-steps ; https://github.com/webship/workspace-phpbb
- Plane: https://github.com/webship/plane-steps ; https://github.com/webship/workspace-plane
- PrestaShop: https://github.com/webship/prestashop-steps ; https://github.com/webship/workspace-prestashop
- Ruby on Rails: https://github.com/webship/rails-steps ; https://github.com/webship/workspace-rails
- Redmine: https://github.com/webship/redmine-steps ; https://github.com/webship/workspace-redmine
- Request Tracker: https://github.com/webship/request-tracker-steps ; https://github.com/webship/workspace-request-tracker
- Roundcube: https://github.com/webship/roundcube-steps ; https://github.com/webship/workspace-roundcube
- Shopify: https://github.com/webship/shopify-steps
- Shopware (queued): https://github.com/webship/shopware-steps ; https://github.com/webship/workspace-shopware
- Spring Boot: https://github.com/webship/spring-boot-steps ; https://github.com/webship/workspace-spring-boot
- Squarespace: https://github.com/webship/squarespace-steps
- Statamic (merged, not yet released): https://github.com/webship/statamic-steps ; https://github.com/webship/workspace-statamic
- Strapi: https://github.com/webship/strapi-steps ; https://github.com/webship/workspace-strapi
- SuiteCRM: https://github.com/webship/suitecrm-steps ; https://github.com/webship/workspace-suitecrm
- Apache Superset: https://github.com/webship/superset-steps ; https://github.com/webship/workspace-superset
- Svelte: https://github.com/webship/svelte-steps ; https://github.com/webship/workspace-svelte
- Symfony: https://github.com/webship/symfony-steps ; https://github.com/webship/workspace-symfony
- Taiga: https://github.com/webship/taiga-steps ; https://github.com/webship/workspace-taiga
- TYPO3: https://github.com/webship/typo3-steps ; https://github.com/webship/workspace-typo3
- UIkit: https://github.com/webship/uikit-steps ; https://github.com/webship/workspace-uikit
- Umami: https://github.com/webship/umami-steps ; https://github.com/webship/workspace-umami
- Umbraco (queued): https://github.com/webship/umbraco-steps ; https://github.com/webship/workspace-umbraco
- Uptime Kuma: https://github.com/webship/uptime-kuma-steps ; https://github.com/webship/workspace-uptime-kuma
- Vaultwarden: https://github.com/webship/vaultwarden-steps ; https://github.com/webship/workspace-vaultwarden
- Vikunja: https://github.com/webship/vikunja-steps ; https://github.com/webship/workspace-vikunja
- Vue: https://github.com/webship/vue-steps ; https://github.com/webship/workspace-vue
- Wagtail: https://github.com/webship/wagtail-steps ; https://github.com/webship/workspace-wagtail
- Webflow: https://github.com/webship/webflow-steps
- WeKan: https://github.com/webship/wekan-steps ; https://github.com/webship/workspace-wekan
- WooCommerce: https://github.com/webship/woocommerce-steps ; https://github.com/webship/workspace-woocommerce
- WordPress: https://github.com/webship/wordpress-steps ; https://github.com/webship/workspace-wordpress

### Odoo

- Release notes: https://www.odoo.com/odoo-19-release-notes
- Support policy: https://www.odoo.com/documentation/19.0/administration/supported_versions.html
- Security: https://github.com/odoo/odoo/blob/20.0/SECURITY.md
- Repo: https://github.com/odoo/odoo

### Mautic

- Releases: https://github.com/mautic/mautic/releases
- Security: https://github.com/mautic/mautic/blob/7.x/SECURITY.md
- Advisories: https://github.com/mautic/mautic/security/advisories

### EspoCRM

- Releases: https://github.com/espocrm/espocrm/releases
- Security: https://github.com/espocrm/espocrm/blob/master/.github/SECURITY.md

### SuiteCRM

- Release notes: https://docs.suitecrm.com/8.x/admin/releases/8.10/
- Security: https://github.com/SuiteCRM/SuiteCRM-Core/blob/hotfix/.github/SECURITY.md

### Moodle

- Releases: https://moodledev.io/general/releases
- Security: https://github.com/moodle/moodle/blob/main/.github/SECURITY.md
- Repo: https://github.com/moodle/moodle

### Open Journal Systems

- Download and versions: https://pkp.sfu.ca/software/ojs/download/
- Security: https://github.com/pkp/ojs/blob/main/SECURITY.md

### Discourse

- Release notes: https://meta.discourse.org/tags/c/announcements/67/release-notes
- Advisories: https://github.com/discourse/discourse/security/advisories

### phpBB

- Repo: https://github.com/phpbb/phpbb
- Security: https://github.com/phpbb/phpbb/blob/master/SECURITY.md
- Lifecycle: https://endoflife.date/phpbb

### BuddyPress

- Blog: https://buddypress.org/blog/
- Security: https://github.com/buddypress/buddypress/blob/master/SECURITY.md

### bbPress

- Blog: https://bbpress.org/blog/
- Security: https://github.com/bbpress/bbPress/blob/trunk/SECURITY.md

### LearnPress

- Changelog: https://wordpress.org/plugins/learnpress/#developers
- Vendor: https://thimpress.com/learnpress/

### MantisBT

- Blog: https://mantisbt.org/blog/
- Security: https://github.com/mantisbt/mantisbt/blob/master/SECURITY.md
- 44 advisories: https://github.com/mantisbt/mantisbt/security/advisories

### Redmine

- Changelog: https://www.redmine.org/projects/redmine/wiki/Changelog
- Security: https://www.redmine.org/projects/redmine/wiki/Security_Advisories

### OpenProject

- Release notes: https://www.openproject.org/docs/release-notes/
- Security: https://github.com/opf/openproject/blob/dev/SECURITY.md

### Taiga

- Announcements: https://community.taiga.io/c/announcements/
- Security: https://github.com/taigaio/taiga-back/blob/main/SECURITY.md

### Plane

- Releases: https://github.com/makeplane/plane/releases
- Security: https://github.com/makeplane/plane/blob/preview/SECURITY.md

### Gitea

- Releases: https://github.com/go-gitea/gitea/releases
- Blog: https://blog.gitea.com/
- Security: https://github.com/go-gitea/gitea/blob/main/SECURITY.md

### Phorge

- Mirror: https://github.com/phorgeit/phorge

### Bugzilla

- Releases: https://www.bugzilla.org/releases/
- Security: https://github.com/bugzilla/bugzilla/blob/5.2/SECURITY.md

### Kanboard

- Releases: https://github.com/kanboard/kanboard/releases
- Security: https://github.com/kanboard/kanboard/blob/main/SECURITY.md

### Vikunja

- Changelog post: https://vikunja.io/changelog/vikunja-2.8.0-was-released/
- Security: https://github.com/go-vikunja/vikunja/blob/main/SECURITY.md

### WeKan

- Changelog: https://github.com/wekan/wekan/blob/main/CHANGELOG.md
- Security: https://github.com/wekan/wekan/blob/main/SECURITY.md

### Leantime

- Releases: https://github.com/Leantime/leantime/releases
- Security: https://github.com/Leantime/leantime/blob/master/SECURITY.md

### osTicket

- Releases: https://github.com/osTicket/osTicket/releases
- Security: https://github.com/osTicket/osTicket/blob/develop/SECURITY.md

### FreeScout

- Releases: https://github.com/freescout-help-desk/freescout/releases
- Security: https://github.com/freescout-help-desk/freescout/blob/dist/SECURITY.md

### Request Tracker

- Release notes: https://docs.bestpractical.com/release-notes/rt/
- Security: https://github.com/bestpractical/rt/blob/stable/SECURITY.md

### Roundcube

- Releases: https://github.com/roundcube/roundcubemail/releases
- News: https://roundcube.net/news

### Nextcloud

- Schedule: https://github.com/nextcloud/server/wiki/Maintenance-and-Release-Schedule
- Changelog: https://nextcloud.com/changelog/
- Security: https://github.com/nextcloud/server/blob/master/SECURITY.md

### Home Assistant

- Release posts: https://www.home-assistant.io/blog/categories/release-notes/
- 2026.12 post: https://www.home-assistant.io/blog/2026/12/02/release-202612/
- Full changelog: https://www.home-assistant.io/changelogs/core-2026.12
- Advisories: https://github.com/home-assistant/core/security/advisories

### Immich

- Releases: https://github.com/immich-app/immich/releases
- Advisories: https://github.com/immich-app/immich/security/advisories

### Jellyfin

- Releases: https://github.com/jellyfin/jellyfin/releases
- Advisories: https://github.com/jellyfin/jellyfin/security/advisories

### Paperless-ngx

- Security: https://github.com/paperless-ngx/paperless-ngx/blob/dev/SECURITY.md

### Vaultwarden

- Releases: https://github.com/dani-garcia/vaultwarden/releases
- Advisories: https://github.com/dani-garcia/vaultwarden/security/advisories

### Huginn

- Releases: https://github.com/huginn/huginn/releases
- Security: https://github.com/huginn/huginn/blob/master/SECURITY.md

### Uptime Kuma

- Releases: https://github.com/louislam/uptime-kuma/releases
- Security: https://github.com/louislam/uptime-kuma/blob/master/SECURITY.md

### Penpot

- Changes: https://github.com/penpot/penpot/blob/develop/CHANGES.md
- Security: https://github.com/penpot/penpot/blob/develop/SECURITY.md

### Keycloak

- Release notes: https://www.keycloak.org/docs/latest/release_notes/
- Security: https://github.com/keycloak/keycloak/blob/main/SECURITY.md

### Grafana

- What's new: https://grafana.com/docs/grafana/latest/whatsnew/
- Changelog: https://github.com/grafana/grafana/blob/main/CHANGELOG.md
- Security: https://grafana.com/security/security-advisories/

### Matomo

- Changelog: https://matomo.org/changelog/
- Betas: https://builds.matomo.org/
- Security: https://github.com/matomo-org/matomo/blob/6.x-dev/SECURITY.md

### Umami

- Releases: https://github.com/umami-software/umami/releases
- Advisories: https://github.com/umami-software/umami/security/advisories

### Meilisearch

- Releases: https://github.com/meilisearch/meilisearch/releases
- Security: https://github.com/meilisearch/meilisearch/blob/main/SECURITY.md

### Metabase

- Changelog: https://www.metabase.com/changelog
- Security: https://github.com/metabase/metabase/blob/master/SECURITY.md

### Apache Superset

- Releasing guide: https://github.com/apache/superset/blob/master/RELEASING/README.md
- Security: https://github.com/apache/superset/blob/master/SECURITY.md

### Shopware

- Releases: https://github.com/shopware/shopware/releases
- Security: https://github.com/shopware/shopware/blob/trunk/SECURITY.md

### OpenCart

- Releases: https://github.com/opencart/opencart/releases

### WooCommerce

- Calendar: https://developer.woocommerce.com/release-calendar/
- Security: https://github.com/woocommerce/woocommerce/blob/trunk/SECURITY.md

### Contao

- Release plan: https://contao.org/en/release-plan
- Advisories: https://github.com/contao/contao/security/advisories

### django CMS

- Releases: https://github.com/django-cms/django-cms/releases
- Security: https://github.com/django-cms/django-cms/blob/main/SECURITY.md

### Filament

- Releases: https://github.com/filamentphp/filament/releases
- Security: https://github.com/filamentphp/filament/blob/4.x/SECURITY.md

### Hugo

- Releases: https://github.com/gohugoio/hugo/releases
- News: https://gohugo.io/news/
- Security: https://github.com/gohugoio/hugo/blob/master/SECURITY.md

### Jekyll

- Releases: https://github.com/jekyll/jekyll/releases
- News: https://jekyllrb.com/news/

### Gatsby

- Release notes: https://www.gatsbyjs.com/docs/reference/release-notes/
- Security: https://github.com/gatsbyjs/gatsby/blob/master/SECURITY.md

### Astro

- Changelog: https://github.com/withastro/astro/blob/main/packages/astro/CHANGELOG.md
- Blog: https://astro.build/blog/
- Security: https://github.com/withastro/astro/blob/main/SECURITY.md

### Docusaurus

- Changelog: https://docusaurus.io/changelog
- Process: https://docusaurus.io/community/release-process

### Flutter

- Release notes: https://docs.flutter.dev/release/release-notes
- Breaking changes: https://docs.flutter.dev/release/breaking-changes
- Hotfix changelog: https://github.com/flutter/flutter/blob/stable/CHANGELOG.md

### FastAPI

- Release notes: https://fastapi.tiangolo.com/release-notes/

### daisyUI

- Changelog: https://daisyui.com/docs/changelog/

### Material UI

- Changelog: https://github.com/mui/material-ui/blob/master/CHANGELOG.md
- Security: https://github.com/mui/material-ui/blob/master/SECURITY.md

### Headless UI

- Releases: https://github.com/tailwindlabs/headlessui/releases

### AdminLTE

- Releases: https://github.com/ColorlibHQ/AdminLTE/releases
- Security: https://github.com/ColorlibHQ/AdminLTE/blob/master/SECURITY.md

### Diffy

- Page: https://diffy.website
- Docs: https://docs.diffy.website

### Squarespace

- Monthly posts: https://www.squarespace.com/blog/product-updates-october-2026

### Webflow

- Page: https://webflow.com/updates

### HubSpot CMS

- Page: https://developers.hubspot.com/changelog

### Jira

- Data Center release notes: https://confluence.atlassian.com/jirasoftware/jira-software-release-notes-776821069.html
- Cloud: https://www.atlassian.com/software/jira/whats-new

## More sources by chapter

These pages back facts in the chapters that are not listed above.

### Chapter 1: What a Release Is

- WordPress version numbering: https://make.wordpress.org/core/handbook/about/release-cycle/version-numbering/

### Chapter 2: The Reader of a Release Note

- Composer 2.11.3 release: https://github.com/composer/composer/releases/tag/2.11.3
- Terraform 1.17.3 release: https://github.com/hashicorp/terraform/releases/tag/v1.17.3
- Storybook 11.0.3 release: https://github.com/storybookjs/storybook/releases/tag/v11.0.3
- Tailwind CSS 4.3.5 release: https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.5
- WordPress 7.1.3 security and maintenance release: https://wordpress.org/news/2026/10/wordpress-7-1-3-maintenance-and-security-release/
- Drupal issue summary template: https://www.drupal.org/node/1155816
- Drupal 11.4.14 security release node: https://www.drupal.org/project/drupal/releases/11.4.14

### Chapter 3: Trust: Calendars, Support Windows and Honest Stability

- Foundation 6.9.0 release: https://github.com/foundation/yeti/releases/tag/v6.9.0

### Chapter 6: Writing the Release Notes

- DDEV v1.25.6: an Installation section in the release: https://github.com/ddev/ddev/releases/tag/v1.25.6
- PHPUnit 13.5.2: Keep a Changelog sections with an install footer: https://github.com/sebastianbergmann/phpunit/releases/tag/13.5.2

### Chapter 8: The Release: Tag, Package, Publish

- OSPS Baseline, version 2026-08-28: https://baseline.openssf.org/versions/2026-08-28-checklist.md
- GitHub changelog: immutable releases 2025-10-28: https://blog.github.com/changelog/2025-10-28-immutable-releases-are-now-generally-available/
- GitHub changelog: npm classic tokens revoked 2025-12-09: https://blog.github.com/changelog/2025-12-09-npm-classic-tokens-revoked-session-based-auth-and-cli-token-management-now-available/
- crates.io development update, July 2025 trusted publishing: https://blog.rust-lang.org/2025/07/11/crates-io-development-update-2025-07/
- crates.io development update, January 2026: https://blog.rust-lang.org/2026/01/21/crates-io-development-update
- Maven Central: register a namespace: https://central.sonatype.org/register/namespace/
- curl and SBOMs 2025-07-09: https://curl.se/mail/archive-2025-07/0008.html
- npm: staged publishing: https://docs.npmjs.com/staged-publishing
- PyPI: attestations: https://docs.pypi.org/attestations/
- PyPI: creating a project through a pending trusted publisher: https://docs.pypi.org/trusted-publishers/creating-a-project-through-oidc/
- GitHub: attest build provenance: https://github.com/actions/attest-build-provenance
- Changesets action: https://github.com/changesets/action
- semantic-release npm plugin: https://github.com/semantic-release/npm
- GoReleaser: SBOMs: https://goreleaser.com/customization/sbom/
- RubyGems: trusted publishing: https://guides.rubygems.org/trusted-publishing/
- Kubernetes: verify signed artifacts: https://kubernetes.io/docs/tasks/administer-cluster/verify-signed-artifacts/
- NuGet: trusted publishing: https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing
- PEP 770: SBOMs in Python packages: https://peps.python.org/pep-0770/
- SLSA v1.2: source requirements: https://slsa.dev/spec/v1.2/source-requirements
- Python: SBOMs for release artefacts: https://www.python.org/downloads/metadata/sbom/

### Chapter 9: Post-Release and Back to DEV

- Drupal core on GitHub mirror of the release tags and commits: https://github.com/drupal/drupal/commits/10.1.x

### Chapter 10: Ladders, Lines and Weekly Trains

- WordPress: proposal for the 2026 major release schedule: https://make.wordpress.org/project/2025/12/18/proposal-2026-major-release-schedule/
- WordPress: roadmap: https://wordpress.org/about/roadmap/
- Strapi: v5.65.0 release: https://github.com/strapi/strapi/releases/tag/v5.65.0

### Chapter 12: Releasing for Many Platforms

- Gitea 28.4.0 release: https://github.com/go-gitea/gitea/releases/tag/v28.4.0
- Kanboard 1.2.58 release: https://github.com/kanboard/kanboard/releases/tag/v1.2.58
- Vaultwarden 1.37.5 release: https://github.com/dani-garcia/vaultwarden/releases/tag/1.37.5
- Plane 1.5.1 release: https://github.com/makeplane/plane/releases/tag/v1.5.1

### Chapter 13: Notifications and the Issue Title

- Symfony, Pull requests: the component prefix and the imperative sentence: https://symfony.com/doc/current/contributing/code/pull_requests.html
- Symfony, Pull request template: the Branch? row: https://raw.githubusercontent.com/symfony/symfony/8.2/.github/PULL_REQUEST_TEMPLATE.md
- Laravel, Contributions: which branch to target: https://laravel.com/docs/13.x/contributions#which-branch
- Joomla, Releases: branch-prefixed pull request titles in the generated notes: https://github.com/joomla/joomla-cms/releases/tag/6.2.0
- Django, Committing code: Fixed #N -- and backport prefixes: https://docs.djangoproject.com/en/dev/internals/contributing/committing-code/

### Chapter 14: The Issue Body and Its Templates

- Drupal, Draft a change record: the Needs change record task: https://drupal.org/contributor-tasks/draft-change-record
- Drupal, Write tests: the Needs tests task: https://drupal.org/contributor-tasks/write-tests
- Joomla, Pull request template: https://github.com/joomla/joomla-cms/blob/6.2-dev/.github/PULL_REQUEST_TEMPLATE.md
- PrestaShop, Pull request template: https://github.com/PrestaShop/PrestaShop/blob/develop/.github/PULL_REQUEST_TEMPLATE.md
- Magento, Pull request template: https://github.com/magento/magento2/blob/2.4-develop/.github/PULL_REQUEST_TEMPLATE.md

### Chapter 16: Commit Messages

- Drupal, Core commits on the 11.x branch GitHub mirror: https://github.com/drupal/drupal/commits/11.x
- Python, Committing: squash commits and reverts: https://devguide.python.org/core-team/committing/
- OpenJDK, Commits on master: https://github.com/openjdk/jdk/commits/master
- TYPO3, Commit message format: https://docs.typo3.org/m/typo3/guide-contributionworkflow/main/en-us/Appendix/CommitMessage.html
- WordPress, Commit messages: https://make.wordpress.org/core/handbook/best-practices/commit-messages/
- MediaWiki, Commit message guidelines: https://www.mediawiki.org/wiki/Gerrit/Commit_message_guidelines
- Vitest, Release 5.1.2: AI co-authors in release notes: https://github.com/vitest-dev/vitest/releases/tag/v5.1.2

### Chapter 18: Languages and Runtimes

- Stabilize never type: https://github.com/rust-lang/rust/pull/155499

### Chapter 19: CMSs and Web Frameworks

- Django 6.1 release notes: https://docs.djangoproject.com/en/dev/releases/6.1/
- Django 6.1.4 release notes: https://docs.djangoproject.com/en/dev/releases/6.1.4/
- Backdrop CMS 1.35.0 release: https://github.com/backdrop/backdrop/releases/tag/1.35.0
- CakePHP 5.4.5 release: https://github.com/cakephp/cakephp/releases/tag/5.4.5
- CodeIgniter v4.7.7 release: https://github.com/codeigniter4/CodeIgniter4/releases/tag/v4.7.7
- Directus v12.7.0 release: https://github.com/directus/directus/releases/tag/v12.7.0
- laminas-mvc 3.8.0 release: https://github.com/laminas/laminas-mvc/releases/tag/3.8.0
- Laravel v13.46.0 release: https://github.com/laravel/framework/releases/tag/v13.46.0
- drupal-mrn: contrib release notes: https://github.com/mglaman/drupal-mrn
- Payload contributing guide: https://github.com/payloadcms/payload/blob/main/CONTRIBUTING.md
- Rails v8.1.4.1 release: https://github.com/rails/rails/releases/tag/v8.1.4.1
- DokuWiki release-2026-07-14: https://github.com/splitbrain/dokuwiki/releases/tag/release-2026-07-14
- Spring Boot v4.2.0 release: https://github.com/spring-projects/spring-boot/releases/tag/v4.2.0
- Statamic contributing guide: https://github.com/statamic/cms/blob/6.x/CONTRIBUTING.md
- Symfony 7.4.25 GitHub release: https://github.com/symfony/symfony/releases/tag/v7.4.25
- Ghost contributing guide: https://github.com/TryGhost/Ghost/blob/main/.github/CONTRIBUTING.md
- Umbraco release.yml: https://github.com/umbraco/Umbraco-CMS/blob/main/.github/release.yml
- Wagtail committing guide: https://github.com/wagtail/wagtail/blob/main/docs/contributing/committing.md
- Wagtail 8.1 release notes: https://github.com/wagtail/wagtail/blob/main/docs/releases/8.1.md
- WordPress 7.1 Field Guide: https://make.wordpress.org/core/2026/08/05/wordpress-7-1-field-guide/
- WordPress 7.1 RC phase: https://make.wordpress.org/core/2026/08/05/wordpress-7-1-release-candidate-phase/
- NestJS contributing guide: https://raw.githubusercontent.com/nestjs/nest/master/CONTRIBUTING.md
- Plone news fragments: https://raw.githubusercontent.com/plone/plone.releaser/master/ADD-A-NEWS-ITEM.rst
- Drupal core release history feed: https://updates.drupal.org/release-history/drupal/current
- WordPress security: https://wordpress.org/about/security/
- Django annual release cycle: https://www.djangoproject.com/weblog/2026/aug/10/annual-release-cycle/
- Getting credit for work on issues: https://www.drupal.org/docs/develop/issues/fields-and-other-parts-of-an-issue/getting-credit-for-work-on-issues
- Abuse of the contribution credit system: https://www.drupal.org/drupalorg/docs/marketplace/abuse-of-the-contribution-credit-system
- Making change logs and release notes for contrib: https://www.drupal.org/node/3171848
- token 8.x-1.15: a drupal-mrn style node: https://www.drupal.org/project/token/releases/8.x-1.15

### Chapter 20: UI Libraries, Developer Tools and Applications

- Bootstrap 6 Alpha 2 post: https://blog.getbootstrap.com/2026/11/23/bootstrap-6-alpha-2/
- Apple App Review Guidelines: https://developer.apple.com/app-store/review/guidelines/
- Flathub MetaInfo guidelines: https://docs.flathub.org/docs/for-app-authors/metainfo-guidelines
- Godot release policy: https://docs.godotengine.org/en/stable/about/release_policy.html
- O3DE release notes: https://docs.o3de.org/docs/release-notes/
- DuckDB release calendar: https://duckdb.org/release_calendar
- F-Droid reproducible builds: https://f-droid.org/docs/Reproducible_Builds/
- Behat v4.1.1 release: https://github.com/Behat/Behat/releases/tag/v4.1.1
- Bevy release content fragments: https://github.com/bevyengine/bevy/tree/main/_release-content
- GitHub CLI releases: https://github.com/cli/cli/releases
- Cucumber-js v13.3.0 release: https://github.com/cucumber/cucumber-js/releases/tag/v13.3.0
- Docker Compose v5.8.1 release: https://github.com/docker/compose/releases/tag/v5.8.1
- Git release notes: https://github.com/git/git/blob/master/Documentation/RelNotes/2.52.0.adoc
- Godot releases on GitHub: https://github.com/godotengine/godot/releases
- Jest v30.5.2 release: https://github.com/jestjs/jest/releases/tag/v30.5.2
- Bulma 1.0.4 release: https://github.com/jgthms/bulma/releases/tag/1.0.4
- Kubernetes CHANGELOG 1.37: https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.37.md
- OpenTofu 1.13 changelog: https://github.com/opentofu/opentofu/blob/v1.13/CHANGELOG.md
- React v19.3.1 release: https://github.com/react/react/releases/tag/v19.3.1
- Bootstrap v5.3.9 release: https://github.com/twbs/bootstrap/releases/tag/v5.3.9
- webpack v5.113.0 release: https://github.com/webpack/webpack/releases/tag/v5.113.0
- Azure CLI support lifecycle: https://learn.microsoft.com/en-us/cli/azure/azure-cli-support-lifecycle
- SQL Server servicing models: https://learn.microsoft.com/en-us/troubleshoot/sql/releases/servicing-models-sql-server
- Snapcraft channels and tracks: https://snapcraft.io/docs/explanation/how-snaps-work/channels-and-tracks/
- Google Play: review times: https://support.google.com/googleplay/android-developer/answer/9859751
- Unity 6 support: https://unity.com/releases/unity-6/support

### Chapter 21: Operating Systems, Mobile and Browsers

- Debian: trixie freeze dates Phoronix: https://www.phoronix.com/news/Debian-13-Freeze-Dates

### Chapter 22: Big Companies, Foundations and the Public Sector

- @jeremyrickard: https://github.com/jeremyrickard
- #144357: https://github.com/kubernetes/kubernetes/pull/144357

### Chapter 23: Credit Where It Is Due

- WordPress: Credits API for 7.2: https://api.wordpress.org/core/credits/1.1/?version=7.2
- Discussed in: https://core.trac.wordpress.org/ticket/66967
- Django: submitting patches: https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/submitting-patches/
- Wagtail: CONTRIBUTORS.md: https://github.com/wagtail/wagtail/blob/main/CONTRIBUTORS.md
- WordPress: Props Bot action: https://github.com/WordPress/props-bot-action
- Developed in: https://github.com/WordPress/wordpress-develop/pull/16284
- Linux: kernel test robot report: https://lkml.iu.edu/hypermail/linux/kernel/2512.2/03238.html
- Drupal: a contribution record: https://new.drupal.org/contribution-record/10101453
- Drupal: write a release note for an issue: https://www.drupal.org/community/contributor-guide/task/write-a-release-note-for-an-issue
- Drupal Code of Conduct: https://www.drupal.org/dcoc
- Drupal: ensuring a fair contribution credit system: https://www.drupal.org/drupalorg/blog/ensuring-a-fair-drupal-contribution-credit-system
- Drupal: finding an issue to work on, the Novice tag: https://www.drupal.org/node/1319140
- Drupal: granting credit to issue contributors: https://www.drupal.org/node/52287
- Microsoft: MSRC Researcher Recognition Program: https://www.microsoft.com/en-us/msrc/researcher-recognition-program

### Chapter 24: Security Releases

- Statamic security policy: unverified AI reports: https://github.com/statamic/cms/blob/6.x/SECURITY.md
- Wagtail 8.1.1: reporters and fixers on the bullet: https://github.com/wagtail/wagtail/releases/tag/v8.1.1
- Drupal SA-CORE-2026-019: an advisory with three credit fields: https://www.drupal.org/sa-core-2026-019
- OMB M-26-05, Adopting a Risk-based Approach to Software and Hardware Security 2: https://www.whitehouse.gov/wp-content/uploads/2026/01/M-26-05-Adopting-a-Risk-based-Approach-to-Software-and-Hardware-Security.pdf

### Chapter 25: Long-Term Support and Release Trains

- Spring Boot generations API: OSS and commercial dates: https://api.spring.io/projects/spring-boot/generations
