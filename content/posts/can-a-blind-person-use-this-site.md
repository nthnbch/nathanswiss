---
title: "Can a Blind Person Use This Site?"
date: 2026-12-27T10:30:00+01:00
description: "I asked a simple question about my own website and the answer was: mostly, except on a phone. What an accessibility check found, what I fixed in the Fraktur theme, and what automated tools do not tell you."
draft: false
tldr: The content was readable, but the mobile menu was confusing with a keyboard or a screen reader. It is fixed in v1.6.0 of the Fraktur theme, and the site looks almost the same.
---

I test software for a living, and this site is about as simple as a website gets: black text, white background, a menu with four links. So I assumed it was accessible. Then I asked the question properly: can a blind person navigate all of it, on their own?

The answer was "mostly", which in QA means no.

## What was checked

I did this with an AI coding assistant, the same way I described in my article on [QA in the age of AI](/posts/qa-in-the-age-of-ai/). It ran [axe-core](https://github.com/dequelabs/axe-core), an open-source accessibility checker, on all 25 pages of the site, in light mode, dark mode and at phone size. Then it went through the blog page in a real browser using only the keyboard.

The basics were fine. The language was declared, links and buttons had names, and on a computer you could move through the page with the Tab key and see where you were.

## The menu that opened behind your back

The worst problem was on mobile, and the automated checker did not report it.

When you opened the menu, it covered the screen, and visually everything was perfect. But the focus stayed on the button, and the next element was not "Home". It was the first article, hidden behind the menu. With a keyboard or a screen reader, you opened a menu and landed somewhere else. You had to go backwards to find the links.

The button did not say whether the menu was open or closed either, the Escape key did nothing, and the button had no visible focus, because one line of CSS had removed it.

Now, opening the menu takes you to its first link. The page behind it cannot be reached until you close it, Escape closes it and brings you back to the button, and the button announces its state.

## The smaller fixes

- **A "Skip to content" link.** Press Tab once on any page and it appears. Without it, you go through the whole menu again on every page.
- **Real landmarks.** The header, menu and footer were plain `div` elements. They now use `header`, `nav` and `footer`, so a screen reader can jump straight to them. The current page is announced too.
- **Readable code blocks.** In dark mode, some of the code was black on almost black. In [one article](/posts/arc-to-zen-export/), the brackets in a command were simply invisible. That one was a bug for everybody.
- **Cleaner headings.** Two old articles had a messy heading structure, which matters when you navigate from title to title.

## The design did not move

Accessibility has a reputation for making things ugly, but here you would struggle to find the difference. Most pages look identical before and after. What changed on screen is the code colors, the headings of those two articles, and an outline when you use the keyboard.

The [Dominium design system](/posts/dominium-design-system/) did not need any change. Its greys were already chosen to have enough contrast. The code blocks were the one place that ignored them and used hard-coded colors instead, and that is exactly where the contrast failed.

The fixes are in [v1.6.0 of the Hugo Fraktur theme](https://github.com/nthnbch/hugo-fraktur-theme/releases/tag/v1.6.0), so anyone using the theme can have them too.

## What a green report does not prove

The checker now finds zero issues. I am happy about that, but I would not accept it as proof from anyone else, so I will not offer it as proof here. Before the fixes, the same tool had nothing to say about a mobile menu that sent people to the wrong place.

These changes have not been tested with a real screen reader yet, or by someone who uses one every day. That is the test that counts. If that is you and something on this site gets in your way, please tell me on [LinkedIn](https://www.linkedin.com/in/nathanbuache/). I will treat it as a bug, because it is one.

If you have a website, try this: put your mouse away, press Tab, and try to reach your own content. It takes two minutes, and you may be surprised.
