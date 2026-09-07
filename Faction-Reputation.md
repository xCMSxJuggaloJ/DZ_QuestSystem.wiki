# Faction Reputation

Reputation is optional, persistent, and independent of trader or shop systems. It provides quest requirements, positive or negative standing changes, a player-visible faction page, admin corrections, and one-time milestone rewards.

Configuration is stored in `$profile:QuestSystem/config/reputation.json`.

## Master switch

```json
{
  "m_EnableReputation": 1,
  "m_Milestones": []
}
```

- `1` enables reputation functions.
- `0` disables reputation functions.

## Quest requirements

```json
"m_FactionID": "survivors",
"m_MinReputation": 100
```

The player must have at least 100 reputation with `survivors` before accepting the quest.

## Quest reputation rewards

```json
"m_ReputationChanges": {
  "survivors": 25,
  "bandits": -10
}
```

Faction IDs are server-defined strings. Use consistent spelling and capitalization everywhere.

## Milestone example

```json
{
  "m_ID": "survivors_100",
  "m_FactionID": "survivors",
  "m_Title": "Trusted Survivor",
  "m_Description": "The survivor community considers you a trusted ally.",
  "m_RequiredReputation": 100,
  "m_Rewards": {
    "m_CurrencyAmount": 0,
    "m_CurrencyType": "",
    "m_CurrencyName": "",
    "m_XPAmount": 500,
    "m_HealthAmount": 0,
    "m_BloodAmount": 0,
    "m_EnergyAmount": 0,
    "m_WaterAmount": 0,
    "m_ReputationChanges": {},
    "m_ItemClassnames": ["BandageDressing", "TacticalBaconCan"],
    "m_ItemQuantities": [2, 3],
    "m_LootTable": {"m_Enabled":0,"m_MinRolls":1,"m_MaxRolls":1,"m_Items":[]}
  }
}
```

Milestones are one-time claims. The claimed milestone ID is saved in the player's profile. Keep milestone IDs unique and stable; changing an ID creates a new claim identity.

Milestones can use the same reward types as quests, including weighted loot and reputation changes.

## Player and admin interfaces

Players can view every known faction standing and eligible milestones in the Journal. Authorized admins can select an online player and:

- Add or subtract an amount.
- Set an exact total.
- Reset a faction to zero.

Changes persist immediately and admin actions are recorded in `admin_audit.log`.
