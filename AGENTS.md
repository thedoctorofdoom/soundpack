# AGENTS.md — Doc's Sound Pack for Project Brutality

## Project Overview

This is **Doc's Sound Pack for Project Brutality** (originally Ravik's
Badass Sounds), a sound replacement add-on for
[Project Brutality](https://github.com/pa1nki113r/Project_Brutality/tree/PB_Staging),
a gameplay overhaul mod for classic Doom played on the
[GZDoom](https://zdoom.org) / [UZDoom](https://github.com/UZDoom/UZDoom) source ports.

The add-on contains **no gameplay code** — no ZScript, DECORATE, or ACS.
It is a pure asset pack (~1,020 files) that overrides Project Brutality's
default sounds and provides title graphics and a startup audio clip. Sounds are resolved by matching filenames and paths
to the sound names defined in Project Brutality's `SNDINFO` lumps.

---

## Engine & Mod Stack

```
GZDoom / UZDoom  (source port — runs the game)
  └─ Doom IWAD   (original game data: doom.wad, doom2.wad, freedoom, etc.)
      └─ Project Brutality  (base gameplay mod — defines actors, weapons, sounds)
          └─ Doc's Sound Pack  (THIS ADD-ON — loaded after PB to override sounds)
```

Load order matters: this add-on **must** be loaded after Project Brutality
so its sound files take priority.

---

## Directory Structure

```
Docs Badass Sounds/              ← pk3/mod root
│
├── AGENTS.md                    ← This file
├── Credits.txt                  ← Attribution for sounds and contributors
├── gameinfo.txt                 ← GZDoom mod metadata (title, startup type)
├── SNDINFO                      ← Sound name → lump mappings (extensionless)
├── sndinfo.txt                  ← Additional sound mapping (title music)
├── NOTCH.png                    ← Notch graphic asset
├── STARTUP.png                  ← Startup splash screen image
├── startupaudio.mp3             ← Audio played on mod startup
├── titlemap                     ← Title map marker (extensionless)
├── titlemap.wad                 ← WAD containing the title map level data
│
├── Graphics/
│   └── Misc/
│       └── TM_BACK.png          ← Title map background graphic
│
├── Hires/
│   ├── 300plogo.jpg             ← High-resolution logo
│   └── titlcopy.jpg             ← Title screen graphic
│
└── Sounds/                      ← All sound assets (~1,008 files)
    ├── Combat/
    │   ├── Atmosphere/           ← Distant / exterior / interior weapon ambiance
    │   │   ├── distant/ext/br/
    │   │   ├── ext/br/
    │   │   └── int/pistol/
    │   ├── Casing/               ← Shell & magazine drop sounds
    │   │   ├── DMR/
    │   │   ├── EmptyMags/
    │   │   ├── Grenade Shells/
    │   │   ├── Iron sights/
    │   │   ├── MediumCasings/
    │   │   ├── Pistol/
    │   │   ├── Shotgun/
    │   │   └── SmallCasings/
    │   ├── Impact/               ← Bullet impact by surface type
    │   │   ├── dirt/  gravel/  metal_a/  metal_b/  water/  wood/
    │   ├── Ricochet/             ← Bullet ricochet effects
    │   └── Weapons/              ← Per-weapon fire/reload/mech sounds
    │       ├── BFGs/             ← BFG, BFG Beam, BlackHole
    │       ├── CryoRifle/
    │       ├── Demon weapons and Nazi weapons/
    │       │   ├── Demon Tech/   Rev Gun/   Unmaker/
    │       │   └── Nazi Weapons/ (MG42, MP40)
    │       ├── Explosive Weapons/  (Rocket Launcher, SGL)
    │       ├── Flamethrower/       (+ Acid sub-variant)
    │       ├── Grenades and Mines/ (Hand, Leech, Mines, Stun)
    │       ├── Melee weapons/      (Axe, Fists, Knife, Saw)
    │       ├── Minigun and Nailgun/
    │       ├── Misc/               (Bracing sounds)
    │       ├── Pistol caliber weapons/ (Deagle, Pistol, Revolver, SMG)
    │       ├── Plasma Rifles/      (M2 Plasma, Plasma, Various)
    │       ├── Railgun/            (Fire, Misc, NightVision)
    │       ├── Rifle caliber weapons/ (Carbine, DMR, LMG)
    │       └── Shotguns/           (Auto, Pump, Quad, SSG)
    │
    ├── Doomguy and Marines/
    │   └── DOOMGUY/
    │       ├── Sounds/           ← Player action sounds
    │       │   ├── Climb/  Fists/  Helmet/  Jump/  Kick/
    │       └── Voice/            ← Player voice lines
    │
    ├── Footstep/                 ← Terrain-specific footstep sounds
    │   ├── carpet/  dirt/  flesh/  gravel/  ground/  hard/
    │   ├── lava/  metala/  metalb/  rock/  run/  sand/
    │   ├── slime/  tilea/  tileb/  water/  wood/
    │
    ├── HD/                       ← High-definition environment sounds (doors, switches, teleport)
    ├── Items/                    ← Pickup sounds (armor, health, ammo, keys, powerups)
    ├── Menu/                     ← UI / menu interaction sounds
    ├── PDA/                      ← PDA interface sounds
    │   └── StatScreen/           ← Level-end stat screen music
    └── Sounds Effects/           ← Miscellaneous environmental SFX
        ├── Barrel and Explosions/
        ├── Broken glass/
        ├── Other/
        └── Water/
```

---

## Entry Points & Configuration Files

### `gameinfo.txt`
GZDoom mod identification. Defines the startup title, color scheme, and
startup behavior. Does **not** override the base game identity — PB handles that.

### `SNDINFO` (extensionless)
Primary sound definition lump. Currently maps two item pickup sounds:
- `ARMOR` → the file/lump named `ARMOR` (green armor pickup)
- `ARMOR2` → the file/lump named `ARMOR2` (blue armor pickup)

All other sounds are resolved **implicitly** by GZDoom's lump-name matching:
files under `Sounds/` with names matching PB's `SNDINFO` entries are
automatically picked up as overrides.

### `sndinfo.txt`
Supplementary sound definition mapping for the title screen:
- `titlemap/rpgbad` → `rpgbad` (title map music)

### `Credits.txt`
Attribution for all contributors, sound sources, games, and mods whose
audio assets appear in this pack. Must be maintained when adding or
removing sound assets.

---

## Audio File Formats

| Format | Count | Usage |
|--------|-------|-------|
| `.ogg` | 964 | Primary sound format (Ogg Vorbis) — weapons, footsteps, UI, impacts, voices |
| `.wav` | 31 | Uncompressed audio — flamethrower, acid, bracing sounds |
| `.mp3` | 13 | Music / longer audio — startup sound, PDA stat screen tracks |

GZDoom supports OGG, WAV, FLAC, and MP3 for sound lumps. **OGG Vorbis is
preferred** for new sounds (good compression, no licensing issues, widely
supported).

---

## Sound Naming Conventions

Sound files use two naming schemes:

1. **Classic Doom-style** — uppercase, prefixed with `DS` or `DSS`:
   `DSPISTL1`, `DSSECRET`, `DSBAREXP`, `DSSAWHIT`
   These directly replace Doom engine sound lumps.

2. **Descriptive / modern** — lowercase or mixed-case, often with
   numeric suffixes for randomization:
   `blt_imp_metal_thick_near_01`, `wood_step1`, `BFGFIRE1`, `RICOCHE1`
   These are referenced by PB's own `SNDINFO` entries.

When GZDoom encounters multiple files with a numbered suffix
(e.g., `RICOCHE1`, `RICOCHE2`, `RICOCHE3`), and PB's SNDINFO uses
`$random`, the engine randomly selects among them during playback.

---

## How Sound Overriding Works

GZDoom resolves sounds through a priority chain:

1. **Explicit `SNDINFO` mapping** — a logical sound name is mapped to a
   lump name. Later-loaded mods win.
2. **Implicit lump matching** — if a file in `Sounds/` matches the lump
   name PB expects, it replaces the original.
3. **`$random` groups** — PB may define a sound as a random pick from a
   list of lump names. Replacing any lump in that list overrides that
   variant.

To add a new sound override, either:
- Place a file with the matching lump name under `Sounds/` in the
  appropriate subfolder, or
- Add an explicit mapping line in `SNDINFO`.

To find what sound names PB expects, consult the PB source (see
references below), specifically the `SNDINFO*` files in the PB repo root.

---

## Relationship to Project Brutality

This add-on **depends on** Project Brutality being loaded first. It does
not function standalone — it has no actor definitions, weapon code, or
game logic. The sound filenames and directory paths are chosen to match
the lump names PB's `SNDINFO` files reference.

Key PB source files that define the sound names this pack targets:

| PB file | Sounds covered |
|---------|----------------|
| `SNDINFO` | Core/misc sound definitions |
| `SNDINFO.PBWeapons` | All weapon fire, reload, mechanism sounds |
| `SNDINFO.PBMonsters` | Monster sounds (not heavily targeted by this pack) |
| `SNDINFO.PBDoomguy and Marines` | Player voice, actions, pain |
| `SNDINFO.PBGore and Nashgore` | Gore and gibs |
| `SNDINFO.Footsteps` | Terrain-based footstep sounds |
| `SNDINFO.Atmosphere_Exterior` | Outdoor ambiance |
| `SNDINFO.Atmosphere_Interior` | Indoor ambiance |
| `SNDINFO.WeaponVolumeBalancing` | Volume overrides for weapon sounds |
| `SNDINFO.Whizby` | Bullet whizby / near-miss sounds |
| `SNDINFO.PDA` | PDA interface sounds |

---

## Guidelines for Agents Modifying This Codebase

### Adding New Sounds
1. Identify the target sound name from PB's `SNDINFO*` files.
2. Prepare audio in OGG Vorbis format (preferred), 44.1 kHz, mono or stereo.
3. Name the file to match the lump name PB expects.
4. Place it in the appropriate `Sounds/` subdirectory following the
   existing organizational structure.
5. If implicit matching is insufficient, add a mapping line to `SNDINFO`.
6. Update `Credits.txt` if the sound comes from a new source.

### Modifying `SNDINFO`
- Format: `<logical-sound-name>  <lump-name>`
- Comments use `//`.
- Special directives: `$random`, `$alias`, `$volume`, `$limit`,
  `$singular`, `$pitchshift`, `$rolloff`, etc.
- Refer to the ZDoom wiki SNDINFO documentation for the full syntax.

### Testing
- Load in GZDoom/UZDoom with a Doom IWAD and Project Brutality.
- Command line: `gzdoom -iwad doom2.wad -file ProjectBrutality.pk3 "Doc's Sound Pack for Project Brutality"`
- Use the console command `soundlist` to verify loaded sounds.
- Use `playsound <name>` to test individual sound lumps.

### Common Pitfalls
- **Filename case sensitivity**: GZDoom on Linux is case-sensitive for
  lump names. Keep filenames matching exactly what PB defines.
- **Path depth**: GZDoom flattens `Sounds/` subdirectories into a single
  namespace. The subdirectory structure is purely organizational — only
  the filename matters for lump matching.
- **Overlong filenames**: Doom's original lump name limit is 8 characters.
  GZDoom relaxes this, but some older tools may truncate.
- **Missing PB dependency**: Without Project Brutality loaded, most sounds
  in this pack will have no effect since nothing references them.

---

## Key References

### ZScript & Engine Documentation
- **Primary ZScript reference (stable docs):**
  <https://github.com/zdoom-docs/stable>
- **UZDoom source (versioned engine context, 4.14.3):**
  <https://github.com/UZDoom/UZDoom/tree/4.14.3>

### DECORATE & Actor Reference (ZDoom Wiki)
- **DECORATE format specifications:**
  <https://zdoom.org/w/index.php?title=DECORATE_format_specifications>
- **Action functions:**
  <https://zdoom.org/w/index.php?title=Action_functions>
- **Classes:**
  <https://zdoom.org/w/index.php?title=Classes>
- **Actor flags:**
  <https://zdoom.org/w/index.php?title=Actor_flags>
- **Actor properties:**
  <https://zdoom.org/w/index.php?title=Actor_properties>
- **Actor states:**
  <https://zdoom.org/w/index.php?title=Actor_states>
- **DECORATE expressions:**
  <https://zdoom.org/w/index.php?title=DECORATE_expressions>

### Project Brutality Source
- **PB_Staging branch (primary development branch):**
  <https://github.com/pa1nki113r/Project_Brutality/tree/PB_Staging>
- Key files to cross-reference for sound names: all `SNDINFO*` files in
  the PB repo root.

### GZDoom Sound System Documentation
- **SNDINFO:** <https://zdoom.org/wiki/SNDINFO>
- **Sound channels & attenuation:** <https://zdoom.org/wiki/A_PlaySound>

---

## File Inventory Summary

| Category | Count | Description |
|----------|-------|-------------|
| Sound files (`.ogg`, `.wav`, `.mp3`) | ~1,008 | Audio assets across all categories |
| Configuration files (`.txt`, extensionless) | 5 | `gameinfo.txt`, `SNDINFO`, `sndinfo.txt`, `Credits.txt`, `titlemap` |
| Image files (`.png`, `.jpg`) | 5 | Startup, title, logo, background graphics |
| WAD files (`.wad`) | 1 | `titlemap.wad` — title map level data |
| **Total** | **~1,020** | |
