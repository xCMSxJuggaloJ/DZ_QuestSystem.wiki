# Advanced Dynamic Quest System & Reputation

Welcome to the official documentation for **Advanced Dynamic Quest System & Reputation v1.0.0** by **xCMSxJuggaloJ**.

This is a server-authoritative DayZ quest framework with persistent player progress, configurable quest-giver NPCs, faction reputation, milestone rewards, fixed and weighted loot rewards, an in-game player journal, live administration tools, localization, and optional Discord logging.

**Community Framework (CF) is the only required dependency.** Expansion, trader, banking, map, and AI mods are optional. The included examples use vanilla DayZ items plus the mod's own public classnames.

## Main features

- Player Quest Journal opened with **J**.
- Admin Quest Control opened with **U** for authorized SteamID64 accounts.
- Eleven supported objective types, including infected, player, animal, fishing, crafting, location, boss, AI, package, and NPC-delivery objectives.
- Multiple objectives in one quest.
- Persistent progress through reconnects and server restarts.
- Configurable NPC quest givers and NPC-specific acceptance or turn-in restrictions.
- Fixed item rewards, weighted random loot, XP, character stats, optional physical currency, and faction reputation changes.
- Persistent one-time reputation milestone rewards.
- Temporary 1,000-slot reward caches with overflow and cleanup controls.
- Optional server-side Discord webhook notifications.
- English, German, Spanish, French, Russian, and Simplified Chinese interface translations.
- Unrestricted permissions for original content controlled by the author.

## Start here

1. Read [[Installation]].
2. Start the server once to generate `$profile:QuestSystem`.
3. Add your SteamID64 to `admins.json`.
4. Review [[Configuration Files]].
5. Use the included examples or the in-game editor described in [[Admin Quest Control]].

## Important paths

```text
$profile:QuestSystem/
  admin_audit.log
  config/
    admins.json
    quests.json
    quests_extra.json
    quests_admin.json
    npcs.json
    reputation.json
    rewards.json
    webhooks.json
  players/
    <SteamID64>.json
```

## Public classnames

| Classname | Purpose |
| --- | --- |
| `DZQS_RewardCache` | Temporary 10 × 100 reward cache |
| `DZQS_SealedBriefcase` | Tracked package-delivery item |
| `DZQS_POXAutoInjector` | Custom quest/reward medical item |

See [[Custom Classnames and Types XML]] before adding these classes to economy or external configuration files.

## Release scope

The v1.0.0 release supports the eleven objective types listed in [[Objective Types]]. It does **not** claim support for unfinished legacy concepts such as VIP escort, zone control, stash recovery, weather survival, radio interception, vehicle repair, daily rotations, or reputation-locked trader shops.

## Support

When requesting help, provide:

- The server script log from the affected start.
- The first relevant `DZ_QuestSystem` error.
- The affected JSON file with private webhook URLs removed.
- The server and client mod versions.

See [[Troubleshooting]] and [[Frequently Asked Questions]] first.
