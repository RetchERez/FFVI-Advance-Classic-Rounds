# Final Fantasy VI Advance: Classic Rounds

AI-directed by Retch

![Classic Rounds in action](screenshots/classic_rounds.gif)

A patch that turns the battles in **Final Fantasy VI Advance** (GBA) into classic, turn-based rounds, like the older Final Fantasy games.

In **Wait** mode, everyone picks what to do first. Then the round plays out, fastest fighter first. No enemy will ever attack while you are still choosing, and the ATB bars are gone.

Prefer the original? Switch to **Active** mode and the game plays exactly like it always did.

| Wait mode | Active mode |
|---|---|
| ![Wait mode, no bars](screenshots/wait_mode.png) | ![Active mode, original ATB bars](screenshots/active_mode.png) |

## How to play

1) Patch your ROM (see below)
2) Start the game and open the menu
3) Go to Config, then Battle Mode
4) Pick Wait for classic rounds, or Active for the original battles

Wait is the game's default, so a new game starts in classic rounds.

## What changes in Wait mode

- Everyone on both sides gets one turn each round
- You pick commands for your party, and nothing moves while you think
- Once everyone has picked, the round plays out from fastest to slowest
- Speed, Haste and Slow decide who goes first; Haste and Slow do not give or take away turns
- The ATB bars are hidden and the party window shows HP and max HP instead
- A back attack or pincer attack gives the enemies a free first round
- A side attack or preemptive attack gives your party a free first round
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

1) Use the ROM: Final Fantasy VI Advance (USA)
2) Open an IPS patcher such as Floating IPS or Rom Patcher JS
3) Apply the patch file from the zip to your ROM
4) Load the patched ROM in your emulator or flash cart

Make a backup of your ROM and your save before patching. Saves from the unpatched game keep working.

| | CRC32 |
|---|---|
| Before patching | `D708F5AB` |
| After patching | `C0D99C3B` |

The patched ROM is 4 KB larger than the original. The patch adds its code at the end of the ROM, so it is not made to be combined with other patches that do the same.

| | |
|---|---|
| ![Battle on the train](screenshots/train.png) | ![Battle in town](screenshots/town.png) |
| ![Battle on the river](screenshots/river.png) | ![Battle in the factory](screenshots/factory.png) |

Screenshots are from test battles set up with cheats, so the enemies and places may not match the real game.

## Tested

Tested by script in an emulator (mGBA); a full hand-played run has not been done yet.

- All 576 enemy formations in the game, every boss included, spawned and fought: no freeze, no crash
- About 400 more battles with random button presses in menus and submenus
- About 100 battles played in order from the start of the game, including the first boss
- Fight, Magic, Items, Tools, Throw, Blitz, Bushido, Rage, Dance, Jump, Runic, Steal, Sketch, Control, Mimic, Slot and more
- Quick, Haste, Slow, Stop, Sleep, Confuse, Berserk, Vanish, Reflect, Doom, Petrify, Zombie, Imp
- Back, pincer, side and preemptive attacks, and running away
- Active mode matches the original game frame for frame

Not checked one by one: summons, Lore, Desperation Attacks, the Colosseum and timed story battles. Please open an issue if something looks wrong.

## Versions

- USA only for now; the Europe and Japan ROMs are not supported
- See also [Final Fantasy V Advance: Classic Rounds](https://github.com/RetchERez/FFV-Advance-Classic-Rounds)
