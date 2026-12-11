# Installing the Light Fantasy II English translation (v1.0)

The download contains only the changes to the game, not the game.
You need your own ROM of **Light Fantasy II (Japan)**.

## What you need

- An unmodified ROM of Light Fantasy II (Japan) for the Super Famicom. It must
  match the [No-Intro](https://datomatic.no-intro.org/) entry
  `Light Fantasy II (Japan)` exactly:

  | | |
  |---|---|
  | File name in No-Intro | `Light Fantasy II (Japan).sfc` |
  | Size | 2,097,152 bytes |
  | CRC32 | `D8F1BF0E` |
  | MD5 | `2f0f72202398e2214a8fb9ff55072b72` |
  | SHA-1 | `f96b9ca521ac6a98f6b0fa0b36f9281dd801f920` |

  The file name does not matter. The checksums do.
- A BPS patcher: [Floating IPS (Flips)](https://github.com/Alcaro/Flips/releases),
  or the web-based [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/).
- A Super Famicom / SNES emulator.

## What is in the zip

| File | What it is |
|---|---|
| `LightFantasyII-EN-v1.0.bps` | The patch |
| `README.txt` | The release notes |

## Check your ROM first

**Size.** If your file is 2,097,664 bytes instead of 2,097,152, it has a 512-byte
copier header at the start (common with old `.smc` files). The patch needs a ROM
without it. Rom Patcher JS has a "remove header" option, or use a header tool to
strip the first 512 bytes.

**Checksum.** On Windows, open PowerShell in the ROM's folder:

```
Get-FileHash "Light Fantasy II (Japan).sfc" -Algorithm SHA1
```

On macOS or Linux:

```
shasum "Light Fantasy II (Japan).sfc"
```

The result must be `f96b9ca521ac6a98f6b0fa0b36f9281dd801f920`.

You do not strictly have to do this by hand: a BPS patch stores the CRC32 of the
ROM it was made for, and the patcher refuses a file that does not match.

## How to apply

### With Flips

1. Open Flips and choose **Apply Patch**.
2. Select `LightFantasyII-EN-v1.0.bps`.
3. Select your `Light Fantasy II (Japan).sfc`.
4. Choose a name for the patched ROM, for example `Light Fantasy II (English).sfc`.

Your original file is left as it is.

### With Rom Patcher JS

1. **ROM file** = your `Light Fantasy II (Japan).sfc`
2. **Patch file** = `LightFantasyII-EN-v1.0.bps`
3. **Apply patch**, and save the file it gives you.

### With the command line

```
flips --apply LightFantasyII-EN-v1.0.bps "Light Fantasy II (Japan).sfc" "Light Fantasy II (English).sfc"
```

## Check the result

The patched ROM is 4,194,304 bytes:

| | |
|---|---|
| CRC32 | `B6FAD419` |
| MD5 | `8c9e805fef1a1d2cd6b77df9e6f30e0c` |
| SHA-1 | `27dc836e48fe00c2cf4626fcc76b601d436279f4` |

## After patching

Start a new game, or load an in-game save. A save state made on the Japanese
game can show wrong text or wrong menu letters. In-game saves are not affected.

## Tested on

Mesen 2.1.1. Not tested on other emulators or on real hardware.
