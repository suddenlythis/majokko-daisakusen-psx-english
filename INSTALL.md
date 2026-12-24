# Installing Majokko Daisakusen: Little Witching Mischiefs, the English translation (v1.0)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Majokko Daisakusen - Little Witching Mischiefs (Japan)** (SLPS-01850), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Majokko Daisakusen - Little Witching Mischiefs (Japan).bin` | 211,607,088 bytes | `c4281b1e88a920788f4fee4a172e86dc5ac31512` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator such as DuckStation, or a console that runs disc images.

## What is in the zip

| File | What it is |
|---|---|
| `MajokkoDaisakusen-EN-v1.0.xdelta` | The patch |
| `Majokko Daisakusen - Little Witching Mischiefs (English).cue` | Goes next to the patched file |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Majokko Daisakusen - Little Witching Mischiefs (Japan).bin`
2. XDelta patch = `MajokkoDaisakusen-EN-v1.0.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Majokko Daisakusen - Little Witching Mischiefs (English).bin`.

### With the command line

```
xdelta3 -d -s "Majokko Daisakusen - Little Witching Mischiefs (Japan).bin" "MajokkoDaisakusen-EN-v1.0.xdelta" "Majokko Daisakusen - Little Witching Mischiefs (English).bin"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Majokko Daisakusen - Little Witching Mischiefs (English).bin` | 211,607,088 bytes | `a07f829f528fd22b6a025fe42cecd8e03fb76371` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
