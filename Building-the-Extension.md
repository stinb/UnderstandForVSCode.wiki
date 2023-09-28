## Setup for Building

TLDR: Install `npm` and `vsce`

Install `npm` on Windows
```
winget install Node.js
echo Add "C:\Program Files\nodejs" to your path and start a new terminal
```

Install `npm` on Ubuntu/Debian
```
sudo apt install nodejs
```

Install `vsce`
```
npm install -g @vscode/vsce
```

## Building

### Build the release version
```
make
```
or
```
npm install
vsce package -o understand.vsix --baseContentUrl https://raw.githubusercontent.com/stinb/UserverVscode/main/res/
```

### Continuously build the debug version when source files change
```
make watch
```
or
```
npm run esbuild-watch
```
