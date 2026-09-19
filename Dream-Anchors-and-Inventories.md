# Dream Anchors and Inventories

Dream Anchors turn a temporary arrival point into a persistent project location.

## Creating an anchor

1. Enter the Reverie.
2. Use a Respawn Anchor block on a Dreamweaver's Bed.
3. The bed becomes a permanent Dream Anchor.

Sneak-use a Respawn Anchor block on the anchored bed to remove its anchor status. The bed remains in place and keeps its owner.

Anchored beds use a pearled shimmer. Holding a Dreamweaver's Bed in a covered Overworld area shows guidance particles and identifies the anchor that bed will use. Named anchors show their name; unnamed anchors show their coordinates.

Reverie arrival beds inherit the owner of the Overworld bed that created them. Anchoring an unclaimed bed claims it for the player creating the anchor. That ownership remains attached if the anchored bed is broken and picked up.

## Coverage

An anchor covers a 5×5-chunk region centered on its Reverie chunk. Overworld Dreamweaver's Beds at matching coordinates inside that region connect to the anchor instead of creating another temporary arrival bed.

Creating an anchor whose region overlaps another requires confirmation. When more than one anchor covers an Overworld bed, Reverie chooses the horizontally closest anchor. That choice controls both the arrival location and the saved Dream Inventory.

## Naming anchors

Use a [[renamed Name Tag|Name-Tag]] on a Dream Anchor to name it. The name appears in Jade, overlap warnings, and the Overworld guidance for beds inside its region. Only the bed owner or an administrator can rename it.

## Dream Inventories

When `anchorScopedInventories` is enabled:

- Each player and anchor combination has a separate saved Creative inventory.
- Returning through a bed connected to the same anchor restores that project's inventory.
- Entering through another anchor loads a different inventory.
- Curios and Accessories functional and cosmetic slots are included when those mods are installed.
- A guest using another player's bed does not receive persistent creative-inventory access.
- Unanchored beds can use a [[Dream Imprint created with a Book|Book]] as their starting inventory.

Dream Inventories never replace the waking-inventory backup. They exist only inside Reverie.

The [[Recovery Compass]] lists saved anchors. Selecting one travels to it; shift-clicking it loads that anchor's saved Dream Inventory.

## Moving and removing anchors

An anchored bed may be moved within the Reverie, but unlink it first so the saved anchor record remains consistent. Operators can inspect and remove records with `/reverie anchors list`, `/reverie anchors remove <pos>`, and `/reverie cleanup`.
