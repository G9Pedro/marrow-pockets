# Parity with upstream

Upstream: https://github.com/apace100/pockets, commit `71e7ae5af92b29f6ce62632c2058fc677fbced70`.

| Upstream | Here |
| --- | --- |
| Right click puts a stack in, counted like a bundle | `stack_clicks` and `.ItemAction`, tested |
| Right click with an empty cursor takes the front stack | tested |
| Shulker boxes and `pockets:pocket_blacklist` stay out | tested |
| Contents thrown out when the pants break | emptied before a hit that may break them, tested |
| Contents thrown out when the item on the ground is destroyed | `.ItemLost`, tested |
| Fullness line in the tooltip | `.ItemTooltip` |
| Bundle tooltip with item pictures | Minecraft's own list of a container's contents |
| Bundle weight of filled pants | a left click with a bundle does not take filled pants, tested |
| Blue fill bar | `item_mark_container_bar`, filled as Minecraft fills a bundle; hidden while the durability bar shows |
| Bundle sounds | the same sounds, at one pitch |

## Different

- The contents are kept in the pants' `minecraft:container` component, not in upstream's own data.
- Every item in `pockets:has_pockets` gets pockets; upstream also asks that it is armor.
- A beehive or bee nest with any stored data fills the pockets; upstream looks for bees.
- With empty pockets, an empty cursor picks the pants up.

## Not verified

In particular: the click in a real inventory (the client may swap the stacks for a moment before the server corrects it), and a hit that lands in the same tick as a click that fills near broken pants.
