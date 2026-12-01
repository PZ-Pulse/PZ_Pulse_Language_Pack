# Translating PZ Pulse

Translating PZ Pulse takes one JSON file. No code and no build step.

All 27 of the game's languages already have a machine-generated translation in the
[PZ Pulse Language Pack](https://github.com/PZ-Pulse/PZ_Pulse_Language_Pack), so the most useful
thing you can do is fix what it got wrong.

## How to help

|  | **Correct the pack** | **Publish your own pack** |
|---|---|---|
| What you do | Open an issue or PR on the pack repo | Publish a Workshop mod with your JSON |
| Size | One word upward | A whole language |
| Kept up to date by | Us | You |

Your language's file is
[`42/media/lua/shared/Translate/<CODE>/UI.json`](https://github.com/PZ-Pulse/PZ_Pulse_Language_Pack/tree/main/42/media/lua/shared/Translate).
Change the values on the right, never the keys on the left.

Publishing your own pack needs no permission. Start from the
[English example](https://github.com/PZ-Pulse/PZ_Pulse_Language_Pack/tree/main/english-example),
a ready-to-publish mod that is also the only English copy in that repo. Two mods translating the
same language collide and load order picks the winner, so players should run one or the other.

## The rules

1.  **Never change a key.** A missing key just stays English, so a partial file is safe.
2.  **No `%` character, anywhere.** Since build 42.20.1 the game blanks the whole string, and the
    error log blames an unrelated mod. Write "percent" out or rephrase.
3.  **Keep `{1}` and `{2}`.** They are filled-in values. Move them wherever your grammar needs.
    `"{1} holes"` becomes `"{1} trous"`.
4.  **Keep it short.** Many strings are panel titles or labels in narrow columns. Prefer a shorter
    synonym, and tell us if a title can't fit.

Any script is fine (accents, Cyrillic, CJK). The dashboard renders in a browser with system fonts.

## Language codes

The folder name must be one of these codes exactly, in uppercase. Any other name is ignored without
an error. The right column is what the game's Language menu shows.

<!-- LANGUAGE-CODES:BEGIN - generated from the installed game by `make_locale.py --codes`; edits here are overwritten -->

| Code | The language menu calls it |
|---|---|
| `AR` | Español (Argentina) |
| `CA` | Català |
| `CH` | Chinese (Traditional) |
| `CN` | Chinese (Simplified) |
| `CS` | Čeština |
| `DA` | Dansk |
| `DE` | Deutsch |
| `EN` | English |
| `ES` | Español (España) |
| `ES_CL` | Español (Chile) |
| `ES_MX` | Español (México) |
| `FI` | Suomi |
| `FR` | Français |
| `HU` | Magyar |
| `ID` | Bahasa Indonesia |
| `IT` | Italiano |
| `JP` | Japanese |
| `KO` | Korean |
| `NL` | Nederlands |
| `NO` | Norsk |
| `PL` | Polski |
| `PT` | Português (Portugal) |
| `PTBR` | Português (Brasil) |
| `RO` | Română |
| `RU` | Russian |
| `STREW` | Strewberrie |
| `TH` | Thai |
| `TR` | Türkçe |
| `UA` | Ukrainian |

<!-- LANGUAGE-CODES:END -->

Easy to get wrong:

*   **`AR` is Spanish (Argentina), not Arabic.** The four Spanish tables never fall back to each
    other, so copy your file into each one you want to cover.
*   **`CH` is Traditional Chinese, `CN` is Simplified.**
*   **`PTBR` has no underscore**, while `ES_MX` and `ES_CL` do. **`JP`**, not `JA`.

## Packaging your own pack

The English example already has this layout. Rename `Translate/XX` to your code.

```
PZ_Pulse_French/
  workshop.txt
  preview.png
  42/
    mod.info
    poster.png
    media/lua/shared/Translate/FR/UI.json
```

```ini
name=PZ Pulse - French
id=PZ_Pulse_French
description=French translation for PZ Pulse.
poster=poster.png
icon=poster.png
author=yourname
category=features
require=PZ_Pulse
modversion=1.0.0
versionMin=42.0.0
```

The `42/` folder is required: without it the mod never appears in the Mods menu. The path must be
`media/lua/shared/Translate/`, because `media/Translate/` is never read.

Put nothing else under `42/media/`. A pack holding only translation files loads on any multiplayer
server, and one extra file makes it silently stop loading there.

## Testing

1.  Set **Options > Language** to your language and **restart the game**.
2.  **Load a save**, then open the dashboard.

**The dashboard stays English at the main menu**, because the strings are handed to it when a save
loads. **Options > Mods > PZ Pulse** translates without a save, so it makes a quick early check.

Still English after loading a save? Check the folder code, the `lua/shared/Translate` path, any
changed keys, and the JSON syntax (a trailing comma is the usual culprit).

## Not in this file

*   **Game data** such as skills, body parts, items and moodles comes from the game, already
    translated.
*   **Panels added by other mods** have their own translation files. **Shift+A** on the dashboard
    lists which mod each panel comes from.
*   **The Shift+Z support dump** and the name "PZ Pulse" stay English so bug reports and support
    instructions match for everyone.

Corrections are credited in the pack repo's commit history. Thank you.
