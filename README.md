# Majokko Daisakusen: Little Witching Mischiefs (PlayStation) English translation v1.0

An unofficial fan translation patch for **Majokko Daisakusen: Little Witching Mischiefs**
(魔女っ子大作戦). It contains only the changes to the game's disc image, not the game: you need
your own disc image of **Majokko Daisakusen - Little Witching Mischiefs (Japan)** (SLPS-01850),
the Redump version.

Majokko Daisakusen brings together the heroines of seven Toei magical-girl series of the 1960s
and 1970s in one turn-based strategy game with real-time 3D battles.

**[Download the patch (v1.0)](https://github.com/suddenlythis/majokko-daisakusen-psx-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01-title.png" height="300" alt="The title screen with the English logo, Little Witches' Grand Operation, and the menu in English: New Game, Continue, Versus, System, Extras.">
</p>

## Progress

Version 1.0: the script, the menus and the pictures with text are translated.

| Area | Status | Details |
|---|---|---|
| English text system | Done | The game draws one Japanese character per 12-pixel cell. The patch draws two English letters in each cell, so a line holds twice as many letters |
| Dialogue | Done | All 179 lines of the story, for every heroine's route and every variant of each scene |
| Endings | Done | The seven epilogues |
| Menus and system text | Done | Commands, status, options, save and load, level-up notices, the ten mini-game cards, map and terrain names, unit and monster names, attack and magic names |
| Text in pictures | Done | The title menu, the heroine-select screen and its seven book pages, the versus map-select header, window headings, the Yes / No plates, the status panel label |
| Title logo | Done | Redrawn in English as "Little Witches' Grand Operation", with the original name Majokko Daisakusen above it and the subtitle "Little Witching Mischiefs" kept |
| Spoken scenes | Subtitled | Lirio's plea in the dream before the opening, and each heroine's spoken introduction after you choose her |
| Movies and voices | Not changed | The movies and the Japanese voices are as on the original disc |
| Tested on | DuckStation | |

Details are in [What is in English](#what-is-in-english),
[What was changed in the game](#what-was-changed-in-the-game),
[Not translated](#not-translated) and [Known issues](#known-issues) below.

## About the game

| | |
|---|---|
| Released | 4 February 1999, Japan only |
| Publisher | Bandai |
| Developer | Toys for Bob |
| Platform | PlayStation |
| Product code | SLPS-01850 |

It was never released outside Japan.

The game was made in California by Toys for Bob, on the engine of their strategy game The Unholy
War, for Bandai, who supplied the cast: Sally the Witch (1966), Akko-chan's Secret (1969), Chappy
the Witch (1972), Cutie Honey (1973), Little Meg the Witch Girl (1974), Lunlun the Flower Child
(1979) and Lalabel, the Magical Girl (1980), with their friends, families and rivals.

**The story.** A mysterious girl appears in a dream, begging for help. Small, strange incidents
follow that nobody notices, except seven girls with magic of their own, each of whom has had the
same dream. Monsters are appearing in the human world, and one by one the seven find each other
and trace them to their source. You choose one of the seven as your lead; the story's meetings
play out differently depending on who she is.

**How it plays.** Each of the twelve maps is a board of hexes. Your base is a Magic Gate guarded
by Lirio, the girl from the dream. You summon units from it for mana, gather more mana by holding
Mana Points, and move across the map toward the enemy's gate and its boss. When two units meet,
the fight is a short real-time 3D battle: punches and kicks, magic shots, special abilities, and
for some units flight. Whirlpools on the map lead to ten mini-games that give experience.

## Screenshots

| | |
|---|---|
| ![The heroine-select book open at 'Sally the Witch', under the heading 'Witch Select'.](screenshots/02-witch-select.png) | ![Dialogue on the first map. Yoshiko: 'W-what are you?! No... get away from us!'](screenshots/03-dialogue.png) |
| ![The map command bar: End Turn, Units, System, Save, Load, End.](screenshots/04-map-commands.png) | ![The unit status panel with names, cost and move names in English.](screenshots/05-status.png) |
| ![The options screen: Cursor Speed, Text Speed, BGM Volume, SE Volume, Sound.](screenshots/06-options.png) | ![Saving: the slot list showing 'Akko, Residential Area, 1'.](screenshots/07-save.png) |
| ![Subtitles in the dream before the opening. Lirio: 'Someone... someone, help me!'](screenshots/08-dream-subtitles.png) | ![Subtitles in Sally's introduction: 'Yoshiko and Sumire are in Class 5-3 too, and we're the best of friends.'](screenshots/09-intro-subtitles.png) |

## How to Patch

You need the Redump version of the disc, **Majokko Daisakusen - Little Witching Mischiefs
(Japan)** (SLPS-01850): one `.cue` and one `.bin`. The `.bin` must be 211,607,088 bytes with SHA-1
`c4281b1e88a920788f4fee4a172e86dc5ac31512`.

Short version: patch the `.bin` with the `.xdelta` file, keep the file name, and open your usual
`.cue`.

Full instructions, for Delta Patcher and for the command line, with the checksum to verify the
result, are in [INSTALL.md](INSTALL.md).

Start a new game. A save state made on the Japanese game keeps the old text in memory, so boot the
game fresh instead.

## About this translation

**Tone.** The game is a children's cartoon crossover played straight: bright, earnest and a
little old-fashioned. The English keeps to that. Nothing has been added and nothing toned down.

**Voices.** Each character keeps a voice of her or his own: Non's cool restraint against Meg's
bluntness, Sally's father's bluster, Togenishia's sneer, Biscus's fussy "yes indeed".

**The lead heroine's lines.** Much of the story is spoken by whichever heroine you chose, and the
game shows the same words for all seven. Those lines are written to suit any of them.

**No honorifics.** There are no Japanese honorifics. The relationship is carried by the wording
instead.

**Names.** The casts of the seven series use their usual English spellings. The three characters
created for the game are Lirio (リーリオ), Azucena (アスセナ) and Zarem (ザーレム); no official
spellings exist for them. If you know of an official spelling that differs from one used here,
please say so.

AI was used to assist with the code and translation.

## What is in English

- All dialogue, with each character's voice kept, and the seven endings.
- English subtitles for the scenes that are spoken with no text on screen: Lirio's plea in the
  dream before the opening movie, and the introduction each heroine speaks after you choose her.
- Menus and system messages: commands, the status panel, options, save and load, level-up and
  other notices, the info panel, the ten mini-game cards.
- Names: units, monsters, maps, terrain, attacks, magic and special abilities.
- The copyright lines on the title screen.
- Pictures with text, redrawn in English:
  - the title logo: "Little Witches' Grand Operation", with the original name above it
  - the five words of the title menu (New Game, Continue, Versus, System, Extras)
  - the "Witch Select" heading and the seven pages of the selection book, each with the show's
    title and its cast
  - the "MAP Select" heading of the versus mode
  - the SYSTEM, LOAD and SAVE window headings and the YES / NO plates
  - the COST label on the status panel

## What was changed in the game

Nothing about the rules, the story or the content was changed.

- Text: every pair of English letters the script uses is given a character code of its own, and
  that character's picture in the game's font is replaced by the two letters side by side. The
  English strings are stored in the space the Japanese strings occupied.
- Pictures: see the list above. Two headings have a blurred shadow painted into their background
  picture; the old shadow was removed and a new one laid in.
- Subtitles: a small addition to the program draws the subtitles over the spoken scenes, with
  the game's own text routine and font, timed to the voice. It is placed in parts of the program
  that the game never uses. This is the only change to the program code.

## Not translated

- The movies (company logos, the opening, the staff roll).
- The voices themselves, which stay in Japanese. Where a scene is spoken with no text on screen,
  it has English subtitles.
- The title of the save file as the console's memory card manager shows it.

## Known issues

- The font is fixed-width: every letter has the same 6-pixel slot.
- A line with an odd number of letters has half a cell left over. In a few notices that insert a
  name or a move name into a sentence this shows as a slightly wider space.
- On the options screen the ends of the speed and volume scales are marked `-` and `+` (the
  Japanese has one character each for slow, fast, low and high).
- On the info panel the terrain label reads "Land:" because the game leaves three cells for it.
- The info panel prints mana as "Mana:44Mana/2Turn", in the order the Japanese has it.

If you find a problem, please open an issue and say where in the game, on which map and with
which heroine it happened.

## Technical

- One file of the disc image is changed, the `.bin`. It stays the same size. Inside it, two files
  are changed in place: the executable (the text and the subtitle code) and `BANDAI.PKG` (the
  font, the move names and the pictures).
- The patch is made against the Redump image (SHA-1 `c4281b1e88a920788f4fee4a172e86dc5ac31512`) and will not apply to any
  other file.
- A save state made on the Japanese game keeps the old text in memory, so boot the game fresh
  after patching.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-09 | First release. Full script, menus, the pictures with text and subtitles for the spoken scenes |

---

This is an unofficial, non-commercial fan work. Majokko Daisakusen and everything in it belong
to their owners. The patch contains no game data that can be used without an original disc
image.
