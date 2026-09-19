# Compatibility and Administration

## Curios and Accessories

Reverie supports functional and cosmetic slots from both Curios and Accessories. Waking equipment is stored with the rest of the player's inventory, and anchored Dream Inventories remember their own equipped items.

Neither mod is required. Support activates when one is installed.

## Jade and JEI

Jade can show a Dreamweaver's Bed owner, current dreamers, capacity, special access rules, anchor and Starbound status, and the viewing player's Dream Time or Drowsiness. A Reverie-side bed uses the live information from the linked Overworld bed. Ordinary default access and temporary-bed labels are hidden to keep the display concise.

JEI adds short information pages for Dreamweaver's Beds and Figment Cages, including Dream Anchor and Dream Time guidance.

Both integrations are optional. Reverie runs normally without either mod.

## Dedicated servers

- Install the same Reverie version on server and clients.
- Server configs are stored per world.
- All `/reverie` commands require permission level 2.
- Run `/reverie doctor` after changing the mod list or registry-ID configuration.
- Prefer incremental purges during normal play and reserve force purges for maintenance windows.

## Persistent world data

Reverie stores separate records for:

- Active player sessions
- Waking recovery snapshots and rollback state
- Dream Anchors
- Waking-to-dream bed links and occupants
- Bed ownership
- Bed access policies, invitations, and temporary hosts
- Anchor-scoped Dream Inventories
- Figment Cage positions and ranges
- Block/item allow/deny overrides
- Mob deny-list overrides
- Dream Time, Drowsiness, and Starbound status
- Dream Imprints
- Recovery Compass destinations and bookmarks
- Recovery history

When enabled in the server configuration, Reverie also writes a concise audit trail for important transitions, recovery actions, and administrative bed changes.

Current saves include an explicit schema version. Older pre-versioned 0.1.0 data is read with default-safe handling for absent fields and malformed entries are ignored where applicable rather than failing the world load.

## Maintenance routine

1. Back up the world.
2. Run `/reverie doctor`.
3. Review `/reverie sessions list` and active recovery snapshots.
4. Run `/reverie cleanup` to remove stale bed/anchor records.
5. Run `/reverie purge run` and monitor `/reverie purge status`.
6. Update the mod only after all players have awakened when possible.

## Source and support

- [Source repository](https://github.com/The-RedGear/Reverie)
- [Issue tracker](https://github.com/The-RedGear/Reverie/issues)
- [Security reports](https://github.com/The-RedGear/Reverie/security/advisories/new)
