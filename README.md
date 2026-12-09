# AliceInBorderland

A 2D action game built with Unity, inspired by *Alice in Borderland*. Pick a character, survive waves of enemies, level up, and defeat the card-themed bosses.

<p align="left">
  <img src="https://img.shields.io/badge/Unity-2022.3.62f1-black?style=flat-square&logo=unity&logoColor=white" alt="Unity" />
  <img src="https://img.shields.io/badge/C%23-Programming%20Language-239120?style=flat-square&logo=csharp&logoColor=white" alt="C Sharp" />
  <img src="https://img.shields.io/badge/Cinemachine-2.10.3-222222?style=flat-square" alt="Cinemachine" />
  <img src="https://img.shields.io/badge/TextMeshPro-3.0.7-blue?style=flat-square" alt="TextMeshPro" />
  <img src="https://img.shields.io/badge/Platform-Unity%20Project-lightgrey?style=flat-square" alt="Unity Project" />
</p>

## About

This is a game development project built with Unity. I'm using it to explore game development and gradually build the different parts of the game.

The project is still being worked on, so some features and details may change over time.

## Features

- **4 playable characters**, each with its own skills and play style
- **10 stages** driven by a stage event system (enemy waves and boss events)
- **3 bosses** with their own skill sets: J Boss (stage 4), Q Boss (stage 8) and Joker (stage 10)
- **Weapons and upgrades:** Sword, Orb, Abysal and Neckle weapons that can be upgraded on level up
- **Equipment:** armor, helmets and rings
- **EXP and level-up system** with an upgrade panel
- **Main menu, intro, character selection, pause menu, game over and credit scenes**
- **Cinemachine camera** and custom animations, sound effects and music

## Characters

| Character | Description |
| --------- | ----------- |
| **Warrior** | A fierce melee fighter who relies on strength and resilience. |
| **Mage** | A master of arcane arts who uses elemental power. |
| **Archer** | A lone ranger skilled with the bow who strikes from a distance. |
| **Summoner** | A master of summoning who calls ancient creatures into battle. |

## Controls

| Input | Action |
| ----- | ------ |
| `W` `A` `S` `D` / Arrow keys | Move |
| Mouse | Aim and attack (e.g. left click for the Warrior) |
| `1` `2` `3` `4` | Use skills (unlocked as you level up) |
| `Esc` | Pause menu |
| `W` / `S` + `E` or `Enter` | Navigate and select in the pause menu |

## Built With

- **Unity:** 2022.3.62f1
- **C#:** Main programming language
- **Cinemachine:** 2.10.3
- **TextMeshPro:** 3.0.7
- **Unity 2D Feature Set:** 2.0.1
- **Timeline:** 1.7.7

## Project Structure

```text
AliceInBorderland/
├── Assets/
│   ├── Animation/     # Animations and animator controllers
│   ├── Audio/         # Music and sound effects
│   ├── Data/          # ScriptableObjects (characters, enemies, stages, weapons)
│   ├── Map/           # Map assets
│   ├── Prefabs/       # Characters, enemies, bosses, weapons, items, UI
│   ├── Resources/
│   ├── Scenes/        # MainMenu, Intro, CharacterSelection, gameplay and ending scenes
│   ├── Scripts/       # Game logic (per character, boss, enemy, UI and common systems)
│   ├── Sprites/       # Sprites and images
│   └── Timeline/
├── Packages/
├── ProjectSettings/
├── .vscode/
├── .gitignore
├── .vsconfig
└── README.md
```

## Development

### My Contributions

I'm currently working on the shared gameplay systems that every character uses:

**Health bar**
- HP bar UI that updates its fill amount from the character's current and max HP (`CommonUI`)
- Damage and healing logic shared by all characters, including floating damage text (`CharacterCommonBehavior`, `DamageText`)

**Experience and level up**
- EXP bar and level display that update as the player gains EXP (`CommonUI`)
- Level-up flow: EXP carries over, the EXP needed for the next level grows each level, and the upgrade panel opens with random upgrade choices (`UpgradePanelManager`, `UpdateData`)

**Weapons**
- Made the weapons work in the game so combat feels better for the player: Sword, Orb, Abysal and Neckle (`Assets/Scripts/Common/Weapons`)
- Weapon system shared by all characters: adding, upgrading and unlocking the next tier (`WeaponManager`, `WeaponInventory`, `WeaponData`, `WeaponStats`)
- Sword (4 tiers): melee attacks, with the top tier striking the nearest enemy
- Abysal (4 tiers): projectiles aimed at the nearest enemy
- Neckle (3 tiers): temporary invincibility for the player
- Orb: spawns and manages its own weapon object (`OrbSpawn`, `OrbWeapon`)

**Common systems and items**
- Armor and helmet items with four tiers each (I to IV) under `Assets/Scripts/Common/Items`
- Equipment tooltip for showing item and weapon information (`EquipmentToolTip`)

### Warrior
![Warrior gameplay](https://res.cloudinary.com/dnrshhldc/image/upload/v1796802739/Wario_ekglom.gif)

### Summoner
![Summoner gameplay](https://res.cloudinary.com/dnrshhldc/image/upload/v1796802761/Summoner_sxnz73.gif)

I'll update this section as the project develops, including gameplay details, screenshots, and implementation notes.

## License

No license has been specified yet. Please contact the repository owner before reusing or distributing any part of this project.

---

*Thanks for checking out the project!*