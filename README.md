# Doc's Sound Pack for Project Brutality

A high-quality sound replacement pack for
[Project Brutality](https://github.com/pa1nki113r/Project_Brutality/tree/PB_Staging),
the gameplay overhaul mod for classic Doom. Originally based on
Ravik's Badass Sounds.

> *"High Quality sounds to give your ears a satisfying punch."*

---

## What's Included

Over **1,000 hand-picked sounds** sourced from dozens of games and
original recordings, covering every major audio category in Project
Brutality:

- **Weapons** — Pistols, shotguns, rifles, plasma, BFG variants,
  flamethrower, railgun, minigun, melee, explosives, and more
- **Combat** — Bullet impacts on multiple surface types, ricochets,
  shell casings, magazine drops, atmospheric gunfire
- **Player** — Doomguy voice lines, fists, kicks, climbing, jumping,
  helmet sounds
- **Footsteps** — 17 terrain types including dirt, metal, carpet, gravel,
  lava, water, wood, tile, rock, and slime
- **Environment** — HD doors, switches, teleporters, barrel explosions,
  breaking glass, water splashes
- **UI & Menus** — Pickup sounds, menu navigation, PDA interface,
  level-end stat screen music
- **Title screen** — Custom startup splash, logo, and music

---

## Requirements

- [GZDoom](https://zdoom.org/downloads) or
  [UZDoom](https://github.com/UZDoom/UZDoom) (latest recommended)
- A Doom IWAD (`doom2.wad`, `doom.wad`, or
  [Freedoom](https://freedoom.github.io/))
- [Project Brutality](https://github.com/pa1nki113r/Project_Brutality/tree/PB_Staging)

---

## Installation

1. Download or clone this repository.
2. Load it **after** Project Brutality in your source port or launcher.

### Command Line

```
gzdoom -iwad doom2.wad -file ProjectBrutality.pk3 "Doc's Sound Pack for Project Brutality"
```

### With a Launcher

If you use a front-end like [DoomRunner](https://github.com/Youda008/DoomRunner),
[ZDL](https://zdl.vectec.net/), or SSGL, add this pack as an additional
mod **below** Project Brutality in the load order.

---

## Sound Categories at a Glance

```
Sounds/
├── Combat/
│   ├── Atmosphere/        Distant & ambient gunfire (exterior/interior)
│   ├── Casing/            Shell drops, empty mags, iron sights
│   ├── Impact/            Bullet hits on dirt, gravel, metal, water, wood
│   ├── Ricochet/          Bullet ricochet effects
│   └── Weapons/           Fire, reload, and mechanism sounds per weapon
│       ├── BFGs/              Shotguns/          Plasma Rifles/
│       ├── Pistol caliber/    Rifle caliber/     Railgun/
│       ├── Explosive/         Flamethrower/      CryoRifle/
│       ├── Minigun & Nailgun/ Grenades & Mines/  Melee/
│       └── Demon & Nazi weapons/
├── Doomguy and Marines/   Player voice and action sounds
├── Footstep/              17 terrain types
├── HD/                    Doors, switches, teleporters
├── Items/                 Pickups (armor, health, ammo, keys, powerups)
├── Menu/                  UI interaction sounds
├── PDA/                   PDA interface & stat screen music
└── Sounds Effects/        Barrels, explosions, glass, water
```

---

## Credits

### Contributors

- **Doc** — Current maintainer, sound implementation and curation
- **Ravik** — Original author (Ravik's Badass Sounds)
- **PC1073** — Original concept (pack continued with permission)
- **TiberiumSoul** — Sound contributions (RIP)
- **Wolvexus** — Sound contributions
- **JM2090** — Armor2 script assistance
- **Jp_valle20/Doom** — Modified titles and low health mod
- **Xortt** — Bullet Time X mod
- **Generic name guy** — Flashlight++ mod

### Sound Sources

Audio sourced from over 100 games, mods, and libraries including:
DOOM (classic through Eternal), Battlefield series, Call of Duty series,
Escape From Tarkov, Fallout series, Half-Life series, Halo, Insurgency:
Sandstorm, Metro Exodus, S.T.A.L.K.E.R. series, and many more.

See [Credits.txt](Credits.txt) for the full list.

---

## License & Modder's Etiquette

This is a community add-on for Project Brutality. If you wish to use
assets from this pack in your own work:

- Ask for permission when possible.
- Always credit original authors.
- If asked to remove something, do so without issue.
- See the [Project Brutality README](https://github.com/pa1nki113r/Project_Brutality/tree/PB_Staging#add-ons-and-mods)
  for the full modder's etiquette guidelines.
