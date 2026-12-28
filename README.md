# Thousand Sons for Dawn of War IV

A faction pack for [DoW4 Factions](https://github.com/narfman0/dow4-factions): **Thousand Sons** as its own entry in the
skirmish lobby, playing on the Space Marines rules. Single-player skirmish only.

**Status:** experimental. It loads, shows its own models, and its AI won its check match; nobody has played it by hand yet.

<!-- base -->
<!-- /base -->

## Commanders

| Commander | Rules of | |
|---|---|---|
| Magnus the Red | `unit_spm_primarch_lion` | The Crimson King, Daemon Primarch of Tzeentch (Primarch rules). |
| Scarab Occult Lord | `unit_spm_termcptuniq_default` | Sorcerer in Terminator armour (Terminator Captain rules). |
| Exalted Sorcerer | `unit_spm_chflibruniq_default` | Master of the cabal (Chief Librarian rules). |
| Lord of Change | `unit_spm_chaplainuniq_default` | Greater daemon of Tzeentch (Chaplain rules). |
| Tzeentch Sorcerer | `unit_spm_phoboscptuniq_default` | Sees the thread before it is cut (Phobos Captain rules). |

## Units

| Thousand Sons | Space Marines unit it is a twin of |
|---|---|
| Cultists | `unit_spm_infiltrat*` |
| Rubric Marines | `unit_spm_intercessor*` |
| Pink Horrors | `unit_spm_infernus*` |
| Khopesh Rubricae | `unit_spm_asintercessor*` |
| Screamers of Tzeentch | `unit_spm_asintjumppack*` |
| Possessed | `unit_spm_bladeguard*` |
| Cabal Sorcerers | `unit_spm_eliminator*` |
| Havocs | `unit_spm_eradic*` |
| Scarab Occult Terminators | `unit_spm_terminator*` |
| Heralds of Tzeentch | `unit_spm_outrider*` |
| Sorcerous Dreadnought | `unit_spm_dreadnoughtrdm*` |
| Deceiver | `unit_spm_invictor*` |
| Chaos Predator | `unit_spm_gladiator_reaper*` |
| Chaos Vindicator | `unit_spm_gladiator_valiant*` |
| Chaos Land Raider | `unit_spm_repulsorexec*` |
| Magnus the Red | `unit_spm_primarch*` |
| Scarab Occult Lord | `unit_spm_termcptuniq*` |
| Exalted Sorcerer | `unit_spm_chflibruniq*` |
| Lord of Change | `unit_spm_chaplainuniq*` |
| Tzeentch Sorcerer | `unit_spm_phoboscptuniq*` |

## Buildings

| Thousand Sons | Space Marines building it is a twin of |
|---|---|
| Desecrated Stronghold | `bdg_spm_hq*` |
| Chaos Temple | `bdg_spm_production1*` |
| Machine Pit | `bdg_spm_production2*` |
| Daemon Pit | `bdg_spm_production3*` |
| Sacrificial Circle | `bdg_spm_researchcenter*` |
| Warp Gate | `bdg_spm_redeployment*` |
| Dreadclaw | `bdg_spm_droppod*` |
| Listening Post | `bdg_spm_listeningpost*` |
| Plasma Generator | `bdg_spm_powergenerator*` |
| Power Node | `bdg_spm_powernode*` |
| Heavy Bolter Turret | `bdg_spm_turretsmall*` |
| Hellfire Tower | `bdg_spm_turretlarge*` |

## Install

1. Install the DoW4 Factions plugin (see its README).
2. Copy this repository's `pack/` folder to `BepInEx/plugins/DoW4Factions/packs/tso/`.
3. Pick **Thousand Sons** in the skirmish lobby's faction list.

## What is in this repository

Data tables only: identifiers, donor links, names and numbers (`pack/*.json`), MIT licence. No models,
pictures or audio are included or distributed. `mapping.json` and `voices.json` describe which model and
voice set go with which unit; the files themselves are built locally with the DoW4 Factions tools from art
you already have and stay on your machine.

Unofficial fan project. Warhammer 40,000 and Dawn of War are trademarks of Games Workshop; Dawn of War IV
is by KING Art Games.

## Screenshots

<!-- shots -->
<!-- /shots -->

## State on 2026-12-28

- **Models:** 36 of 36 photographed in the last tour.
- **Skirmish AI:** check match **won** (this faction on VeryHard with two stock allies against three VeryEasy opponents, one map).
- **Resource:** **Cabal Power**: Gathered by study: it grows with time and with the places of research.
- **Magnus** is a stand-in in this pack: the model is Ultimate Apocalypse's Daemon Prince of Tzeentch. A model of your own goes over it as `models/override/magnus.tyrm` (`tools/pack_override.py`).
- **Buildings** are the Chaos Space Marines' in this legion's colours.

Not tested: playing it by hand, the HUD colour, voices by ear, animations judged in motion, stratagem and ability names on screen, other maps, matches between two Chaos factions.
