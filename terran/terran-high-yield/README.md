# Terran High-Yield

![Terran High-Yield Production](images/cover-production.jpg)

Three X4: Foundations mods (game version 9.00+) that let a Terran player build **denser**:
bigger production modules, bigger storage and bigger haulers, each unlocked by research at your
Player HQ. Each mod works on its own, and they pair well.

| Mod | What it adds | Steam Workshop |
|---|---|---|
| **Terran High-Yield Production** | Mk2 (4x) and Mk3 (8x) versions of the eight Terran production modules and the Terran Scrap Recycler | [Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3849173808) |
| **Terran High-Capacity Storage** | Mk2 to Mk5 (2x to 16x) Terran container, liquid and solid storage, in S, M and L | [Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3849174051) |
| **Terran Sol-Class Haulers** | Ceres (2x), Ganymede (8x) and Jupiter (16x) hold versions of the Okinawa and Hokkaido | [Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3849174152) |

**You need the Cradle of Humanity DLC** for all three, and a Player HQ to do the research.

![The research lines at the HQ](images/research-tree.jpg)

## How it works

Denser, not stronger. A tier-N module or ship is N standard ones in one: output, inputs,
workforce, hull, price and build cost all scale with the tier. Cycle times, speed and equipment
stay vanilla. Mining ships mine at the vanilla rate; a bigger hold just means fewer trips.

Everything is player-only: no faction sells or builds these, and the vanilla modules and ships
are unchanged. The blueprints are granted the moment a research completes.

### Production (`terran_hiyield_core`)

High-Yield Mk2 and Mk3 versions of Computronic Substrate, Energy Cells, Medical Supplies,
Metallic Microlattice, MREs, Protein Paste, Silicon Carbide and Stimulants production, plus
(since 1.02) the Terran Scrap Recycler, which turns scrap metal into Computronic Substrate and
Silicon Carbide. Only the Terran recycler is included, not the Commonwealth one.

| Research | Cost | Time |
|---|---|---|
| High-Yield Production Mk2 | 9,700 computronic substrate, 100,000 metallic microlattice, 10,600 silicon carbide (about 100 M credits) | 15 min |
| High-Yield Production Mk3 (needs Mk2) | 48,300 / 500,000 / 53,000 (about 500 M) | 30 min |

### Storage (`terran_hiyield_storage`)

36 modules: Mk2 (2x), Mk3 (4x), Mk4 (8x) and Mk5 (16x) of each Terran container, liquid and solid
storage in S, M and L. An L container storage holds 1,000,000 m³ in vanilla and 16,000,000 m³ at Mk5.

| Research | Cost | Time |
|---|---|---|
| Mk2 | 2,400 / 25,000 / 2,700 (about 25 M) | 15 min |
| Mk3 | 12,100 / 125,000 / 13,300 (about 125 M) | 30 min |
| Mk4 | 24,200 / 250,000 / 26,500 (about 250 M) | 1 h |
| Mk5 | 48,300 / 500,000 / 53,000 (about 500 M) | 2 h |

### Haulers (`terran_hiyield_ships`)

| Ship | Vanilla hold | Ceres / Ganymede / Jupiter |
|---|---|---|
| Okinawa (L container freighter) | 42,000 m³ | 84,000 / 336,000 / 672,000 m³ |
| Hokkaido Mineral and Hokkaido Gas (L miners) | 51,300 m³ | 102,600 / 410,400 / 820,800 m³ |

| Research | Cost | Time |
|---|---|---|
| Ceres | 9,700 / 100,000 / 10,600 (about 100 M) | 15 min |
| Ganymede | 96,600 / 1,000,000 / 106,000 (about 1 billion) | 1 h |
| Jupiter | 193,000 / 2,000,000 / 212,000 (about 2 billion) | 2 h |

Costs are computronic substrate / metallic microlattice / silicon carbide. Each tier needs the
one before it. Your HQ needs container storage for the research wares: the big haulers need up
to about 16 M m³, which is where the storage mod comes in.

## Install

Easiest: subscribe on the Steam Workshop (links above).

Manual: copy the mod folder(s) you want (`terran_hiyield_core`, `terran_hiyield_storage`,
`terran_hiyield_ships`) into `X4 Foundations/extensions/`, so you end up with e.g.
`extensions/terran_hiyield_core/content.xml`.

**Safe to add to an existing game.** The research shows up in your HQ menu after loading.
**Don't remove them from a game where you've used them**: modules and ships built from them would
disappear. Since Production 1.03, Storage 1.02 and Haulers 1.02, saves no longer require them, so
the game will **not** warn you if they're missing.

Use either the Workshop version or a manual copy, not both at once.

## Tested

I tested all three in my own game: the production and storage modules, all nine research lines
and their blueprints (including adding the mods to an existing save), building the haulers, and
the packed Workshop build. All 14 game languages are included; the extra ones are
machine-assisted, and module and ship names come from the game's own text, so they match your
language. Only English was checked in game. The Scrap Recycler added in 1.02 has not been
tested in game yet.

## License

[CC BY 4.0](../../LICENSE). Use it, change it, put it in your own mods or modpacks. Just give me
(**Midnight**) credit.

## Credits

- **Midnight**: that's me. The idea, the design, the balance and the testing.

## AI use statement

The idea, the design, the balance and every decision about how it should work are mine, and I
did the in-game testing. I used an AI assistant (Claude, by Anthropic) to build it: it wrote the
generator scripts that produce the modules, ships, research and text from my rules, checked
everything against the unpacked game data with validation tools, and did the translations. The
cover images are made from my own screenshots. There's no AI-generated voice in the mods.

## Disclaimer

These are unofficial fan mods. They aren't affiliated with or endorsed by Egosoft. X4: Foundations
is a trademark of Egosoft GmbH. This folder only contains my own mod files, not any game data.
