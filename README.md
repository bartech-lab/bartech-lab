# Hi, I'm Bartosz

Senior QA engineer. I design end-to-end test suites and the test infrastructure behind them, for web, mobile and APIs, in e-commerce, healthcare and SaaS.

## Test engineering

**[e2e-casebook](https://github.com/bartech-lab/e2e-casebook)** · [live demo](https://e2e-proving-ground.onrender.com)

A web app I built to be hard to test: [200+ cases](https://github.com/bartech-lab/e2e-casebook/tree/main/cases) such as realtime chat with reconnects, offline queues, time zones and DST, payments in frames and accessibility.

- The server exposes [72 documented test hooks](https://github.com/bartech-lab/e2e-casebook/blob/main/docs/test-hooks.md) for seeding data, injecting faults and controlling the clock.
- Each case is solved several ways in Playwright. Every approach is scored against bugs planted into the app, 10 runs per bug, so a test that only sometimes fails doesn't count as a catch.
- [12 worked solutions](https://github.com/bartech-lab/e2e-casebook/tree/main/solutions), 3 to 5 approaches each, with scores and trade-offs. In 5 of 11 scored cases no single approach catches every planted bug.
- An [AI-agent benchmark](https://github.com/bartech-lab/e2e-casebook/tree/main/solutions/benchmark) on the same cases: what coding agents test, miss and get wrong.

## Tools I built

**[intercom-support-assistant](https://github.com/bartech-lab/intercom-support-assistant)**: a Chrome extension in daily use by a multi-brand support team. It signs each reply for the right brand in the customer's language, blocks closing a conversation whose escalation is still open, and alerts on urgent inboxes.

- 2,200+ unit and integration tests in about 15 seconds; each new test must first fail against a deliberate bug
- a leak scanner, itself tested against planted values, keeps real customer data out of the public code

**[dotfiles](https://github.com/bartech-lab/dotfiles)**: my macOS and Arch Linux setup, from one installer that is safe to re-run. It contains:

- a local LLM server: a 27B model on one consumer GPU, behind [a proxy](https://github.com/bartech-lab/dotfiles/blob/main/linux/bin/bonsai-cc-proxy.py) that keeps two large sessions from crashing it (58 tests)
- hourly git sync across machines
- a monitor that reports failed background services

## Open source

- **OpenSSL** (Dec 2026): fixed the CMake package config, which gave builds a wrong include path when OpenSSL was found through a symlinked folder. [Merged commit](https://github.com/openssl/openssl/commit/6e40ec4312976a5a61edbf0c4b669e6d138e2aa5), issue [openssl/openssl#33012](https://github.com/openssl/openssl/issues/33012).
- **Firefox** (Nov 2026): fixed a browser crash when a page and an extension read the same ARIA property, with a regression test. Merged by Mozilla for Firefox 163: [Mozilla bug 2090055](https://bugzilla.mozilla.org/show_bug.cgi?id=2090055). I found it while debugging a Playwright test that crashed on Firefox ([microsoft/playwright#43967](https://github.com/microsoft/playwright/issues/43967)).
- **Node.js** (Oct 2026): reported a heap buffer overflow in `fs.readFileSync` on short pipe reads, fixed by the Node.js team: [nodejs/node#66341](https://github.com/nodejs/node/issues/66341).

## Volunteering

**[Tokens for Good](https://tokensforgood.ai/)**: research on nonprofits' measured impact, run on spare AI capacity. Gold contributor: 783 contributions, 100% acceptance (as of 2026-11-27).

## Contact

[LinkedIn](https://www.linkedin.com/in/bkow/)
