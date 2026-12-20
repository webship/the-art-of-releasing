# Dedication and Acknowledgments

## Dedication

To everyone who has pressed the release button and then stayed to answer the first issue.

A release is a promise made in public. This book is for the people who keep that promise: the maintainers who write the note before the tag, the testers who run the suite one more time, and the reviewers whose names rarely reach the front page.

<div class="page-break"></div>

## Acknowledgments

### The open-source communities

Everything in this book was learned from people who published their way of working so that others could copy it. The Linux kernel wrote down its stable rules. Rust gave every release a page of thanks. curl names every reporter, bots included. PostgreSQL credits reviewers and testers, not only authors. Python, PHP, Go, Debian, Kubernetes, WordPress, TYPO3, Django and hundreds of other projects keep their release processes in plain sight, in documents anyone can read and improve. Part IV of this book is a long thank-you to them, with a link to every source in Appendix A.

To every maintainer, release manager, packager, tester, translator and issue reporter whose public work made this book possible: thank you.

### The Drupal community

I have released Drupal software since 2013. Almost everything I know about releasing well, I learned in the Drupal issue queues, and I want to say thank you with specifics.

Thank you for the **release node**: one page per release, with the install command, the notes and the support statement, written by the maintainer who made it.

Thank you for the **issue summary template**, and for its last section, the **Release notes snippet**, which taught me to write the note while the change is still fresh, in the issue, before the tag exists.

Thank you for the **credit system**: a contribution record on every issue, organisations and volunteers recorded side by side, published rules for what earns credit, and a policy against farming it. Few communities have taken the work of saying "thank you" so seriously.

Thank you for the **commit format**. For fifteen years, `Issue #NNN by name: Summary` made every `git log` a roll of honour. In November 2025, Drupal core adopted Conventional Commits with its own type list and `By:` trailers (https://www.drupal.org/node/3586390). This book recommends that format to every ecosystem, because it is clear, typed, and generous to contributors.

Thank you for the **calendar**: patch releases on the first Wednesday, security releases on the third, and a schedule published more than a year ahead. And thank you to the Security Team, whose advisories score risk openly and name who reported, who fixed and who coordinated.

Thank you to the core committers, release managers, mentors and contributors who built these standards and keep them, issue after issue.

### Colleagues and family

Thank you to the colleagues who planned, reviewed, tested and credited releases with me over the years. More than six hundred credit links in the release notes of one distribution name them, and the most credited people in that count are team members, ahead of me.

Thank you to Mohammed Razem, for the room to practise this craft for many years, and for arguing by example that giving back to the projects we depend on is part of the job.

Thank you to Tasneem Natshah and Shaimaa Natshah, my co-authors on *Automated Functional Testing Recipes*. Tasneem published the webship-js 1.x releases from 2022 to 2026; the testing chapters of this book stand on that work.

<div class="page-break"></div>

## How to Read This Book

The book has seven parts and five appendices.

- **Part I, Why Releases Matter**, defines a release, its readers, and the trust a calendar and an honest note build.
- **Part II, The Method**, is the heart of the book: how I release software, from the Plan issue to Back to DEV, and how every part is tested before the tag. It ends with the platforms Webship tests.
- **Part III, Issues and Commits**, covers notifications, issue titles, issue bodies, Checkpoints and commit messages, and answers a question honestly: is there an international standard for them?
- **Part IV, How the World Releases**, sets the method beside languages, CMSs, frameworks, developer tools, applications, operating systems, mobile platforms, big companies, foundations and the public sector. It describes patterns, not encyclopedias.
- **Part V, Credit and Community**, is about thanking people properly.
- **Part VI, Security, Support and Recovery**, covers security releases, long-term support, release trains, rollbacks and metrics.
- **Part VII, Methods and Templates You Can Copy**, collects the templates in one place and sets out each method step by step: the issue, the work item, the merge request, the release of every kind of package, and the changelog. Each method is also written as an AI agent, so a person and a robot follow the same steps. Appendix D holds the templates as files you can copy.

Read Part II first if you want the method. Read Part IV first if you want to compare ecosystems. Every chapter ends with a summary and its sources. Appendix A lists the release notes, process, security and changelog links of more than two hundred projects, all checked on 9 December 2026.

### A note on facts and dates

The research for this edition was done in December 2026. Release calendars, support windows and version numbers change. Where a fact is likely to change, the text gives its date. When a link in this book and a project's own page disagree, trust the project's page.

### A note on names

My release work for a large Drupal distribution, which I have released since 2016, is described without its product name. The numbers, the notes and the commits are real; only the name is left out. Sample data uses generic names such as Jane Doe, editor1 and example.com.

### Conventions

- Commands, file names and code are set in `monospace`.
- `type: #issue Summary` is the commit and title format the book recommends; Chapter 16 explains it.
- The marks ✅, ❌ and ➖ mean done, not done, and not applicable, as they appear in real issues.

### Editions and errors

The book is released the way it recommends releasing software. Each edition is a tagged release with its own notes, a PDF and an EPUB: https://github.com/webship/the-art-of-releasing/releases. Please report errors and suggestions as issues at https://github.com/webship/the-art-of-releasing/issues.

Webship.co offers this book and *Automated Functional Testing Recipes* as part of its help and services: https://webship.co
