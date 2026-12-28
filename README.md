# Pockets (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Pockets in the game](./docs/cover.webp)

![takenout](./docs/takenout.webp)
<!-- /pictures -->

Unofficial Marrow port of [Pockets](https://github.com/apace100/pockets) by Apace (MIT), for Minecraft `26.4.1` and Marrow `0.3.17`.

Not made by, endorsed by, or affiliated with the upstream author or Mojang Studios.

## What this mod does

Leather pants have pockets with the room of a bundle.

- Right click the pants in an inventory with a stack to put it in.
- Right click them with an empty cursor to take the front stack out.
- The tooltip lists what is inside and how full the pockets are.
- What is inside is thrown out when the pants break, and when they are destroyed on the ground.

Data packs choose the items with upstream's tags `pockets:has_pockets` and `pockets:pocket_blacklist`.

## Install

In the Marrow launcher, or `marrow add pockets`.

## Status

Its in-game test, [`tests/e2e/pockets.json`](./tests/e2e/pockets.json), passes in the real Minecraft 26.4.1.

Passes the `SimHost` tests, `check --strict-wiring`, `pack`, a full compile and a short fuzz.

## Better than the original

- **Empty pockets do not get in the way.** A right click with an empty cursor picks the pants up as usual when nothing is inside. Upstream swallows the click.

## Limits

- The pockets are emptied **before** a hit that may break the pants, so this can happen one hit early.
- Pants worn out by something other than damage to their wearer (for example another mod) lose their contents.
- Damaged pants show Minecraft's durability bar and no blue fill bar. The original shows both.
- As upstream: repairing two pairs in a crafting grid, grindstone or anvil keeps at most one pair's contents.
- Does not work in the creative inventory's own item screen.

## License

Port code is MIT (`LICENSE`). The upstream license is in `LICENSE-UPSTREAM`. See `THIRD_PARTY_NOTICES.md`.
