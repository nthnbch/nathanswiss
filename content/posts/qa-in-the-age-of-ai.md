---
title: "QA and test automation in the age of AI"
date: 2026-12-07T10:00:00+01:00
description: "AI is everywhere and the QA and test automation jobs have already changed. A practical guide to keeping up: better acceptance criteria, better test documentation, faster Playwright, easier migrations, and automation during the sprint instead of after release."
draft: false
tldr: QA is not dying. It moved. Use AI to write better acceptance criteria, document and automate faster, learn on your own, and test earlier.
---

If you work in QA or test automation, you have probably felt it. A few years ago, writing a solid end-to-end suite was a skill that took months to build. Today, a developer can ask an assistant to generate a test file in thirty seconds. Job posts mention AI in every line, and colleagues share demos where a model "does the testing" by itself.

So, is the job going away? I don't think so. But I am sure of one thing: **the job has already changed**, and pretending otherwise is the real risk. This article is about what changed, why QA and test automation are still very much needed, and what you can do, starting this week, to keep the pace and even set it. It is written for testers, QA engineers, SDETs and test managers, wherever you are in the world. No hype, no fear, just practical habits.

## What actually changed

Producing code and text became cheap. Test scripts, test cases, bug reports, user stories: a model drafts all of them in seconds. The boring parts of our work, like boilerplate, repetitive documentation and regression clicking, are disappearing, and good riddance.

What became more valuable is verification. When anyone can produce a lot of output quickly, the scarce skill is knowing whether that output is *right*. Developers use AI too, so more code ships faster, often with less human review. More change means more risk, and more need for people who think about risk.

What did not change is that someone still has to understand the business, the user and the danger of a release, and decide what "good enough to ship" means. A model can help with that thinking, but it cannot own it. When a release goes wrong, nobody blames the autocomplete. They ask who was responsible for quality.

## Why QA is not in danger (but lazy QA is)

AI is very good at producing plausible things, and plausible is exactly where bugs live. A generated test can pass while asserting nothing useful. A generated test plan can cover the happy path three times and forget the edge case that costs money. A model has no idea that your payment provider times out every Monday morning, or that an "optional" field is required by a legal rule in one country.

QA brings what the tools do not: context, skepticism and judgement. Context is the business rules, the history and the past incidents. Skepticism is the habit of asking "and what if?" and "how would I know this is wrong?". Judgement is deciding what to test, what to skip, what to automate and what to explore by hand. On top of that comes communication, the ability to make a product owner, a developer and a support agent agree on what the behavior should be.

The people at risk are not the testers. They are the ones who only do what a tool can now do alone: click through the same script, copy steps into a spreadsheet, write brittle selectors by hand all day. If that sounds uncomfortable, the way out is clear, and it starts with using the tools before they are used instead of you.

## Use AI upstream: better acceptance criteria

The cheapest bug to fix is the one that never gets coded. Acceptance criteria are where QA can have the biggest impact, and where AI helps the most.

Start from the raw business need: a ticket, an email, a meeting note, a design link. Paste it into your assistant and ask it to do what a good QA does in a refinement meeting. Ask for the ambiguities and missing information, for the questions you should put to the product owner, and for acceptance criteria in Given/When/Then format ([Gherkin](https://cucumber.io/docs/gherkin/reference/) is a good shared language). Then ask for the negative cases, boundary values and edge cases that nobody wrote down.

Then challenge the result, because this is the part that is yours. The assistant will give you a decent first draft and it will also invent things. Remove what is wrong, confirm what is unclear with a human, and keep the final version honest.

You can use the same approach again once code exists. Give the assistant the pull request diff and the acceptance criteria, and ask which behavior in the code is not covered by any criterion, and which criterion the code does not seem to implement. It will not replace a conversation with the developer, but you will arrive with precise questions instead of "can you walk me through this?". And the more real context you give (domain vocabulary, existing rules, past bugs), the less generic the answer.

## Use AI to document tests properly

Almost every team has the same problem: test documentation is missing, outdated, or something nobody reads. AI makes it cheap enough that there is no excuse left.

Give a Playwright test to an assistant and ask for a plain-language summary of what it covers, what it does not and what data it needs, then store that next to the test in the repository. After an exploratory session, paste your raw notes and get back a clean charter with findings, risks and follow-up ideas. For bug reports, give it the logs and your steps and ask for a clear title, reproduction steps, expected versus actual behavior and a severity suggestion. You still decide the severity, but a developer who receives a clear report fixes it faster.

Keep these documents close to the code. Markdown files reviewed in pull requests age better than a wiki page nobody opens. My rule of thumb is simple: let the AI write the first version, and spend your own time on the second one.

## Automate better, not just more

Automation is where the change is the most visible, and where some people feel the most pressure. It is also where you can gain the most.

### Fill the gaps in your knowledge

Nobody knows every framework deeply. Maybe your team just moved to [Playwright](https://playwright.dev/docs/intro) and you only used Selenium or Cypress before. Maybe you never worked with network mocking, fixtures or parallel execution. An assistant is an excellent and patient tutor, as long as you use it to *learn* and not only to copy. Ask it to explain a concept, then to show a small example, then ask why it chose this locator and what the alternatives are. Ask it to review one of your existing tests for flaky patterns like hard waits, fragile selectors or shared state.

Then verify against the source, because models sometimes use outdated APIs. The official documentation is excellent. Start with the [best practices](https://playwright.dev/docs/best-practices) and the page on [locators](https://playwright.dev/docs/locators), which explains why role and text based locators beat long CSS chains. [Codegen](https://playwright.dev/docs/codegen) records an interaction and gives you a first test to clean up. The [Trace Viewer](https://playwright.dev/docs/trace-viewer) is the best way to understand why a test failed, with DOM snapshots and network calls for every step. And once you are ready, the guide to [running tests in CI](https://playwright.dev/docs/ci-intro) gets everything running on each push.

### Let the AI see your real application

This is where things became really interesting recently. With the [Model Context Protocol](https://modelcontextprotocol.io), an assistant can use tools, and the [Playwright MCP server](https://github.com/microsoft/playwright-mcp) lets a model drive a real browser: open your app, read the page structure, click, fill forms and observe what happens. The difference is huge. Instead of guessing the HTML, the assistant writes a test after having looked at the real page, finds the right locators and proposes something that actually runs. Playwright even ships [test agents](https://playwright.dev/docs/test-agents), a planner, a generator and a healer, that explore an app, write tests and repair broken ones. They are young, but they show the direction of travel.

Treat all of this as an assistant that works for you, not as an autopilot. You review every test and you check that the assertions mean something. A green test that checks nothing is worse than no test, because it gives false confidence.

### Speed up migrations with skills and MCP

Migrations are the work nobody enjoys and everybody postpones: Selenium to Playwright, Cypress to Playwright, an old page object model to a cleaner structure, JavaScript to TypeScript. AI is very well suited to this, because the work is repetitive, rule-based and verifiable. The old test and the new one must give the same result.

The method that works for me starts by writing the rules down once: how tests are named, how page objects are structured, which locator strategy to use, which helpers exist. Put them in a markdown file or a reusable skill (assistants like Claude Code support [skills](https://docs.claude.com/en/docs/claude-code/skills) for exactly this), so that every conversion follows your standards instead of a generic style. Then migrate one test by hand with the assistant and refine the rules until the result is something you would accept in a code review. Only then batch the rest. If the assistant can also run the test, read the failure and fix its own mistake through MCP tools, you finish in a few hours what used to take a sprint. And review everything, because a migration is the best moment to delete useless tests instead of porting them faithfully. The skill is no longer typing the conversion. It is defining the standards, checking the output and deciding what deserves to survive.

## Automate during the sprint, not after production

This one is not really about AI, but AI makes it finally realistic. In many teams, automation happens after the feature is delivered, sometimes after it is in production. The tests arrive late, cover what already works and never catch the bug they were supposed to prevent.

The shift is to move automation to the left. Be present in refinement, write or review the acceptance criteria with the team, and think about testability before the first line of code exists. While the feature is being built, use an assistant to draft the test skeleton from those criteria, so that when the feature lands in a test environment you only have to complete and run it. Make the automated check of the main flows part of the definition of done, not "next sprint", and run it on every pull request, because fast feedback beats a perfect nightly run nobody looks at. Martin Fowler's [practical test pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) is still the best guide to decide what belongs at which level.

The time you save goes back to exploratory testing, where the most interesting bugs are. When automation moves left, QA stops being the gate at the end and becomes a partner from the start. That position is stronger, and much harder to replace.

## Stay proactive

You do not need to become a machine learning engineer. You need a few habits. Pick one repetitive task each week and try it with an assistant, then measure honestly whether it was faster and whether the quality held. Read the [release notes](https://playwright.dev/docs/release-notes) of the tools you use, since they move fast. Once a month, build something small for your team, like a reusable prompt, a skill or a little MCP workflow, and show it to your colleagues. Being the person who shares what works is the best way to stay ahead.

Three precautions. Never paste confidential data, customer information or secrets into a tool your company has not approved, and ask your security team what is allowed. Verify everything, because models are confident even when wrong and your credibility depends on what you validate. And keep your fundamentals strong: risk analysis, boundary values, equivalence partitioning, exploratory testing. The [ISTQB](https://www.istqb.org) syllabi and the [Ministry of Testing](https://www.ministryoftesting.com) community remain excellent resources, and AI makes these fundamentals *more* valuable, because you need them to recognize a weak test when you see one.

## Mistakes to avoid

The most common one is trusting generated tests blindly. Read them, break the application on purpose, and check that the test really fails. The second is automating everything: automation is a tool, not a goal, and some checks are better done by a human in five minutes. The third is ignoring the tools out of fear or pride, because the people who learn them will set the standards and everybody else will follow. Finally, don't use AI only for code. Some of the biggest gains are in thinking, communication and documentation, and you don't need anybody's permission to try on a small scope and show a result.

## The job in one sentence

QA and test automation are not disappearing, they are moving up. Less typing, more thinking. Less repetition, more judgement. Less "after the release", more "from the first conversation".

The tools will keep changing every few months. The curiosity, the skepticism and the care for the user will not. If you keep those and add a few good habits around AI, you will not just keep the pace, you will be the one people ask when they want to know whether something is really ready.

If you have a workflow that works for you, or a mistake that taught you something, I would love to hear it. We are all figuring this out together, and the QA community has always been at its best when we share.
