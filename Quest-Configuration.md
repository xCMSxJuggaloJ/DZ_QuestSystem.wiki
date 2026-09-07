# Quest Configuration

Quests are stored in a root object containing an `m_Quests` array:

```json
{
  "m_Quests": [
    {
      "m_ID": "example_infected",
      "m_Title": "Clear the Area",
      "m_Description": "Eliminate five infected.",
      "m_Type": 1,
      "m_FactionID": "survivors",
      "m_MinReputation": 0,
      "m_IsRepeatable": 1,
      "m_CooldownHours": 12,
      "m_Objectives": [
        {
          "m_ID": "obj_example_infected",
          "m_Type": 1,
          "m_Description": "Eliminate infected",
          "m_TargetCount": 5,
          "m_CurrentCount": 0,
          "m_TargetClass": "",
          "m_SourceNPCID": "",
          "m_TargetNPCID": "",
          "m_TargetLocation": [0, 0, 0],
          "m_Radius": 25,
          "m_TimeRequiredSec": 0,
          "m_RadioFrequency": 0,
          "m_IsCompleted": 0
        }
      ],
      "m_Rewards": {
        "m_CurrencyAmount": 0,
        "m_CurrencyType": "",
        "m_CurrencyName": "",
        "m_XPAmount": 250,
        "m_HealthAmount": 0,
        "m_BloodAmount": 0,
        "m_EnergyAmount": 0,
        "m_WaterAmount": 0,
        "m_ReputationChanges": {"survivors": 10},
        "m_ItemClassnames": ["BandageDressing"],
        "m_ItemQuantities": [1],
        "m_LootTable": {
          "m_Enabled": 0,
          "m_MinRolls": 1,
          "m_MaxRolls": 1,
          "m_Items": []
        }
      }
    }
  ]
}
```

## Quest fields

| Field | Meaning |
| --- | --- |
| `m_ID` | Unique stable quest ID; do not reuse it for an unrelated quest |
| `m_Title` | Player-facing title or `#STR_` localization reference |
| `m_Description` | Player-facing briefing or localization reference |
| `m_Type` | Primary quest type used for organization; objectives carry their own types |
| `m_FactionID` | Faction associated with availability and reputation |
| `m_MinReputation` | Minimum saved faction reputation required to accept |
| `m_IsRepeatable` | `1` permits replay after cooldown; `0` makes completion one-time |
| `m_CooldownHours` | Delay before a repeatable quest becomes available again |
| `m_Objectives` | One or more objective objects; all must complete |
| `m_Rewards` | Fixed, weighted, stat, currency, XP, and reputation rewards |

## Objective fields

| Field | Meaning |
| --- | --- |
| `m_ID` | Unique objective ID within the quest |
| `m_Type` | Supported objective number from [[Objective Types]] |
| `m_Description` | Player-facing objective text |
| `m_TargetCount` | Required completion count |
| `m_CurrentCount` | Template value; normally `0` |
| `m_TargetClass` | Exact classname, special action ID, `ANY_FISH`, or blank where supported |
| `m_SourceNPCID` | Required quest/source NPC when applicable |
| `m_TargetNPCID` | Required completion/turn-in NPC when applicable |
| `m_TargetLocation` | `[X, Y, Z]`; location completion uses X/Z and ignores height |
| `m_Radius` | Horizontal completion radius in meters |
| `m_TimeRequiredSec` | Reserved field; leave `0` unless a supported feature documents otherwise |
| `m_RadioFrequency` | Reserved field; leave `0` |
| `m_IsCompleted` | Template value; normally `0` |

## Multiple objectives

Add multiple objects to `m_Objectives`. Every objective must finish before the quest becomes ready to claim. Objectives can use different supported types in the same quest, such as hunting an animal and then skinning a carcass.

## IDs and existing player data

- Keep IDs stable after release.
- Changing a quest ID creates a different quest from the persistence system's perspective.
- Do not duplicate quest IDs across primary, extra, or admin-overlay files.
- Deleting or replacing a quest does not require deleting player profiles.

## Editor or JSON

The in-game Quest Editor is recommended for normal creation because it validates and searches installed classnames. Manual JSON remains useful for bulk editing and reusable quest packs. Full templates are included in `Extras/Quest Examples`.
