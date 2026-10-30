If you're new to VS Code, like a tester, I highly recommend that you change the following settings. This will be under the "User" section not "Workspace" or "Folder." Click [here](https://code.visualstudio.com/docs/configure/settings#_settings-editor) to find the settings UI.

- Keep `task.allowAutomaticTasks` set to "off", which is the default. It can only be set in User settings, so a folder or a _.code-workspace_ file can't turn it on.
- Unchecking `security.workspace.trust.enabled` removes the trust prompts and the extensions that trust disables. VS Code doesn't recommend it: every folder is then trusted.

For more information, read about the trust feature [here](https://code.visualstudio.com/docs/editing/workspaces/workspace-trust).