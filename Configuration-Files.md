# Configuration Files

Active server configuration is stored under `$profile:QuestSystem/config`.

| File | Purpose |
| --- | --- |
| `admins.json` | SteamID64 accounts authorized to use the admin interface |
| `quests.json` | Primary quest definitions |
| `quests_extra.json` | Optional additive quest pack |
| `quests_admin.json` | Overlay created by the in-game Quest Editor |
| `quests_admin_backup.json` | Backup of the admin quest overlay |
| `npcs.json` | NPC definitions, equipment, positions, and quest assignments |
| `npcs_backup.json` | NPC editor backup |
| `reputation.json` | Reputation master switch and milestone definitions |
| `rewards.json` | Reward-cache cleanup behavior |
| `webhooks.json` | Private Discord webhook configuration |

Player state is stored separately under `$profile:QuestSystem/players`.

## Configuration precedence

`quests.json` provides the primary definitions. `quests_extra.json` can add optional quest packs. Changes created in Admin Quest Control are saved to `quests_admin.json` and override matching quest IDs without rewriting the primary file.

Deleting a base quest through the editor stores a stable-ID deletion marker so it stays deleted after reloads and restarts while preserving player history.

## Editing rules

- Back up `$profile:QuestSystem` first.
- Stop the server before manual edits whenever possible.
- Use valid JSON with double-quoted field names and strings.
- Keep quest IDs, objective IDs, NPC IDs, and milestone IDs unique.
- Use exact case-sensitive DayZ classnames.
- Do not edit a player's JSON while that player is online.
- Do not publish `webhooks.json` after adding a real webhook URL.

## Applying changes

Use **Reload Quest Configuration** for supported configuration changes. Restart the server if a change does not apply cleanly or involves packed mod content.

Changes to a packed `stringtable.csv`, script, layout, `config.cpp`, or model require repacking the client PBO and restarting DayZ clients.

## Extras directory

The Workshop package's `Extras` directory is documentation and templates. Files there are not loaded automatically. Copy or merge only the examples you need into the active profile configuration.
