---
title: "I Ran a Full QA Campaign on Everyday Life. Nothing Passed."
date: 2027-05-18T07:00:00+02:00
description: "A tester's audit of the objects and systems we use every day: USB plugs, oven icons, shower mixers, the Swiss laundry room schedule, taxed trash bags and more. Severity, steps to reproduce, and verdicts. Nothing passed."
draft: false
tldr: I applied professional test methodology to everyday objects. USB plugs, ovens, shower mixers, laundry rooms and car park machines all failed. The only thing that passed is a pencil.
---

There is a curse that comes with working in QA for long enough. You stop being able to *use* things. You can only *test* them.

You press a button and immediately wonder what happens if you press it twice. You read a sign and spot the ambiguity. You look at a door and think "this needs a usability study." My friends no longer ask me if I liked a restaurant. They ask me how many defects I found.

So I stopped fighting it. I ran a proper test campaign on everyday life, with real methodology: test cases, severity, steps to reproduce and a final verdict. Here is the report.

## Scope and method

**In scope:** objects and systems an average person meets in a normal week in Switzerland.
**Out of scope:** people. I tried once. HR got involved.
**Test environment:** real life, production. There is no staging environment for real life, which is in itself a critical finding.

## Test case 1: The USB plug

**Steps to reproduce:**
1. Take a USB-A cable.
2. Try to plug it in.
3. It does not fit. Flip it.
4. It does not fit. Flip it again.
5. It fits.

**Expected:** a plug with two sides works on the first or the second try.
**Actual:** it works on the third try, against all laws of geometry.
**Severity:** Major. Reproducible 100% of the time, by everyone on the planet, for over twenty years.
**Status:** Marked "Fixed in USB-C". Classic. Instead of fixing the bug, they released a new product and told everyone to migrate. I have been on the receiving end of that answer in my career. I did not like it then either.

## Test case 2: The oven icons

The average modern oven has eleven modes. Each one is represented by an icon made of lines, dots and what is either a fan or a small sun. The manual explains them using the same icons, which is the documentation equivalent of a test case that says "Expected: works as expected."

**Steps to reproduce:**
1. Want to cook a pizza.
2. Look at the icons.
3. Pick one with confidence.
4. Bake the top of the pizza only. Or the bottom only. Or activate the grill and the fan at the same time, creating a small indoor desert.

**Severity:** Critical. Directly impacts dinner.
**Workaround:** Everyone in the world uses exactly one mode and has never touched the other ten. This is not a workaround. This is 91% dead features.

## Test case 3: The shower mixer in someone else's home

**Test data:** any shower that is not yours. Hotel, friend's apartment, gym.

**Steps to reproduce:**
1. Turn the handle.
2. Nothing happens.
3. Turn it the other way. Ice water.
4. Push it. Pull it. Lift it. Rotate it like a safe.
5. Water comes from a second shower head you had not seen, directly into your face, at the temperature of the sun.

**Expected:** a consistent interface for one of the oldest technologies in human history.
**Actual:** every shower is a puzzle game with no tutorial and real consequences.
**Severity:** Major. Also a potential safety issue.
**Note:** Shower UX has no industry standard. I checked. Well, I did not check. But I have been in enough showers to know.

## Test case 4: The Swiss laundry room schedule

For international readers: in many Swiss buildings, there is one shared laundry room, and each apartment gets a fixed time slot. Your slot might be Tuesday from 7:00 to 12:00. Forever. Until you move. Or die.

**Steps to reproduce:**
1. Need to do laundry on a Thursday.
2. Check the schedule on the door.
3. Thursday belongs to Mrs. X, since 1987.
4. Wait for Tuesday.

**Edge cases tested:**
- Leaving your clothes in the dryer five minutes after the end of your slot: triggers a handwritten note. The note is polite. The politeness is terrifying.
- Forgetting to clean the lint filter: a second note, with underlining.
- Using another tenant's slot "just this once": not tested. I want to keep living here.

**Severity:** None. This system is perfect. It has zero downtime, perfect resource allocation and a fully decentralized monitoring system powered by neighbors. Honestly, this is the most reliable distributed system I have ever audited, and it runs on paper.

**Verdict:** ✅ Passed. Do not touch it. Do not "digitize" it.

## Test case 5: The taxed trash bag

Many Swiss municipalities require official, taxed trash bags. A normal bag means a fine. The fine is real. Someone opens the bag to find out who you are. They will find out who you are.

**Steps to reproduce:**
1. Run out of official bags on a Sunday.
2. Discover that shops are closed on Sunday.
3. Live with your trash until Monday, like a medieval peasant guarding their treasure.

**Severity:** Minor, but with a high emotional impact.
**Root cause:** two Swiss features working perfectly on their own and failing together. This is a textbook integration bug. I would like to frame it.

## Test case 6: The car park payment machine

**Steps to reproduce:**
1. Arrive at the machine. It accepts coins, cards, and an app.
2. It does not accept your coins. It does not accept your card. The app requires an account, a password, an SMS code, and your soul.
3. Behind you, a queue forms. The queue has opinions.
4. Insert the same card a fourth time, slower, as if speed was the issue.
5. It works.

**Expected:** pay for parking.
**Actual:** an escape game with a time limit and an audience.
**Severity:** Critical.
**Note:** Inserting a card slower is not a real fix, yet everyone does it, and it seems to work. This is exactly how flaky tests are "fixed" in many companies. Add a wait. Ship it. Pray.

## Test case 7: "Reply all"

**Steps to reproduce:**
1. Someone sends an email to 400 colleagues.
2. Someone replies all: "Please remove me from this list."
3. Forty people reply all: "Me too."
4. Someone replies all: "STOP REPLYING ALL."

**Expected:** humanity learns.
**Actual:** humanity has been reproducing this bug since the invention of email, with a 100% success rate.
**Severity:** Blocker. Entire departments lose a morning.
**Status:** Won't fix. It is not a software bug. It is a feature of our species.

## Test case 8: The pencil

**Steps to reproduce:**
1. Pick up a pencil.
2. Write.

**Expected:** it writes.
**Actual:** it writes. On paper, on wood, upside down, in the cold, without battery, without update, without account, without cookies banner.
**Edge cases:** It breaks? Sharpen it. You made a mistake? It has an eraser. It even has a rollback feature built in.
**Severity:** None.
**Verdict:** ✅ Passed. Flawless since the sixteenth century. No release notes needed.

## Final report

| Test case | Verdict |
|---|---|
| USB plug | ❌ Failed (fixed in v2, they say) |
| Oven icons | ❌ Failed |
| Someone else's shower | ❌ Failed, with injuries |
| Swiss laundry room | ✅ Passed, do not touch |
| Taxed trash bag | ❌ Failed (integration) |
| Car park machine | ❌ Failed |
| Reply all | ❌ Won't fix |
| Pencil | ✅ Passed |

**Pass rate:** 25%. In a real project, this release would be blocked. In real life, it shipped a long time ago, and we all use it every day anyway.

## Conclusion

What did I learn from this campaign? Two things.

First, the systems that work best are rarely the most advanced. A pencil and a sheet of paper on a laundry room door beat most of the smart devices in my apartment. Simple, predictable, no updates. If that sounds familiar, it is because I keep saying the same thing about [software](/posts/dominium-personal-erp/).

Second, and more importantly, I am not cured. While writing this conclusion, I noticed that my keyboard has a key whose purpose I do not know. I have already opened a ticket.

If you have found bugs in your own daily life, feel free to report them. Please use [the template](/posts/bug-report-developers-love/). I will mark them "cannot reproduce" with great pleasure.
