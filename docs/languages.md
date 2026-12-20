# Language files

Open Settings → General → Language and save the selection. The Windows installer, portable executable, Android app and web interface include US English, Australian English, Simplified Chinese, French, German, Spanish and Japanese. Windows also reads editable JSON catalogues beside the executable. Android uses the built-in translations on first launch and ignores an old factory copy of en-US.json after upgrades.

Calculator function keys, names, examples and expression syntax stay the same in every language. Function search accepts the English names and descriptions as well as translated descriptions. Generated note titles use the same English word lists on every device. Older notes keep their original suggested names.

Use a locale filename such as `en-US.json`, `en-CA.json`, or `fr-CA.json`:

```json
{
  "friendlyName": "English USA",
  "language": "English",
  "country": "USA",
  "shortLanguage": "en",
  "shortCountry": "us",
  "langData": {
    "language": { "section": "Language" }
  }
}
```

Copy the shipped catalogue to retain all text keys. Preserve placeholders such as `{p0}`, protocol error codes, links, and document anchors. Missing entries use built-in English. Select the language in General and save settings; Refresh languages reloads edits. Native menus use the selected catalogue at startup. Only English USA ships initially.

For a WUI build, place locale files in `languages/` before building. Vite generates `languages.json` and includes the catalogues in offline assets. The executable uses `langData.native`, Android uses `langData.android`, server messages use `langData.server`, and the shared UI and help use the remaining groups.
