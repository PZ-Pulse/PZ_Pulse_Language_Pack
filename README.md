# PZ Pulse Language Pack

[PZ Pulse](https://steamcommunity.com/sharedfiles/filedetails/?id=3753700423) in all 27 languages
Project Zomboid speaks. Where the game already has a word (*Hunger*, *Fracture*, *Traits*), the
pack uses it. The rest is machine-generated, so expect mistakes.

## Found a bad string?

[Open an issue](https://github.com/PZ-Pulse/PZ_Pulse_Language_Pack/issues/new) with the language,
the label (a screenshot is easiest), and what it should say. One word is a fine report.

PRs against [`42/media/lua/shared/Translate/<CODE>/UI.json`](42/media/lua/shared/Translate) are
welcome too. Those files are generated, so fixes are applied by hand at the source rather than
merged directly.

## Translating a language yourself

[`english-example/`](english-example) is the English source as a ready-to-publish mod, and
[`TRANSLATING.md`](TRANSLATING.md) is the full guide. Two mods translating the same language
collide, and load order decides which wins, so players should run one or the other.

**Never use a `%` character in a value.** Project Zomboid blanks the whole string.

## Licence

[0BSD](LICENSE). The PZ Pulse name and EKG logo are not included, which is why the images here are
placeholders.
