---
title: "QA and test automation in the age of AI"
date: 2026-12-07T10:00:00+01:00
description: "AI is everywhere and the QA and test automation jobs have already changed. A practical guide to keeping up: better acceptance criteria, better test documentation, faster Playwright, easier migrations, and automation during the sprint instead of after release."
draft: false
tldr: QA is not dying. It moved. Use AI to write better acceptance criteria, document and automate faster, learn on your own, and test earlier.
---

If you work in QA or test automation, you have probably felt it. A few years ago, writing a solid end-to-end suite was a skill that took months to build. Today, a developer can ask an assistant to generate a test file in thirty seconds. Job posts mention AI in every line. Colleagues share demos where a model "does the testing" by itself.

So, is the job going away?

I don't think so. But I am sure about one thing: **the job has already changed**, and pretending otherwise is the real risk. This article is about what changed, why QA and test automation are still very much needed, and what you can do, starting this week, to keep the pace and even set it.

It is written for QA engineers, testers, SDETs, test managers and anyone who ships quality for a living, wherever you are in the world. No hype, no fear, just practical habits.

## What actually changed

Let's be honest about the shift.

- **Producing code and text got cheap.** Test scripts, test cases, bug reports, user stories: a model can draft all of them in seconds.
- **Verifying got more valuable.** When anyone can produce a lot of output quickly, the scarce skill is knowing whether the output is *right*. That is our job.
- **Developers also use AI.** More code is shipped faster, often with less human review. More change means more risk, and more need for people who think about risk.
- **The boring parts are disappearing.** Boilerplate, selectors, repetitive documentation, manual regression clicking. Good riddance.

What did not change: someone still has to understand the business, the user, the risk, and decide what "good enough to ship" means. A model can help with that thinking. It cannot own it. When a release goes wrong, nobody blames the autocomplete. They ask the team who was responsible for quality.

## Why QA is not in danger (but lazy QA is)

AI is very good at producing plausible things. Plausible is exactly where bugs live.

A generated test can pass while asserting nothing useful. A generated test case can cover the happy path three times and forget the edge that costs money. A model has no idea that your payment provider times out every Monday morning, or that the "optional" field is actually required by a legal rule in one country.

QA brings what the tools do not:

- **Context.** Business rules, history, users, past incidents.
- **Skepticism.** The habit of asking "and what if?" and "how would I know this is wrong?".
- **Judgement.** What to test, what to skip, what to automate, what to explore by hand.
- **Communication.** Making a product owner, a developer and a support agent agree on what the behavior should be.

The people in danger are not the testers. They are the ones who only do what a tool can now do alone: click through the same script, copy steps into a spreadsheet, write brittle selectors by hand all day. If that sounds uncomfortable, the good news is that the way out is clear, and it starts with using the tools before they are used instead of you.

## 1. Use AI upstream: better acceptance criteria

The cheapest bug to fix is the one that never gets coded. Acceptance criteria (AC) are where QA can have the biggest impact, and where AI helps the most.

Here is a workflow that works well.

**Start from the raw business need.** A ticket, an email, a meeting note, a Figma link. Paste it into your assistant and ask it to do the job a good QA would do in a refinement meeting:

- List the ambiguities and missing information in this request.
- List the questions I should ask the product owner before this is developed.
- Propose acceptance criteria in Given/When/Then format ([Gherkin syntax](https://cucumber.io/docs/gherkin/reference/) is a good shared language).
- Propose negative cases, boundary values and edge cases that are not in the description.

**Then challenge the result.** This is the key part. The AI will give you a decent first draft and will also invent things. Your job is to remove what is wrong, confirm what is unclear with a human, and keep the final version honest.

**Use it again when code exists.** Once a pull request is open, give the assistant the diff and the acceptance criteria and ask:

- Which behavior in the code is *not* covered by any acceptance criterion?
- Which acceptance criterion does the code *not* seem to implement?
- What could break around the changed code (regression areas)?

This is a very effective review of intent versus implementation. It will not replace a conversation with the developer, but it will make that conversation sharper. You arrive with precise questions instead of "can you walk me through this?".

A tip: always give the model your real context (domain vocabulary, existing rules, past bugs). The better the input, the less generic the output.

## 2. Use AI to document tests properly

Almost every team has the same problem: test documentation is either missing, outdated or nobody reads it. AI makes it cheap enough that there is no excuse left.

Ideas that work in practice:

- **From automated test to readable description.** Give a Playwright test to an assistant and ask for a plain-language summary: what it covers, what it does not, which data it needs. Put that in the repository next to the test.
- **From exploratory session to structured notes.** Dictate or paste your raw notes after an exploratory session, and ask for a clean charter, a list of findings, risks and follow-up ideas.
- **Better bug reports.** Paste logs, steps and screenshots description, and ask for a clear title, reproduction steps, expected versus actual behavior and a severity suggestion. You still validate the severity. A developer receiving a clear report fixes it faster.
- **Test plans and traceability.** Ask for a matrix linking requirements to test cases and automated tests, then review the gaps. A gap list is more useful than a perfect-looking table.
- **Keep it close to the code.** Markdown files in the repository, reviewed in pull requests, age better than a wiki page nobody opens.

Rule of thumb: let the AI write the first version, and spend your time on the second one.

## 3. Automate better, not just more

Automation is where the change is the most visible, and where some people feel the most pressure. Here is how to turn that pressure into an advantage.

### Fill the gaps in your knowledge

Nobody knows every framework deeply. Maybe your team just moved to [Playwright](https://playwright.dev/docs/intro) and you have only used Selenium or Cypress before. Maybe you never worked with network mocking, fixtures or parallel execution.

An assistant is an excellent, patient tutor for this, as long as you use it to *learn* and not only to *copy*:

- Ask it to explain a concept, then ask for a small example, then read the official documentation to confirm.
- When it generates code, ask "why did you choose this locator?" or "what are the alternatives?".
- Ask it to review your existing test and point out flaky patterns (hard waits, fragile selectors, shared state between tests).

Then **verify against the source**. The official docs are the reference, and models sometimes use outdated APIs. Useful starting points:

- [Playwright best practices](https://playwright.dev/docs/best-practices): web-first assertions, isolated tests, resilient locators.
- [Locators](https://playwright.dev/docs/locators): prefer role and text based locators over CSS chains.
- [Codegen](https://playwright.dev/docs/codegen): record an interaction and get a first test, then clean it up.
- [Trace Viewer](https://playwright.dev/docs/trace-viewer): the best way to understand why a test failed, step by step, with DOM snapshots and network calls.
- [Running in CI](https://playwright.dev/docs/ci-intro): get your tests running on every push.

### Let the AI see your real application

This is where things became really interesting recently. With the [Model Context Protocol (MCP)](https://modelcontextprotocol.io), an assistant can use tools. The [Playwright MCP server](https://github.com/microsoft/playwright-mcp) lets a model drive a real browser: open your app, read the page structure, click, fill forms, and observe what happens.

What this changes for a test automation engineer:

- The assistant writes a test *after having looked at the real page*, not by guessing the HTML.
- It can explore a flow, find the right locators and propose a test that actually runs.
- Playwright also ships [test agents](https://playwright.dev/docs/test-agents) (a planner, a generator and a healer) that explore an app, write tests and repair broken ones. They are young, but they show the direction of travel.

Treat all of this as an assistant that works for you, not as an autopilot. You review every test. You check that the assertions mean something. A green test that checks nothing is worse than no test, because it gives false confidence.

### Skills and MCP to speed up migrations

Migrations are the type of work nobody enjoys and everybody postpones: Selenium to Playwright, Cypress to Playwright, an old page object model to a cleaner structure, JavaScript to TypeScript, a framework upgrade.

AI is very well suited to this because the work is repetitive, rule-based and verifiable (the old and the new test must give the same result).

A method that works:

1. **Write down the rules once.** How do we name tests? How do we structure page objects? Which locator strategy do we use? Which helpers exist? Put this in a markdown file (many assistants support project instructions or reusable skills, for example [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills)). Now every conversion follows your standards, not a generic style.
2. **Migrate one test by hand, with the assistant.** Refine the rules until the result is exactly what you would accept in a code review.
3. **Batch the rest.** Convert test by test, run each one, and compare the behavior against the original.
4. **Use MCP tools to close the loop.** An assistant that can run the test, read the failure and fix its own mistake finishes in minutes what used to take a sprint.
5. **Review everything.** Migration is the best moment to delete useless tests, not to port them faithfully.

The skill is no longer "typing the conversion". It is defining the standards, checking the output and deciding what deserves to survive.

## 4. Automate during the sprint, not after production

This one is not about AI, but AI makes it finally realistic.

In many teams, automation is a separate activity that happens *after* the feature is delivered, sometimes after it is in production. The result: tests that arrive late, cover what already works, and never catch the bug they were supposed to prevent.

Here is the shift to aim for:

- **Be in refinement.** Write or review the acceptance criteria with the team (see section 1). Think about testability before a line of code exists.
- **Prepare tests while the feature is built.** With clear acceptance criteria, an assistant can help you draft the test skeleton on day one. As soon as the feature lands in a test environment, you complete and run it.
- **Test in the same sprint.** The definition of done includes the automated check of the main flows, not "automation next sprint".
- **Run on every pull request.** Fast feedback beats a perfect nightly run nobody looks at. See the [practical test pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) by Martin Fowler to decide what belongs at which level.
- **Keep exploratory testing for humans.** Use the time you save to explore, question and break things. That is where the most interesting bugs are.

When automation moves left, QA stops being the gate at the end and becomes a partner from the start. That is a stronger position, and one that is much harder to replace.

## 5. Stay proactive: a simple habit plan

You do not need to become a machine learning engineer. You need a few habits.

**Every week**
- Pick one task you do repeatedly and try to do it with an assistant. Measure whether it was really faster, and whether the quality was the same.
- Read one article or doc page about a tool you use. Playwright's [release notes](https://playwright.dev/docs/release-notes) are a good one: the tool moves fast.

**Every month**
- Build something small: a script, a reusable prompt, a skill, a tiny MCP-based workflow for your team.
- Share what worked and what did not. A short demo to your colleagues makes you the person who helps the team move forward.

**Always**
- **Never paste confidential data** (customer data, secrets, private code) into a tool your company has not approved. Ask your security team what is allowed.
- **Verify, verify, verify.** Models are confident even when wrong. Your credibility depends on what you validate.
- **Keep your fundamentals strong.** Risk analysis, test design techniques, boundary values, equivalence partitioning, exploratory testing. Resources like the [ISTQB](https://www.istqb.org) syllabi and the [Ministry of Testing](https://www.ministryoftesting.com) community remain excellent. AI makes strong fundamentals *more* valuable, because you can recognize a weak test when you see one.

## Common mistakes to avoid

- **Trusting generated tests blindly.** Read them. Break the application on purpose and check that the test fails.
- **Automating everything.** Automation is a tool, not a goal. Some checks are better done by a human in five minutes.
- **Ignoring the tools out of fear or pride.** The people who learn them will set the standards, and everybody else will follow them.
- **Using AI only for code.** The biggest gains are often in thinking, communication and documentation.
- **Waiting for permission.** Try on a small scope, show a result, then propose to scale it.

## The job in one sentence

Test automation and QA are not disappearing, they are moving up. Less typing, more thinking. Less repetition, more judgement. Less "after the release", more "from the first conversation".

The tools will keep changing every few months. The curiosity, the skepticism and the care for the user will not. If you keep those, and you add a few good habits around AI, you will not just keep the pace. You will be the one people ask when they want to know whether something is really ready.

If you have a workflow that works for you, or a mistake that taught you something, I would love to hear it. We are all figuring this out together, and the QA community has always been at its best when we share.
