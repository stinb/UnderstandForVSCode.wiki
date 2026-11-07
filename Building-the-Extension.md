## Setup for Building

TLDR: Install [Node.js](https://nodejs.org/en/) and optionally Make

Install `node` and `npm` on Windows
```
winget install --id OpenJS.NodeJS.LTS
echo Add "C:\Program Files\nodejs" to your path and restart your terminal program
```

Install `node` and `npm` on Ubuntu/Debian
```
sudo apt install nodejs npm
```

## Building

```
npm run build
```

or 

```
make
```

`make` doesn't rebuild the graph view (`res/views/graph.js`) or the template rules (`res/views/templateRules.js`), so use `npm run build` after you change `src/graphView/` or `src/other/templateRules.ts`.

Building results in a [.vsix file](https://code.visualstudio.com/api/working-with-extensions/publishing-extension), which is a zip archive of the bundled JavaScript and a few other files.

### Rebuild `extension.js` whenever a source file changes

Run `npm install` first.
```
npm run watch
```

or

```
make watch
```

## Installing

If you install it while using it, you must restart the extensions.

```
npm run install
```

or

```
make install
```

or

[Installing the Extension](https://github.com/stinb/UnderstandForVSCode/wiki/Installing-the-Extension)

## Translations

The extension's own text goes through VS Code's localization: `package.nls.json` for `package.json`, and `l10n/bundle.l10n.json` for the TypeScript and the webview scripts. Protocol values such as graph names, and the text the server sends, stay as they are. The translated files, `package.nls.<lang>.json` and `l10n/bundle.l10n.<lang>.json`, are seeded from *Understand*'s Qt translations:

```
python -I scripts/l10n/seed_from_qt.py . <sti repository>
```

It also writes `l10n/untranslated.<lang>.txt`, the list for the translator. `l10n/README.md` has the details, including how to add a string.

To add a language, create `package.nls.<lang>.json` and `l10n/bundle.l10n.<lang>.json` named after VS Code's language id, `ko` or `zh-tw` for example; VS Code finds them by that id. If *Understand* has translations for the language, add it to the `LANGS` table in `scripts/l10n/seed_from_qt.py` before seeding, and to run the language test for it add its Marketplace language pack to `PACKS` in `test/l10n/run.js`. The README's "Adding a language" section walks through it.

To see the extension in a language, `node test/l10n/run.js . <workspace> ja` downloads a VS Code, installs the language pack and runs the tests; with `UNDERSTAND_L10N_VISUAL=1` it also opens the views and screenshots them. Language packs are built per VS Code version, so the runner pins one, its fourth argument.
