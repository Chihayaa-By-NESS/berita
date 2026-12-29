---
title: NESS Update!!! — Ranked Mode, Shidou AI and NESS Client
category: Update
preview: Test your skill in Ranked Mode and raise your NLO, challenge Shidou, the AI player who learns osu! from zero, and play without any hassle with NESS Client. Here is the full explanation.
---

Hi everyone! 🎉 Only a day after the last update, there is another big pile of things to try. The three stars are **Ranked Mode**, **Shidou** and **NESS Client**. We explain them one by one, including how to use them.

## Short summary

- ⚔️ **Ranked Mode**, solo and 1v1 duels, with NLO points
- 🤖 **Shidou**, an AI player who learns osu! from zero
- 🖥️ **NESS Client** with live PP and automatic updates
- ✅ **Two-stage nomination** and 3 requests per day
- 🎼 **Guest difficulties** for maps made together
- 🔔 **Notifications**, an Info page and comments on news
- 🎖️ **New medals, badges and tags** on profiles
- 🎁 **Bigger invite rewards** and more team slots
- 🌏 **Website in many languages**
- 🛠️ **Many other fixes**

## 1. Ranked Mode

You can now compete with clear rules and a referee who never sleeps: **Chihaya**. All matches use **ScoreV2** and are available for osu!, taiko, catch and mania.

**How to start:** type these commands in the in-game chat.

- `!ranked solo [mode]` to play alone
- `!ranked duel [mode]` to find an opponent close to your level
- `!ranked duel [mode] [player name]` to challenge a certain player
- `!ranked accept` or `!ranked decline` to answer a challenge
- `!ranked nlo` to see your points
- `!ranked cancel` to stop searching or leave the match

You can write these modes: `std`, `taiko`, `catch` and `mania`.

> Example: type `!ranked duel catch Shidouu` to challenge Shidouu in osu!catch. A challenge is valid for 2 minutes.

### Your level comes from your profile

As soon as all players are in the room, Chihaya reads your scores **in the mode you play**: star rating, accuracy, AR, BPM and the mods you usually use. With that, Chihaya picks maps that fit you. You **no longer have to pick a map in song select** to start.

After every map, your level is calculated again. A full combo makes the next map harder, and if you struggle, the next one is easier. In duels, the maps are chosen to be fair for both players.

### Three phases, taking turns with bans and picks

- **Phase 1:** NoMod
- **Phase 2:** the mods are given (HD or DT, and HR for players who are used to it)
- **Phase 3:** FreeMod, choose your own mods

**Duel:** every phase has 3 bans and 6 picks, so 18 maps at most. There are always 12 maps to choose from, replaced every round. The highest score gets the point.

**Solo:** every phase has 3 bans and 4 picks, 12 maps in total. Every map has a **target accuracy**. Beat the target on more than 6 maps to win.

You have 5 minutes to ban and 3 minutes to pick. When everybody is ready, the map starts in 5 seconds.

### No Fail is always on in duels

In duels, the **No Fail** mod is turned on for both players automatically, so the song always plays to the end, even if your health is empty. Your ScoreV2 score is not reduced by it.

### NLO and tiers

**NLO** are your ranked points, separate for each mode and starting at **1000**. Solo and duels use the same NLO.

- **Bronze:** below 1000
- **Silver:** from 1000
- **Gold:** from 1200
- **Platinum:** from 1450
- **Diamond:** from 1700

Beating a player with a higher NLO gives more points. Win streaks and consistent play also give a bonus. Duels change your NLO much more than solo. Be careful: **leaving in the middle of a match counts as a loss**.

The ranking is on the [Leaderboard](/leaderboard/ranked), and the ranked history of every player is on their profile. Every match also has its own page with all maps, bans and results.

## 2. Meet Shidou, the AI player 🤖

**Shidouu** is no ordinary player. It is an **AI that learns osu! from zero**, in all four modes. Its scores are not made up: it really plays every map, fails, and then trains from that.

**What you can do with Shidou:**

- **Chat** in any channel or in private messages, also while it takes a break
- **Teach it:** give tips in the chat, and it will try to understand and practise them right away
- **Tell it to watch** another player or a replay, so it learns from that
- **Ask it to change the mode** or invite it to a multiplayer room
- **Watch it play** by spectating
- **Challenge it to a ranked duel**

For now, only the owner of the server can request maps for Shidou.

> Example: in taiko, write "hit the spinner fast, alternating don and kat". Shidou will practise that part and try it in the next song.

Shidou has its own personality. It decides on its own what to play, can get nervous close to a full combo, sometimes takes a short break, sleeps at night, and may turn down your invitation. 😄

**How Shidou learns:**

- **Basic training in all modes**, with the parts it often fails repeated again and again
- **Learning from other players** by spectating and with replays
- **Reflecting on its play** and keeping the lessons
- **Its brain grows** when it has mastered its training, so it can keep learning

**What's new with Shidou:**

- **Remembers chats:** start a chat in private messages, then ask to move to `#spectator`, and it continues the same topic
- **More natural movement:** the cursor in osu! flows more smoothly, and the plate in catch no longer shakes
- **Uses mods on its own**, like HD, HR or DT when it is bored
- **Goes for rank 1** in all modes, but with a limited pp gain so it stays reasonable
- **Gives you a chance:** when it is number 1 in a mode, it moves to **ScoreV2**. If somebody passes it, it waits **3 days** before it may chase again
- **Plays solo ranked when it wants to** to raise its NLO, so don't be surprised to see it on the ranked leaderboard
- **Shorter breaks**, 4 minutes at most

It is still learning, so in some modes it is still a beginner. Be patient, and teach it!

## 3. NESS Client: play without any hassle

You no longer have to install Tailscale, change an IP or install a certificate yourself. Download **NESS Client** on the [Client](/client) page, press **Play now**, and osu! connects to the server right away.

**What you need:** Windows 10/11 64-bit and osu!stable (not lazer).

**Extra features when you open osu! with the client:**

- **Live PP** while you play, with the same formula as the server. You can change its size and position
- **Max PP** in song select: the PP of the map if it is played perfectly with the chosen mods
- **Instafade Circles**, circles disappear as soon as you hit them
- **Mute Hitsounds** for osu!mania
- **Catch Splash**, set how bright the light is when you catch fruit
- **Online Ranking** on the results screen for Relax and Autopilot
- **NESS MAP:** make another version of a map with the CS, AR, OD, HP, speed or BPM you want, great for practice

The settings are in the **NESS** and **NESS MAP** categories at the bottom of the osu! settings. Maps made with NESS MAP are only for practice, so their scores are not sent to the server.

### Automatic updates

From **version 2.6.0**, the client looks for a new version when it opens and every hour, and installs it by itself. If you are playing, the new version is installed after you close the client, so your game is not interrupted. The latest version right now is **2.7.0**.

> Still on version 2.5.3 or older? Download it again **just once** from the [Client](/client) page. After that, everything is automatic.

## 4. Two-stage nomination

- **3 requests per day**, up from 1
- **Nominators** check the map first and say whether it is suitable
- **NQA** (Nomination Quality Assurance) then decides the status: Qualified, Ranked or Loved
- **Every difficulty can be judged separately**, and the length of the Qualified phase is more flexible
- **News on Discord** when a new map is Qualified

All requests and their status are on the [Nomination](/nominations) page.

## 5. Guest difficulties

Making a map with friends? The mapper of every difficulty can now be credited, up to **10 mappers per difficulty**. Your difficulties in maps of others are also shown on your profile.

## 6. New on the website

- **Notifications:** the bell at the top has the latest news for you
- **[Info](/info) page:** all news and the staff list in one place
- **Comments on news:** write what you think below an article, also with GIFs
- **Most popular beatmaps** per mode on the home page, counted from plays on this server
- **Recent plays and score history** on profiles, and graphs that always go up to today
- **Support page** that is tidier, with one QRIS code
- **Number of keys** looks better on mania beatmap pages
- **Many languages:** Indonesian, English, German, Spanish, French, Japanese, Russian, Ukrainian and Chinese

## 7. Medals, badges and tags

- **Medals for Relax, ScoreV2 and Loved**, so playing these modes is rewarded too
- **Special osu!ness medals** that we made ourselves
- **Badges and tags on profiles** given by the staff, for example to winners of events

## 8. Invites and teams

**Inviting friends is now good for both of you:**

- **You:** 1 week of ness!supporter + 15 NESS Coins
- **The friend you invited:** 1 week of ness!supporter + 45 NESS Coins

The new player has to play at least 5 times. Besides the link, the invite code can also be entered by hand on the [Invite Friends](/invite) page on the first day.

**Teams** now have **20 slots**, and every member with ness!supporter adds **2 more**.

## 9. Important fixes

- **Scores that could not be processed** are now repaired automatically
- **Play counts and favourites** of beatmaps only count this server
- **`!mp start`** can only be used by the host of the room
- **Private messages:** if you write to somebody first, they can answer even if you only accept messages from friends
- **Ranked duels** no longer stop in the middle of a song when the opponent runs out of health

## If something looks wrong

Ranked Mode and Shidou are still very new, so we may have missed some bugs. If you find one, tell us on Discord with:

- A link to the match or the name of the map
- What you did before the bug happened
- A screenshot if you have one

Thank you for playing on osu!ness. So, who dares to be the first Diamond? 💜

*Have fun, and see you in Ranked Mode!*
