# Commands

All Reverie commands require permission level 2. Player names, registry identifiers, entity identifiers, and positions use Minecraft's normal tab completion where applicable.

## Player and session safety

| Command | Purpose |
|---|---|
| `/reverie awaken <player>` | Safely awaken an online player using the normal restoration path. |
| `/reverie sessions list` | List active dreamers, elapsed time, waking/dream beds, and persistent-inventory state. |
| `/reverie audit <player>` | Inspect one player's session, dimension, beds, owner, inventory mode, elapsed time, and recovery state. |

## Recovery

| Command | Purpose |
|---|---|
| `/reverie recovery status <player>` | Show whether a waking snapshot exists, whether it represents an active dream, and whether rollback is available. |
| `/reverie recovery restore <player>` | Restore the latest waking backup. Reverie first captures the player's current state as a rollback. |
| `/reverie recovery rollback <player>` | Undo an accidental recovery restore using the automatically captured pre-restore state. |
| `/reverie recovery history <player>` | Show recent recovery activity for a player. |

Recovery commands require the target player to be online.

## Block and item list

| Command | Purpose |
|---|---|
| `/reverie blocklist add <id>` | Persistently block a registered block/item identifier. |
| `/reverie blocklist add hand` | Block the item held in the operator's main hand and its block form when applicable. |
| `/reverie blocklist remove <id>` | Persistently allow an identifier, overriding a built-in tag entry. |
| `/reverie blocklist remove hand` | Allow the held item and its block form when applicable. |
| `/reverie blocklist list` | List additions and explicit removals for blocks and items. |

Adding a new entry starts one incremental loaded-chunk audit immediately.

## Mob list

The mob list is a **deny list**: every registered mob is allowed unless listed.

| Command | Purpose |
|---|---|
| `/reverie moblist add <id>` | Add an entity type to the denied list. |
| `/reverie moblist remove <id>` | Remove an entity type from the denied list. |
| `/reverie moblist list` | Show all denied entity types. |

## Anchors, beds, and inventories

| Command | Purpose |
|---|---|
| `/reverie anchors list` | List all registered Dream Anchor positions. |
| `/reverie anchors remove <pos>` | Remove an anchor record at a loaded position and clear its visual state. |
| `/reverie bed owner <player>` | Transfer the Overworld Dreamweaver's Bed currently under the operator's crosshair to an online player. Range is six blocks. |
| `/reverie bed permission <default\|private\|public>` | Change access for the Overworld bed under the operator's crosshair. Default keeps the normal owner-first rules. |
| `/reverie bed invite <player>` | Invite a player to the targeted bed. |
| `/reverie bed uninvite <player>` | Remove a player's invitation from the targeted bed. |
| `/reverie bed host set <player>` | Assign an online player as the targeted bed's temporary active host. |
| `/reverie bed host reset` | Return hosting responsibility to the targeted bed's owner. |
| `/reverie inventory clear <player> <anchor>` | Delete one player's saved Dream Inventory for a loaded anchor position. |
| `/reverie cleanup` | Remove stale bed-owner, bed-link, temporary-bed, and anchor records whose blocks no longer exist. |

Bed access commands act on the Overworld Dreamweaver's Bed the operator is looking at.

## Purging

| Command | Purpose |
|---|---|
| `/reverie purge run` | Start or restart one incremental audit of all currently loaded Reverie chunks. |
| `/reverie purge status` | Display running state, loaded/remaining chunks, inspected positions, and removals. |
| `/reverie purge stop` | Stop the active incremental audit. |
| `/reverie purge force` | Synchronously audit all currently loaded Reverie chunks. May cause a temporary pause. |

## Diagnostics and configuration

| Command | Purpose |
|---|---|
| `/reverie config show` | Display the active bed, inventory, Dream Time, cage, and purge settings. |
| `/reverie doctor` | Validate the dimension and configuration, then summarize sessions, recovery safety, access overrides, notifications, audit status, and optional integrations. |

## Dream Time and Reverie lighting

Clock previews are personal. Operators retain exact control over the Reverie's default lighting and can adjust player Dream Time.

| Command | Purpose |
|---|---|
| `/reverie time query` | Show the current Reverie time. |
| `/reverie time add <player> <minutes>` | Add Dream Time to a player. |
| `/reverie time remove <player> <minutes>` | Remove Dream Time from a player. |
| `/reverie time day` | Use early daylight. |
| `/reverie time noon` | Return to the default bright lighting. |
| `/reverie time night` | Use nighttime lighting. |
| `/reverie time midnight` | Use the darkest nighttime lighting. |
| `/reverie time set <ticks>` | Freeze the lighting at an exact time from 0 through 23999. |
| `/reverie time reset` | Reset the Reverie to noon. |
