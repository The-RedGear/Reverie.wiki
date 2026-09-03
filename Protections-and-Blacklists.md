# Protections and Blacklists

Reverie is designed to provide creative freedom without transferring creative advantages into Survival.

## Player-state protections

- The complete waking player state is saved before entry.
- A second independently persisted recovery snapshot is flushed to world storage before the dream inventory is cleared.
- Waking game mode, position, inventory, armor, selected slot, experience, and supported modded equipment are restored on awakening.
- XP gain and level changes are blocked in Reverie.
- Food remains full with zero saturation and exhaustion gain.
- Active potion and status effects are cleared on entry and awakening.
- Player damage and player-versus-player damage are canceled.
- Vanilla and third-party advancement progress is blocked. Reverie's own three onboarding advancements are allowed.

## World protections

- Explosion visuals and sounds may occur, but explosions cannot destroy blocks.
- Nether portal creation, End portal activation, and unauthorized dimension travel are blocked.
- Falling into the void awakens rather than killing the player.
- Illegal block states are rejected at the dimension level, including many automated and schematic placement paths.
- Schematics and automated placement still pass through Reverie's restrictions.

## Illegal items and blocks

The blacklist combines two datapack tags with persistent per-world operator overrides:

- `#reverie:unusable_in_reverie` for blocks
- `#reverie:unusable_in_reverie` for items

The default list focuses on portals, shared or remote storage, chunk loading, admin tools, and anything else that could carry dream resources into survival or bypass the rules.

Blocked content is removed wherever it appears in the Reverie, including player inventories, equipment, Curios and Accessories slots, containers, and dropped items.

## Dynamic overrides

`/reverie blocklist add <id>` blocks both forms when an identifier exists as a block and item. Adding an entry immediately starts one incremental audit of loaded Reverie chunks. `hand` may replace the identifier when an operator is holding the desired item.

`/reverie blocklist remove <id>` creates an explicit allow override, including over a matching datapack-tag entry. Use `/reverie blocklist list` to see additions and removals.

## Loaded-chunk purge

The audit scans only currently loaded Reverie chunks. It runs in configurable batches and never loads terrain simply to scan it.

Recurring audits are disabled by default. Operators may start one incremental pass with `/reverie purge run` or use `/reverie purge force` for a synchronous pass. A force pass can temporarily pause a server with many loaded chunks.
