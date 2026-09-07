# Persistence and Upgrades

The quest system stores player state in:

```text
$profile:QuestSystem/players/<SteamID64>.json
```

Saved state includes active quest progress, objective counts, accepted timestamps, cooldowns, completed quest IDs, XP, faction reputation, claimed milestone IDs, and tracked package generations.

Progress has been tested through reconnects, repeated server restarts, and interrupted connections.

## Before updating

1. Stop the server.
2. Back up the entire `$profile:QuestSystem` directory.
3. Keep the `players` directory to preserve progress and reputation.
4. Keep or carefully merge active server configuration.
5. Never overwrite a configured private webhook file with a public example without preserving the server's intended settings.
6. Review release notes and classname migration information.

## Admin editor data

Admin Quest Control stores edited definitions in `quests_admin.json`. These definitions override matching base quest IDs. Deletion markers preserve live editor deletions across reloads and restarts.

Do not delete the admin overlay unless you intend to discard admin-created or overridden quests.

## Safe backups

Back up at minimum:

```text
$profile:QuestSystem/config
$profile:QuestSystem/players
$profile:QuestSystem/admin_audit.log
```

Use timestamped copies before major edits or Workshop updates.

## When a restart is required

- Normal supported JSON changes: use **Reload Quest Configuration** or restart.
- Packed script, layout, `config.cpp`, or string-table changes: repack and restart server/clients as appropriate.
- Workshop binary update: ensure server and clients use the same version and signature key.

## Do not reset player data casually

Deleting the `players` directory removes saved quest progress, completed history, reputation, and milestone claims. It is not a normal update step.
