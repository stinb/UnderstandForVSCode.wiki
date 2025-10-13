## Setup for Building

TLDR: Install [Node.js](https://nodejs.org/en/) and optionally Make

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
npm run build
```

or 

```
make
```

Building results in a [.vsix file](https://learn.microsoft.com/en-us/visualstudio/extensibility/anatomy-of-a-vsix-package) which is basically JavaScript and a few other files archived, and the .zip file is renamed as .vsix.

### Continuously build the debug version when source files change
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
