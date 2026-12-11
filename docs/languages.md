# Language files

General settings lists JSON language files. Windows loads these from beside the executable; the installer includes `en-US.json`. Portable copies can place the same file beside the EXE. Android packages this catalogue and uses its private application directory. The server image includes the catalogue beside its executable and serves language assets with the WUI.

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
