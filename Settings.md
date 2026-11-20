Every setting starts with `understand.`. To change one, open **File > Preferences > Settings** and search for *understand*, or run **Understand: Settings** from the Command Palette. A setting that belongs to one project, such as the project path, usually goes in **Workspace** settings rather than **User** settings.

## Project and analysis

| Setting | Default | What it does |
|---|---|---|
| `project.pathFindingMethod` | Automatic | **Automatic** uses `project.path` if it is set, and otherwise the first `.und` project that it finds in your workspace. **Manual** uses only `project.path`. |
| `project.path` | none | The full path of the `.und` project folder. Both methods use it when it is set. |
| `analysis.automaticallyAnalyze` | on | Analyzes when the project opens, and again whenever a file is saved, created or deleted. Turn it off to analyze only when you run an Analysis command. |
| `files.watch` | `**` | Which files to watch for changes, as a [glob pattern](https://aka.ms/vscode-glob-patterns). For example, `**/src/**/*.{c,h}`. |
| `fileDecorations.enabled` | on | Shows file badges in the Explorer, on editor tabs and in Open Editors. A dimmed name with no letter means the file isn't in the project. |

## Views

| Setting | Default | What it does |
|---|---|---|
| `graphsView.enabled` | on | Fills the Graphs view. Off leaves the view empty. |
| `graphs.reuseTab` | off | Opens a graph in the active graph tab instead of a new one, like the Reuse checkbox in *Understand*'s graph window. |
| `metricsView.enabled` | on | Fills the Metrics view. Off leaves the view empty. |
| `metricsView.disabledMetrics` | the Git metrics *(next release)* | The metrics to hide, by API name, such as `AvgCountLine`. Git metrics are hidden by default because they read the repository's whole history, which takes minutes on a large repository. Remove them from the list to show them. |
| `referencesView.enabled` | on | Fills the References view. Off leaves the view empty. |
| `referencesView.organization` | Files | Groups references by file (**Files**) or lists them in one list (**Flat**). |
| `referencesView.preserveFocus` | on | Keeps the focus in the References view when you click a reference. Turn it off to move the focus to the editor. |
| `infoView.enabled` | on | Shows the API Info view. |
| `aiView.enabled` | on | Fills the AI Overview view. Off leaves the view empty. |
| `aiView.automaticallyGenerate` | off | Generates an AI Overview for every card the AI Overview view shows, as *Understand*'s AI Overview window does, instead of waiting for a click. The view's title bar toggles it *(next release)*. |
| `violationsView.enabled` | on | Shows the Violations view. |
| `annotationBrowser.enabled` | on | Shows the Annotations view. |

## Editor

| Setting | Default | What it does |
|---|---|---|
| `hover` | none | Replaces the declaration at the top of the hover for a kind of entity. The comments and annotations still follow it. Each key is a kind filter, such as `Function` or `Python Function`. Each value is the text to show, which can use `{name}`, `{longname}`, `{kind}`, `{type}`, `{parameters}` and `{value}`. |
| `violations.hover.detailedDescription` | on | Shows a check's detailed description when you hover over its violation. |
| `inlayHints.types` | on | Shows the type after a declared name when the source leaves the type out, such as a C++ `auto` variable or a Rust `let`. Lines edited since the last analysis show no hint until the next one *(next release)*. |
| `inlayHints.parameterNames` | on | Shows the parameter's name before each argument of a call, from the called function's own parameter list. An argument that already says the name gets none *(next release)*. |
| `annotations.enabled` | on | Shows annotations everywhere in VS Code. Turning it off hides them but doesn't delete them. |
| `annotations.gutterIcons` | on | Marks annotated lines in the gutter and on the scrollbar. |

### Make inlay hints stand out

Most themes draw inlay hints in a faint grey, so they can be hard to see. VS Code's own settings change how they look; the extension can't. These settings apply to every extension's hints. Add them to your User `settings.json`:

```json
"editor.inlayHints.padding": true,
"workbench.colorCustomizations": {
  "editorInlayHint.typeForeground": "#000000",
  "editorInlayHint.typeBackground": "#ffd000",
  "editorInlayHint.parameterForeground": "#000000",
  "editorInlayHint.parameterBackground": "#40d0ff"
}
```

This draws type hints in black on yellow and parameter names in black on blue, each in its own box. To show hints only while you hold <kbd>Ctrl</kbd>+<kbd>Alt</kbd>, set `editor.inlayHints.enabled` to `offUnlessPressed`.

## AI

| Setting | Default | What it does |
|---|---|---|
| `AI.provider` | Understand Local | The AI provider: Understand Local or Remote, LM Studio, Ollama, ChatGPT, Claude, Gemini, Grok or another. Run **Understand: AI: Edit Understand AI Provider Settings** to set it up. |
| `ai.chatSize` | Half | **Half** opens a chat beside your code. **Full** opens it in the current editor group. |

## License

| Setting | Default | What it does |
|---|---|---|
| `license.code` | none | A license code that only the extension's language server uses. It is never written to the machine's shared license settings. This is meant for containers. |
| `license.deregisterOnExit` | off | Deregisters this machine's installation of the license code when the language server stops, so a container that exits doesn't leave an installation registered. |

## Language server

| Setting | Default | What it does |
|---|---|---|
| `server.executable` | none | The command or full path for `userver`. When this is empty, VS Code looks for `userver` on your PATH, and on macOS also in `/Applications/Understand.app`. |
| `server.communicationProtocol` | Named Pipe | How VS Code talks to `userver`: **Named Pipe** or **TCP Socket**. |
| `server.communicationTcpPort` | 6789 | The port to use with TCP Socket. |
| `trace.server` | Off | Logs the messages between VS Code and `userver` in the Output panel's *Understand* channel. **Verbose** logs the most detail, which helps when you report a problem. |

The server is started with `--locale` set to VS Code's display language when the extension has translations for that language. Otherwise it uses the system locale, as *Understand* does. The server's own text changes only when Understand's translation files for that language are installed.
