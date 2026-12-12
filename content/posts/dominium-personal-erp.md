---
title: "Dominium: Building My Own Personal ERP"
date: 2027-01-19T07:00:00+01:00
description: "Why I replaced a pile of SaaS subscriptions with Dominium, my own personal ERP: one place for my life admin, the time it saves me, and the deep pleasure of making it smarter week after week, without any AI model."
draft: false
tldr: Dominium replaces a dozen apps with one tool I own. It saves me time every day, and making it smarter with plain rules instead of an LLM is the most satisfying side project I have.
---

In December I wrote about the [Dominium design system](/posts/dominium-design-system/), the visual language shared by all my apps. I mentioned in passing that its first user is **Dominium** itself, my personal "ERP". A few people asked what that means. So here it is, without the technical details, because the interesting part is not the stack. It is the idea.

## A life spread across a dozen apps

If you are a bit organized, you probably know the situation. One app for tasks. Another for notes. A spreadsheet for the budget. A tracker for subscriptions, another for habits, a reading list somewhere, documents in a cloud drive, reminders in the phone, and a calendar that knows nothing about any of it.

Each of these tools is good at its job. Together, they are a mess. None of them talks to the others. Every one has its own login, its own subscription, its own idea of what a "project" or a "tag" is. And the real work, the connections between them, happens in my head. That bill belongs to that contract, which renews next month, which means I need to make a decision, which should be a task, on a specific day.

After a few years of practicing [GTD](/posts/gtd/), I realized I was not managing my life anymore. I was managing the tools that were supposed to manage it.

## The idea: one place I own

Companies solved this problem a long time ago. They do not run sales in one tool and accounting in another with nothing in between. They have an ERP, a single system where data lives once and every module can see it.

So I built one for myself. Dominium (Latin for "domain", the things that belong to you) brings together, in one place, what was spread over all those services: tasks, notes, money, recurring obligations, documents, the small administrative life of a household. One interface, one search, one way of doing things, and data that belongs to me.

I will not go into how it is built or where it runs. Partly because it does not matter much, and partly because a personal ERP is, by definition, personal.

## Where the time comes back

The obvious gain is fewer subscriptions. The real one is elsewhere: fewer switches.

Every time you jump from one app to another, you pay a small price. You find the right window, remember where you put the thing, copy a date, paste a link, come back. Five seconds here, thirty there. It feels like nothing, and it adds up to hours over a month, plus something worse than lost time: lost attention.

In Dominium, things that belong together are together. A document sits next to the task it triggered. An expense knows which contract it comes from. A note can point to the project it belongs to. When I open something, its context is already there.

The second gain is trust. Because everything is in one system, I can check it. Did I forget a renewal? Is something overdue? Which projects have not moved in a month? Those used to be anxious questions answered by searching through five apps. Now they are a view.

## The fun part: making it smarter, without an LLM

This is where it becomes addictive.

Once all your data lives in one place, you start to see patterns, and each pattern is an opportunity to teach the system something. A recurring payment shows up: it can create the matching entry by itself. A contract is about to renew: the reminder appears early enough to actually decide. A task has been postponed five times: it gets flagged, because at that point it is not a task anymore, it is a question I am avoiding.

None of this uses a language model. No AI, no prompts, no "assistant". Just rules, dates, relations and a bit of logic. And I find that deeply satisfying, for three reasons.

**It is predictable.** A rule does the same thing every time. I know why something happened, and I can explain it. As a QA person, that matters a lot to me: deterministic behavior can be tested, and what can be tested can be trusted.

**It is mine.** Every rule exists because I noticed a real friction in my real life. Nothing is generic. The system slowly takes the shape of how I actually work, not how a product team imagined their average user works.

**It compounds.** Each small improvement saves a few seconds or a small worry, forever. Add one every week or two, and after a few months the tool feels a step ahead of you. It reminds you before you forget. It prepares the boring part so you only do the part that needs a human decision.

There is a very specific pleasure in seeing a rule you wrote fire for the first time on its own, at the right moment. It is the same pleasure as a green test suite, but for your life.

## Is it for everyone?

No. Building your own ERP takes time, and it only pays off if you enjoy building as much as using. If you want something that works tomorrow, a good off-the-shelf tool is the better choice.

But if you have ever looked at your phone full of productivity apps and thought "this should be one thing", you are not wrong. It can be. And the smartest version of it might not need any AI at all, just someone who knows exactly how they want their life to run, and a bit of patience to teach it to a machine.
