# Dreamweaver's Bed

The Dreamweaver's Bed is how players enter and leave the Reverie.

The player who places a bed owns it. Its last available place is reserved for that owner, and the owner never pays the guest entry cost. Other players can still share it when the configured capacity allows.

Sneak-use an Overworld bed to check whether it is yours and see its current occupancy and capacity without entering.

It behaves like a bed when placed. Breaking either half drops it, even by hand, and axes mine it faster. Dreaming does not change your respawn point.

## Transitions

- Entry produces a wind-charge gust at the waking and arrival locations.
- Entry plays a random variation from `entity.breeze.idle_ground`.
- Awakening plays a random variation from `entity.breeze.slide`.
- Dream effects are cleared on both sides of the transition.

## Shared beds

An Overworld bed can support multiple simultaneous dreamers up to `maxDreamersPerBed`.

When the bed is already occupied, a Survival guest must hold the configured `sharedBedCostItem`. The item is consumed only when `consumeSharedBedCost` is enabled. Creative players do not pay the guest cost.

Everyone entering through the same Overworld bed shares one arrival bed. The temporary arrival bed remains until the final linked dreamer leaves. Its automatic removal does not drop an item.

If the owner awakens or logs out inside the Reverie, guests receive a 60-second countdown before they are safely awakened. The countdown is cancelled if the owner returns to the same bed's active dream session before it expires. An offline owner does not allow new guests to enter.

An occupied Overworld bed receives a pearled visual effect and displays its current dreamers to nearby players. The owner's name is highlighted while guest names remain white; players do not need to aim at the bed to see them.

## Destruction and fallback

Breaking the waking bed removes its temporary Reverie counterpart. When someone awakens, Reverie uses Minecraft's normal bed exit search to find solid footing and clear standing space beside the bed. If the bed is missing or every exit is obstructed, the player returns to their valid respawn point, respawn anchor, or world spawn instead.

## Ownership

The first player to use an unowned waking bed becomes its recorded owner. Ownership affects persistent anchor-inventory access and can be transferred by an operator with `/reverie bed owner <player>` while looking at the bed.
