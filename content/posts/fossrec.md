---
title: "Recordium: A New Little Project"
date: 2026-04-30T07:00:00+02:00
description: "A minimal, private Android audio recorder that minds its own business."
draft: false
aliases:
  - /posts/fossrec-torii/
---

*Update, December 2026: this app was called FossRec when the article was published. It is now Recordium.*

A new repo just landed on my GitHub. It records audio, and I built it because the existing options were either bloated, suspicious, or both.

## Recordium: An Audio Recorder That Minds Its Own Business

Every audio recorder on the Play Store seems to think it needs internet access, an account, and probably your firstborn's biometric data. I tried a dozen of them. They all had at least one fatal flaw: unnecessary permissions, silent uploads, mandatory accounts, or hidden telemetry. So I did what any reasonable person would do: I wrote my own.

**Recordium** is a minimal, private Android audio recorder. It does exactly one thing: record audio from the microphone and save it locally on the device.

That's it. No internet permission. No account. No cloud. No tracking. No "we value your privacy" banner hiding a 33-page data policy.

### Built With

- Kotlin
- Android native (no third-party SDKs)
- Gradle Kotlin DSL

Tested on Pixel 7 Pro only. If it works on your phone, congratulations. If it doesn't, well, it works on mine.

The source code is intentionally minimal. There's nothing clever going on under the hood, and that's the entire point. The most interesting thing about Recordium is everything it *doesn't* do.

Check it out: [github.com/nthnbch/Recordium](https://github.com/nthnbch/Recordium)

## Why Open Source?

The philosophy is simple: do one thing, do it well, don't be creepy about it. A privacy-focused audio recorder that helps you record things nobody else should hear.
