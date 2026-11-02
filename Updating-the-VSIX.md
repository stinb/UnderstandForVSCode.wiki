A release goes to the Marketplace, which is where most people install from, and to the GitHub releases page, which is where people without Marketplace access get the VSIX. Do both, or the two drift apart.

## Before you build

1. In `package.json`, set `version` to the new version, such as `1.3.1`.
2. In `CHANGELOG.md`, turn the `[Unreleased]` heading into the version and the date, such as `# [1.3.1] - 2026 Nov 5`, and start a new empty `[Unreleased]` heading above it. Read the bullets once more: each one should name something a user can see, and a setting it names must exist in `package.json`.
3. Commit those two files.

## Build

[Create the VSIX](https://github.com/stinb/UnderstandForVSCode/wiki/Building-the-Extension) with `npm run build`. It writes `understand.vsix`. Install it once and check that the version in the Extensions view is the new one.

## Publish to the Marketplace

Log into https://marketplace.visualstudio.com/manage. The login is in the Shared-Server folder with the name 'VS Code Marketplace'.

Click these 3 dots to access the menu to Update the extension, and upload `understand.vsix`:

<img width="1778" height="634" alt="image" src="https://github.com/user-attachments/assets/0a32acdf-678f-4314-8cda-924073c3f214" />

The Marketplace takes a few minutes to verify the upload before the new version shows.

## Publish to GitHub

Tag the commit and attach the same VSIX to a release. The release body is the version's section of `CHANGELOG.md`.

```sh
git tag v1.3.1
git push origin main v1.3.1
gh release create v1.3.1 understand.vsix --title "Release 1.3.1" --notes-file notes.md
```

The [Installing the Extension](Installing-the-Extension) page tells people the releases page can lag behind the Marketplace, so the GitHub release is the step that is easiest to forget.
