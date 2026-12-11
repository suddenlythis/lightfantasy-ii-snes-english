# Light Fantasy II (Super Famicom) English translation v1.0

An unofficial fan translation patch. It contains only the changes to the game,
not the game: you need your own ROM of **Light Fantasy II (Japan)**.

**[Download the patch (v1.0)](https://github.com/suddenlythis/lightfantasy-ii-snes-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01-title.png" width="512" alt="Title screen with the line: ENGLISH v1.0: suddenlythis">
</p>

## Progress

| Area | Status | Details |
|---|---|---|
| English font and text system | Done | A proportional font for the dialogue box and a narrow English font for menus. The ROM is expanded from 2 MB to 4 MB to hold the script |
| Dialogue | Done | All 5,076 messages: story, townspeople, shops, battle and system messages |
| Menus | Done | Field menu, items, magic, equipment, status screen, settings, battle commands, shops |
| Names | Done | Items, spells, monsters, party members and recruits, races, traits, conditions, 727 location names |
| Name entry | Done | An English letter grid with upper case, lower case and digits. Names are still 4 letters at most |
| Text drawn as pictures | Done | The 12 speech bubbles shown when someone is hit or missed in battle |
| Tested on | Mesen 2.1.1 | Not tested on other emulators or on real hardware |

Details are in [What is in English](#what-is-in-english),
[What was changed in the game](#what-was-changed-in-the-game) and
[Known issues](#known-issues) below.

## About the game

Light Fantasy II (ライトファンタジーII) is a role-playing game for the Super
Famicom, the sequel to Light Fantasy (1992).

| | |
|---|---|
| Released | 27 October 1995, Japan only |
| Publisher | Tonkin House (the title screen reads "©TONKINHOUSE 1995") |
| Product code | SHVC-ALRJ-JPN |
| Scenario and character design | Reiko Haketa |
| Program | Noboru Fujisawa |
| Sound | CUBE |
| Directors | Ryuichi Ema, Shogo Fukuda |
| Producer | Ikuro Urai |

The staff names come from the game's own credits, which are written in
Japanese kana. The spellings above are my romanizations and have not been
checked against other sources.

It was never released outside Japan. This is the first time this game has
been made available in English.

**The story.** Centuries after the hero Alf defeated the Demon Dragon, monsters
are hunting for his descendant. Ash is that descendant: eleven years old, timid,
and not at all sure he is a hero. To hide him, his sister Refia and two fallen
goddesses turn him into a baby, and Refia lets herself be taken in his place.
Ash sets out to rescue her, growing back a little each time he finds his courage.

**How it plays.** Towns and dungeons are seen from above. Battles take place on
a small field where each side moves and attacks in turn, and many of the
creatures you meet can be talked into joining the party. The tone is light and
often silly, with sad and serious moments in the main story.

## Screenshots

| | |
|---|---|
| ![Name entry with an English letter grid](screenshots/02-name-entry.png) | ![The opening scene in the hut](screenshots/03-opening.png) |
| ![Refia explains her plan](screenshots/04-opening-plan.png) | ![Jewelbug Village](screenshots/05-jewelbug-village.png) |
| ![The field menu](screenshots/06-field-menu.png) | ![The status screen](screenshots/07-status.png) |
| ![The battle command menu](screenshots/08-battle-menu.png) | ![A speech bubble in battle](screenshots/09-battle-bubble.png) |
| ![The tug-of-war minigame](screenshots/10-tug-of-war.png) |  |

## Installing

Short version: apply `LightFantasyII-EN-v1.0.bps` to an unmodified, headerless
ROM of **Light Fantasy II (Japan)** with Floating IPS (Flips) or any other BPS
patcher.

The ROM must match the No-Intro entry `Light Fantasy II (Japan)`:

| | |
|---|---|
| Size | 2,097,152 bytes (no 512-byte copier header) |
| CRC32 | `D8F1BF0E` |
| SHA-1 | `f96b9ca521ac6a98f6b0fa0b36f9281dd801f920` |

Full instructions, including how to check your ROM and the result, are in
[INSTALL.md](INSTALL.md).

Start a new game or load an in-game save after patching, rather than loading a
save state made on the Japanese game.

## About this translation

Names. The hero's default name is Ash and you can change it. Speech habits in
the Japanese are kept as English ones: the mouse Squeaky ends his sentences with
"chu", the Bo tribe with "bo", the cat merchant with "meow".

## What is in English

- All dialogue: story scenes, townspeople, shops, inns, minigame explanations,
  battle and system messages, and the staff credits.
- Menus: the field menu, items, magic, equipment, status, settings, the battle
  command menu, shop and storage menus, and the choices offered in conversations.
- Names of items, spells, monsters, party members and recruitable creatures,
  races, traits, conditions and battle tactics.
- The names of all 727 locations, shown on the save screen and elsewhere.
- Name entry: an English letter grid, and the default name is filled in.
- The 12 speech bubbles shown over a character in battle ("Miss!", "Ouch!" and
  so on). The original draws these as small pictures, so they were redrawn.

## What was changed in the game

Text alone would not fit: the original has room for about 15 wide characters per
line, and its text banks were almost full. So besides the words, the patch
changes how the game stores and draws them. Nothing about the rules, the story,
the difficulty or the content was changed.

Text storage
- The ROM is expanded from 2 MB to 4 MB. The script and the name lists live in
  the new space, and the game's text lookups were redirected to them.

Font
- Dialogue is drawn with a proportional font made from the game's own Latin
  letters, about 34 characters per line instead of 15.
- Menus use a narrow English font that replaces the Japanese menu characters.

Menus and names
- Menu windows were re-laid for English words. Where a slot has only four or
  five cells, labels are shortened (for example Team, Gear, Opts).
- Name fields on the status screen were widened to eight letters.

Pictures
- The 12 battle speech bubbles were redrawn in English.

## Known issues

- Shops, inns, saving and loading, and level-up messages have had little testing.
- The hero's name is limited to four letters, as in the original.
- Some windows show only the first four letters of a name: longer party names
  are cut short in the party pop-up and in the battle display.
- Some menu labels are abbreviated to fit their slots.
- The spellings of the staff names in the credits are unverified romanizations.

If you find a problem, please open an issue and include a screenshot.

## Technical

- The patch is in BPS format and is made against the No-Intro ROM. A BPS patch
  stores the checksum of the ROM it expects, so a patcher refuses any other file.
- The patched ROM is 4,194,304 bytes (LoROM, expanded), with a corrected header
  checksum.
- Save states made on the Japanese game, or on an older build of this patch, can
  show wrong text or wrong menu letters until the game reloads that data.
  In-game saves are not affected.
- Tested on Mesen 2.1.1. Not tested on other emulators or on real hardware.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-11 | First release. Full script, menus, names, location names, English name entry, redrawn battle speech bubbles |

---

This is an unofficial, non-commercial fan work. Light Fantasy II and everything
in it belong to their owners. The patch contains no game data that can be used
without an original ROM.
