# Medabots Card Robattle – Kabuto Version (English Patch)

An English fan translation patch for **Medarot Cardrobottle – Kabuto Version** (メダロット カードロボトル カブトバージョン), the 2000 Game Boy Color card game from Imagineer and Natsume. This repo has the patch and its release notes.

![Screenshots](docs/screenshots/overview.png)

## Why this exists

I saw a request for this while browsing Reddit. I figured it would be a good trial run for a Game Boy Color project, and it's the holidays, so here we are. It started as "can I get the text in?" and ended up with a variable-width font, a redrawn title logo and the Medabots dub names.

## Current version: 0.9.0

This is the last stop before 1.0. Everything I know about is translated and the early game has been played through on the patched ROM. What's left before 1.0 is a full playthrough to catch anything on later screens. See [CHANGELOG.md](CHANGELOG.md) for the history.

## How to patch

1. Get your own copy of the Japanese ROM. This repo does **not** include it, and please don't ask for it.
   - File: `Medarot Cardrobottle - Kabuto Version (Japan) (SGB Enhanced) (GB Compatible).gbc`
   - CRC32 `4F03D80A`, MD5 `b1dba18c324554a433893073599777a7`, 2,097,152 bytes
2. Apply `patch/medarot_cardrobottle_kabuto_en_v0.9.0.ips` with any IPS patcher (Floating IPS, Lunar IPS, or an online patcher like Rom Patcher JS).
3. Play it in any Game Boy Color emulator. It should also work from a flash cart, but it hasn't been tested on real hardware yet.

## A note on the translation

**The translation was done with machine learning (AI).** It reads naturally and holds up through everything I've played. But nobody fluent in Japanese has gone over it line by line. Treat this as a "good enough" release until someone wants to actually translate it properly and give it that special sauce. If that's you, open an issue and I'm happy to share the script.

## What's translated

- All dialogue, tutorials, battle and link messages, menus, the glossary, items, cards, place names and character names (2,800+ strings)
- A **variable-width font** for dialogue and card text, so about 25 letters fit per line instead of 14
- English name entry
- Graphics: the title logo and title menu, the opening credits, the town map banner, the battle phase banners, the CONFIRM banner, card labels, the VS screen and part-ability labels

## Dubification

I went with the names from the English *Medabots* anime and games instead of a literal translation.

| Japanese | In this patch |
|---|---|
| Medarot | Medabot |
| Medarotter | Medafighter |
| Robottle / Card Robottle | Robattle / Card Robattle |
| RoboRobo Gang | RubberRobo Gang |
| Dr. Medarot | Dr. Medabot |
| Arika | Erika |
| Hikaru | Henry |
| Kikuhime / Kagamiyama / Iwanoi (the Screws) | Samantha / Sloan / Spyke |
| Sakekaasu / Shiokara / Surume / Salami | Seaslug / Squidguts / Gillgirl / Shrimplips |
| Dr. Hebereke | Dr. Meta-Evil |
| Mr. Uruchi | Mr. Referee |
| メダロット / カードロボトル title logo | MEDABOTS / CARD ROBATTLE |

Characters who never appeared in the anime keep their Japanese names. Erika, Karin, Koji, Nae, Metabee and Brass have the same names in both versions.

### Locations are not dubbed yet

The place names are straight translations of the Japanese. I haven't watched the show in a while, so matching them to the dub is a future update. If you know the dub names, open an issue.

Omikuji Town, Medabot Lab, Ikki's House, School, Hanazono Academy, Harbor, Convenience Store, Bancho's House, Station Plaza, Game Center, Surprise Site, Witch's Castle, Medabot Company, Medafighters, Select HQ, Select Branch

## Abbreviated names

Some names show up in boxes that the game fills one letter per tile, for example the bar at the top of the battle screen and the character list. Those boxes only fit 5 to 8 letters, so long names are shortened there. Dialogue and card text always use the full name.

<details>
<summary>Full list (372 names)</summary>

| Full name | Shown as |
|---|---|
| AA Missile | `AA Missl` |
| Absolute Zero | `Abs.Zero` |
| Aim Rifle | `AimRifle` |
| Air-Ptera | `AirPtera` |
| All Repair | `All Rep.` |
| Angel Arm | `AngelArm` |
| Angel Body | `Ang.Body` |
| Angel Hand | `Ang.Hand` |
| Angel Leg | `AngelLeg` |
| Angel's Smile | `AngSmile` |
| Anti-Skyer | `Anti-Sky` |
| Anti-Water | `AntiWatr` |
| Antique & Import Store | `Antiques` |
| Arm Candy | `ArmCandy` |
| Armor Car | `ArmorCar` |
| Assault Rifle | `AslRifle` |
| Asunaro | `Asnaro` |
| Attack Leg | `Atk. Leg` |
| Attack-Tyrano | `A-Tyrano` |
| Auroraqueen | `AuroraQn` |
| Awamori | `Awamri` |
| Bad Feeling | `Bad Feel` |
| Ballrider | `Ballridr` |
| Barrier Buster | `BarrBust` |
| Battery Vulcan | `BatVulcn` |
| Battle Rifle | `BtlRifle` |
| Beam Saber | `BeamSabr` |
| Beisuke Agata | `Beisuke` |
| Betty Bear | `Betty B.` |
| Bipedal | `Biped` |
| Black Hole | `BlkHole` |
| Blast Gun | `BlastGun` |
| Block Tank | `BlockTnk` |
| Blue Submarine | `BlueSub` |
| Body Blow | `BodyBlow` |
| Body Conscious | `BodyCons` |
| Body Press | `BodyPres` |
| Body Shot | `BodyShot` |
| Bonaparte | `Bonaprte` |
| Booby Trap | `BoobyTrp` |
| Boss's Pride | `BossPrde` |
| Bottom Spanking | `Spanking` |
| Breadwinner | `Breadwnr` |
| Breath Fire | `BrthFire` |
| Bronzebang | `BronzBng` |
| Bronzebell | `BronzBel` |
| Bunny Hop | `BunnyHop` |
| Cape Shield | `CapeShld` |
| Card Robattle | `Robattle` |
| Chachamaru | `Chacha` |
| Chameleon R1 | `ChamelR1` |
| Chameleon R2 | `ChamelR2` |
| Chanbara Sword | `Chanbara` |
| Charging Scoop | `ChgScoop` |
| Charm Point | `CharmPt.` |
| Chick Seller | `ChickSlr` |
| Chiharu | `Chihru` |
| Choosing the Target | `Pick the Target` |
| Clear Shield | `Clr Shld` |
| Coffin Bat | `CoffnBat` |
| Commander | `Commandr` |
| Construction Worker | `Builder` |
| Coral Reef | `CorlReef` |
| Cosmo-Alien | `CsmAlien` |
| Crow Tengu | `CrowTngu` |
| Crush Legs | `CrushLgs` |
| Cucumber Bomb | `CukeBomb` |
| Cure Hand | `CureHand` |
| Cut Radar | `CutRadar` |
| Damage Assignment | `Assign Damage` |
| Dark Hole | `DarkHole` |
| Dash Attack | `Dash Atk` |
| Death Beam | `Dth.Beam` |
| Death Blast | `Dth.Blst` |
| Death Bomb | `Dth.Bomb` |
| Death Break | `Dth.Brk` |
| Death Crawler | `DthCrawl` |
| Death Laser | `Dth.Lasr` |
| Death Missile | `Dth.Msl` |
| Defending Medabot | `Defender` |
| Dekamaru | `Dekamr` |
| Denemon | `Denmon` |
| Devil Arm | `DevilArm` |
| Devil Body | `Dvl.Body` |
| Devil Hand | `Dvl.Hand` |
| Devil Leg | `DevilLeg` |
| Don't Move | `DontMove` |
| Dr. Medabot | `Dr.Mdbot` |
| Dr. Meta-Evil | `Dr.MetaEvil` / `MetaEvil` / `M-Evil` |
| Dr.Bokchoy | `Bokchoy` |
| Dragon Crystal | `DrgCryst` |
| Dragon R4 | `DragonR4` |
| Dragon's Bed | `DragnBed` |
| Dream Tag | `DreamTag` |
| Elec-Charger | `ElecChrg` |
| Elec-Driver | `ElecDrvr` |
| Electric Blast | `ElecBlst` |
| Electro-Wave | `ElecWave` |
| Energy Barrier | `En.Barr` |
| Field Barrier | `FldBarr` |
| Fierce Tiger | `FrcTiger` |
| Fighter Hair | `FghtHair` |
| First Aid | `FirstAid` |
| Fisherman | `Fishrman` |
| Flame Gun | `FlameGun` |
| Flare Gather | `FlrGathr` |
| Flea Waltz | `FleaWltz` |
| Flexor Sword | `FlexSwrd` |
| Flip-Flap | `FlipFlap` |
| Flower Charge | `FlwrChrg` |
| Flower Fly | `FlowrFly` |
| Force Barrier | `FrcBarr` |
| Full of Thrills | `Thrills!` |
| Fuyun Fortress | `FuyunFrt` |
| Garasha | `Grasha` |
| Generator | `Generatr` |
| Gigant Laser | `GigLaser` |
| Gillgirl | `Gilgrl` |
| Grand Bomb | `GrndBomb` |
| Great Axe | `GreatAxe` |
| Great Shield | `GrtShld` |
| Gym Teacher | `Gym Tchr` |
| Hacchan the Octopus | `Hacchan` |
| Hachiro | `Hachro` |
| Hand Grenade | `Grenade` |
| Hand Whip | `HandWhip` |
| Handy Car | `HandyCar` |
| Hani-Head | `HaniHead` |
| Haniwa Golem | `HaniGolm` |
| Head Cannon | `HdCannon` |
| Heal Angel | `HealAngl` |
| Healing Water | `HealWatr` |
| Heat Sink | `HeatSink` |
| Hidden Break | `HiddnBrk` |
| Holy Nurse | `HlyNurse` |
| Homing Laser | `HomLaser` |
| Hyoroku | `Hyroku` |
| Hyper Laser | `HypLaser` |
| I Am the Strongest | `Strongst` |
| Inesaku Agata | `Inesaku` |
| Insect Prof's Assistant | `Bug Asst` |
| Instant Restraint | `Restrain` |
| Invisi-Arm | `InvisArm` |
| Invisi-Body | `InvsBody` |
| Invisi-Hand | `InvsHand` |
| Iron Wall | `IronWall` |
| Jar Suihan | `JarSuihn` |
| Jellyfish R1 | `JellyR1` |
| Jellyfish R2 | `JellyR2` |
| Jet Engine | `Jet Eng.` |
| Jinpachi | `Jinpch` |
| Kabuto R1 | `KabutoR1` |
| Kabuto R2 | `KabutoR2` |
| Kabuto R3 | `KabutoR3` |
| Kabuto R4 | `KabutoR4` |
| Kajiken | `Kajikn` |
| Kappa Beam | `KappaBm` |
| Katokichi | `Katoki` |
| Kimiharu | `Kimiha` |
| King of Beasts | `BeastKng` |
| King Pharaoh | `Pharaoh` |
| Kinta Leg | `KintaLeg` |
| Knight Armor | `Kn.Armor` |
| Knight R1 | `KnightR1` |
| Knight R2 | `KnightR2` |
| Knight R3 | `KnightR3` |
| Knight Shield | `KnShield` |
| Konitan | `Konitn` |
| Kraken R1 | `KrakenR1` |
| Kraken R2 | `KrakenR2` |
| Krosserdog | `KrossDog` |
| Kunikichi | `Kuniki` |
| Kuwagata R1 | `Kuwa R1` |
| Kuwagata R2 | `Kuwa R2` |
| Kuwagata R3 | `Kuwa R3` |
| Kuwagata R4 | `Kuwa R4` |
| Landbrachio | `LBrachio` |
| Landmotor | `Landmotr` |
| Leave It to the Doc | `LeaveDoc` |
| Left Arm Part Card | `L Arm Part Card` |
| Left Beam | `LeftBeam` |
| Left Shield | `LShield` |
| Leg-High Heels | `HighHeel` |
| Librarian | `Librarin` |
| Light Axe | `LightAxe` |
| Light Blow | `LghtBlow` |
| Light Circuit | `LtCircut` |
| Linear Cannon | `Lin.Cann` |
| Lotus Bomb | `LotusBmb` |
| Machine Gun | `MachnGun` |
| Mad Muscle | `MadMuscl` |
| Magenta Cat | `MagntCat` |
| Magiclown | `Magiclwn` |
| Magnet-Wave | `MagnWave` |
| Maiko Agata | `Maiko A.` |
| Margarita | `Margrita` |
| Medabot Company | `MedabtCo` |
| Mega-Emperor | `MegaEmpr` |
| Megaphant | `Megaphnt` |
| Megaton Punch | `MgtPunch` |
| Megator Laser | `MgtrLasr` |
| Melt Bomb | `MeltBomb` |
| Melt Cone | `MeltCone` |
| Melt Rain | `MeltRain` |
| Mermaid R1 | `MermdR1` |
| Mermaid R2 | `MermdR2` |
| Mermaid R3 | `MermdR3` |
| Metabee | `Metbee` |
| Meteor Strike | `MeteorSt` |
| Micro Sword | `MicroSwd` |
| Mikazuchi | `Mikazchi` |
| Miniskirt | `Miniskrt` |
| Minus-Driver | `MinusDrv` |
| Mistyghost | `MstyGhst` |
| Monkey Gong | `MnkyGong` |
| Monkey R1 | `MonkeyR1` |
| Monkey R2 | `MonkeyR2` |
| Moon Dragon | `MoonDrgn` |
| Moon Rabbit | `MoonRbbt` |
| Morning Call | `MornCall` |
| Mr. Referee | `Referee` |
| Multikolor | `MultiKlr` |
| Music Teacher | `MusicTch` |
| Mute Body | `MuteBody` |
| Mute Hand | `MuteHand` |
| Native Step | `NatvStep` |
| Nin-Ninja | `NinNinja` |
| Ninja Legs | `NinjaLgs` |
| No Apologies! | `NoSorry!` |
| Normal Laser | `NrmLaser` |
| Nukesaku | `Nukesk` |
| Observatory | `Obsrvtry` |
| Ochitsuker | `Ochitskr` |
| Octo Legs | `OctoLegs` |
| On the Case Sir | `OnIt,Sir` |
| One Mind and Body | `OneMind` |
| Papa Is Rich | `RichPapa` |
| Peacekeeper | `PeaceKpr` |
| Peak Thrills | `PeakThrl` |
| Penguin R1 | `PnguinR1` |
| Penguin R2 | `PnguinR2` |
| Peppercat | `Pepprcat` |
| Phoenix R1 | `PhoenxR1` |
| Phoenix R2 | `PhoenxR2` |
| Picopeco Hammer | `PicoHmmr` |
| Pincer Attack | `PincrAtk` |
| Pipe Organ | `PipeOrgn` |
| Plasma Dash | `PlsmDash` |
| Plasma Laser | `PlsmLasr` |
| Plus-Driver | `PlusDrvr` |
| Pocket Sword | `PktSword` |
| Point Radar | `PntRadar` |
| Powder Bomb | `PowdrBmb` |
| Principal | `Princpal` |
| Psycho-Wave | `PsyWave` |
| Quick Alert | `QckAlert` |
| Quick Legs | `QuickLgs` |
| Rabbit R1 | `RabbitR1` |
| Rabbit R2 | `RabbitR2` |
| Range Shooter | `RngShtr` |
| Ranged Cannon | `Rng.Cann` |
| Ray Blaster | `RayBlstr` |
| Ray Masher | `RayMashr` |
| Redmatador | `Redmatdr` |
| Repair Arm | `Rep.Arm` |
| Resurrector | `Resurrct` |
| Retort Lady | `RetrtLdy` |
| Return Sound | `RtnSound` |
| Revival Spring | `RevSprng` |
| Right Arm Part Card | `R Arm Part Card` |
| Right Beam | `RghtBeam` |
| Right Jab | `RightJab` |
| Right Shield | `RShield` |
| River Saucer | `RivSaucr` |
| Robo-Emperor | `RoboEmpr` |
| Roller Tank | `RollTank` |
| RubberRobo Battered | `RRBattrd` |
| RubberRobo Gang | `RR Gang` / `RRGang` |
| RubberRobo Revenge | `RRRevnge` |
| RubberRobo Soldier | `RRSoldr` |
| Ryunosuke | `Ryuno` |
| Sailor-Multi | `SlrMulti` |
| Sailormate | `SailrMte` |
| Sakurako | `Sakura` |
| Samantha | `Sam` |
| Samidii | `Samidi` |
| Samurai Blast | `SamBlast` |
| Samurai Saber | `SamSaber` |
| Sanctuary | `Sanctury` |
| Sandayu | `Sandyu` |
| Scared by a Devil | `Scared!` |
| School Nurse | `SchNurse` |
| Science Teacher | `Sci Tchr` |
| Scout Arm | `ScoutArm` |
| Scout Hand | `ScoutHnd` |
| Search Radar | `SrchRadr` |
| Seaslug | `Seaslg` |
| Select Corps | `Select` |
| Select Officer | `Sel Ofcr` |
| Self-Sufficient | `SelfSuff` |
| Shamojiel | `Shamojel` |
| Sharp Edge | `ShrpEdge` |
| Shell Cushion | `ShlCushn` |
| Shell Tank | `ShellTnk` |
| Shigeki | `Shigki` |
| Shishio | `Shshio` |
| Shojiro | `Shojro` |
| Shoot Barrel | `ShtBarrl` |
| Short Shot | `ShrtShot` |
| Shrimplips | `Shrmplps` / `Shrimp` |
| Simple Is? | `Simple?` |
| Slow and Steady | `SlowStdy` |
| Smoke Gas | `SmokeGas` |
| Snailcargot | `SnailCgt` |
| Snailoader | `SnailLdr` |
| Snipe Rifle | `SnpRifle` |
| Solar Laser | `SolLaser` |
| Solar Plate | `SolPlate` |
| Solar Power | `SolPower` |
| Sound Copy | `SndCopy` |
| Space Conquest | `SpcCnqst` |
| Spaghetti | `Spagheti` |
| Spider Net | `SpdrNet` |
| Spider R1 | `SpiderR1` |
| Spider R2 | `SpiderR2` |
| Spin Knuckle | `SpinKnkl` |
| Spin-Spin | `SpinSpin` |
| Spray Water | `SprayWtr` |
| Squidguts | `Squidgts` / `Squid` |
| Stabilizer | `Stabilzr` |
| Sticky Trap | `StkyTrap` |
| Straw Hammer | `StrwHmmr` |
| Strike Hit | `Strk.Hit` |
| Strong & Painful | `Str&Pain` |
| Stun Stick | `StunStck` |
| Submachinegun | `SubMGun` |
| Sumilidon | `Sumildon` |
| Swordplay | `Swrdplay` |
| Tank Missile | `TankMssl` |
| Tension Up | `Tension+` |
| Tentaclam | `Tentaclm` |
| Terranos Laser | `TrnosLsr` |
| That's My Credit | `MyCredit` |
| Thrilling | `Thrillng` |
| Tokkuri | `Tokkri` |
| Tomo-chan | `Tomo` |
| Top-Secret Route | `SecretRt` |
| Tortoise R1 | `TortseR1` |
| Tortoise R2 | `TortseR2` |
| Totalizer | `Totalizr` |
| Tracking Laser | `TrkLaser` |
| Trap Buster | `TrapBust` |
| Trap Spider | `TrapSpdr` |
| Trojan Horse | `TrojHrse` |
| Tsubasa | `Tsubsa` |
| Twin Mermaids | `TwinMrmd` |
| Undertower | `Undrtowr` |
| Unicorn R1 | `UnicrnR1` |
| Unicorn R2 | `UnicrnR2` |
| Unicorn R3 | `UnicrnR3` |
| Vanilla | `Vanila` |
| Variable Hair | `VarHair` |
| Victory Armor | `VictArmr` |
| Warbandit | `Warbandt` |
| Weeping Guitar | `WeepGuit` |
| Wonderful | `Wondrful` |
| World Conquest | `WorldCnq` |
| Yellow Turtle | `YlwTurtl` |
| Yone Agata | `Yone A.` |
| You're Under Arrest | `Arrest!` |
| Young Lion | `YngLion` |
| Young Tiger | `YngTiger` |

</details>

## Known issues

- Only the early game has been played on the patched ROM. Later screens could still have a stray Japanese graphic or a clipped line. Screenshots in an issue are very welcome.
- "Random Select Deck?" is translated but I haven't seen it in-game yet.
- Other towns may have their own Japanese name banner on the town map.
- On the title screen, a few pixels at the edges of the CARD ROBATTLE box are darker than they should be. That's a Game Boy Color colour limit (4 colours per 8x8 square).

## Credits

- Original game: Imagineer and Natsume. Character design by Rin Horuma.
- English names follow the *Medabots* anime and Natsume's English games.
- Patch and translation: AI-assisted fan project.

This is an unofficial fan project, not affiliated with Imagineer, Natsume or anyone who owns Medabots. No ROMs are distributed here.
