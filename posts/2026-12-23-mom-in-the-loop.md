---
title: "Mom in the Loop"
url: "https://scriptease.dev/posts/2026-12-23-mom-in-the-loop/"
author: "Scriptease"
created: "2026-12-23"
published: "2026-12-23T16:19:13+01:00"
description: "From Thailand, I asked my laptop in Munich for sharks, whales and a turtle that has to come up for air. It took itself down instead. Twice. Both times my mom brought it back."
tags: ["ai", "claude", "agent", "mac", "saga"]
---

# Mom in the Loop

_The [Fish Slop saga](https://scriptease.dev/sagas/#fish-slop): [1. Hosting Fish Slop](https://scriptease.dev/posts/2026-07-31-hosting-fish-slop/) · [2. Mugging the mugger](https://scriptease.dev/posts/2026-08-09-mugging-the-mugger/) · [3. Overachiever](https://scriptease.dev/posts/2026-08-09-overachiever/) · [4. Friendly Competition](https://scriptease.dev/posts/2026-08-16-friendly-competition/) · [5. Lost in Compression](https://scriptease.dev/posts/2026-08-25-lost-in-compression/) · 6. Mom in the Loop_

From Thailand, I asked my laptop in Munich for sharks, whales and a turtle that has to come up for air.

It took itself down instead. Twice. Both times my mom brought it back.

## Updating my reef while waiting for my pickup to go diving

The reef is my pet project: a cartoon coral reef in a web page, fish drifting, a shark you can drag around. It has been a game and an excuse to argue about crabs.

I was in Thailand, six hours ahead of home, on my phone, waiting for my pickup to go diving. I dictated a wish list to Claude, the AI that writes code with me, running on my laptop back in the apartment: add sounds, realistic wildlife, different kinds of sharks and whales, a lionfish that's more dominant, defensive clownfish, schools swimming together, a turtle needing to breathe, an octopus that camouflages. Use helpers. Keep it cartoonish but realistic.

Claude took "use helpers" seriously. It split the reef into seven layers and handed each one to its own helper agent, a second Claude working in parallel on its own piece. Each helper wanted to see what it was building, so each one opened its own invisible web browser to look at the reef and take screenshots.

Seven browsers. Seven reefs. One laptop.

## And it's gone.

Then my laptop stopped answering. Not the reef: everything. My private network to it, the chat bot it uses to message me, the link Claude's own app keeps to it. All dark at once.

I opened Claude on my phone and typed what I knew: *it was just running claude agents and suddenly it is no longer online.*

We went through the list. Sleep? It would have told me: my laptop posts a little 💤 message before it naps, and none came. Battery? It had been running for five days straight. Could it be some kind of permission screen? Probably not, a popup only blocks the app that asked for it.

Then Claude asked whether I could reach anything else on that network.

*No, there was only the laptop running.*

## I am in Thailand and my laptop is at home

That changed the advice from "check the router" to "send someone with a key."

One last trick: Find My, Apple's lost-device locator. It showed my laptop sitting in my apartment, found "now." For a second that looked like good news. Then I asked it to play a sound, and it said it would play one *when connected*. The location came over Bluetooth from someone's passing iPhone. The laptop itself had no internet.

So it had crashed, or rebooted into the password screen. My Mac locks its disk when it restarts, and nothing of mine runs until someone types the password at the keyboard. The keyboard was in Munich.

Luckily my mom was coming by anyway, to water the lemon tree, the succulents and the tropical plants.

## Contingencies

Laptop first, plants second. I walked her through it on a video call, she brought it back, and went off with the watering can.

Claude picked up where it left off and found its work gone. It had kept everything in a temporary folder, and a restart empties that folder. The foundation and seventeen minutes of the helpers' work, wiped.

But the conversations survived. Every file the helpers wrote and every edit they made was still in their transcripts, in order. Claude replayed them like a tape.

Two minutes into the replay, the laptop went down again.

![A porcupine fish with huge round eyes peeking out from under a plate of coral, lit by a dive torch.](https://scriptease.dev/posts/2026-12-23-mom-in-the-loop/assets/mom-in-the-loop/puffer.jpg)

One of the pictures I sent my mom that day. The porcupine fish was as surprised as I was.

She was still there. Between the plants we were chatting and trading pictures, so I asked for two more favours. First, wake my other laptop, the one that had been sitting in the same apartment all along. Then bring the first one back again.

This time Claude stopped and read the crash report before touching anything. The whole Mac had frozen, and its watchdog, the part of macOS that checks the Mac is still responding, had restarted it. Then it found the reason, and wrote:

*Cause confirmed, and it's my fault.*

The reef had filled the laptop's working memory, the space a computer thinks in, six to seven times over. Asking for a turtle that needs air had made the laptop run out of it.

The fix was to stop handing out unlimited memory: one browser at a time, closed the moment it asks for too much. Claude finished the reef alone: orcas chasing the great white out, the clownfish mother charging anything near her anemone, including my cursor. The turtle runs low on air, swims up, takes a breath and dives again. The lionfish at first struck nine times and ate nothing. It kept going for fish too big to swallow.

## Spare keys for everything

The reef was saved. The problem wasn't.

My laptop had died and I'd had no way back in. *Only the laptop running* wasn't quite true. The other laptop was right there in the apartment. I had never put it on my private network, so from Thailand it didn't exist.

So I sat down with Claude to make the two laptops each other's spare key. The second one joined Tailscale, the private network that links my devices wherever I am. Claude restarted it and typed the disk password in over the network, the exact move my mom had just made by hand. Then it logged that laptop back in to Claude itself. That login had quietly expired, and every message I'd sent it from my phone that day had come back the same: *the agent could not complete this request*, zero words written. Signing in again didn't fix it. The agents take their login from the Keychain, the little safe where macOS keeps passwords, and the safe still held the old one. Claude put the new one in.

I typed "Hi" on my phone.

*Hi. Nothing in progress on my side. … What do you need?*

## Mom in the loop

People who build with AI talk about keeping a *human in the loop*: a person who checks the AI's work before it does something it can't undo. My loop this week was my mom with a watering can and a video call.

Next time, one laptop can type the password into the other. Nobody needs a key.

The sharks, the whales, the turtle that comes up for air: [here's the reef](https://scriptease.github.io/underwater-reef/3d.html). Click once for the sound.

You decide if it was worth mobilizing my mom.

![The finished 3D reef: a school of sardines under a rippling surface, a sea turtle, a reef shark and a whale shark in the blue, a lionfish, clownfish in their anemone and an orange octopus on the sand.](https://scriptease.dev/posts/2026-12-23-mom-in-the-loop/assets/mom-in-the-loop/reef.jpg)
