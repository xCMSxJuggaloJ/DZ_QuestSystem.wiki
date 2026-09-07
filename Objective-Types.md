# Objective Types

Version 1.0.0 exposes eleven supported objective types. Reserved legacy values are retained internally for compatibility but are intentionally hidden from the editor.

| Value | Type | Target configuration |
| ---: | --- | --- |
| 1 | Infected Kill | Blank for any infected, or exact infected classname |
| 2 | Player Kill / Bounty | Confirmed real-player kills; target may be left blank |
| 3 | Collect Item | Exact inventory-item classname |
| 4 | Package Delivery | `DZQS_SealedBriefcase` plus source and target NPC IDs |
| 5 | Visit Location | `[X,Y,Z]` position and radius; Y/height is ignored |
| 7 | Craft Item | Exact crafted-output classname |
| 10 | Hunt / Fish | Blank for any animal, exact class, `ANY_FISH`, or exact fish class |
| 13 | Boss Elimination | Exact vanilla or installed modded entity classname |
| 15 | AI Bandit Hunt | Blank for any supported AI, or exact provider entity class |
| 16 | Gameplay Action | Supported action identifier |
| 17 | NPC Item Delivery | Exact item classname plus source and target NPC IDs |

## 1 — Infected Kill

```json
{"m_ID":"obj_infected","m_Type":1,"m_Description":"Eliminate infected","m_TargetCount":5,"m_CurrentCount":0,"m_TargetClass":"","m_SourceNPCID":"","m_TargetNPCID":"","m_TargetLocation":[0,0,0],"m_Radius":25,"m_TimeRequiredSec":0,"m_RadioFrequency":0,"m_IsCompleted":0}
```

Leave `m_TargetClass` blank to accept any infected, or use an exact infected classname.

## 2 — Player Kill / Bounty

```json
{"m_ID":"obj_player","m_Type":2,"m_Description":"Eliminate a hostile survivor","m_TargetCount":1,"m_CurrentCount":0,"m_TargetClass":"","m_SourceNPCID":"","m_TargetNPCID":"","m_TargetLocation":[0,0,0],"m_Radius":25,"m_TimeRequiredSec":0,"m_RadioFrequency":0,"m_IsCompleted":0}
```

Counts confirmed kills of real players and is separated from supported AI kills.

## 3 — Collect Item

```json
{"m_ID":"obj_collect","m_Type":3,"m_Description":"Collect two apples","m_TargetCount":2,"m_CurrentCount":0,"m_TargetClass":"Apple","m_SourceNPCID":"","m_TargetNPCID":"","m_TargetLocation":[0,0,0],"m_Radius":25,"m_TimeRequiredSec":0,"m_RadioFrequency":0,"m_IsCompleted":0}
```

The items must remain available for the system's inventory check. Use type 17 when items must be consumed by an NPC turn-in.

## 4 — Package Delivery

```json
{"m_ID":"obj_package","m_Type":4,"m_Description":"Deliver the sealed package","m_TargetCount":1,"m_CurrentCount":0,"m_TargetClass":"DZQS_SealedBriefcase","m_SourceNPCID":"source_npc","m_TargetNPCID":"target_npc","m_TargetLocation":[0,0,0],"m_Radius":25,"m_TimeRequiredSec":0,"m_RadioFrequency":0,"m_IsCompleted":0}
```

The source and target IDs must exist in `npcs.json`. A lost tracked package can be reissued without abandoning the quest.

## 5 — Visit Location

```json
{"m_ID":"obj_location","m_Type":5,"m_Description":"Reach the marked area","m_TargetCount":1,"m_CurrentCount":0,"m_TargetClass":"","m_SourceNPCID":"","m_TargetNPCID":"","m_TargetLocation":[7500,0,7500],"m_Radius":50,"m_TimeRequiredSec":0,"m_RadioFrequency":0,"m_IsCompleted":0}
```

Only the map's X and Z coordinates and horizontal radius matter. Elevation does not affect completion.

## 7 — Craft Item

```json
{"m_ID":"obj_craft","m_Type":7,"m_Description":"Craft a fireplace","m_TargetCount":1,"m_CurrentCount":0,"m_TargetClass":"Fireplace","m_SourceNPCID":"","m_TargetNPCID":"","m_TargetLocation":[0,0,0],"m_Radius":25,"m_TimeRequiredSec":0,"m_RadioFrequency":0,"m_IsCompleted":0}
```

Use the exact output classname. Modded outputs can work when installed and exposed through normal DayZ crafting actions.

## 10 — Hunt / Fish

Any animal:

```json
{"m_ID":"obj_hunt","m_Type":10,"m_Description":"Hunt an animal","m_TargetCount":1,"m_CurrentCount":0,"m_TargetClass":"","m_SourceNPCID":"","m_TargetNPCID":"","m_TargetLocation":[0,0,0],"m_Radius":25,"m_TimeRequiredSec":0,"m_RadioFrequency":0,"m_IsCompleted":0}
```

Any caught fish uses `"m_TargetClass":"ANY_FISH"`. An exact animal or fish classname restricts the objective to that class.

## 13 — Boss Elimination

```json
{"m_ID":"obj_boss","m_Type":13,"m_Description":"Eliminate the bear","m_TargetCount":1,"m_CurrentCount":0,"m_TargetClass":"Animal_UrsusArctos","m_SourceNPCID":"","m_TargetNPCID":"","m_TargetLocation":[0,0,0],"m_Radius":25,"m_TimeRequiredSec":0,"m_RadioFrequency":0,"m_IsCompleted":0}
```

Use an installed vanilla or modded entity classname. The editor provides a searchable installed-entity list.

## 15 — AI Bandit Hunt

```json
{"m_ID":"obj_ai","m_Type":15,"m_Description":"Eliminate AI bandits","m_TargetCount":3,"m_CurrentCount":0,"m_TargetClass":"","m_SourceNPCID":"","m_TargetNPCID":"","m_TargetLocation":[0,0,0],"m_Radius":25,"m_TimeRequiredSec":0,"m_RadioFrequency":0,"m_IsCompleted":0}
```

Requires a supported AI provider. Test one provider at a time; do not combine AI frameworks known to conflict.

## 16 — Gameplay Action

Supported action IDs:

- `LIGHT_FIREPLACE`
- `SKIN_AND_QUARTER_ANIMAL`
- `DEPLOY_TERRITORY_FLAG_KIT`

```json
{"m_ID":"obj_action","m_Type":16,"m_Description":"Light a fireplace","m_TargetCount":1,"m_CurrentCount":0,"m_TargetClass":"LIGHT_FIREPLACE","m_SourceNPCID":"","m_TargetNPCID":"","m_TargetLocation":[0,0,0],"m_Radius":25,"m_TimeRequiredSec":0,"m_RadioFrequency":0,"m_IsCompleted":0}
```

## 17 — NPC Item Delivery

```json
{"m_ID":"obj_turnin","m_Type":17,"m_Description":"Deliver two bandages","m_TargetCount":2,"m_CurrentCount":0,"m_TargetClass":"BandageDressing","m_SourceNPCID":"source_npc","m_TargetNPCID":"target_npc","m_TargetLocation":[0,0,0],"m_Radius":25,"m_TimeRequiredSec":0,"m_RadioFrequency":0,"m_IsCompleted":0}
```

The target NPC consumes the configured quantity. The NPC IDs must match active definitions.

## Unsupported legacy concepts

Values 6, 8, 9, 11, 12, and 14 are not supported editor objectives in v1.0.0. Do not advertise or configure them as working escort, zone, weather, stash, or radio systems.
