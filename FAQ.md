### The extension doesn't start
The extension starts when the folder that you open in VS Code contains a `.und` project folder. Open the folder that contains your project, or create a project with **Understand: Explore in Understand: New Project**.

### "Language server executable not found"
VS Code can't find `userver`, which comes with *Understand*. On Windows, the installer usually adds it to your PATH. Elsewhere, set `understand.server.executable` to the full path of `userver`.

### A view or command I expected is missing
Some views need more than the base license. See [Licensing and Features](Licensing-and-Features). File-specific commands appear only in files that belong to the project.

### Results are out of date after I add, delete or fix something
Run **Understand: Analysis: Analyze Changed Files**. If your project uses `compile_commands.json`, build your project first so that the new files are listed.

### A violation shouldn't apply to some files
You can exclude the file or folder from CodeCheck: right-click it in the Explorer and choose **Exclude from CodeCheck**. To keep one violation and record why it is acceptable, use **Ignore** instead.

### Some reference kinds are missing
Not every token has an entity. Keywords and number literals don't. Not every entity has every kind of reference, either. For example, C has no implementations, and a primitive `int` has no type definition.

### How do I see every command?
Open the Command Palette and type *Understand*. You can add your own keyboard shortcuts from there.

### Where can I get help?
Contact [SciTools support](https://support.scitools.com), or [open an issue](https://github.com/stinb/UnderstandForVSCode/issues).
