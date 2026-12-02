---
title: "Feedback Loop"
url: "https://scriptease.dev/posts/2026-12-02-feedback-loop/"
author: "Scriptease"
created: "2026-12-02"
published: "2026-12-02T08:06:39+01:00"
description: "A screenshot landed in our team chat: an iPad that couldn't sync, and an error that just said \\\"Error 0\\\". We spent the next six hours cutting through bugs that were real but weren't it. When the one report with the full data finally arrived, it took us twenty minutes."
tags: ["debugging", "ios", "production", "ai", "saga"]
---

# Feedback Loop

_The [First Responder saga](https://scriptease.dev/sagas/#first-responder): [1. Report to Production in Nine Minutes](https://scriptease.dev/posts/2026-11-18-report-to-production-in-nine-minutes/) · [2. A Zero Day a Day](https://scriptease.dev/posts/2026-11-19-a-zero-day-a-day/) · 3. Feedback Loop_

A screenshot landed in our team chat: an iPad that couldn't sync, and an error that just said "Error 0". We spent the next six hours cutting through bugs that were real but weren't it. When the one report with the full data finally arrived, it took us twenty minutes.

## Sunday 23:30 · Exposure

A new release of our server went out. Among other things, it started believing a field our server had always ignored: whether someone is marked inactive. The list of who works at the customer comes from their own staff system, and on their side some people were wrongly marked inactive. From now on, inactive meant no access to anything.

Nothing happened.

## Monday 19:21 · 41 cases

The release had a bug with territories, the sales areas each rep covers, and an emergency fix had gone out earlier that day. That evening the next delivery from the customer's staff system came in. Within seconds, 41 people lost their territories and their customers.

Nobody noticed. Tuesday was the release author's day off. The other colleague on it works half days.

## Tuesday 10:32 · Patient zero

The iPad belongs to a field rep at one of our customers. Our app is what they work with all day: their customers, orders and marketing requests. Every morning it syncs with our server and rebuilds a small database on the iPad, half a million records.

That morning it stopped partway, with a red message: Error 0. The next sync started over from the first record, and stopped at the same place. And the next.

I sent the screenshot to my AI and asked: "can it be a simple thing like disk full or something".

It could be, it said, but this message would never tell us. The zero wasn't an error code. The code that talks to the database sorts its errors into a short list of kinds, and zero was the position of the first kind in that list. The database's real message, the one that says what went wrong, got thrown away on the way to the screen. A doctor's note that only says "diagnosis number one".

So the first fix of the day was an error message that talks. Minutes later it was up for review. It would only help from the next app version on. Today's iPads would keep saying zero.

## Tuesday 12:07 · Feedback required

The app has a button for this: send feedback. It takes a screenshot and the log, and if you tick a box, a packed copy of the app's data. With that copy we can open their database on our desk and see exactly what they see.

Reports started rolling in, four by now. Two had the same error as the screenshot, at the same spot in the same half million records. A full disk stops every iPad at a different point, depending on how full it is. Three iPads stopping in the same place pointed at the data.

The other two reports were something else entirely: an older bug we had already fixed, still stuck on those iPads from before the update.

And the data we needed wasn't there. Two people had ticked the box. No copy arrived from either.

So we went after the feedback instead of the bug. A full disk could stop the packing, so we read the code for that and didn't find it happening. What we found was the screenshot editor. The form lets you draw on your screenshot. Opening the editor covers the form, the form thinks it's closing, and it tidies up after itself: it deletes the packed copy. The tick stays, the copy still shows as attached, Send still works. Nothing arrives. My AI tried it on a simulated iPad: a finished copy, deleted the moment the editor opened.

That explained one missing copy. The other one was on its way up, and kept failing halfway through.

## Tuesday 12:51 · Contact tracing

Then we found the link. Two of the three people with the error were among the 41 switched off the evening before.

A colleague had a theory. The app keeps a search index, like a patient's file: every order gets an entry added, and when the order is deleted, its entry is taken out. His guess was that the app takes some entries out twice, and once a file is empty, taking one out again fails. My AI rebuilt that in a small test, and it failed with exactly our error. People who lose access lose everything at once. It fit.

It also came with a way out. The app has a hidden reset that throws the search index away and builds a new one. Switch the 41 back on, ask the stuck reps to reset, done. By the afternoon most of the 41 were back.

## Tuesday 13:39 · A race against time

Meanwhile, the stuck upload. The copy goes up in small pieces. The app hands all of them over at once, and the iPad's network sends them one after another. The first twenty got through. Then the server started rejecting the others.

Every request to our servers passes a gate first, Traefik. Nobody had set a time limit on it, so it used its own default: one minute. A piece still waiting in line after a minute gets hung up on. With a long line of pieces on a slow connection, the last ones never make it. It wasn't new either: for a month, more pieces had failed than arrived.

I asked in our infrastructure channel whether we could raise it, with a ready-made change set to ten minutes.

The one-minute default is there for a reason. It protects against an attack where someone opens thousands of connections and trickles in a byte at a time, until there's no room left for anyone else. And the gate only had one rule, all or nothing, for every server behind it. So instead of fixing the upload, we discussed it. The upload will get a narrower rule when the dust settles.

To show that the gate was the problem, we needed the data. The data was stuck at the gate.

## Tuesday 16:13 · Lupus?

Then a fourth rep sent feedback. Same error, same spot. "No update possible. The marketing requests are gone." This time the box was ticked, and the copy started going up.

He wasn't on the list of 41. He had never been switched off, and nothing had been deleted in his territories. He had only been moved to two other territories, a change that had nothing to do with the 41.

When I saw that he wasn't on the list, I knew the bug was something else. Without him, we would have switched everyone back on, asked for resets, and called it a day.

In the TV series House, the doctors suspect lupus in almost every episode, and it's almost never lupus. Our lupus was the deletes.

His copy died at the gate like the ones before. Now we really, really needed his feedback in full. That one opened the gate. Three hours after I asked, the limit finally went up.

## Tuesday 16:58 · Double dose deletes

We asked him for a second report, box ticked, and his iPad retried the first one on its own. This time both arrived, complete: his whole database, one and a half gigabytes unpacked.

Minutes later we had it.

It was lupus.

The file keeps a count of its entries on the cover. Every "take this entry out" lowers the count, without checking whether the entry was still in the file. Our app had been taking out entries for things that were already deleted, again and again, for weeks. Each time the count dropped for nothing. On his iPad, the cover of the file for marketing requests lied. It said 35 entries. The folder itself was bursting, pages over pages of them.

It wasn't that everything got deleted. It deleted more than it had.

The move to new territories made our server resend his whole history, and with it a wave of deletions. The 36th delete would have taken the count below zero, and the database refused. Finally we saw the real error behind Error 0 in action, the one the morning's fix now puts on screen. Every sync started over and failed at the same delete.

Twenty minutes after his report arrived, the real bug was in the chat.

## Tuesday 17:56 · It would have gotten away with it

Two fixes went into the version our reps run: the search index, and the error message that talks. I put it into App Store review myself. The feedback form fix isn't in it; it comes with the next version.

Two weeks earlier, our problems had come [one a day](https://scriptease.dev/posts/2026-11-19-a-zero-day-a-day/). This time they came stacked: a silent error, a feedback form that ate its homework, an old bug, 41 people switched off, a one-minute gate. And under all of them, a counter that had been drifting for weeks.

Deploying right before a day off started the trouble. One release brought in a bug we could easily fix, and we ended up finding a bug we never knew we had.
