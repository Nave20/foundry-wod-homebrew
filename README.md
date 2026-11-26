<p align="center">
  <img src=".github/assets/banner.svg" alt="WoD Homebrew: a World of Darkness game system for Foundry VTT" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Foundry_VTT-v14_(14.369)-14c8a8?style=flat-square&labelColor=12141a" alt="Foundry VTT v14">
  <img src="https://img.shields.io/badge/version-1.0.0-3d9bff?style=flat-square&labelColor=12141a" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/games-V20_·_W20_·_M20_·_DA20-14c8a8?style=flat-square&labelColor=12141a" alt="V20, W20, M20, Dark Ages V20">
  <img src="https://img.shields.io/badge/API-ApplicationV2_·_DataModels-ffb21e?style=flat-square&labelColor=12141a" alt="ApplicationV2 and TypeDataModel">
  <img src="https://img.shields.io/badge/license-MIT-ff5f45?style=flat-square&labelColor=12141a" alt="MIT license">
</p>

<p align="center">
  <b>English</b> · <a href="README.fr.md">Français</a>
</p>

**One system for the whole World of Darkness table.** WoD Homebrew is a Foundry VTT game system for classic World of
Darkness chronicles (20th anniversary editions). Mortals, Vampires, Ghouls, Werewolves and Mages share one sheet base,
each with its own colours, gauges and powers, plus a simple sheet for animals, spirits and other creatures.

Click the dots, roll your pool, spend blood or Willpower: the sheet does the counting, and combat plays out on a chat
card where players roll their own defence, damage and soak.

> [!NOTE]
> **The interface is in French.** The system holds no rules text from the books, only the trait names the sheets
> need: you need the core books to play.

<table>
  <tr>
    <td width="33%"><img src=".github/assets/sheet-vampire.webp" alt="Vampire sheet with clickable dots, Willpower blades and a blood orb"></td>
    <td width="33%"><img src=".github/assets/sheet-werewolf.webp" alt="Werewolf sheet on the Form tab, with the five silhouettes, rage claws and gnosis moon"></td>
    <td width="33%"><img src=".github/assets/sheet-mage.webp" alt="Mage sheet with the quintessence and paradox wheel"></td>
  </tr>
  <tr>
    <td align="center"><sub>Vampire: the blood orb fills and drains</sub></td>
    <td align="center"><sub>Werewolf: five forms, rage and gnosis</sub></td>
    <td align="center"><sub>Mage: quintessence and paradox wheel</sub></td>
  </tr>
</table>

<p align="center"><sub>Demo characters made for these screenshots.</sub></p>

## Features

- **Five playable creatures, one base.** Mortal, Vampire, Ghoul, Werewolf and Mage, plus a Creature sheet whose
  natural attacks work as weapons. Each sheet picks its game (V20, Dark Ages V20, W20, M20), which sets its abilities.
- **Live gauges.** A blood orb, rage claws and a gnosis moon, a quintessence and paradox wheel, Willpower blades: all
  animated and clickable.
- **Rolls that count for you.** Attribute + ability pools, successes, botches, specialities, extended rolls, wound
  penalties, and resources spent straight from the roll.
- **Combat on a chat card.** Weapons and armour feed the rolls; players roll defence, damage and soak themselves, and
  the GM can correct any step.
- **Werewolf forms.** Five silhouettes on the Form tab; changing form changes attributes and health.
- **Built for a real chronicle.** A GM panel to rename, hide or add traits, trait profiles to share, and import tools
  for characters, weapons, powers and merits from Markdown notes.

## How it works

```mermaid
flowchart LR
    S["Sheet<br/>dots and gauges"] -->|pool| R{{"d10 roll<br/>successes"}}
    R --> C["Chat card"]
    C -->|defence, damage, soak| P(["Players"])
    G["GM panel<br/>traits and profiles"] -.-> S
    classDef teal fill:#12141a,stroke:#14c8a8,color:#f3f4f6,stroke-width:2px
    classDef sky fill:#12141a,stroke:#3d9bff,color:#f3f4f6,stroke-width:2px
    classDef amber fill:#12141a,stroke:#ffb21e,color:#f3f4f6,stroke-width:2px
    class S,C teal
    class R amber
    class G,P sky
```

Each creature type is a `TypeDataModel` on a shared base, drawn by ApplicationV2 sheets with Handlebars. Rolls build a
d10 pool from the sheet, count successes and post a card that the table finishes together.

## Quick start

1. Clone the repository into Foundry's systems folder, under the name `wod_homebrew`:

   ```bash
   git clone https://github.com/Nave20/foundry-wod-homebrew "<Foundry data>/Data/systems/wod_homebrew"
   ```

   The data folder is `%LOCALAPPDATA%/FoundryVTT` on Windows, `~/Library/Application Support/FoundryVTT` on macOS,
   `~/.local/share/FoundryVTT` on Linux.
2. Restart Foundry (it only discovers new systems at startup).
3. Create a world with **Monde des Ténèbres (Homebrew)**, then create an actor and pick its type.

<details>
<summary><b>Full feature list</b></summary>

| Feature | Status |
|---|---|
| 5 character types (Mortal, Vampire, Ghoul, Werewolf, Mage) on a shared base | ✅ |
| Simple Creature sheet (animals, spirits, artificial creatures), natural attacks as weapons | ✅ |
| Game chosen per sheet (V20, Dark Ages V20, W20, M20), which changes the list of abilities | ✅ |
| Attributes, abilities, secondary abilities, backgrounds, merits, flaws | ✅ |
| Willpower, health (levels, bashing / lethal / aggravated damage, computed penalty) | ✅ |
| Creature fields: clan, generation, virtues, path, blood · rage, gnosis, renown, gifts, rites, fetishes · spheres, arete, quintessence, paradox | ✅ |
| Items: weapon, armour, miscellaneous | ✅ |
| GM-only notes | ✅ |
| French interface | ✅ |
| Clickable dots, colour per creature, compact header | ✅ |
| Secondary abilities by column, specialities | ✅ |
| Ready-made lists (backgrounds, merits, flaws, archetypes, clans, tribes, traditions…) | ✅ |
| GM panel and chronicle traits (rename, hide, add traits) | ✅ |
| Welcome scene and image | ✅ |
| Trait profiles (books, homebrew, world profiles, export / import) | ✅ |
| Dice rolls: attribute + ability pool (or attribute alone), successes, botches, speciality, modifiers, extended rolls | ✅ |
| Resources in rolls: Willpower, blood, quintessence (max = Avatar + Prime) | ✅ |
| Clickable health and wound penalty in rolls; Willpower roll | ✅ |
| Animated gauges: blood orb, rage claws and gnosis moon, quintessence / paradox wheel, Willpower blades | ✅ |
| Weapons, armour and artefacts linked to rolls: Combat tab, combat card (defence, damage, soak, GM corrections) | ✅ |
| Import of weapons and armour from a vault into a world compendium (`tools/`) | ✅ |
| Werewolves: Form tab (5 silhouettes, change of form, attributes and health by form) | ✅ |
| Combat: players roll defence, damage and soak themselves (optional) | ✅ |
| Powers tracked on the sheet (Power item, drag and drop), rollable spheres and Arete, import of disciplines and gifts into compendiums | ✅ |
| Merits and flaws: reference compendium, dropped on the sheet they add a line | ✅ |
| Import of characters (PCs, NPCs, creatures) from the vault | ✅ |

The session-by-session history is in the [CHANGELOG](CHANGELOG.md) (in French).

</details>

## Development

The system uses the V14 API only: `TypeDataModel`, ApplicationV2 with Handlebars, and `documentTypes` instead of
`template.json`. It was built with the Claude skill [foundry-v14-system](https://github.com/Nave20/foundry-v14-system-skill).

```bash
# rules and sheet logic: combat, forms
node --test tests/*.test.mjs

# import tools for vault notes
python -m unittest discover -s tools/tests

# regenerate the README banner
node tools/readme-banner.mjs
```

## Credits and legal

<img src="assets/darkpack.png" alt="Dark Pack" height="80" align="left">

Portions of the materials are the copyrights and trademarks of Paradox Interactive AB, and are used with permission. All rights reserved. For more information please visit [worldofdarkness.com](https://www.worldofdarkness.com).

<br clear="left">

**This is not official World of Darkness material.** A free, non-commercial fan creation made under the
[Dark Pack](https://www.paradoxinteractive.com/games/world-of-darkness/community/dark-pack-agreement). This project is
not affiliated with or endorsed by Paradox Interactive or Foundry Gaming LLC.

- The welcome image (`assets/accueil-4k.webp`) is made from an illustration and the Dark Pack logo of Paradox's free
  *World of Darkness Community Assets* pack.
- The repository holds no rules text from the books, only the trait names the sheets need.

The code is released under the [MIT](LICENSE) license.

<p align="center"><sub>Made by <a href="https://github.com/Nave20">Nave20</a>, Game Master and student at 42 Lyon.</sub></p>
