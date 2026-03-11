# 4 Wanderers (Four Wanderers)

A story-driven visual novel with D&D-inspired skill checks, built in Ren'Py.

## Synopsis

**Ami** has spent half a year chasing shadows through filthy taverns. A former crew member of Captain Osvik's ship, he searches for his captain's lost seal — and Luvein is his last hope. Guided to the port tavern **"Four Wanderers"**, he must navigate bribes, persuasion, and deception to uncover the truth.

## Game Mechanics

### Resource System
- **Silver coins** — Starting with 20 coins, you spend them on bribes, drinks, and information. Your choices affect how much you retain for later encounters.

### D20 Skill Checks
Player choices are resolved using dice rolls (1d20) with varying difficulty:

| Skill | Situation | Success DC |
|-------|-----------|------------|
| **Intimidation** | Coachman at the gate | ≥ 12 |
| **Persuasion** | Coachman bargain | ≥ 8 |
| **Persuasion** | Bartender haggling | 20 (critical success) |
| **Deception** | Convincing the elf | ≥ 16 |
| **Persuasion** | Earnest appeal to elf | ≥ 14 |

Choices are tagged in the UI (e.g. `[[Intimidation]]`, `[[Persuasion]]`) so you know which approach you're taking.

### Branching Narrative
- Multiple paths through each scene based on dialogue choices.
- Option to pay, refuse, or attempt skill checks.
- Cyclic question system with NPCs (e.g. Torvald) — you can ask several questions before moving on.
- Outcomes are tracked via variables (`silver_coins`, `torvald_asked`, etc.).

## Characters

| Name | Role |
|------|------|
| **Ami** | Protagonist — former sailor, searching for Osvik's seal |
| **Coachman** | Demands extra payment at Luvein's gate |
| **Torvald** | Dwarf bartender and owner of "Four Wanderers" |
| **Kai Alari** | Mysterious elf with a notebook |
| **Grog & Sten** | Sailors with dubious business ideas |

## Project Architecture

```
four-wanderers/
├── game/
│   ├── script.rpy      # Main story, dialogue, labels, skill checks
│   ├── screens.rpy     # Ren'Py screens (say, choice, menus, etc.)
│   ├── gui.rpy         # GUI variables (colors, fonts, layout)
│   ├── options.rpy     # Game config, version, build settings
│   ├── libs/           # Third-party libraries
│   └── tl/             # Translations
├── project.json        # Build configuration
└── README.md
```

### Key Implementation Details
- **Labels** — Each scene/branch is a distinct label (`start`, `scene_2_port`, `intimidate_check`, etc.).
- **Variables** — `default silver_coins`, `default torvald_asked` for persistent state.
- **Menu choices** — Tagged skills in choice text; `renpy.random.randint(1, 20)` for rolls.
- **Cyclic menus** — `set torvald_asked` used to track which questions have been asked.

## Requirements

- [Ren'Py](https://www.renpy.org/) 8.x or compatible version
- Designed for 1920×1080 resolution

## Running the Game

1. Install [Ren'Py](https://www.renpy.org/).
2. Open the Ren'Py launcher and add this project (or open the project folder).
3. Click **Launch Project** to run.

## Building

Use Ren'Py's **Build Distributions** to create PC, web, or Android builds. The project is configured for `FourWanderers` as the build name.

## Status

**Demo / First Act** — The current build covers:
- Gate encounter with the coachman
- Streets of Luvein and approach to the tavern
- Interior of "Four Wanderers"
- Bartender dialogue and information gathering
- Optional sailors scene
- Dialogue with Kai Alari
- Torvald Q&A
- Climactic scene on the stairs → **"TO BE CONTINUED"**