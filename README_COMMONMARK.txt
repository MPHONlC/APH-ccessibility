# APH-ccessibility (Accessibility)

Accessibility helpers: chat shown as subtitles, a no-chat mode, hidden players, a focus panel for quests and your own list, a frame rate cap and a key binding keeper.

## Dependencies

Requires **LibAPH** (shared helper library, hard dependency).

Optionals for additional features:
- **LibAddonMenu-2.0:** required for the PC Settings Menu.
- **LibHarvensAddonSettings:** required for the Console Settings Menu.
- **LibQuestData:** the next quest in a chain.
- **LibAPH-ccessibilityFonts:** subtitle typefaces (PC only).

Without the settings libraries, your keys still work.

## Features

- **Subtitles:** chat shown as subtitles, with high-contrast and colour-blind presets. On PC you can pick a typeface from LibAPH-ccessibilityFonts.
- **Which chat:** pick the channels that get subtitles.
- **Chat window:** keep new chat on screen from 1 second to 5 minutes, or for good.
- **No-chat mode:** one key hides chat, bubbles and NPC subtitles and mutes voices.
- **Other players:** hide their names, the bar under the compass, interact prompts, followers, or the players themselves.
- **Focus panel** and **Objective on screen:** your tracked quest, what's next and your list, kept in view.
- **My list:** notes to yourself, as many as you like.
- **Frame rate (PC):** a cap you type, no cap, or one that adapts and lowers graphics to hold it.
- **Key bindings (PC):** your changed keys are kept by the add-on, so they don't count toward the game's limit.

Subtitles start on; everything else starts off.

## Slash Commands

- /aphccessibility or /accdm: opens the settings (PC).
- /accquiet: turns quiet on or off (PC). With chat hidden you can't type it, so set a key or use the settings.
- /acctodo and some text: adds it to your list (PC).

## Keybinds

Set these under Controls, Keybindings, APH-ccessibility:

- Turn subtitles on or off.
- Turn quiet (no-chat mode) on or off.
- Show or hide the focus panel.
- Open APH-ccessibility settings (PC).

**Console Testing Notes:** This addon was developed and tested on **PC / Steam Deck** (using Force Console Flow for console testing).

## License

Copyright © 2026 @APHONlC. All rights reserved. See LICENSE.md.

This add-on is not created by, affiliated with, or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.

For permissions or inquiries, contact @APHONlC on ESOUI.

## Credits

I would like to thank the following, for providing resources and their awesome projects:

- ESOUI Wiki
- @sirinsidiator
- @Flat-Badger-1971
- @Baertram (Mer Torchbug - Fixed and Improved "Variable inspector/Scripts/Events/and more")
- @sirinsidiator & @Seerah (LibAddonMenu-2.0)
- @Harven & @votan (LibHarvensAddonSettings)
- @Sharlikran (LibQuestData)

Requested By:
- @AHB182
- @HeyIt'sAmber

Testers & Suggestions:
- @Drakius192
- @AHB182
- @HeyIt'sAmber

Check out my other addons/projects:
- Auto Lua Memory Cleaner
- Permanent Memento
- Tamriel Trade Center, HarvestMap, ESO-Hub, ESOUI Auto-Updater (Linux, macOS, SteamDeck, & Windows)
- APH Search
- APH-On Manager
- APH Profiler
- APH FPS Graph
- APH CodeRunner
- Character Bound Item Hider
- One APH a Time
- ALC Benchmark
- LibAPH

## Bug Reports

If you encounter any issues, please submit a report on ESOUI

For feature requests, please submit them on ESOUI
