# Recovery and Troubleshooting

## Item-safety model

Before entering a dream, Reverie saves the player's waking state and writes a separate recovery backup to disk before clearing anything.

Normal awakening:

1. Saves an authorized anchor-scoped Dream Inventory when applicable.
2. Clears all temporary vanilla and supported modded dream slots.
3. Restores the waking state.
4. Marks the recovery snapshot complete but retains it for administrative recovery.

## Emergency commands

Start with:

```text
/reverie doctor
/reverie audit <player>
/reverie recovery status <player>
```

If the player is still in an active session, prefer:

```text
/reverie awaken <player>
```

If normal awakening cannot restore the correct state:

```text
/reverie recovery restore <player>
```

That command first records the player's current state. If the restore was incorrect, reverse it with:

```text
/reverie recovery rollback <player>
```

Do not repeatedly run restore/rollback without taking a world backup.

## Common issues

### The dimension is missing

Run `/reverie doctor` and inspect the server log. Confirm the same current Reverie JAR is installed on server and client. Remove duplicate/older JARs and restart.

### A player cannot enter

Check that the bed is in the Overworld, the second click occurs within five seconds, the bed is below capacity, the guest holds the configured cost, and no sleep-preventing monster is nearby. Creative players bypass the monster and guest-cost checks.

### A cage skips a range

Use an empty **main hand** while sneaking. Current versions restrict the interaction to the main hand so one click changes exactly one charge.

### An illegal block already exists

Adding it to the blocklist automatically starts an incremental loaded-chunk audit. Use `/reverie purge status`. For an immediate maintenance-window scan, use `/reverie purge force`.

### An optional-slot effect remains active

Confirm the item is actually absent from both functional and cosmetic Curios/Accessories slots, then relog. Run `/reverie audit <player>` and include the relevant mod versions in a bug report.

## Reporting bugs

Use the [GitHub issue tracker](https://github.com/The-RedGear/Reverie/issues). Report inventory-duplication or item-loss exploits privately through [GitHub Security Advisories](https://github.com/The-RedGear/Reverie/security/advisories/new).
