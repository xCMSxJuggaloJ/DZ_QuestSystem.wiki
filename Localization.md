# Localization

The mod uses DayZ's native `stringtable.csv` system. There is no server-wide language selector. Each player sees the language selected by their own DayZ client.

Bundled interface languages:

- English / Original
- German
- Spanish
- French
- Russian
- Simplified Chinese

Unsupported or empty language cells fall back to Original/English.

## Player language selection

Players choose their language through DayZ or Steam settings and restart DayZ. Different players on the same server can see different languages simultaneously.

## Built-in interface text

Built-in journal, admin, reputation, notification, control, and custom-item text comes from:

```text
DZ_QuestSystem/stringtable.csv
```

Changing this packed table requires updating the client PBO and restarting clients.

## Custom quest and NPC text

Plain text remains valid and displays exactly as entered. For translated server-authored content, create a string-table key without `#`:

```csv
"Language","original","english","german","spanish","french"
"STR_MYQUEST_TITLE","Medical Run","Medical Run","Medizinischer Einsatz","Misión médica","Mission médicale"
```

Reference it in JSON with `#`:

```json
"m_Title": "#STR_MYQUEST_TITLE"
```

The string table must be available to the client through the mission or a client-loaded server content mod.

## Rules

- JSON references begin with `#STR_`.
- CSV keys do not include the leading `#`.
- Keep every key unique.
- Use only letters, numbers, and underscores in keys.
- Populate Original and English as fallbacks.
- Do not translate IDs, classnames, faction IDs, action IDs, or technical fields.
- Preserve the full CSV header and column order.
- Keep CSV values quoted and save as UTF-8 comma-delimited CSV.
- Do not save as XLSX or semicolon-delimited text.

Templates and detailed instructions are included in `Extras/Localization` and `Extras/Languages`.

## Raw STR keys appear in game

If the interface displays a key such as `STR_MYQUEST_TITLE`:

1. Confirm the JSON begins with `#STR_`.
2. Confirm the CSV key does not begin with `#`.
3. Check spelling and capitalization.
4. Confirm the string table is client-loaded.
5. Confirm the file is actually named `stringtable.csv`.
6. Restart DayZ after changing packed localization data.
