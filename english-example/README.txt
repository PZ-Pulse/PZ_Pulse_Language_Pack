PZ PULSE - ENGLISH EXAMPLE
==========================

A ready-to-publish PZ Pulse translation mod, still in English. It is also the only English copy
in the PZ Pulse Language Pack repo, so read it to see what a string should say. The full guide is
TRANSLATING.md.


STEPS
-----

1. Rename 42/media/lua/shared/Translate/XX/ to your language code (list below). Until you do,
   the pack does nothing.
2. In UI.json, translate the right-hand side only. Save as UTF-8.

       "UI_PZ_Pulse_Panel_skills": "Skills"  ->  "UI_PZ_Pulse_Panel_skills": "Competences"

3. In 42/mod.info and workshop.txt, replace LANGUAGE and YOURNAME, and change the id
   (id=PZ_Pulse_Lang_XX -> id=PZ_Pulse_Lang_FR). Leave workshop.txt's "id=" empty.
4. Rename this folder to match the id, swap in your own poster.png and preview.png, then test
   and publish through the game's Workshop menu.


RULES
-----

- Never change a key. A missing key stays English, so a partial file is safe to ship.
- No "%" anywhere. Since build 42.20.1 the game blanks the whole string. Write "percent" out.
- Keep {1} and {2}. They are filled-in values. Move them wherever your grammar needs.
- Keep it short. Many strings are panel titles or labels in narrow columns.
- Put nothing under 42/media/ except JSON files in lua/shared/Translate/. That keeps it a
  "translation mod", which loads on any multiplayer server. Break it and the pack silently
  stops loading in multiplayer.


TESTING
-------

1. Put this folder in Zomboid/mods/ and enable it with PZ Pulse.
2. Options -> Language -> your language, then RESTART the game.
3. LOAD A SAVE, then open the dashboard. It stays English at the main menu, which looks like a
   broken file but isn't. Options -> Mods -> PZ Pulse translates without a save.

Still English? Check the folder code, the lua/shared/Translate path, any changed keys, and the
JSON syntax (a trailing comma is the usual culprit).


BEFORE YOU PUBLISH
------------------

The PZ Pulse Language Pack already covers all 27 languages. Two packs for one language collide
and load order picks the winner, so players should run one or the other. Corrections sent to that
pack instead are credited in its commit history.


LANGUAGE CODES
--------------

The folder name must be exactly one of these, uppercase. The right column is what the game's
Language menu shows.

LANGUAGE-CODES:BEGIN

  AR      Español (Argentina)
  CA      Català
  CH      Chinese (Traditional)
  CN      Chinese (Simplified)
  CS      Čeština
  DA      Dansk
  DE      Deutsch
  EN      English
  ES      Español (España)
  ES_CL   Español (Chile)
  ES_MX   Español (México)
  FI      Suomi
  FR      Français
  HU      Magyar
  ID      Bahasa Indonesia
  IT      Italiano
  JP      Japanese
  KO      Korean
  NL      Nederlands
  NO      Norsk
  PL      Polski
  PT      Português (Portugal)
  PTBR    Português (Brasil)
  RO      Română
  RU      Russian
  STREW   Strewberrie
  TH      Thai
  TR      Türkçe
  UA      Ukrainian

LANGUAGE-CODES:END

Easy to get wrong:

  - AR is Spanish (Argentina), not Arabic. The four Spanish tables never fall back to each
    other, so copy your file into each one you want to cover.
  - CH is Traditional Chinese, CN is Simplified.
  - PTBR has no underscore, while ES_MX and ES_CL do. JP, not JA.

Thank you.
