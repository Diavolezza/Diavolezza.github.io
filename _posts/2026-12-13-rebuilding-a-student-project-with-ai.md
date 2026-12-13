---
layout: post
title: "Rebuilding an old student project with AI"
description: "CreepSmash, a tower defense game from a 2008 student project, rebuilt as an iOS app with Claude: what the AI did well, where I had to step in and where the limits are."
lang: en
categories: [en]
tags: [ai, swift, ios, gamedev]
translation: /blog/2026/studierendenprojekt-mit-ki-neu-gebaut/
published: false
---

## Background

In this project, the AI wrote all of the code. My part was decisions, game feel and tests with real people. Where things went wrong, it was mostly in places you only see on real devices, with real players and when dealing with Apple. The code itself was rarely the problem.

In the summer semester of 2008, ten students in my course *Informatikprojekt 2* (a software project course) at HFT Stuttgart built a multiplayer tower defense game: CreepSmash. It had a Java client and its own server. The two exchanged text messages over TCP. Players started the client with Java Web Start. If you send creeps to your opponent, your income goes up. If you let too many through, you are out.

It was the most successful game in 20 years of this course. I think it is still a lot of fun to play today.

In autumn 2026, I rebuilt the game with Claude as an app for iPhone, iPad and Mac, in Swift and without a server of its own. The table shows the main steps.

| Date | Milestone |
| --- | --- |
| October 5, 2026 | First commit with the game core and its tests, a computer opponent, 6 maps, sounds and a logo. In the afternoon, two devices played each other on the local network |
| October 13, 2026 | 3 to 4 players on the local network, with handover when the host leaves |
| October 22, 2026 | Version 1.0 submitted to Apple |
| Early November 2026 | 1.0 in the App Store, then leaderboards and achievements in Game Center |
| December 2, 2026 | Version 1.1: online play through Game Center, 2 to 4 players |

The project has about 70 commits, about 16,500 lines of Swift, 129 automated tests and 2,700 lines of Python for graphics, sounds, maps and the App Store setup. All 49 commits in the [public repository](https://github.com/Diavolezza/CreepSmashIOS) list Claude as co-author.

I did not write a single line of code and read very little of it. The commits are spread over 26 days in a little more than nine weeks. I spent much less time than that. Often the work ran on the side: Claude built and tested while I worked on other things.

## What Claude did well

### Rebuilt, not translated

Claude did not convert the Java code to Swift line by line. It extracted the rules and values from the original and wrote them down in a specification: what the new version keeps and where it changes things on purpose. One example is 500 instead of 200 credits at the start, because the opening was too slow.

The architecture is different from 2008. Instead of a central server, a deterministic game core without any user interface runs on every device. The devices only exchange inputs and compute in lockstep. Checksums are used to detect when devices get out of sync. This decision paid off three times: for network play, for saved games (only the setup and the inputs are saved, and resuming replays them) and for the tests.

The idea came from Claude, not from me.

### Speed at the start

The first commit already contained a playable core with tests, a computer opponent, six maps, sounds and a logo. A few hours later, two devices played each other on the local network. One week later, three and four players could play together. If the host disappears in the middle of a game, another player takes over.

### Everything around the code

The original is licensed under GPLv3. This license is generally considered incompatible with the App Store. So nothing from the original was to go into the app. Claude wrote Python scripts that generate all graphics, sound effects, the music, the maps and the app icon. Everything can be rebuilt from source and is under the MIT license.

There were other things I had not expected:

- Claude traced the history from the original through a version from 2011 to its successor CreepTD. It explicitly did not decompile CreepTD's launcher, because its license forbids that.
- A script starts two to four simulators that play each other, also with a host who leaves after 25 seconds. The store screenshots in German and English are made by a script as well.
- Claude created the 9 leaderboards and 39 achievements in Game Center through the App Store Connect API, in two languages and with images. I did not do this by hand.
- In test builds, the app writes a network log. Claude analyzed it for round-trip times, waiting times and data volume per round. In all online rounds since mid-November, no device waited more than 0.2 seconds for packets.

What surprised me most was how fast the game came together, graphics included, and how fast it became stable. Most of my time went into the look of the game. I refined it a lot, but only through Claude. I also followed up on ideas.

## Where I had to step in

### Game feel

The first computer opponents mostly sent masses of small creeps. That was within the rules, but boring. After my feedback, they now save up for strong waves that match the opponent's defense. On "Hard", they target the player with the weakest defense.

The same goes for the pace. In the original, income came every 15 seconds. With 15, 10 and 8 seconds, a game between equally strong players takes about 19, 13 and 11 minutes. Claude could simulate that. Whether 8 seconds feels good, I had to find out by playing.

Many rules for network play also came from such trade-offs. If the host is gone, another player takes over instead of ending the round for everyone. A player who pauses for more than two minutes is out.

### Expert judgment

After each game, the app rates each player's defense in Green IT terms. An early metric was "cost per 1,000 defense". Claude had implemented it correctly, but it was useless. It depended on how hard the opponent attacked. Players who were overrun looked especially thrifty. You can only compare efficiency at the same service level. I had to see this and explain it before we found a better metric.

### Robustness as a rule

In a test version, the app crashed on the leaderboard page. Game Center returned entries without a date, although the date is not declared as optional in the Swift interface. After that, I set a fixed rule: Postel's law. Everything that comes from outside (other devices, Game Center, saved files) is checked and never used unchecked.

I did not have to explain the rule at length. Postel's law is a semantic anchor: an established term behind which the language model knows a whole concept. Instead of describing the behavior I want in detail, I only name the anchor. The AI knows the rest. The LLM Coding Community keeps a collection of such anchors, Postel's law included, at [Semantic Anchors](https://llm-coding.github.io/Semantic-Anchors/).

Since then, Claude has applied the rule throughout. Names from other devices are shortened. If a message is too large, the connection is closed. Implausible game settings are rejected. The AI follows a rule reliably once it has been stated. But the rule itself came from me.

### Real devices, real people

You cannot test Game Center in the simulator. You need real devices with two different accounts, which means a second person. The first attempts showed bugs that no automated test had found:

- A round never became ready because Game Center was still waiting for a player.
- A game stood still at tick 1 for 84 seconds.
- On the invited player's device, the game was running, but the multiplayer page stayed on top of it. It had opened while the Game Center screen was still closing.

You can only see the third bug on the second device. Claude fixed it quickly from my description and the log, but a person had to find it. In a later test with an acquaintance 600 km away, all five rounds connected: by invitation, with random opponents, by code and as a rematch.

### Apple

Two lessons came from dealing with Apple itself. In version 1.0.4, the Game Center items were not part of the submission. The app went live and reported "Game Center not available". Since then, we check the draft before every submission. Claude also described steps in Apple's Games app from memory. They were wrong. Now Claude first takes a screenshot from the device and then guides me step by step.

### Decisions nobody can make for me

Whether to replace all original assets, whether the name is free to use as a trademark, whether I publish in the App Store as a private person or as a company and when a version comes out: Claude did the research and suggested options. I made the decisions.

### A detour

I wanted the app to use as little energy as possible. After one of the changes for this, the game stuttered now and then and was no longer nice to play. I wish we had given up on this path sooner. In a game, game feel matters most.

## Limits

The limits were almost never in the programming. They were where experience, access to the real world or responsibility was needed.

1. Claude knows Apple's interfaces only from the documentation. What is not documented, it finds only by trying things on the device. One example: in Game Center leaderboard entries, an internal object handles all property requests. That is why the usual check whether a property exists returns "no". We only found this with a developer build on my iPhone.
2. Claude has no feeling for the game. Simulations give you game lengths and win rates. Whether a game is fun, you cannot see from them.
3. Claude has no access to the world. A second Game Center account, real connections over the internet and Apple's review were up to me. The AI is very good at analyzing logs, but someone has to play.
4. License, trademark, privacy and the presence in the App Store are questions of responsibility. The AI can help with them, but a person has to decide.

My role changed because of this. I did not program. I made decisions, tested and set rules. This is closer to being a product owner with a very fast, very hard-working team than to programming as I know it.

For teaching, this leads to a clear conclusion. In 2008, ten students worked on CreepSmash for a whole semester. Today nobody needs to write code anymore. The same is true for graphics and sound. What students need to learn is to specify clearly and to check the results carefully, one part at a time.

I think I would do it this way again. Working in small steps also proved its worth: try a version, give feedback, have it improved.

CreepSmash is free, with no ads and no tracking, in the [App Store](https://apps.apple.com/app/creepsmash/id6825708987). The source code is on [GitHub](https://github.com/Diavolezza/CreepSmashIOS).
