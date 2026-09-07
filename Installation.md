# Installation

## Requirements

- A DayZ server and matching DayZ client version.
- [Community Framework (CF)](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036).
- Advanced Dynamic Quest System & Reputation installed on the server and subscribed by clients.
- The included `.bikey` copied to the server's `keys` directory.

No Expansion, trader, banking, map, AI, or building mod is required.

## Install the mod

1. Install CF and `@DZ_QuestSystem` on the server.
2. Copy the quest-system `.bikey` into the server `keys` folder.
3. Add both mods to the launch parameters, with CF first:

```text
-mod=@CF;@DZ_QuestSystem
```

4. If you use an optional AI framework, load it before `@DZ_QuestSystem`.
5. Start the server once.
6. After startup completes, stop the server before manually editing generated configuration.
7. Open `$profile:QuestSystem/config/admins.json` and add authorized SteamID64 values.
8. Restart the server.

## First-start files

The first server start creates:

```text
$profile:QuestSystem/
  admin_audit.log
  config/
    admins.json
    npcs.json
    quests.json
    reputation.json
    rewards.json
    webhooks.json
  players/
```

Additional files such as `quests_extra.json`, `quests_admin.json`, and backup files may appear as content is added or edited.

## Add an administrator

Use the administrator's SteamID64—not their player name:

```json
{
  "m_AdminSteamIDs": [
    "REPLACE_WITH_STEAMID64"
  ]
}
```

After joining the server:

- Press **J** to open the Player Quest Journal.
- Press **U** to open Admin Quest Control.

## Verify installation

Check the server script log for:

```text
[DZ_QuestSystem] Runtime version 1.0.0
```

Also confirm CF loaded first, the signing key is installed, server and client versions match, and `$profile:QuestSystem` was generated.

## Safe first configuration

1. Back up `$profile:QuestSystem`.
2. Replace the example NPC's Green Mountain coordinates if using another map.
3. Create quests with the in-game editor or merge selected files from `Extras/Quest Examples`.
4. Configure reputation, rewards, and webhooks only if needed.
5. Use **Reload Quest Configuration** after supported JSON changes, or restart the server.

Never place a private Discord webhook URL in a public PBO, GitHub repository, or shared support log.
