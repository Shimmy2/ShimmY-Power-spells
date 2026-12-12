# Shimmy Power Spells

## Description
Non-damage spells scale with your hero's **Spell Power**. Weak spells gain new effects, some damage spells are rebalanced, and the spellbook shows the exact values for your hero.

Scaling stops at **50 Spell Power** (damage, healing and summoning formulas keep growing).

Playing with **Unlimited Luck and Morale** is recommended. Without it, luck and morale are capped at +3 / -3.

`13 -> 20%` means the value is 13% at 0 Spell Power and grows up to 20% at 50 Spell Power.

## Buffs and debuffs

- **Shield**
    - Basic: 13 -> 20%
    - Advanced / Expert: 25 -> 40%
- **Air Shield**
    - Basic: 20 -> 35%
    - Advanced / Expert: 40 -> 65%
- **Protection from Air / Fire / Water / Earth**
    - Basic: 25 -> 50%
    - Advanced / Expert: 50 -> 75%
- **Fire Shield**
    - Basic: 20 -> 30%
    - Advanced: 25 -> 40%
    - Expert: 30 -> 50%
- **Magic Mirror (mass at Expert)**
    - Basic: 25 -> 40%
    - Advanced / Expert: 40 -> 65%
- **Bloodlust, Precision, Stone Skin, Weakness**
    - Basic: 2 at 0, 3 at 10, 4 at 25, 5 at 40
    - Advanced / Expert: 5 -> 10
- **Prayer**
    - Basic: 2 at 0, 3 at 25, 4 at 50
    - Advanced / Expert: 3 -> 6
- **Haste**
    - Basic: 2 at 0, 3 at 10, 4 at 30, 5 at 50
    - Advanced / Expert: 4 -> 9
- **Slow**
    - Basic: 20 -> 35%
    - Advanced / Expert: 40 -> 65%, then +1 speed
- **Disrupting Ray**
    - Basic: 2 at 0, 3 at 15, 4 at 30, 5 at 45
    - Advanced: 3 at 0, 4 at 15, 5 at 30, 6 at 45
    - Expert: 4 at 0, 5 at 15, 6 at 30, 7 at 45
- **Mirth, Sorrow, Fortune, Misfortune**
    - Basic: 1 at 0, 2 at 20, 3 at 40
    - Advanced / Expert: 2 at 0, 3 at 20, 4 at 40

Heroes specializing in luck or morale spells get +2 more at Basic and +1 more at Advanced / Expert.

## New effects
- **Bless / Curse**: Bless also deals more damage for each other positive spell on the unit; Curse deals less for each other negative one
    - Basic: 5% per spell at 20 SP
    - Advanced / Expert: 5% per spell at 20 SP, 10% at 40 SP
- **Bless / Curse**: damage above maximum (Bless) or below minimum (Curse)
    - Basic: +/-1 at 40 SP
    - Advanced / Expert: +/-1 at 10, +/-2 at 30, +/-3 at 50 SP
- **Slayer**: extra damage against any enemy. Specialists get more per hero level
    - Basic: +9 -> 14% damage
    - Advanced: +18 -> 28% damage
    - Expert: +18 -> 28% damage, all your units
- **Frenzy**: how much of the unit's Defense becomes Attack (grows up to 30 SP)
    - Basic: 90 -> 120%
    - Advanced: 135 -> 180%
    - Expert: 180 -> 240%
- **Frenzy**: the unit returns after attacking (40 SP), the enemy cannot retaliate (50 SP)
    - All levels: 40 and 50 SP
- **Berserk**: the berserked unit deals less damage
    - All levels: 50 -> 0% less
- **Counterstrike**: extra retaliations each round
    - Basic: +1 at 0, +2 at 30 SP
    - Advanced: +2 at 0, +3 at 20, +4 at 40 SP
    - Expert: same as Advanced, all your units
- **Counterstrike**: retaliation hits harder
    - Basic: +10% at 15, +20% at 45 SP
    - Advanced: +10% at 10, +20% at 30, +30% at 50 SP
    - Expert: same as Advanced
- **Forgetfulness**: the unit also gets weaker (mass only at Expert)
    - Basic: -3 Defense at 15, -3 Attack at 30, no retaliation at 45 SP
    - Advanced: same as Basic
    - Expert: same as Basic, all enemy units
- **Teleport**: Defense buff until the unit's next turn, can be dispelled
    - All levels: +0 -> 5 Defense
- **Force Field**: any creature next to it, friend or enemy, gets more Health
    - All levels: +0 -> 25%
- **Clone**: the clone survives one hit; later you get two clones that die from one hit
    - Basic: one hit more at 25 SP, two clones at 50 SP
    - Advanced / Expert: same as Basic
- **Anti-Magic**: your helpful spells still work on the protected unit
    - All levels: at 40 SP
- **Dispel**: your curses stay on enemies
    - Basic: -
    - Advanced: at 30 SP
    - Expert: at 20 SP
- **Dispel**: your buffs stay on your units
    - All levels: at 40 SP

## Duration, number and walls
- **Blind, Hypnotize**: now last fewer turns
    - Basic: 2 turns at 0, 3 at 40 SP
    - Advanced: 3 turns at 0, 4 at 25, 5 at 50 SP
    - Expert: 4 turns at 0, 5 at 15, 6 at 30, 7 at 45 SP
- **Land Mine, Quicksand**: how many appear
    - Basic: 4 at 0, 5 at 30 SP
    - Advanced: 6 at 0, 7 at 25, 8 at 50 SP
    - Expert: 8 at 0, 9 at 15, 10 at 30, 11 at 45 SP
- **Earthquake**: walls hit x damage
    - Basic: 2x1 at 0, 3x1 at 25 SP
    - Advanced: 3x1 at 0, 4x1 at 20, 4x2 at 40 SP
    - Expert: 4x1 at 0, 5x1 at 12, 5x2 at 25, 6x2 at 37, 6x3 at 50 SP

Earthquake always hits different wall sections.

## Damage, healing and summoning
SP = Spell Power. Lists with three values are Basic / Advanced / Expert.

- Fireball: increased damage to SP x15
- Inferno: increased damage to SP x15 + 25/50/100
- Frost Ring: increased damage to SP x15 + 20/40/80
- Ice Bolt: increased fixed damage to 20/40/80
- Fire Wall, Land Mine: increased damage to SP x15
- Armageddon: decreased damage to SP x40
- Titan's Lightning Bolt: increased damage to SP x60, reduced fixed damage to 0
- Implosion: decreased damage to SP x70. Increased mana to 35/30
- Earthquake: decreased mana to 12/9
- Cure: increased healing to SP x5 + 10/20/40
- Hypnotize: increased Health limit to SP x40 + 10/20/50
- Sacrifice: increased resurrection to (SP + creature Health + 10/15/20) x number sacrificed. Decreased mana to 15/12. Now level 3
- Dimension Door: decreased casts to once per day, twice at Advanced and Expert
- Elementals: increased mana to 30/25. Decreased number for Fire and Earth to SP x2 / x2.5 / x3

Spells cast by creatures keep their default values.

## Installation
1. Extract the mod folder to your Heroes III ERA/Mods/ installation directory
2. Enable the mod in the Mod Manager
3. Start a new game and have fun

## Compatibility
Compatible with Blizzard Spell, Reinforcements Spell, Rebalanced Heroes and JS - main module.

Not compatible with Advanced Classes Mod.

## Languages
English and Russian.

## About
This mod was created by **ShimmY** to enhance the Heroes of Might and Magic III gaming experience.
