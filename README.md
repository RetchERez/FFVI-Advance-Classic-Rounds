# Final Fantasy VI Advance: Classic Rounds

AI-directed by Retch

![Classic Rounds in action](screenshots/classic_rounds.gif)

| Version | Before patching | After patching | Download |
|---|---|---|---|
| USA | `D708F5AB` | `3D1D6794` | `FFVI_Adv_USA_Classic_Rounds_v1.1.zip` |
| Europe | `D15DEBA5` | `35C9A323` | `FFVI_Adv_EU_Classic_Rounds_v1.1.zip` |

CRC32 values. SHA-256 values are [further down](#checksums).

A patch that turns the battles in **Final Fantasy VI Advance** (GBA) into classic, turn-based rounds, like the older Final Fantasy games.

In **Wait** mode, everyone picks what to do first. Then the round plays out, and faster fighters usually go first. No enemy will ever attack while you are still choosing, and the ATB bars are gone.

Prefer the original? Switch to **Active** mode and the game plays exactly like it always did.

| Wait mode | Active mode |
|---|---|
| ![Wait mode, no bars](screenshots/wait_mode.png) | ![Active mode, original ATB bars](screenshots/active_mode.png) |

## New in v1.1

- Turn order now has a small random roll: each fighter rolls once per round, up to 20% faster or slower; faster fighters usually go first, but not always
- Speed 33 beats speed 30 about 63% of the time, 40 beats 30 about 85%, 50 beats 30 about 98%, and Haste beats a normal fighter of the same speed about 95%
- Haste, Slow or a speed change in the middle of a round counts right away
- The Battle Speed setting no longer changes who goes first; v1.0 slowed the enemies down at the slower settings
- Bushido: techniques 1 to 4 go at normal speed, 5 and 6 at 75% speed, 7 and 8 at half speed, all in the same round; in v1.0 the strongest one was free
- New patch for the Europe version, in all five languages
- Works together with the popular sound, color and battle window patches; the code moved to a part of the ROM they do not use
- The ROM keeps its original size

## How to play

1) Patch your ROM (see below)
2) Start the game and open the menu
3) Go to Config, then Battle Mode
4) Pick Wait for classic rounds, or Active for the original battles

Wait is the game's default, so a new game starts in classic rounds.

## What changes in Wait mode

- Everyone on both sides gets one turn each round
- You pick commands for your party, and nothing moves while you think
- Once everyone has picked, the round plays out; faster fighters usually go first
- Speed, Haste, Slow and a small random roll decide who goes first; Haste and Slow do not give or take away turns
- The ATB bars are hidden and the party window shows HP and max HP instead
- A back attack or pincer attack gives the enemies a free first round
- A side attack or preemptive attack gives your party a free first round
- Bushido: the strongest techniques act later in the round
- Quick still gives the caster two extra turns at once
- Berserk, Confuse, Rage, Dance and other automatic fighters act once per round
- Timed effects like Stop, Sleep, Regen, Poison, Doom and Morph advance a set amount each round; Stop lasts about 4 rounds
- Hold L and R to run as usual; the enemies keep taking their rounds while you hold them
- Time only passes when fighters act, so use Defend to wait
- Scripted story battles and scripted enemy first strikes run as in the original

![A side attack: your party takes the first round](screenshots/side_attack.png)

![Picking commands while the enemy waits](screenshots/veldt.png)

## Download and patch

Get the zip from the [Releases](../../releases) page. It has the patch and a readme. No ROM is included.

1) Pick the zip for your version, USA or Europe
2) Open an IPS patcher such as Floating IPS or Rom Patcher JS
3) Apply the patch file from the zip to your ROM
4) Load the patched ROM in your emulator or flash cart

Make a backup of your ROM and your save before patching. Saves from the original game and from v1.0 keep working. If you used the v1.0 patch, start again from a clean ROM. Version 1.0 stays available on the Releases page.

## Compatibility

| Hack | Version | USA | Europe |
|---|---|---|---|
| Sound Restoration (Bregalad) | 2.1 | Tested | Tested |
| Sound Restoration, orchestra version (Bregalad) | 2.1 | - | Tested |
| Color Restoration with animation, lightning and monster extras (Novalia Spirit) | 1.01 | Tested | Tested |
| Battle Window Patch, dialogue style | 0.8 / 1.2 | Tested | Tested |
| Battle Window Patch, battle gradient style | 0.8 / 1.2 | Tested | Tested |
| Battle Window Patch, no gradient style | 0.8 / 1.2 | Tested | Tested |
| Battle Window Patch, SNES style | 0.8 / 1.2 | Tested | Tested |
| Large Font, normal and caps | 4 | Tested | Tested |
| Font Modification (T.D. Stoneheart) | 2019-08-27 | Tested | - |
| Font Facelift, slim and thick (FlamePurge) | 0.4 / 0.5 | - | Tested |
| European Font Enhancement (Sephiroth Crescent) | 0.4 | - | Tested |
| Original Font (darkvadd7) | 1.0 | - | Tested |
| Woolsey-Slattery Compromise Patch (Black Telomeres) | 2 | - | Tested |
| Leveled Out Glitch Fix |  | Tested | Tested |
| Rage Fix | 1.0 | - | Tested |
| Block/Dodge/Parry Animation Types Fix (silverd) | 1.0 | Tested | Tested |
| Tritoch Animation Fix |  | Tested | Tested |
| Auction Chocobo Fix | 1.1 | Tested | Tested |
| Border Crossing | 1.0a | Tested | Tested |
| Wrong Way Idiot | 1.1 | Tested | Tested |
| Worthwhile Espers | 1.00 | Tested | Tested |
| Graphics Reverter, Siren and Chadarnook | 0.2a | Tested | Tested |
| General Violence |  | Tested | Tested |

### Used together

| Hacks | USA | Europe |
|---|---|---|
| Color + Battle Window dialogue style + Sound | Tested | Tested |
| Color + Battle Window no gradient style + Sound | Tested | Tested |
| Color + Battle Window battle gradient style + Sound + font (Large Font on USA, Font Facelift slim on Europe) | Tested | Tested |
| Color + Battle Window battle gradient style + Sound + Font Facelift 0.5 slim + Block/Dodge/Parry Fix | - | Tested |
| Color + Battle Window battle gradient style + orchestra Sound + Font Facelift slim | - | Tested |
| Color + Battle Window no gradient style + orchestra Sound | - | Tested |
| Color + Battle Window SNES style | Tested | Tested |

### Do not combine

| Hacks | Region | Why |
|---|---|---|
| Sound Restoration + Battle Window SNES style | USA, Europe | The game does not start, with or without Classic Rounds |
| Orchestra Sound Restoration + Battle Window dialogue or SNES style | Europe | Both write to the same place in the ROM |

### Patch order

1) Color Restoration, main patch
2) Battle Window Patch (use its Color Restoration version)
3) Color Restoration extras (animation, lightning, monster)
4) Sound Restoration
5) Font patches and small fixes
6) Classic Rounds, always last

Tested means Classic Rounds v1.1 was applied last, the game was started from power-on and 15 battles were run by script.

| | |
|---|---|
| ![Battle on the train](screenshots/train.png) | ![Battle in town](screenshots/town.png) |
| ![Battle on the river](screenshots/river.png) | ![Battle in the factory](screenshots/factory.png) |

Screenshots are from test battles set up with cheats, so the enemies and places may not match the real game.

## Tests

- Tested by script in an emulator (mGBA) with cheats, such as poked stats and forced battles; not played by hand yet
- All 576 enemy formations on USA and all 576 on Europe, every boss included, were spawned and fought: no freeze and no crash caused by the patch
- Every fighter acted exactly once per round over a 100 round battle on both versions; fighters who were asleep sat out
- No fighter acted during the command phase in those battles
- Turn order odds measured over 2,000 rounds per matchup on both versions: all within 3 points of the target, and equal speeds are 50/50
- Haste, Slow, Stop, Sleep, Berserk, Confuse, Doom, Poison, Regen, Petrify, Zombie, Imp and Freeze
- KO and revive in the middle of a round: a fallen fighter never acts
- Back, pincer, side and preemptive attacks, and running away
- All 27 summons and all 24 Lores, Desperation Attacks, and automatic Colosseum fights
- Bushido turn order at every charge step
- Attack, Blitz, Bushido, Rage, Dance, Jump, Runic, Steal, Sketch, Control, Mimic, GP Rain, Slot and 23 spells, Quick included
- Europe battle menus and HP display in English, German, French, Italian and Spanish
- Active mode matches the original game on both versions
- Battles that end by themselves on the original USA game, such as scripted story scenes, also end on both patched versions, by themselves or once you give commands
- Saves from the original game load and play in v1.1 on both versions, and so does a v1.0 save on USA

## Known issues and not tested

- Not tested on real hardware, and no full playthrough
- Timed story battles were not played one by one; on-screen countdowns run at the original speed, and timers inside enemy scripts pause while you choose
- Four story event formations (187, 1FA, 1FD and 1FE) could not be checked; forced as normal battles they never finish, on the original games too
- Bushido techniques 1 to 8 are still picked by letting the gauge fill, but enemies wait while it does
- Japan is not supported yet

## Checksums

| File | CRC32 | SHA-256 |
|---|---|---|
| USA ROM before patching | `D708F5AB` | `1310f2ad3c13f5446cf6c43d01d48aad640d6b8a4fbba2b92c776f4f6d90e6ff` |
| USA ROM after patching | `3D1D6794` | `f816f3b342020add564649adb7a731668b0ba085b2955056113104185d00eb57` |
| `FFVI_Adv_USA_Classic_Rounds_v1.1.ips` | `9F1ED5CF` | `3d9e6e624e8547a3c8062c05000a04afb2fb67869f9cab75a7ecf40791c871c0` |
| `FFVI_Adv_USA_Classic_Rounds_v1.1.zip` | `642A799E` | `f7f14bcc44c4b0f5864f83f82f54bf169ed984276d7813afc35de66eae001d05` |
| Europe ROM before patching | `D15DEBA5` | `0820ee1469f2ed588319fef0c0629891bffd937b95965c31faa3e67dec0c8530` |
| Europe ROM after patching | `35C9A323` | `d0fb21ea9b759d09fb060c68b60f9b7c1db4770246470ce2909fa9e0f6fecf7f` |
| `FFVI_Adv_EU_Classic_Rounds_v1.1.ips` | `DCA7B5AD` | `10f4b714b10718450798c1422c53ac7d890516c68d8d5542f37b698b54ea2780` |
| `FFVI_Adv_EU_Classic_Rounds_v1.1.zip` | `0351FEC7` | `6052322474b9983a6ebebc425a2ef1e8547fef9824adddd703e6b5e1c45eddd8` |

## Special thanks

- altaihero, for asking for a turn-based Final Fantasy Advance and inspiring these patches
- rabite890, for the Bushido report

## All Classic Rounds patches

- [Final Fantasy IV Advance: Classic Rounds](https://github.com/RetchERez/FFIV-Advance-Classic-Rounds)
- [Final Fantasy V Advance: Classic Rounds](https://github.com/RetchERez/FFV-Advance-Classic-Rounds)
- [Final Fantasy VI Advance: Classic Rounds](https://github.com/RetchERez/FFVI-Advance-Classic-Rounds)

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
