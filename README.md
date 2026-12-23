# VapoRAPTOR languages

[Download the translation template](https://raw.githubusercontent.com/marlovitsh/VapoRAPTOR/main/languages/VapoRAPTOR-template.json) or try the [Brazilian Portuguese pack](https://raw.githubusercontent.com/marlovitsh/VapoRAPTOR/main/languages/community/VapoRAPTOR-pt-BR.json).

## Install in the browser simulator

In the simulator, open **Options → Language → +**, check the desired languages and press the save icon. Refresh reloads the list. Built-in languages stay checked. A laptop icon with a check mark after the language name identifies local imports and older packs with unknown origin. Unchecking a pack removes it after confirmation. This uses your browser connection independently of the simulated Wi-Fi controls. For offline import, save a community JSON file locally. Under **Options → Language**, press **+** twice, select **Import file**, choose the file and save. To create a new local pack instead, enter its native name, BCP 47 code, direction and translation of “Language”, then add and save it. Export the template to complete the remaining translations. The language becomes active immediately. Switch languages using the globe under Options. The counter shows translated entries and the number using English fallback. Installed packs are stored in this browser, separately from recipe backups. Device firmware installation is not yet available.

## Language catalogue

The six built-in languages and 32 installable packs cover 32 languages including regional and script variants. Each pack contains 401 entries. English is the fallback. The new translations are AI-generated drafts checked for import compatibility. Native review and on-device layout testing are pending.

| Language | Code | Type |
| --- | --- | --- |
| [Deutsch](languages/VapoRAPTOR-de.json) | de | Built-in |
| [English](languages/VapoRAPTOR-en.json) | en | Built-in |
| [Español](languages/VapoRAPTOR-es.json) | es | Built-in |
| [Français](languages/VapoRAPTOR-fr.json) | fr | Built-in |
| [Italiano](languages/VapoRAPTOR-it.json) | it | Built-in |
| [Русский](languages/VapoRAPTOR-ru.json) | ru | Built-in |
| [العربية](languages/community/VapoRAPTOR-ar.json) | ar | Download · RTL |
| [Български](languages/community/VapoRAPTOR-bg.json) | bg | Download |
| [Čeština](languages/community/VapoRAPTOR-cs.json) | cs | Download |
| [Dansk](languages/community/VapoRAPTOR-da.json) | da | Download |
| [Deutsch (Österreichisch)](languages/community/VapoRAPTOR-de-AT.json) | de-AT | Download |
| [Deutsch (Schweiz)](languages/community/VapoRAPTOR-de-CH.json) | de-CH | Download |
| [Deutsch (Deutschland)](languages/community/VapoRAPTOR-de-DE.json) | de-DE | Download |
| [Ελληνικά](languages/community/VapoRAPTOR-el.json) | el | Download |
| [فارسی](languages/community/VapoRAPTOR-fa.json) | fa | Download · RTL |
| [Suomi](languages/community/VapoRAPTOR-fi.json) | fi | Download |
| [עברית](languages/community/VapoRAPTOR-he.json) | he | Download · RTL |
| [Magyar](languages/community/VapoRAPTOR-hu.json) | hu | Download |
| [Bahasa Indonesia](languages/community/VapoRAPTOR-id.json) | id | Download |
| [日本語](languages/community/VapoRAPTOR-ja.json) | ja | Download |
| [한국어](languages/community/VapoRAPTOR-ko.json) | ko | Download |
| [Norsk (bokmål)](languages/community/VapoRAPTOR-nb.json) | nb | Download |
| [Nederlands (België)](languages/community/VapoRAPTOR-nl-BE.json) | nl-BE | Download |
| [Nederlands (Nederland)](languages/community/VapoRAPTOR-nl-NL.json) | nl-NL | Download |
| [Polski](languages/community/VapoRAPTOR-pl.json) | pl | Download |
| [Português (Brasil)](languages/community/VapoRAPTOR-pt-BR.json) | pt-BR | Download |
| [Português (europeu)](languages/community/VapoRAPTOR-pt-PT.json) | pt-PT | Download |
| [Quenya](languages/community/VapoRAPTOR-qya.json) | qya | Download · experimental |
| [Română](languages/community/VapoRAPTOR-ro.json) | ro | Download |
| [Slovenčina](languages/community/VapoRAPTOR-sk.json) | sk | Download |
| [Svenska](languages/community/VapoRAPTOR-sv.json) | sv | Download |
| [ไทย](languages/community/VapoRAPTOR-th.json) | th | Download |
| [tlhIngan Hol](languages/community/VapoRAPTOR-tlh.json) | tlh | Download · experimental |
| [Türkçe](languages/community/VapoRAPTOR-tr.json) | tr | Download |
| [Українська](languages/community/VapoRAPTOR-uk.json) | uk | Download |
| [Tiếng Việt](languages/community/VapoRAPTOR-vi.json) | vi | Download |
| [中文 (简体)](languages/community/VapoRAPTOR-zh-Hans.json) | zh-Hans | Download |
| [中文 (繁體)](languages/community/VapoRAPTOR-zh-Hant.json) | zh-Hant | Download |

If an older local import such as the partial Brazilian Portuguese example is installed, back up any edits before removing it. Then select the online pack and save again.

The experimental Klingon pack uses Latin script. Capitalization and apostrophes matter. Many flavour labels retain their English product names. Klingon terminology and grammar need community review.

Built-in **Deutsch** uses Swiss Standard German spelling. **Deutsch (Schweiz)** is a separate downloadable variant, not a dialect translation. Regional names follow the base language in parentheses.

Quenya uses Latin script and experimental Neo-Quenya terminology for modern controls. Many flavour labels retain their product names. Linguistic review is welcome.

## Contribute

1. Copy [VapoRAPTOR-template.json](languages/VapoRAPTOR-template.json). The six built-in packs in [languages](languages) are reference files.
2. Set `language` to a canonical BCP 47 tag such as `pt-BR`, `name` to the native name and `direction` to `ltr` or `rtl`.
3. Translate the English values. Preserve the German lookup keys and the number and order of @ placeholders in each English value. Use plain text. Omit untranslated entries or leave them empty. Do not insert HTML, scripts or font data.
4. Test both display sizes, dialogs, mixed numeric text and dynamic recipe names. Browser font coverage depends on the operating system. RTL text support is preliminary.
5. Submit a pull request with `languages/community/VapoRAPTOR-<language>.json`. Include only interface translations. Keep personal data, recipes and device backups private.

To update a pack, export the template while the pack is active. Existing translations are retained and missing entries are filled with English for editing. Translate them before importing again. The importer counts supplied entries, not linguistic accuracy.
