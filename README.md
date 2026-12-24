# Majokko Daisakusen - Little Witching Mischiefs (PS1) English translation v1.0

An unofficial fan translation patch for **Majokko Daisakusen: Little Witching Mischiefs** (Majokko Daisakusen - Little Witching Mischiefs / 魔女っ子大作戦).
It contains only the changes to the game's files, not the game. You need your own copy of
**Majokko Daisakusen - Little Witching Mischiefs (Japan)** (SLPS-01850), the Redump version.

Majokko Daisakusen is a strategy game from Bandai, made by Toys for Bob on the engine of their game The Unholy War and released in Japan in 1999 for the PlayStation. It brings together the heroines of seven Toei magical-girl series, from Sally the Witch (1966) to Lalabel, the Magical Girl (1980). Each of the twelve maps is a board of hexes, and when two units meet the fight is a short real-time 3D battle. This release has the full game in English.

A mysterious girl appears in a dream, begging for help. Small, strange incidents follow that nobody notices, except seven girls with magic of their own, each of whom has had the same dream. Monsters are appearing in the human world, and one by one the seven find each other and trace them to their source. You choose one of the seven as your lead, and the story's meetings play out differently depending on who she is.

**[Download the patch (v1.0)](https://github.com/suddenlythis/majokko-daisakusen-psx-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The title screen with the English logo, Little Witches' Grand Operation, and the menu in English: New Game, Continue, Versus, System, Extras.">
</p>

## Progress

Version 1.0: the whole game in English, from the dialogue and the seven endings to the menus, the pictures with text and subtitles for the spoken scenes.

| Area | Status | Details |
|---|---|---|
| English text system | Done | Two English letters are drawn in each of the game's character cells, so a line holds twice as many letters |
| Story | Done | All 179 lines of dialogue, for every heroine's route, and the seven endings |
| Menus and system text | Done | Commands, status, options, save and load, notices, the ten mini-game cards, and every name in the game |
| Pictures with text | Done | The title logo, the title menu, the heroine-select book, window headings and labels |
| Spoken scenes | Done | English subtitles for the dream before the opening and each heroine's spoken introduction |
| Tested on | DuckStation and PCSX-Redux | |

## About the game

<p align="center">
  <a href="screenshots/cover.png"><img src="screenshots/cover.png" width="260" alt="The cover of Majokko Daisakusen - Little Witching Mischiefs (PS1, Japan)"></a>
</p>

| | |
|---|---|
| Released | 4 February 1999, Japan only |
| Genre | Strategy |
| Players | 1-2 |
| Publisher | Bandai |
| Developer | Toys for Bob |
| Platform | PS1 |
| Product code | SLPS-01850 |

It was never released outside Japan.

A mysterious girl appears in a dream, begging for help. Small, strange incidents follow that nobody notices, except seven girls with magic of their own, each of whom has had the same dream. Monsters are appearing in the human world, and one by one the seven find each other and trace them to their source. You choose one of the seven as your lead, and the story's meetings play out differently depending on who she is.

## Screenshots

| | |
|---|---|
| ![The heroine-select book open at 'Sally the Witch', under the heading 'Witch Select'.](screenshots/02_witch_select.png) | ![Dialogue on the first map. Yoshiko: 'W-what are you?! No... get away from us!'](screenshots/03_dialogue.png) |
| ![The map command bar: End Turn, Units, System, Save, Load, End.](screenshots/04_map_commands.png) | ![The unit status panel with names, cost and move names in English.](screenshots/05_status.png) |
| ![The options screen: Cursor Speed, Text Speed, BGM Volume, SE Volume, Sound.](screenshots/06_options.png) | ![Saving: the slot list showing 'Akko, Residential Area, 1'.](screenshots/07_save.png) |
| ![Subtitles in the dream before the opening. Lirio: 'Someone... someone, help me!'](screenshots/08_dream_subtitles.png) | ![Subtitles in Sally's introduction: 'Yoshiko and Sumire are in Class 5-3 too, and we're the best of friends.'](screenshots/09_intro_subtitles.png) |

## How to patch

Short version: patch your `Majokko Daisakusen - Little Witching Mischiefs (Japan).bin` with the `.xdelta` file and open the result
in a PlayStation emulator such as DuckStation, or a console that runs disc images.

Full instructions, with the checksums to verify your files and the result, are in [INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching.

## About this translation

- The game is a children's cartoon crossover played straight. The English keeps to that. Nothing has been added and nothing toned down.
- Much of the story is spoken by whichever heroine you chose, and the game shows the same words for all seven. Those lines are written to suit any of them.
- There are no Japanese honorifics. The relationship is carried by the wording instead.
- The casts of the seven series use their usual English spellings. The three characters made for the game are Lirio, Azucena and Zarem. No official spellings exist for them.

## What is in English

- All dialogue, for every heroine's route, and the seven endings.
- Menus and system messages, the status panel, options, save and load, notices, the ten mini-game cards.
- Names of units, monsters, maps, terrain, attacks, magic and special abilities.
- The copyright lines on the title screen.
- The title logo, redrawn in English as Little Witches' Grand Operation.
- The title menu, the Witch Select heading and the seven pages of the selection book.
- The MAP Select heading, the SYSTEM, LOAD and SAVE headings, the YES and NO plates and the COST label.
- English subtitles for the scenes that are spoken with no text on screen.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- Every pair of English letters the script uses has its own character code, and that character's picture in the game's font shows the two letters side by side.
- The English text is stored in the space the Japanese text took.
- The title logo was redrawn in English, with the original name Majokko Daisakusen above it and the subtitle Little Witching Mischiefs below.
- The pictures with text listed above were redrawn in English. Two headings had a shadow painted into their background, and it was redrawn to match.
- A small addition to the program draws subtitles over the spoken scenes, with the game's own font, timed to the voice. This is the only change to the program code.
- The title screen has the English credit after the copyright line.

## Not translated

- The movies (company logos, the opening and the staff roll).
- The voices, which stay in Japanese. Where a scene is spoken with no text on screen, it has English subtitles.
- The title of the save file as the console's memory card manager shows it.

## Known issues

- The font is fixed-width. Every letter has the same 6-pixel slot.
- A line with an odd number of letters has half a cell left over. In a few notices that put a name into a sentence this shows as a slightly wider space.
- On the options screen the ends of the speed and volume scales are marked - and +. The Japanese has one character each for slow, fast, low and high.
- On the info panel the terrain label reads Land: because the game leaves three cells for it.
- The info panel prints mana as Mana:44Mana/2Turn, in the order the Japanese has it.

If you find a problem, please open an issue and say where in the game it happened.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-24 | First release. The whole game in English, with the title logo redrawn and subtitles for the spoken scenes. |

---

This is an unofficial, non-commercial fan work. Majokko Daisakusen and everything in it belong to their
owners. The patch contains no game data that can be used without an original copy of the game.
