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
