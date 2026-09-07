# Troubleshooting

## Start with the first error

Use the server script log and locate the first relevant `DZ_QuestSystem` error. Later errors or crashes may be fallout from the original failure.

Confirm the log includes:

```text
[DZ_QuestSystem] Runtime version 1.0.0
```

## Client cannot join

- Confirm CF and the quest system are loaded by both server and client.
- Confirm CF loads first.
- Copy the current `.bikey` to the server `keys` folder.
- Confirm the Workshop versions match.
- Remove obsolete duplicate PBOs or old keys from prior test builds.

## Admin menu does not open

- Use **U**.
- Confirm the exact SteamID64 is in `admins.json`.
- Validate the JSON.
- Reload/restart after changing authorization.
- Check the audit and script logs for authorization messages.

## Quest is missing

- Validate `quests.json`, `quests_extra.json`, and `quests_admin.json`.
- Check for duplicate IDs or an admin deletion marker.
- Confirm reputation is high enough.
- Check repeatability and cooldown.
- For NPC-specific quests, interact with the configured source NPC.
- Confirm the selected NPC offers all quests or includes the quest ID.

## Objective does not progress

- Confirm the objective type is one of the eleven supported values.
- Verify the exact target classname or action ID.
- Confirm the player accepted the quest.
- For collection, keep the item in player inventory.
- For NPC delivery, use the configured target NPC and required quantity.
- For location, verify map X/Z coordinates and radius; height is ignored.
- For AI, verify the matching supported provider is installed and working.
- For crafting, verify the configured value is the produced output classname.

## Rewards do not appear

- Confirm classnames exist and quantities align with their classname array.
- Check the player's feet for `DZQS_RewardCache` and overflow caches.
- Some items that cannot enter cargo may use fallback placement.
- Verify weighted loot is enabled and contains positive weights.
- Save/select the quest before testing its weighted table in the editor.

## NPC does not spawn or offer quests

- Set `m_Enabled` to `1`.
- Verify its entity classname and map position.
- Check `m_OfferAllQuests` and `m_QuestIDs`.
- Confirm source/target IDs match exactly.
- Verify reputation requirements.

## Raw localization key appears

See [[Localization]]. The key is missing, misspelled, lacks the correct leading `#` in JSON, or is not available to the client.

## Webhook sends nothing

- Confirm `m_Enabled` is `1`.
- Use a complete Discord URL containing `/api/webhooks/`, not an invite.
- Compare the active profile file with the current field names.
- Press **Test Webhook**.
- Look for queued, delivered, failed, or timed-out entries.
- Do not post the private URL in support messages.

## Information to include in a bug report

- Server script log.
- RPT if relevant.
- First observed error and steps to reproduce.
- Server/client mod version and load order.
- Sanitized affected JSON with webhook secrets removed.
- Whether the problem survives a clean restart.

Support Discord: https://discord.gg/H2qMmCxXV7
