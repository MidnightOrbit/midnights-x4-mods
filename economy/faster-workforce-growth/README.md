# Faster Workforce Growth

![Faster Workforce Growth x10](images/cover-x10.jpg)

X4: Foundations mod (game version 9.00+) that makes station workforce grow faster. It comes in
four strengths; pick one.

| Variant | Base growth per 10-minute tick | Steam Workshop |
|---|---|---|
| **x2** (`faster_workforce_x2`) | 20 → 40 workers | [Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3849858876) |
| **x5** (`faster_workforce_x5`) | 20 → 100 workers | [Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3849858961) |
| **x10** (`faster_workforce_x10`) | 20 → 200 workers | [Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3849858994) |
| **Cheat** (`faster_workforce_cheat`) | 20 → 100,000 workers: stations staff up almost at once | [Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3849859030) |

## How it works

It changes one number: the base workforce growth rate in `libraries/parameters.xml`. The game's
own bonuses for habitat space and sector population still apply on top, as a percentage of that
base. You can see it in game: hover over **Expected change** in a station's Workforce panel, and
the first line, **Base Growth**, shows the new value.

Good to know:

- Habitat space, food and medical supplies still limit your workforce. It just gets there faster.
- A station grows to the workers its production needs. Tick **Fill whole habitat** in the
  station's Workforce panel to fill every habitat.
- It affects **all** stations, NPC included.

## Install

Easiest: subscribe on the Steam Workshop (links above).

Manual: copy **one** variant folder into `X4 Foundations/extensions/`, so you end up with e.g.
`extensions/faster_workforce_x10/content.xml`.

**Use only one variant at a time.** Safe to add or remove mid-game: saves don't require it.

## Compatibility

It changes only the base workforce growth rate. Another mod that changes the same value will
conflict, and whichever loads last wins.

## Tested

I tested x10 in my own game: Base Growth showed +200 (vanilla +20). x2, x5 and the cheat are the
same one-line change with a different number and were not tested separately.

## License

[CC BY 4.0](../../LICENSE). Use it, change it, put it in your own mods or modpacks. Just give me
(**Midnight**) credit.
