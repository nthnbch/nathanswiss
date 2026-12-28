---
title: "Fraktur, Broken for Real"
date: 2026-12-28T20:00:00+01:00
description: "Why I made my own version of a blackletter typeface, where its name comes from, and why its letters are falling apart."
draft: false
tldr: DominiumFraktur is UnifrakturCook with letters that crumble at the bottom. It is free, open source, and it writes the titles of this site and of all my apps.
---

The big title at the top of this page is falling apart. That is on purpose.

It is set in **DominiumFraktur**, the typeface I now use for this site and for all my apps. It is not drawn from scratch: it starts from UnifrakturCook, the blackletter I had been using until now, and then it breaks it.

## Why break it

I wrote [an article about Fraktur](/posts/fraktur/) last year. The word comes from the German for "broken", because the strokes change direction abruptly instead of curving. But in a normal Fraktur, nothing is actually broken. The letters are solid.

So I took the name literally.

<p class="fraktur-word" style="font-size:3.5rem;line-height:1.3">fraktur</p>

The other reason is practical. UnifrakturCook is a beautiful typeface, but anyone can use it. My [design system](/posts/dominium-design-system/) has no color and a single decorative element, the title. That title had to be recognizable.

## Why the name

**Fraktur** is the style, and now also a description. **Dominium** is the name of my personal app and of the design system that grew out of it.

I could not have kept the original name anyway. UnifrakturCook is published under the SIL Open Font License, which lets you modify a font and share the result, but its name is reserved: a modified version has to be called something else. That seems fair to me.

## From one crack to rubble

Version 1.0 had a single clean crack in every letter. It worked, but it looked a bit like a cut made with scissors.

For version 2.0, I compared several ways of breaking a letter side by side. The one I chose is crumbling: the top of the letter stays intact, so it remains readable, and the bottom right corner breaks into small pieces that start to drift away.

Four others were too good to throw away, so they became a small library: **Impact**, **Slide**, **Realist** and **BisVertical**.

No crack is drawn by hand. A script breaks each letter, and the same letter always breaks in the same way. When I change the script, the titles and icons of my apps are updated from it.

## Use it

DominiumFraktur is free, under the same license as the original. The five fonts are in the [Dominium design system release](https://github.com/nthnbch/dominium_design-system/releases/tag/v2.2.0).

Use it big, and for a few words only. At small sizes, the rubble just looks like dust.

Thanks to j. 'mach' wust and Peter Wiegel, who made UnifrakturCook. I only broke it.
