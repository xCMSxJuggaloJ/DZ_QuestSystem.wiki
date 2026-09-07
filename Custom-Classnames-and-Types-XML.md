# Custom Classnames and Types XML

## Canonical release classnames

| Classname | Description |
| --- | --- |
| `DZQS_RewardCache` | Temporary 10 × 100, 1,000-slot reward cache |
| `DZQS_SealedBriefcase` | Sealed package/delivery item |
| `DZQS_POXAutoInjector` | P.O.X. Auto-Injector quest/reward item |

Use these names in quests, reward tables, admin-editor entries, spawn tools, traders, and economy files.

## Zero-spawn economy entries

The supplied `Extras/types.xml` contains entries with nominal and minimum values of zero. They register appropriate economy lifetimes without making custom quest items spawn as normal loot.

```xml
<type name="DZQS_SealedBriefcase">
    <nominal>0</nominal>
    <lifetime>14400</lifetime>
    <restock>0</restock>
    <min>0</min>
    <quantmin>-1</quantmin>
    <quantmax>-1</quantmax>
    <cost>0</cost>
</type>
```

Merge the supplied `<type>` nodes into the appropriate mission economy file according to your server's normal process. Do not replace an entire existing `types.xml` with the small Extras file.

## Development classname migration

| Old beta classname | Canonical classname |
| --- | --- |
| `DZ_QuestRewardContainer` | `DZQS_RewardCache` |
| `SealedBriefcase_QuestItem` | `DZQS_SealedBriefcase` |
| `POX_AutoInjector` | `DZQS_POXAutoInjector` |

The system migrates old names found in loaded quest objectives, fixed rewards, weighted tables, reputation milestones, admin data, and NPC equipment. External mission, event, trader, spawn, or economy files must be updated manually.

Physical beta-class items already stored by the DayZ hive may disappear after their old CfgVehicles classes are removed. Replace them before upgrading when possible and reissue active package quests when needed.
