# Road to Elysium

![Road to Elysium](images/cover.jpg)

An X4: Foundations mod (game version 9.00+). Six new sectors lead out of Sol, past Mercury, to
**Elysium of Light**: a sunlit, unclaimed star system, rich in resources and waiting for someone to
call it home.

**Get it on the Steam Workshop:** https://steamcommunity.com/sharedfiles/filedetails/?id=3848135062

**You need the Cradle of Humanity DLC, and a new game.**

## Where to start

The road begins in **Mercury**. A new accelerator there takes you to **First Flight**, the last
Terran outpost, and from there the road runs outward to Elysium of Light.

The road is not empty. The Xenon got there first, and they never left. Scout carefully, and bring
a capable fleet before you try to take Elysium.

*Midnight Star is my favourite sector. No bias whatsoever. I'm just Midnight.*

| | |
|---|---|
| ![Elysium of Light](images/01-elysium-of-light.jpg) | ![The six new sectors on the map](images/02-map-six-new-sectors.jpg) |
| ![First Flight](images/03-first-flight.jpg) | ![Midnight Star](images/04-midnight-star.jpg) |
| ![Midnight Star](images/05-midnight-star-2.jpg) | ![Willing Sacrifice](images/06-willing-sacrifice.jpg) |
| ![Willing Sacrifice](images/07-willing-sacrifice-2.jpg) | ![Dark Waters](images/08-dark-waters.jpg) |
| ![Shore of Infinity](images/09-shore-of-infinity.jpg) | ![Elysium of Light](images/10-elysium-of-light-2.jpg) |

## Install

Easiest: subscribe on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3848135062).

Manual: copy the `road_to_elysium` folder into `X4 Foundations/extensions/`, so you end up with
`extensions/road_to_elysium/content.xml`. Use either the Workshop version or a manual copy, not both.

**New game required.** The sectors are created when a new game starts, so adding the mod to an
existing save won't add them. **Don't remove it from a running game**: saves made with it need it,
and the game will tell you so if it's missing.

## Compatibility

It adds new content only and changes no existing values, so it works alongside most mods, including
overhauls and other sector mods. It may clash with a mod that places its own sectors in the empty
area beyond Mercury, or one that replaces Mercury's sector. The Xenon guardians use the standard
Xenon ships, so mods that change those ships change the guardians too.

## License

My own work here (the sector design, the XML and the planet textures I made) is
[CC BY 4.0](../../LICENSE): just credit **Midnight**. Two parts are not mine to license:

- **Egosoft files.** The sky meshes in `assets/environments/cluster/` (the `mo_cluster_*_data`
  folders and `.ANI` files) and the backdrop definitions are copied from X4: Foundations and the
  Cradle of Humanity DLC, and adapted.
  They remain Egosoft's (© Egosoft GmbH) and are included only so the mod works; they are not
  covered by CC BY 4.0.
- **Planet and cloud textures** are derived from [Solar System Scope](https://www.solarsystemscope.com/textures/)
  textures, CC BY 4.0. See [CREDITS.txt](road_to_elysium/CREDITS.txt).

## Credits

- **Midnight**: that's me. The idea, the sectors, the names and the testing.
- **Solar System Scope**: the source textures for the planets and clouds (CC BY 4.0).
- **Egosoft**: the sky meshes the backdrops are built on.

## AI use statement

The idea, the sector layout, the names, the look and every decision are mine, and I did the
in-game testing. I used an AI assistant (Claude, by Anthropic) to build it: it wrote the map,
backdrop and guardian XML from my design, generated the planet textures from the Solar System Scope
sources, and checked everything against the unpacked game data with validation tools. The
screenshots are from my own game. Sector names use the game's own voiced names, so there's no
AI-generated voice.

## Disclaimer

This is an unofficial fan mod. It isn't affiliated with or endorsed by Egosoft. X4: Foundations
is a trademark of Egosoft GmbH.
