### The extension doesn't find my project
The extension starts with VS Code and looks for a `.und` project folder in the folder that you open. If the *Understand* item in the status bar shows an error, open the folder that contains your project, set `understand.project.path`, or create a project with **Understand: Explore in Understand: New Project**.

### "Launching server using command userver failed"
VS Code can't find `userver`, which comes with *Understand*. On Windows, the installer usually adds it to your PATH. On macOS, VS Code also looks in `/Applications/Understand.app`. Otherwise, set `understand.server.executable` to the full path of `userver`.

### A view or command I expected is missing
Some views need more than the base license. See [Licensing and Features](Licensing-and-Features). File-specific commands appear only in files that the project has analyzed.

### Results are out of date after I add, delete or fix something
Run **Understand: Analysis: Analyze Changed Files**. If your project uses `compile_commands.json`, build your project first so that the new files are listed.

### A violation shouldn't apply to some files
You can exclude the file or folder from CodeCheck: right-click it in the Explorer and choose **Exclude from CodeCheck**. To keep one violation and record why it is acceptable, use **Ignore** instead.

### Some reference kinds are missing
Not every token has an entity. Keywords and number literals don't. Not every entity has every kind of reference, either. For example, C has no implementations, and a primitive `int` has no type definition.

### Why are some problems errors and others warnings?
Each problem takes the severity of the check that found it *(next release)*:

| Found by | Shown as |
|---|---|
| Analysis errors, and Urgent checks | Error |
| Analysis warnings, and High and Medium checks | Warning |
| Low and Informational checks | Information |

Change a check's severity in its CodeCheck configuration in *Understand*. VS Code picks up the new severity at the end of the next analysis (**Analyze Changed Files** is enough), or when the project opens again. The checks don't need to run again.

### What do the letters next to file names mean?
* **X**: CodeCheck skips the file. Its tooltip names the configurations that exclude it.
* **!**: the file changed since it was last analyzed.
* **?**: the file hasn't been analyzed yet.
* A dimmed name with no letter means the file isn't in the project.

A file without a letter is analyzed and up to date. You can turn the letters off with `understand.fileDecorations.enabled`.

### Why don't I see the Git metrics?
They are hidden by default because they read the repository's whole history, which takes minutes on a large repository. To show them, remove the ones you want from `understand.metricsView.disabledMetrics`. See [Settings](Settings).

### A graph says it covers the whole project and can take minutes
A graph on the root of an architecture includes every file, so VS Code asks before it draws one. Choose **Draw** to go ahead, or draw the graph on a smaller part of the architecture.

### How do I collect logs for a support request?
1. Set `understand.trace.server` to **Verbose**.
2. Reproduce the problem.
3. Copy the *Understand* channel from the Output panel.

The language server also writes serious errors to `userver.log` in *Understand*'s settings folder. On Windows, that's `%APPDATA%\SciTools\userver.log`.

### The extension or the AI overviews are in the wrong language
The extension follows VS Code's display language, which you set with the *Configure Display Language* command; it needs that language's pack from the Marketplace. Translations exist for Japanese and Simplified Chinese, partial ones seeded from Understand's; a string without one stays English. The language server follows VS Code's language too, so AI overviews come back in it when the installed Understand is the Japanese or Chinese kit, which ship those translations. An English kit has no translation files, so its overviews stay English. In an English VS Code the server uses the system locale instead, so a Japanese Windows with the Japanese kit still gets Japanese overviews.

### How do I see every command?
Open the Command Palette and type *Understand* to see the commands that apply right now. Others are in the right-click menus and the views' title bars. You can add your own keyboard shortcuts from the Command Palette.

### Where can I get help?
Contact [SciTools support](https://docs.scitools.com/help/getting-started/contact-support.html), or [open an issue](https://github.com/stinb/UnderstandForVSCode/issues).
