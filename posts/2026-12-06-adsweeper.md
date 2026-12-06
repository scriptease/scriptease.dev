---
title: "Adsweeper"
url: "https://scriptease.dev/posts/2026-12-06-adsweeper/"
author: "Scriptease"
created: "2026-12-06"
published: "2026-12-06T20:03:27+01:00"
description: "The first bug in my mum's anti-ad game was an ad blocker."
tags: ["ai", "claude", "game", "ads", "dark-pattern", "saga"]
---

# Adsweeper

_The [AI Parenting saga](https://scriptease.dev/sagas/#ai-parenting): [1. AI Parenting 101](https://scriptease.dev/posts/2026-07-18-ai-parenting-101/) · [2. Load-Bearing Constraints](https://scriptease.dev/posts/2026-07-21-load-bearing-constraints/) · [3. Childproofing an AI](https://scriptease.dev/posts/2026-07-22-childproofing-an-ai/) · [4. Or Else](https://scriptease.dev/posts/2026-09-22-or-else/) · [5. Unsupervised](https://scriptease.dev/posts/2026-11-07-unsupervised/) · 6. Adsweeper_

The first bug in my mum's anti-ad game was an ad blocker.

## The app that blasts ads

It started at dinner, with an app. Every time you open it, it plays an ad. Loud. And the little X to close it only shows up after a few seconds, so you sit there and wait.

From there the conversation escalated. Most normal websites are basically unusable unless you already know the tricks. We traded examples: cookie banners where you have to untick a row of checkboxes first, cookie banners where you scroll through a page of text to find the right button.

All of these have a name: dark patterns. Designs built to make you click what the site wants, not what you want.

## Every ad is a mine

So, still at the table, I took out my phone and dictated one sentence to my AI:

> I want to teach my mum how to ignore advertisements on a website and create a game like minesweeper but you have to click away ads everything as a webapp and in German

Minesweeper is the old Windows game where you clear a field without stepping on hidden mines. In mine, there's a made-up website covered in ads. You have to find the real way to close each one. Clicking the ad itself is the mine.

Nine minutes later it existed, a game that opens like any website. Eight rounds, one trick each. Among them: the tiny X, the fake "Close" button that is part of the ad, the cookie banner, the virus warning, the video you have to sit out, the "No thanks" link. A wrong click costs a life, opens a new ad, and explains why it was a trap. Three wrong clicks and the round is lost. At the end there's a printable cheat sheet with eight rules.

![Round one of Adsweeper: a made-up recipe site for an apple tray bake, covered by three yellow pop-up ads (two for a "Wonder Pan PRO", one for "Majorca from €199"), each with a small X in its corner. On the right: 3 ads left, three hearts for misclicks left, a timer, and a tip: "Every ad has a small X somewhere, usually at the top right. Click only there. Don't touch the ad itself."](https://scriptease.dev/posts/2026-12-06-adsweeper/assets/adsweeper/round-one-small-x.jpg)

Its German name is Werberäumer, a pun on *Minenräumer*, the German word for minesweeper, with *Werbung*, ads, as the mines.

## The X'es

I had my AI share it through Tailscale, which connects my devices as if they were all on the same home Wi-Fi. I opened it on my iPad and handed it across the table.

The hardest part started before round one: reading the instructions, figuring out what to do, how the game itself works. She kept trying to get us to help her. I didn't, on purpose.

The X in the corner, she blasted through. She already knew how to get rid of those. What slowed her down were the ads that pop up later, and the ones where you actually have to read: the tiny little grey text that is the real way out.

## Cookies and bugs

The first round where she was really stuck was the cookie banner. It showed its text, but not its buttons. No "Accept all", no "Only necessary". Nothing to click. I reported it from the table, and everyone waited for the bugfix.

On my AI's screen, both buttons were there. Its theory: on a short screen, the bottom of the fake website, where the buttons sit, slipped out of view. It fixed that, and the fix was real. It just wasn't my bug.

So I sent a screenshot. The whole banner was in view, except for the buttons. Next to the web address sat a little badge with a "3" on it. It belonged to my own content blocker, a filter that hides ads and cookie banners before I ever see them.

In the game's code, the buttons had hidden names with "cookie" in them. The blocker did what it was built to do and hid them, like the buttons of a real cookie banner. It couldn't tell a fake one from a real one.

Renaming everything with "cookie" or "ad" in it fixed it. The whole thing took far longer than I expected, with everyone at the table waiting.

The buttons were back. She was still stuck.

## "Sie hat bestanden"

After we'd cleaned up the table, she got my iPad back and played it to the end.

On the way back she asked if she could have her own version, on her iPad. That link only worked on my devices, so I put the game on my website. Then I drew her a guide: two pen strokes on a screenshot, showing her how to put it on her home screen, next to her other apps.

What I typed to my AI that evening:

> Ja klappt sie hat bestanden!

"Yes, it works, she passed!"

## More features, more moms

Part 1 had one cookie banner, and even with the bug fixed, it held her up. The ones we had talked about at dinner were worse. On the way home on public transport, I dictated Part 2 with everything else from the table: a cookie banner with two layers, ads dressed up as search results, the booking landmines, the prices too good to be true. Then I let it run overnight.

In Part 1 you close ads. Part 2 is one story: the search for a flight to Mallorca for €59. All ten rounds build on each other, from the first search to the payment screen, and along the way you have to decide which offers and links to trust.

The next day a colleague asked about a Spanish version, for her mum. My AI wrote English and Spanish, and a second AI, from another company, reviewed them. Its verdict: not fit as is, about eighty fixes. In one fake ad, the Spanish said *levadura*, yeast, where the German meant baking powder. It also wanted new names. I kept Adsweeper for English, even though it's already the name of a browser add-on. I kept *Buscanuncios* for Spanish, a play on *Buscaminas*, the Spanish Minesweeper, even though it reads as "look for ads".

## Building confidence

The morning after the dinner, I was on the phone with my mum while she played Part 2. I couldn't see her screen, and I didn't ask to. I didn't want to spoil anything. The figuring out is the most important part.

It was almost too realistic. She didn't like being put on the spot, seeing so plainly every place where she had trusted a website too much. But she saw that every lesson was a real one. The round in Part 1 where you have to sit out a video before you can skip it was the exact app we had started dinner with.

She wants to plan a holiday: a train ticket to Italy, to Verona or Venice. She hasn't started yet. She's building up the confidence. If I show her how, I haven't taught her to do it on her own. I'll help her get it done. I won't help her get started.

Every rule on those cheat sheets started with a real trap. In the game, a mine costs one life out of three. The side effect is confidence, in the minefield that is the internet.

The last line on the Part 2 cheat sheet:

This list is not complete.

## Hand it to your mum

It runs in the browser, on a phone, a tablet or a computer. Send her the link, and don't help.

- Deutsch: [agionline.de/werberaeumer](https://agionline.de/werberaeumer/)
- English: [agionline.de/adsweeper](https://agionline.de/adsweeper/)
- Español: [agionline.de/buscanuncios](https://agionline.de/buscanuncios/)

Part 2 is linked from the menu and from the cheat sheet at the end.
