# Installing the Majokko Daisakusen English translation (v1.0)

The download contains only the changes to the game's disc image, not the game. You need your own
disc image of Majokko Daisakusen - Little Witching Mischiefs (Japan), the Redump version.

## What you need

- The Redump version of **Majokko Daisakusen - Little Witching Mischiefs (Japan)** (product code
  SLPS-01850): one `.cue` and one `.bin`.
- The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Majokko Daisakusen - Little Witching Mischiefs (Japan).bin` | 211,607,088 bytes | `c4281b1e88a920788f4fee4a172e86dc5ac31512` |

  With any other file the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web
  browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator, such as DuckStation.

## What is in the zip

| File | What it is |
|---|---|
| `MajokkoDaisakusen-EN-v1.0.xdelta` | The patch for the `.bin` |
| `Majokko Daisakusen - Little Witching Mischiefs (English).cue` | Optional cue sheet, only for the side-by-side alternative below. Most people do not need it |
| `README.txt` | The release notes, with these steps |

## How to apply

Patch the `.bin` with the `.xdelta`. Keep the file name, and open your usual `.cue`. That is all.

### With Delta Patcher

1. Original file = your `Majokko Daisakusen - Little Witching Mischiefs (Japan).bin`
2. XDelta patch = `MajokkoDaisakusen-EN-v1.0.xdelta`
3. Tick Backup original file in the settings, then Apply patch.

### With the command line

xdelta3 writes a new file, so rename the original first:

```
ren "Majokko Daisakusen - Little Witching Mischiefs (Japan).bin" "original.bin"
xdelta3 -d -s "original.bin" MajokkoDaisakusen-EN-v1.0.xdelta "Majokko Daisakusen - Little Witching Mischiefs (Japan).bin"
```

### Check the result

The patched file is 211,607,088 bytes with this SHA-1 checksum:

| File | SHA-1 after patching |
|---|---|
| `.bin` | `22017037f1c7987ac1080119132c149f7ed12c7b` |

## Alternative: keep the Japanese and English discs side by side

Leave your files alone, save the patched file as
`Majokko Daisakusen - Little Witching Mischiefs (English).bin` in the same folder, and open
`Majokko Daisakusen - Little Witching Mischiefs (English).cue` from the zip.

## After patching

Start a new game. An emulator save state made on the Japanese game keeps the old text in memory,
so boot the game fresh instead.

Controls: Circle confirms, Cross cancels, Select opens the map commands, Start pauses.

## Tested on

DuckStation.
