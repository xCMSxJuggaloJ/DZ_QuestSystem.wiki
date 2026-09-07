# Frequently Asked Questions

## Is Community Framework required?

Yes. CF is the only required mod dependency and must load before `@DZ_QuestSystem`.

## Is DayZ Expansion required?

No. Expansion, trader, banking, map, AI, and building mods are optional.

## Can I create quests without editing JSON?

Yes. Authorized administrators can create, copy, edit, delete, assign, and test quests through Admin Quest Control with **U**.

## Can one quest contain multiple objectives?

Yes. All configured objectives must complete before the quest becomes ready to claim.

## Can NPC-specific quests be accepted from the journal?

No. A quest restricted to a source NPC must be accepted by interacting with that NPC.

## Does a Visit Location objective check height?

No. It checks horizontal X/Z distance and radius. Elevation is ignored.

## Can lost delivery packages be replaced?

Yes. The tracked sealed package can be reissued without abandoning the quest.

## Do player-kill objectives work with AI?

Player Kill counts real players. Use AI Bandit Hunt for supported AI providers.

## Can rewards use modded items?

Yes, when the classname exists in the server/client mod set and is a valid inventory entity. The base examples stay vanilla-only.

## Why did multiple reward caches spawn?

The system creates overflow caches when one cache cannot hold all rewards.

## Does reputation unlock trader shops?

Not by itself. The included reputation system provides requirements, standing changes, admin corrections, and milestone rewards without requiring reputation-locked traders.

## How do players select a language?

They select their DayZ or Steam language and restart DayZ. The mod automatically uses the corresponding string-table column.

## Can I edit and repack the mod?

Yes, for original content controlled by the author. See [[License and Permissions]]. Third-party content retains its own rights.

## Do I need to put Extras inside the PBO?

No. Extras contains documentation and templates. The runtime `DZ_QuestSystem/stringtable.csv` must be inside the packed client addon, but the Extras language copies do not need to be packed.

## Can configuration be reloaded without restarting?

Many supported profile changes can be applied with **Reload Quest Configuration**. Packed code, layouts, config, and string-table changes still require an updated PBO and appropriate restarts.
