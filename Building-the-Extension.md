## Setup for Building

TLDR: Install [Node.js](https://nodejs.org/en/)

Install `node` and `npm` on Windows
```
winget install Node.js
echo Add "C:\Program Files\nodejs" to your path and restart your terminal program
```

Install `node` and `npm` on Ubuntu/Debian
```
sudo apt install nodejs
```

## Building

```
make
```
or on Windows
```
npm install --ignore-scripts
node node_modules/typescript/bin/tsc
node node_modules/esbuild/bin/esbuild ./src/main.ts --bundle --outfile=extension.js --external:vscode --format=cjs --platform=node --minify
node node_modules/@vscode/vsce/vsce package -o understand.vsix
```
or on Non-Windows
```
npm install --ignore-scripts
node node_modules/typescript/bin/tsc
node_modules/esbuild/bin/esbuild ./src/main.ts --bundle --outfile=extension.js --external:vscode --format=cjs --platform=node --minify
node node_modules/@vscode/vsce/vsce package -o understand.vsix
```

Building results in a [.vsix file](https://learn.microsoft.com/en-us/visualstudio/extensibility/anatomy-of-a-vsix-package) which is basically JavaScript and a few other files archived, and the .zip file is renamed as .vsix.

### Continuously build the debug version when source files change
```
make watch
```
or on Windows
```
node node_modules/esbuild/bin/esbuild ./src/main.ts --bundle --outfile=extension.js --external:vscode --format=cjs --platform=node --minify --watch
```
or on Non-Windows
```
node_modules/esbuild/bin/esbuild ./src/main.ts --bundle --outfile=extension.js --external:vscode --format=cjs --platform=node --minify --watch
```

## [Installing](https://github.com/stinb/UnderstandForVSCode/wiki/Installing-the-Extension)