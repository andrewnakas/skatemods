---
title: "ReSkate Animator Studio: install it, make tricks, add packs"
description: ReSkate Animator Studio lets you edit skate.'s trick animations in game with F8. How to install it, make your first custom trick, and add trick packs from the market.
game: skate-2025
level: intermediate
order: 7.5
updated: 2026-12-02
downloads:
  - { label: "Animator Studio (latest release)", url: "https://github.com/FourthStudio/ReSkate-Animator-Studio/releases/latest", note: "one file, ReSkate.dll, with a .sha256 to check it" }
  - { label: "ReSkate", url: "https://github.com/Dingo-Shenanigans/ReSkate/releases", note: "install the ReSkate version the studio release names first" }
  - { label: "skate. on Steam", url: "https://store.steampowered.com/app/3354750/", note: "free-to-play; mods only work on the PC version" }
faq:
  - q: What is ReSkate Animator Studio?
    a: >-
      A modified build of the ReSkate runtime that adds an in-game animation editor to skate.
      (Skate 4). Press F8 to browse the game's own trick animations, edit body and board keys, save
      your own versions and share them as packs. It's made by 22sh, Fourth Studio, Norms and Steez,
      it's open source under the GPL-3.0, and it isn't affiliated with EA or Full Circle.
  - q: Is Animator Studio safe?
    a: >-
      Its source is public on [GitHub](https://github.com/FourthStudio/ReSkate-Animator-Studio) and
      every release ships a `.sha256` file you can check the DLL against. Download it only from that
      GitHub releases page. It reads the game's files to build its trick library and never changes
      them. Like ReSkate itself, it can set off antivirus machine-learning warnings; see
      [is ReSkate safe](/faq/is-reskate-safe/).
  - q: Why doesn't my custom trick show up in game?
    a: >-
      Saving a trick doesn't turn it on. Add it to a playlist in LIBRARY > PLAYLISTS, choose SET AS
      DEFAULT, press RESUME if playback is paused, and check that Custom tricks in game is on in
      the studio's settings.
  - q: Does Animator Studio work on Steam Deck or Mac?
    a: >-
      Windows is the only platform its makers test. It may run through Proton on Steam Deck or
      Linux, but that isn't validated, and there's no macOS build. Consoles can't run it at all,
      the same as [ReSkate on PS5 and Xbox](/faq/reskate-ps5-xbox/).
  - q: How do I go back to the normal ReSkate?
    a: >-
      Turn Install ReSkate updates back on in the launcher's settings and start the launcher. It
      puts the official ReSkate.dll back by itself. Your ReSkate.Tricks folder, with your tricks and
      packs, is kept.
---

ReSkate Animator Studio is an in-game animation editor for skate. (Skate 4) on PC. It runs on top of [ReSkate](/guides/play-skate-with-reskate/): you press **F8** in game, pick one of the game's own tricks, change how the skater and board move, and play your version from then on. Other players' trick packs install from the studio's built-in market, and there are close to a hundred of them on Thunderstore. Browse them on [Animator Studio trick packs](/reskate/animations/).

It's made by 22sh, Fourth Studio, Norms and Steez, released on [GitHub](https://github.com/FourthStudio/ReSkate-Animator-Studio) under the GPL-3.0. It's a fan project with no link to EA or Full Circle, and you need your own copy of skate. on Steam.

## How it installs

For now, Animator Studio is a single file: a `ReSkate.dll` that replaces ReSkate's own. Each studio release is built for one ReSkate version, named in the release title (in early December 2026, Animator Studio 2.1.5 for ReSkate 20261116). Once the ReSkate team folds the studio into ReSkate itself, updating ReSkate will be all it takes.

1. Install the ReSkate version the studio release names, from [ReSkate's releases](https://github.com/Dingo-Shenanigans/ReSkate/releases), and start it once the normal way so it sets itself up. New to ReSkate? Start with [how to install ReSkate](/guides/play-skate-with-reskate/).
2. In the launcher, open **Settings > LAUNCHER** and turn **Install ReSkate updates** off. While it's on, the launcher puts the official `ReSkate.dll` back.
3. Close the launcher and the game.
4. Open your ReSkate folder, the one with `Skate.exe` and `ReSkateLauncher.exe`. Back up `ReSkate.dll`, and your `ReSkate.Tricks` folder if you have one.
5. Download `ReSkate.dll` from the [latest Animator Studio release](https://github.com/FourthStudio/ReSkate-Animator-Studio/releases/latest) and copy it into that folder, replacing the old one.
6. Start the game from `ReSkateLauncher.exe` as usual. Once it's loaded it says **Modified build: AnimatorStudio**.

Press **F8**, or hold **L3 + R3** on a controller, to open the studio. It's also on the ReSkate menu's **ANIMATOR** and **SKATER** pages once your skater is in game and Park Editor is closed. The first time, the studio builds its trick library from your copy of the game. That takes about a minute and 1.6 GB of disk, and it only reads the game's files.

To update the studio later, close the game and swap in the new `ReSkate.dll`. Your tricks, packs and settings in `ReSkate.Tricks` stay.

## Make your first custom trick

1. Open **TRICKS**, search for an animation and pick one of the game's tricks or pops to edit.
2. Scrub or play the timeline, move or rotate the body and board joints, and add keys. Blend-in and blend-out on a key ease your change into the game's own pose.
3. Save it under a name of your own.
4. In **LIBRARY > PLAYLISTS**, create or pick a playlist, choose **+ ADD ANIMATIONS** and add your save. Then choose **SET AS DEFAULT**, and **RESUME** if playback is paused.
5. Close the studio and do the trick in game.

**Saving alone doesn't change your tricks.** The default playlist is what plays. A second, optional button playlist swaps in alternate animations while you hold its modifier. **TEST IN GAME** tries an edit until you reopen the studio or restart. Playlists keep your choices between sessions.

When several packs cover the same trick, the playlist decides. **Fixed** plays the highest entry, **In turns** cycles through variants in order, and **Shuffle** picks one at random. Stance matters too. A trick made regular can mirror when your other foot leads, or you can make separate normal, fakie, switch and switch-fakie versions. For pops, **ANY** fills in low, mid and high versions for you; **COPY TO LOW, MID AND HIGH** lets you edit each one.

## Install trick packs

Open the studio and go to **MARKET** to browse and preview packs. Install one, then add it to an enabled playlist, the same as your own tricks. You don't need an account to browse or install.

The most downloaded packs in early December 2026 were:

- [VersacePlug Pack](/reskate/Heatz/VersacePlug_Pack/) by Heatz: normal tricks and more, the most downloaded pack by far
- [RENZKIPACK](/reskate/FIENDSKATEBOARDS/RENZKIPACK/) by FIENDSKATEBOARDS: new nollies, a nollie bigspin and a new crook
- [steez](/reskate/Worthless/steez/) by Worthless: style tweaks, plus bigspin and bigflip tricks
- [smonkpack](/reskate/smonky/smonkpack/) by smonky
- [Just Better Grinds](/reskate/leafbro/Just_Better_Grinds/) by leafbro: new grind loops, ins and outs
- [EARLY 2000S STYLE](/reskate/OG_Team/EARLY_2000S_STYLE/) by OG_Team: over 70 tricks
- [Animator Studio test pack](/reskate/Fourth_Studio/Reskate_Animator_Studio_Test/) by Fourth Studio: three custom ollies from the studio's own team

The full list, most downloaded first and refreshed every few hours, is on [Animator Studio trick packs](/reskate/animations/).

To publish your own pack, open **MARKET > ACCOUNT / SIGN IN** and link your Thunderstore team with its service account token. Publish from the pack's sharing controls rather than zipping your `ReSkate.Tricks` folder, and never share the files in `ReSkate.Tricks/market/`, which hold your token.

## What it can't do yet

- Tricks follow the game's own animation timing. A trick done off a bigger drop or a higher pop than it was made for hands back to the game's catch and landing, unless you turn on **OWN CATCH + LANDING** for that trick.
- Grinding into an unmodified grind hands the lower body back to the game's board. A saved grind loop is picked separately.
- Not everything in the trick library can be edited or played live. The library indexes every clip and transition, but only some are wired to gameplay.
- Windows is the only tested platform.

Everything the studio saves lives in `ReSkate.Tricks` beside `Skate.exe`. Back that folder up before trying a new studio build. If something looks wrong, press **F7** at that moment to mark it, then use **SETTINGS > STUDIO > REPORT A BUG**. It builds a ZIP you can attach to an issue on the studio's GitHub.
