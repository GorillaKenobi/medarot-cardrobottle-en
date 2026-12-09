# Changelog

Development builds were numbered 1 to 15 (internally 0.1 to 0.15). The first public release is **0.9.0**, which puts it close to 1.0. What's left before 1.0 is a full playthrough to catch anything on later screens.

## 0.9.0 (first public release)
- Everything from the development builds below.
- Title logo: sprite overlays fix the squares that needed more colours than the Game Boy Color allows per tile. The M/E and A/B letter edges and the T now have the right colours, and the purple swoosh outline over the floor plate no longer shows as grey.
- README and screenshots.

## Development builds

### Dev build 15
- Dr. Meta-Evil's speaker name plate reads "Dr.MetaEvil" (the full name with hyphen didn't fit); dialogue keeps "Dr. Meta-Evil".

### Dev build 14
- Characters use their English Medabots anime names: Henry (Hikaru), Samantha, Sloan and Spyke (the Screws), Seaslug, Squidguts, Gillgirl and Shrimplips (Rubberobo Gang leaders), Dr. Meta-Evil (Dr. Hebereke) and Mr. Referee (Mr. Uruchi). Characters with no anime counterpart keep their Japanese names.

### Dev build 13
- Clearer short forms for about 340 names that don't fit their boxes (e.g. "LvIttthD" -> "LeaveDoc", "CrwTng" -> "CrowTngu", "Kbto R1" -> "KabutoR1", "CcmbrBmb" -> "CukeBomb").
- The Doctor's entry in the name lists no longer shows broken characters ("Dr.<IC"); it reads "Doctor".

### Dev build 12
- Fixed leftover Japanese letters after short words in the battle's top bar (e.g. "Attack" followed by stray characters).

### Dev build 11
- Town map banner: ~Omikuji Town~.
- VS screen: "Rank S" / "Rank C" instead of ランク.
- "Random Select Deck?" deck choice in English.

### Dev build 10
- Opening credits: "Character Design / Rin Horuma" in English. The Imagineer, Comic BomBom and Natsume logos are left as they are.

### Dev build 9
- English title menu: Continue / New Game / Link.

### Dev build 8
- Title matched more closely to the mockup: the floor plate now shows through beside CARD ROBATTLE and around the logo instead of black blocks, and the MEDABOTS CARDROBATTLE strip is narrower and centred like the mockup.

### Dev build 7
- Title screen redone pixel-exact from the mockup (cleaner letter edges, medal and swirl). The ring lettering is the original artwork with one hand-drawn A.

### Dev build 6
- Title: CARD ROBATTLE, MEDABOTS CARDROBATTLE and CARDROBATTLE on the ring.
- Dr. Medarot is now Dr. Medabot; the RoboRobo Gang is now the RubberRobo Gang (short fields use "R.Robo").

### Dev build 5
- New English title logo (MEDABOTS / CARD ROBOTTLE / MEDABOTS CARDROBOTTLE), drawn in the game's own colours from a mockup. The old logo's outline sprites are switched off; the medal, the ring lettering, the swirl and PUSH START are the original sprites.
- US-style names through the whole script: Medarot -> Medabot, Medarotter -> Medafighter, Robottle -> Robattle (e.g. "Card Robattle").

### Dev build 4
- English graphics: part-ability labels (41), card-view word labels (36), phase banners (Reset / Draw / Energy / Select / Action Phase), the CONFIRM banner, and "Deck" on the VS screen. Energy cards now read e.g. "Shoot En.".
- Text that was stored inside the game code: tutorial deck names ("Lesson 1" / "Lesson 2") and "Unset".
- Better short forms in the fixed-width menus (e.g. "Give Up", "Pass", "Field", "Sup/Heal"), and the last entry of each fixed name list is now translated.

### Dev build 3
- Battle and card-screen messages now use the variable-width font too (they were still using spaced-out letters that ran off the box).
- Energy card texts reworded so the last line doesn't hide behind the card's corner icon.

### Dev build 2.1
- **Important fix:** the variable-width font was storing its working data in memory the game also uses, which could cause glitches while walking around. Moved to a safe spot.
- Two-dot trail-offs ("hard to hit..") in dialogue are now proper ellipses.

### Dev build 2
- Variable-width font added. Card text that overflowed its window went from 229 strings to 0.
- Fixed: text no longer overwrites map tiles or the TOWN MAP banner when you hold A.
- English name entry screen and help text.

### Dev build 1
- First test patch: script inserted with the original fixed-width font.
