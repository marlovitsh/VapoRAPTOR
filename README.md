# VapoRAPTOR languages

[Download the translation template](https://raw.githubusercontent.com/marlovitsh/VapoRAPTOR/main/languages/VapoRAPTOR-template.json) or try the [partial Brazilian Portuguese example](https://raw.githubusercontent.com/marlovitsh/VapoRAPTOR/main/languages/community/VapoRAPTOR-pt-BR.json).

## Install in the browser simulator

In the simulator, open **Options → Language → +**, check the desired languages and press the save icon. Refresh reloads the list. Built-in languages stay checked. A laptop icon with a check mark after the language name identifies local imports and older packs with unknown origin. Unchecking a pack removes it after confirmation. This uses your browser connection independently of the simulated Wi-Fi controls. For offline import, save a community JSON file locally. Under **Options → Language**, press **+** twice, select **Import file**, choose the file and save. To create a new local pack instead, enter its native name, BCP 47 code, direction and translation of “Language”, then add and save it. Export the template to complete the remaining translations. The language becomes active immediately. Switch languages using the globe under Options. The counter shows translated entries and the number using English fallback. Installed packs are stored in this browser, separately from recipe backups. Device firmware installation is not yet available.

## Contribute

1. Copy [VapoRAPTOR-template.json](languages/VapoRAPTOR-template.json). The six built-in packs in [languages](languages) are reference files.
2. Set `language` to a canonical BCP 47 tag such as `pt-BR`, `name` to the native name and `direction` to `ltr` or `rtl`.
3. Translate the English values. Preserve the German lookup keys and the number and order of @ placeholders in each English value. Use plain text. Omit untranslated entries or leave them empty. Do not insert HTML, scripts or font data.
4. Test both display sizes, dialogs, mixed numeric text and dynamic recipe names. Browser font coverage depends on the operating system. RTL text support is preliminary.
5. Submit a pull request with `languages/community/VapoRAPTOR-<language>.json`. Include only interface translations. Keep personal data, recipes and device backups private.

To update a pack, export the template while the pack is active. Existing translations are retained and missing entries are filled with English for editing. Translate them before importing again. The importer counts supplied entries, not linguistic accuracy.
