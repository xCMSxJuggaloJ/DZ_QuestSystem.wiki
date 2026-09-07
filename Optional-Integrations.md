# Optional Integrations

Community Framework is the only required dependency. Everything on this page is optional.

## AI objectives

Objective type 15 can count kills from supported Expansion AI/eAI-style or AI Bandits providers when the relevant framework is installed.

- Load the provider before `@DZ_QuestSystem`.
- Leave `m_TargetClass` blank to accept any recognized AI from the active provider.
- Use an exact provider entity classname to restrict the objective.
- Test each provider independently.
- Do not run AI frameworks known to conflict with one another.

Without a supported provider, the vanilla quest system remains usable, but an AI Bandit Hunt objective cannot complete.

## Modded items and entities

The editor searches installed vanilla and modded inventory or entity classnames. A classname must exist on both the server and clients when required by the content mod.

Avoid unfinished internal DayZ classes such as names containing `$unt$`; these can be unsafe in player inventory or hands.

## Currency items

Currency uses:

```json
"m_CurrencyAmount": 100,
"m_CurrencyType": "INSTALLED_CURRENCY_CLASSNAME",
"m_CurrencyName": "Credits"
```

`m_CurrencyType` must be a server-recognized physical item classname. Use amount `0` and blank strings when no currency is awarded. Base templates contain no optional currency dependency.

## Maps and waypoints

No map mod is required. Visit Location completion uses world X/Z coordinates and radius, ignoring elevation. Players may navigate using vanilla maps, compass/GPS, or a compatible installed map solution. Objective completion does not depend on the map interface.

## Traders and building mods

The quest system does not require trader or building mods. Installed item rewards and crafting outputs may reference their valid classnames, but compatibility should be tested on the target server.
