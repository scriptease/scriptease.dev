---
title: "Make No Mistakes"
url: "https://scriptease.dev/posts/2026-12-04-make-no-mistakes/"
author: "Scriptease"
created: "2026-12-04"
published: "2026-12-04T10:45:04+01:00"
description: "Every AI model I've run on my laptop could build something on the first try. Point at a mistake and some could fix it. None could fix one I couldn't point at. This morning one did."
tags: ["ai", "llm", "localai", "webgl", "saga"]
---

# Make No Mistakes

_The [Local AI saga](https://scriptease.dev/sagas/#local-ai): [1. Little Gemma vs Big Desk](https://scriptease.dev/posts/2026-07-05-little-gemma-vs-big-desk/) · [2. Three Different OCRs](https://scriptease.dev/posts/2026-07-29-three-different-ocrs/) · [3. Friendly Competition](https://scriptease.dev/posts/2026-08-16-friendly-competition/) · [4. 95% Done, 100% Blue Sky](https://scriptease.dev/posts/2026-08-17-95-done-100-blue-sky/) · [5. Lost in Compression](https://scriptease.dev/posts/2026-08-25-lost-in-compression/) · [6. Qwen Revisited](https://scriptease.dev/posts/2026-09-06-qwen-revisited/) · 7. Make No Mistakes · [8. Hmmm Hmmm](https://scriptease.dev/posts/2026-12-04-hmmm-hmmm/)_

Every AI model I've run on my laptop could build something on the first try. Point at a mistake and some could fix it. None could fix one I couldn't point at. This morning one did.

## Memory huggers

Qwen 4 is out. Qwen is the model family that has been the main character of this saga: it [won my aquarium contest](https://scriptease.dev/posts/2026-08-16-friendly-competition/), [designed a temple in August it could never show me](https://scriptease.dev/posts/2026-08-17-95-done-100-blue-sky/), and [built me a new one in September](https://scriptease.dev/posts/2026-09-06-qwen-revisited/).

This morning I sent my assistant to do the homework: find a shrunk-down copy of the new model that fits my laptop, upgrade the engine that runs it, download it, and run my usual tests.

The download was 33 gigabytes. The engine refused to load it.

It has a guard that checks free memory before loading a model, so a big model can't freeze the whole machine. The model needed 22 gigabytes of working memory. The guard allowed 13.

My assistant went looking for what was taking the rest. The worst one was a program I wasn't even using: Docker, a tool for building software, keeps a small computer running inside my laptop. It was sitting on 11 gigabytes and doing nothing. My assistant quit Docker. The guard raised its limit. Still three and a half gigabytes short. I closed apps until it fit.

Nine seconds later the model said hello.

## Twice as fast

Tokens per second is this hobby's speedometer. In September, Qwen 3.8 managed about 30. The last model I tested, Inkling, did 40 to 50.

Qwen 4 did 92 to 95.

It ran my three standard tests. A tic-tac-toe game: playable as written. An aquarium: one leftover line of code that sent 46 of its 50 fish swimming off the screen. Delete the line and the reef filled up. And the temple, the exam this saga keeps coming back to:

![A red torii gate in front of a two-tier pagoda with dark curved roofs and a gold spire, round pink cherry trees on both sides, petals in the air, a soft sun and mountains in the distance. Japanese caption at the bottom with "drag to look around".](https://scriptease.dev/posts/2026-12-04-make-no-mistakes/assets/make-no-mistakes/temple-oneshot.png)

*First try, under four minutes, no errors. You can drag to look around.*

So I made the exam harder.

## These are not voxels but triangles

Same sentence as always, plus three words: *in voxel style*. Voxel style means cute cubes, like the game Minecraft.

```
Build a single page HTML file with the Japanese temple in voxel style,
surrounded by cherry blossom trees, swinging in the wind as a 3-D scene
without using any libraries, and it must render even in Safari on the
iPad
```

And this time it had to draw them with WebGL, the browser's bare 3D system, no helpers.

It built this:

![A pagoda and cherry trees made entirely of sharp shards: black and red slivers stab out sideways from the tower, the trees are clouds of pink triangles on brown spikes.](https://scriptease.dev/posts/2026-12-04-make-no-mistakes/assets/make-no-mistakes/voxel-triangles.png)

*Version one. Everything is where it should be. Nothing is a cube.*

I sent a screenshot and one line: *something is off these are not voxels but triangles.*

It rewrote a big part of the drawing code and sent a new version. I opened it.

*Same issue.*

## Guessed wrong

Pointing at a mistake you can see had worked before: [in September](https://scriptease.dev/posts/2026-09-06-qwen-revisited/), Qwen 3.8 moved its floating treetops down onto their trunks when I told it to.

This one you couldn't point at. The shards were a symptom. The model had just guessed at a cause and missed.

I sent a second screenshot, again without a diagnosis. The third version came back.

![A pagoda made of blocks: four dark stacked roofs with a gold spire, a red torii gate in front, a sand path, and blocky pink cherry trees made of cubes on both sides, petals as small pink squares on the grass.](https://scriptease.dev/posts/2026-12-04-make-no-mistakes/assets/make-no-mistakes/voxel-fixed.png)

*Version three. Cubes.*

My reply was four words: *i am sooo impressed.*

Afterwards I had my assistant compare the versions to find what had actually changed. Every cube face sat in a table as one row of numbers: first three that say which way the face points, then twelve for its four corners. The code that read the corners started two numbers too early. Like reading an address starting two words early: the house number ends up in the street name. So every cube face came out as a sliver.

The second version had rewritten everything around that line and kept the line. The third went back to how the table was laid out, read the corners one by one, and added a check of its own.

The whole conversation took 46,848 tokens.

## Someone else's mistakes

One fix could be luck. So my assistant dug out the three broken files from earlier chapters that no local model had ever repaired, and handed them to Qwen 4 as if it had written them itself. Each round it got only what I would give it: a screenshot, the error message if there was one, and one sentence about what looked wrong. Three rounds per file, at most.

A tic-tac-toe game by Qwen 3.8 where the X's and O's never showed up and every win crashed. Qwen 3.8 had made nine edits to it back then and fixed neither bug; in the end another AI fixed them. Qwen 4 fixed both in the first round.

Inkling's 3D temple, the one that needed five fixes from me. The first round stopped the crash. Then the scene came up upside down, ground in the sky, no temple. No error message this time, only the picture and *looks upside down*. Qwen 4 found the camera code with its rows and columns swapped.

And the [blue-sky temple](https://scriptease.dev/posts/2026-08-17-95-done-100-blue-sky/). The one from August that never drew a single pixel in five rounds, and that Gemini, a far bigger model in the cloud, needed six more tries to rescue. Round one fixed the syntax error that had kept it blue. Round two fixed the next error, which turned it black. Round three, the walls came back as slivers, and Qwen 4 found a loop that built six corners for every face and then only wrote four. The same family of bug as its own voxels that morning.

![A two-tier red temple with dark roofs and a gold tip on a stone platform, a red torii gate on the left, cherry trees with blurry pink treetops, petals everywhere, a bright sun. Title at the top: Sakura Temple, drag to look around, pinch to zoom.](https://scriptease.dev/posts/2026-12-04-make-no-mistakes/assets/make-no-mistakes/august-temple-repaired.png)

*Qwen 3.8's temple file from August, rendering for the first time. Repaired by its successor.*

Three files, seven rounds, no hand edits.

The repairs also came back faster than the originals. The first temple had come out at 92 to 95 tokens a second. The repair rounds hit 166. My assistant spotted why. The engine has a trick: the model guesses several words ahead and checks them all in one go, the way you finish a friend's sentence. A repair is mostly the old file copied back with a few lines changed, so the guesses are almost always right.

Make no mistakes, and it's even faster.

## Twice as clever

My favorite line about programming: debugging is twice as hard as writing the code, so you need to be twice as clever to fix it as you were to write it. Brian Kernighan said it about people. It holds for AIs.

There's a meme where people end every prompt with *make no mistakes*, as if the model had been planning to. I forgot to add it this morning.

It didn't matter. Writing something once is the easy part. Fixing is where mistakes compound: every repair stacks on the last, and one bad guess makes the next one worse. That's how the blue-sky temple ended in August.

Qwen 4 made mistakes all morning: a leftover line in the aquarium, shards instead of cubes, a wrong first guess.

The temple from August has walls now.
