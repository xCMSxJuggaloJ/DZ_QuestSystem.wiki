# NPC Configuration

NPC definitions are stored in `$profile:QuestSystem/config/npcs.json`.

```json
{
  "m_NPCs": [
    {
      "m_ID": "valentin",
      "m_DisplayName": "Valentin",
      "m_InteractionText": "Talk to Valentin",
      "m_Classname": "SurvivorM_Mirek",
      "m_Position": [3713.195313, 402.013184, 6007.007324],
      "m_Orientation": [164.88562, 0, 0],
      "m_Enabled": 1,
      "m_Invulnerable": 1,
      "m_Role": "QUEST_GIVER",
      "m_OfferAllQuests": 1,
      "m_QuestIDs": [],
      "m_Outfit": [
        "M65Jacket_Black",
        "CargoPants_Black",
        "MilitaryBoots_Black"
      ],
      "m_HandsItem": "M4A1"
    }
  ]
}
```

## Field reference

| Field | Meaning |
| --- | --- |
| `m_ID` | Unique stable NPC identifier used by quests |
| `m_DisplayName` | Visible name or `#STR_` localization key |
| `m_InteractionText` | Interaction prompt or localization key |
| `m_Classname` | Survivor/entity classname used for the NPC |
| `m_Position` | World `[X,Y,Z]` position |
| `m_Orientation` | `[yaw,pitch,roll]` orientation |
| `m_Enabled` | `1` spawns the NPC; `0` disables it |
| `m_Invulnerable` | `1` protects the NPC; `0` allows normal damage |
| `m_Role` | NPC role; quest givers use `QUEST_GIVER` |
| `m_OfferAllQuests` | `1` offers every eligible quest; `0` uses `m_QuestIDs` |
| `m_QuestIDs` | Quest IDs offered when offer-all is disabled |
| `m_Outfit` | Clothing and equipped inventory classnames |
| `m_HandsItem` | Classname placed in the NPC's hands |

## Assign specific quests

```json
"m_OfferAllQuests": 0,
"m_QuestIDs": [
  "medical_run",
  "signed_and_sealed"
]
```

Quest IDs must match active quest definitions exactly.

## Source and target NPCs

Package Delivery and NPC Item Delivery objectives use `m_SourceNPCID` and `m_TargetNPCID`. These values reference `m_ID`, not the visible NPC name.

When a source NPC is configured, the quest cannot be accepted from the unrestricted journal. The player must interact with that NPC. Multiple NPCs can offer or complete the same quest when configured accordingly.

## Positioning

The bundled NPC is a Green Mountain example for Chernarus. Replace its coordinates for your map. The Admin NPC Editor can create, move, equip, enable, assign, and delete NPCs live.

## Common problems

If an NPC does not appear or offer quests, verify:

- `m_Enabled` is `1`.
- The classname exists on the server and client.
- Position is correct for the active map.
- `m_OfferAllQuests` and `m_QuestIDs` are configured correctly.
- Quest IDs exist and satisfy reputation requirements.
- Source-NPC restrictions match the selected NPC ID.
