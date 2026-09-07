# Rewards and Weighted Loot

A quest or reputation milestone can combine several reward categories.

## Supported rewards

- XP.
- Fixed item classnames and quantities.
- Weighted random loot rolls.
- Health, blood, energy, and water changes.
- Positive or negative faction reputation.
- Optional physical currency items when their classname is installed.

## Reward object

```json
{
  "m_CurrencyAmount": 0,
  "m_CurrencyType": "",
  "m_CurrencyName": "",
  "m_XPAmount": 500,
  "m_HealthAmount": 0,
  "m_BloodAmount": 0,
  "m_EnergyAmount": 0,
  "m_WaterAmount": 0,
  "m_ReputationChanges": {
    "survivors": 25,
    "bandits": -10
  },
  "m_ItemClassnames": ["BandageDressing", "TacticalBaconCan"],
  "m_ItemQuantities": [2, 3],
  "m_LootTable": {
    "m_Enabled": 0,
    "m_MinRolls": 1,
    "m_MaxRolls": 1,
    "m_Items": []
  }
}
```

`m_ItemClassnames` and `m_ItemQuantities` must have matching positions and counts.

## Weighted loot table

```json
"m_LootTable": {
  "m_Enabled": 1,
  "m_MinRolls": 1,
  "m_MaxRolls": 3,
  "m_Items": [
    {"m_Classname":"Apple","m_DisplayName":"Apple","m_Quantity":1,"m_Weight":70,"m_Rarity":"Common"},
    {"m_Classname":"BandageDressing","m_DisplayName":"Bandage Dressing","m_Quantity":1,"m_Weight":20,"m_Rarity":"Rare"},
    {"m_Classname":"Morphine","m_DisplayName":"Morphine","m_Quantity":1,"m_Weight":10,"m_Rarity":"Legendary"}
  ]
}
```

Weights are relative. In this example, each roll selects Apple 70%, Bandage Dressing 20%, or Morphine 10%. Every roll is independent, so the same entry may be selected more than once.

`m_Rarity` is a display label and does not change probability by itself. `m_Weight` controls probability.

The player journal displays possible weighted rewards so an enabled table does not appear to have no item rewards. The admin editor can test a saved table before players claim it.

## Reward cache

Items are placed in `DZQS_RewardCache` containers at the player's feet whenever possible.

- Capacity: 10 × 100, or 1,000 slots.
- Additional caches spawn if rewards overflow.
- Items that cannot enter cargo use a safe fallback placement.
- A cache can delete itself after it becomes empty.
- A timeout can remove abandoned caches.

Configure `$profile:QuestSystem/config/rewards.json`:

```json
{
  "m_DeleteWhenEmpty": 1,
  "m_CleanupSeconds": 1800
}
```

`m_DeleteWhenEmpty` set to `1` removes the cache after its final item is taken. `m_CleanupSeconds` is the timeout in seconds; `1800` is 30 minutes.

## Currency

For no currency reward, use amount `0` and blank strings. For physical currency, `m_CurrencyType` must be an installed CfgVehicles classname. The base configuration does not require any banking or trader mod.
