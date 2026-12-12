---
title: "How to Write a Bug Report Developers Actually Want to Read"
date: 2027-03-16T07:00:00+01:00
description: "A practical guide to writing bug reports that get fixed: a clear title, minimal steps, expected versus actual, the right evidence, honest severity, and a template you can copy. For testers, developers, product owners and anyone who reports bugs."
draft: false
tldr: A good bug report is a short story with one ending. Clear title, minimal steps, expected vs actual, evidence, environment, honest severity. Write it for a tired developer at 5 pm, and it gets fixed.
---

Every team has two kinds of bug reports. The ones that get fixed the same day, and the ones that sit in the backlog for months with a comment saying "cannot reproduce". Most of the time, the difference has nothing to do with the bug itself. It has to do with how it was written.

After years in QA, I am convinced that writing a good bug report is one of the most underrated skills in software. It saves hours of back and forth, it builds trust between testers and developers, and it is the most visible output of a tester's work. The good news: it is a skill you can learn in an afternoon. Here is how.

## Write for a tired developer at 5 pm

Before anything else, picture your reader. A developer who is in the middle of something else, has twenty other tickets, and will give yours about thirty seconds before deciding if it is clear or not.

Every rule below comes from that picture. If your report can be understood in thirty seconds and reproduced in two minutes, it will be fixed. If it requires a meeting to understand, it will wait.

## 1. The title is half the report

Most people read only the title. In a backlog, in a notification, in a sprint review, the title is often the only thing anyone sees. So make it do the work.

A good title answers three questions: **what** is broken, **where**, and **under which condition**.

- Bad: "Checkout bug"
- Bad: "It doesn't work!!!"
- Good: "Checkout: 'Pay' button stays disabled after editing the delivery address"
- Good: "iOS app crashes when opening a notification while offline"

Keep the feeling out of the title. "Urgent", "critical" and exclamation marks belong in the severity field, if anywhere.

## 2. Steps to reproduce: minimal and numbered

The steps are the heart of the report. Two rules make all the difference.

**Make them minimal.** Remove every step that is not needed to trigger the bug. If you found the issue after twenty minutes of exploration, take five more minutes to find the shortest path. That shortened path is often where the root cause becomes obvious, sometimes even to you.

**Make them exact.** Not "add some products", but "add 2 units of any product". Not "log in", but "log in with a user that has no saved address". Ambiguity in the steps is the number one cause of "cannot reproduce".

```
1. Log in as a customer without a saved address
2. Add any product to the cart
3. Go to checkout and enter a delivery address
4. Click "Edit" on the address, change the postcode, click "Save"
```

Also say how often it happens. "Every time", "3 times out of 10", "only once so far". An intermittent bug is still a bug, but the developer needs to know what to expect.

## 3. Expected versus actual

This is where many reports stay vague, and it is the most important part. Write two short sentences, separately.

- **Expected:** the "Pay" button becomes active again after saving the new address.
- **Actual:** the button stays disabled. Reloading the page fixes it.

Separating the two forces you to state what *should* happen, which sometimes reveals that the behavior was never specified. That is a finding too, and a valuable one: it is a question for the product owner, not a bug for the developer.

## 4. Evidence: show, don't describe

A screenshot is worth a paragraph. A short screen recording is worth a page. For anything involving movement, timing or a sequence of clicks, record it. Most operating systems do it natively, and it takes ten seconds.

Then add what only a technical eye would look for:

- the **console errors** in the browser,
- the **network request** that failed, with its status code,
- the relevant **log lines**, with a timestamp,
- an **ID** the developer can search for: order number, user ID, request ID.

Paste error messages as text, not only as an image. Text can be searched, copied and compared.

## 5. Environment: the boring part that saves the day

So many "cannot reproduce" stories end with "oh, it only happens on Safari" or "it was on the staging server with the old data". List the context:

- application version or build number,
- environment (production, staging, test),
- device, operating system, browser and their versions,
- language, account type, feature flags, anything unusual about the data.

It feels boring. It is also exactly the information that is impossible to guess afterwards.

## 6. Severity and priority, honestly

Severity is about impact: how bad is it for the user or the business? Priority is about order: how soon should it be fixed? They are not the same thing. A typo on the homepage is low severity and can be high priority. A crash in an admin screen used once a year can be high severity and low priority.

Be honest with both. If everything is "critical", nothing is. Your credibility as a reporter is built over many tickets, and it is spent quickly. A tester whose "critical" always means critical gets listened to the moment it matters.

## 7. One bug per report

If you found three problems on the same screen, write three reports, and link them if they seem related. A ticket that mixes several bugs can never be properly closed: one part gets fixed, the rest gets forgotten, and the ticket becomes a discussion thread.

## 8. Facts, not blame

"The developer forgot to handle the empty case" is a guess, and an unpleasant one. "When the list is empty, the page shows an error" is a fact. Describe what you observed, not who you think is responsible.

The tone of a bug report sets the tone of the relationship between testers and developers. A neutral, precise report says: I am on your side, here is everything you need. That is how QA becomes a partner instead of a gatekeeper.

## A template you can copy

Here is the structure I use. Paste it into your bug tracker as the default description and adapt it to your team.

```
Title: [Area] What is broken, where, under which condition

Steps to reproduce:
1.
2.
3.

Frequency: every time / X out of Y / once

Expected:
Actual:

Evidence: screenshot / recording / console / logs / IDs

Environment:
- Version / build:
- Environment:
- Device, OS, browser:
- Account / data / flags:

Severity:        Priority:
Notes: workaround, first seen, related tickets
```

## What about AI?

In my article on [QA in the age of AI](/posts/qa-in-the-age-of-ai/), I explained how an assistant can help draft test cases and documentation. Bug reports are no exception. You can paste your raw notes and ask for a structured report following the template above, or ask what information is missing.

But the observation itself, the minimal steps and the honest severity are still yours. An assistant can make a vague report look professional. It cannot make it true. Check every line before you submit it.

## The real goal

A bug report is not a complaint and not a formality. It is a short story with one ending: the bug gets fixed. Everything you write should help reach that ending faster.

Write it for the tired developer at 5 pm. Make it short, exact and kind. You will be surprised how quickly "cannot reproduce" disappears from your backlog.
