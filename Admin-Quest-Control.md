# Admin Quest Control

Press **U** to open Admin Quest Control. Access is server-authorized through SteamID64 entries in `$profile:QuestSystem/config/admins.json`.

```json
{
  "m_AdminSteamIDs": [
    "REPLACE_WITH_STEAMID64"
  ]
}
```

## Player Progress

Select an online player and quest to:

- Assign or start a quest.
- Reset or remove a quest.
- Force a quest ready to claim for testing or recovery.

Forced completion bypasses objective validation and should be used deliberately.

## Quest Editor

- Create new quests.
- Copy an existing quest.
- Edit or delete quests live.
- Add, update, or remove multiple objectives.
- Configure IDs, text, faction, reputation requirement, repeatability, and cooldown.
- Configure fixed rewards, stats, currency, reputation changes, and weighted loot.
- Search installed vanilla and modded item/entity classnames.
- Exclude unknown, unsafe, and unfinished inventory classes from normal selection.
- Test a saved weighted table.
- Assign quests to specific NPCs.

Weighted loot settings belong to a saved quest. Save or select the quest before opening and testing its weighted table.

Editor changes are stored in `quests_admin.json`, leaving the primary quest file intact.

## NPC Editor

- Create, position, orient, enable, or delete NPCs.
- Change visible names and interaction text.
- Set survivor classname and invulnerability.
- Add outfit classnames and a hands item.
- Offer all eligible quests or assign specific quest IDs.

## Reputation

- View selected-player faction totals.
- Add or subtract reputation.
- Set an exact value.
- Reset a faction to zero.

## Reload and webhook test

**Reload Quest Configuration** applies supported profile configuration changes without a full restart. **Test Webhook** queues a Discord test event; final delivery status appears in the server script log.

## Audit log

Administrative quest and reputation actions are recorded in:

```text
$profile:QuestSystem/admin_audit.log
```

Keep this log when investigating unexpected quest or reputation changes.
