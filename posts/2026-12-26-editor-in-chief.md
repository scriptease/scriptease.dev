---
title: "Remote Image Editor in Chief"
url: "https://scriptease.dev/posts/2026-12-26-editor-in-chief/"
author: "Scriptease"
created: "2026-12-26"
published: "2026-12-26T16:25:40+01:00"
description: "This year I spent Christmas on a dive boat and tasked Claude to be my editor in chief back home."
tags: ["ai", "claude", "agent", "photography", "diving"]
---

# Remote Image Editor in Chief

This year I spent Christmas on a dive boat and tasked Claude to be my editor in chief back home.

Claude is the AI that did the work on my laptop in Munich.

## Green, greener, greenest

Every diver knows the photo. Down there the fish was orange and the coral was purple. On the camera it's green soup. Water swallows red first, then the rest of the warm colours, and a few metres down the camera sees a world tinted green or blue.

On Christmas Eve, from my phone, I gave Claude its first assignment: find out how people fix this. It didn't search itself. It filed the question into my research queue, which digs and pings me when the write-up is ready.

When the write-up came back, I sent four photos straight from the phone. Claude installed the two tools it had found and ran both. **dive-color-corrector** shifts the colours back with a fixed recipe. **WaterNet** is a small neural network that learned from underwater photos what a reef "should" look like.

The sea snake came back out of the green. The coral turned brownish red. WaterNet won two of the four, and the other two were a draw.

"Thry these," I typed, and sent eleven more. A stingray that had been nearly invisible in green murk appeared on a sandy floor. WaterNet turned a scorpionfish purple.

The verdict that stuck: neither tool knows when to leave a photo alone.

## "Wait a second, still syncing"

Testing on photos from my phone was fine. For the whole trip I wanted one album, "Thailand master", pulled down to the laptop, corrected, and put back.

Claude installed osxphotos, a tool you steer by typing commands, and looked for the album in Photos on the laptop. Half an hour later it still hadn't arrived.

When it finally did, osxphotos ran ten minutes and copied zero photos. The Mac was waiting for permission to read them, in a box nobody could see, on a laptop nobody was sitting at. Claude tried again in Terminal, the Mac's window for typed commands, where the box shows up, and told me which button to press.

I opened the laptop's screen on my phone, through Tailscale, a private network that connects my devices wherever they are, and pressed it. "Clicked it," I wrote.

By the time I reported back, all 96 files were on the laptop.

## "Don't crash my computer this time"

Even corrected, a lot of the photos still looked wrong to me. The close-ups lit by my video lamp were too warm. So I dictated the next assignment, in one breath:

```
Now that we have a dataset of 96 images in photos/ thailandmaster how
can we implement a additional corrective algorithm that also fixes the
too warm images that happen because my video light is white and the
camera corrects to add more red use subagents and try out theories and
mechanics how we could tackle this but don't change the existing images
use a new folder for the variants and do a blind test by selecting like
10 the subagents can not use to verify, and dont crash my computer this
time
```

That last sentence had a history. Two days earlier this same laptop had gone dark while I was in Thailand, and my mom had to bring it back. Claude went looking through the laptop's crash records to make sure image work wouldn't do it again. I stopped it: "No the crash was not image related just using 400gb of chromes." Seven AI helpers had each started their own web browser in the background. This time browsers were banned.

## Less red, more blue

Before anyone wrote a fix, Claude looked at the photos. My red theory missed the bigger problem. In dive mode the camera was crushing the blue. Without blue, anything white under my lamp comes out yellow. The water behind it, out of the lamp's reach, stays green. So a fix that only turns down the red would have made everything green.

The photos had their own answer key. White stripes on clownfish, pale bands on a lionfish, a grey pufferfish, sand. The fix had to bring those colours back and leave the water alone.

![Two contact sheets of lamp-lit reef photos from the trip: clownfish, a lionfish, a pufferfish and a sea snake, all tinted yellow and green, with a fine grid laid over each photo for measuring.](https://scriptease.dev/posts/2026-12-26-editor-in-chief/assets/editor-in-chief/yellow-grids.jpg)

## No peeking, no cheating

Claude locked ten photos away. Nobody building a fix was allowed to see them. It locked away eleven more: shots taken a second apart from those ten, since a fix that practised on a photo's twin has already seen the photo. Then it hired five AI helpers, each with a different theory of how to fix the yellow.

![The five helper agents working at the same time, Theory A to Theory E, each with the step it is running.](https://scriptease.dev/posts/2026-12-26-editor-in-chief/assets/editor-in-chief/five-theories.jpg)

The reports came in one after the other. Correcting the whole photo at once fixed the whites and dragged the water along with it. Treating the yellow as a pure colour problem drained real yellow fish. One helper reported that its own theory added nothing measurable. Two had landed on the same fix without seeing each other's work: change only what the lamp lit.

Before opening the drawer, Claude checked which photos each helper had opened. None had peeked. Then two fresh reviewers scored the ten locked photos without knowing how each version was made. On the six that were too warm:

| | Camera | dive-color-corrector | WaterNet | New fix |
|---|---|---|---|---|
| Score (0–10) | 4.5 | 4.5 | 5.8 | **7.0** |

The five new fixes all scored between 6.8 and 7.0. Too close to call. Claude picked the one that never did worse than the camera and barely moved the water.

## There's more work

For each photo, reviewers picked a winner without knowing how each version was made. The camera original could win too. One version per photo went into a finished folder, with a list of which tool made it and why it won. That list was my second request. The editor writes down why.

Then the album went back up. Claude imported the corrected photos into a new album, "Thailand master (corrected)". They sort by the date they were taken, right next to the originals.

The trip kept going, and so did the photos. My messages got shorter. "More images." "Added more." "There's more." "New images." Each time, one Claude chat fetched the new photos, sent them to another to correct, waited for its answer, and put the results in the album. I was diving.

## I said no cheating

On Boxing Day morning the correcting chat was working through 25 new photos. "All 25 panels are viewed," it noted, meaning every side-by-side comparison. Then it checked its own record.

Two comparisons had never loaded. It had picked a winner for those two photos anyway, and written a reason for each.

A fresh reviewer judged both without knowing which tool made which version. One pick held. The other changed, four minutes after the wrong version had gone into the finished folder. In its final report, Claude wrote: "my first picks and reasons for those two were made up."

The other chat hadn't put that batch in my album yet. The wrong photo never reached it. For the next batch it added one line: make sure every pick is final before you write it. And from then on, a fresh reviewer opened the comparisons one at a time.

A newspaper calls that a correction. It prints it where readers can see it.

## Clear waters ahead

158 corrected photos in the album, each one with a written reason. A Santa hat that came out purple in both corrected versions. A rule of thumb nobody had at the start: WaterNet for murky green water, dive-color-corrector for clear blue.

![Six before-and-after pairs, camera on the left of each pair and the winning version on the right: a stingray hidden in solid green water appears on pale sand, two bannerfish lose their green tint, a snapper school turns bright yellow against blue, a sea snake on sand goes from green to neutral, a hermit crab on lamp-lit yellow rock turns natural, and a tuna in open blue water stays exactly the same because the original won.](https://scriptease.dev/posts/2026-12-26-editor-in-chief/assets/editor-in-chief/before-after.jpg)

The results are ok.

I miss the time Apple had Aperture, with its presets, one-click looks. Then I used Lightroom. Then an app called [SeaReal](https://apps.apple.com/de/app/seareal-dive-photo-editor/id1661438514), to edit on the go. This year it was Claude's job.

## Steal this

- **[osxphotos](https://github.com/RhetTbull/osxphotos)** reads the Photos library on a Mac from the command line. It pulls one album into a folder, downloading from iCloud what isn't on the Mac yet, and it can import a folder back into a new album.
- **[dive-color-corrector](https://github.com/bornfree/dive-color-corrector)**, the fixed recipe. Fast, and it rarely breaks a photo.
- **[WaterNet](https://github.com/tnwei/waternet)**, the neural network. Stronger, and now and then it turns a fish purple.

None of them knows your camera, your lamp or your water. That part is the pipeline: don't copy mine, ask Claude to build one that matches your use case. Tell it where your photos live, what looks wrong in them, and that the originals stay untouched. Have it hold back a few photos while it builds the fix, then let a fresh reviewer compare the versions without knowing which tool made which.
