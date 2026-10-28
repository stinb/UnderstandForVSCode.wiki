Every setting starts with `understand.`. To change one, open **File > Preferences > Settings** and search for *understand*, or run **Understand: Settings** from the Command Palette. A setting that belongs to one project, such as the project path, usually goes in **Workspace** settings rather than **User** settings.

## Project and analysis

| Setting | Default | What it does |
|---|---|---|
| `project.pathFindingMethod` | Automatic | **Automatic** finds the `.und` project in your workspace. **Manual** uses `project.path`. |
| `project.path` | none | The full path of the `.und` project folder, used when the method is Manual. |
| `analysis.automaticallyAnalyze` | on | Analyzes when the project opens, and again whenever a file is saved, created or deleted. Turn it off to analyze only when you run an Analysis command. |
| `files.watch` | `**` | Which files to watch for changes, as a [glob pattern](https://aka.ms/vscode-glob-patterns). For example, `**/src/**/*.{c,h}`. |
| `fileDecorations.enabled` | on | Shows file badges in the Explorer, on editor tabs and in Open Editors. A dimmed name means the file isn't in the project. |

## Views

| Setting | Default | What it does |
|---|---|---|
| `graphsView.enabled` | on | Shows the Graphs view. |
| `graphs.reuseTab` | off | Opens a graph in the active graph tab instead of a new one, like the Reuse checkbox in *Understand*'s graph window. |
| `metricsView.enabled` | on | Shows the Metrics view. |
| `metricsView.disabledMetrics` | the Git metrics | The metrics to hide, by API name, such as `AvgCountLine`. Git metrics are hidden by default because they read the repository's whole history, which takes minutes on a large repository. Remove them from the list to show them. |
| `referencesView.enabled` | on | Shows the References view. |
| `referencesView.organization` | Files | Groups references by file (**Files**) or lists them in one list (**Flat**). |
| `referencesView.preserveFocus` | on | Keeps the focus in the References view when you click a reference. Turn it off to move the focus to the editor. |
| `infoView.enabled` | on | Shows the API Info view. |
| `aiView.enabled` | on | Shows the AI Overview view. |
| `violationsView.enabled` | on | Shows the Violations view. |
| `annotationBrowser.enabled` | on | Shows the Annotations view. |

## Editor

| Setting | Default | What it does |
|---|---|---|
| `hover` | none | Replaces the hover text for a kind of entity. Each key is a kind filter, such as `Function` or `Python Function`. Each value is the text to show, which can use `{name}`, `{longname}`, `{kind}`, `{type}`, `{parameters}` and `{value}`. |
| `violations.hover.detailedDescription` | on | Shows a check's detailed description when you hover over its violation. |
| `annotations.enabled` | on | Shows annotations everywhere in VS Code. Turning it off hides them but doesn't delete them. |
| `annotations.gutterIcons` | on | Marks annotated lines in the gutter and on the scrollbar. |

## AI

| Setting | Default | What it does |
|---|---|---|
| `AI.provider` | Understand Local | The AI provider: Understand Local or Remote, LM Studio, Ollama, ChatGPT, Claude, Gemini, Grok or another. Run **Understand: AI: Edit Understand AI Provider Settings** to set it up. |
| `ai.chatSize` | Half | Opens a chat at full or half width. |

## License

| Setting | Default | What it does |
|---|---|---|
| `license.code` | none | A license code that only the extension's language server uses. It is never written to the machine's shared license settings. This is meant for containers. |
| `license.deregisterOnExit` | off | Releases the license when the language server stops, so a container that exits doesn't leave a license registered. |

## Language server

| Setting | Default | What it does |
|---|---|---|
| `server.executable` | none | The command or full path for `userver`. When this is empty, `userver` must be on your PATH. |
| `server.communicationProtocol` | Named Pipe | How VS Code talks to `userver`: **Named Pipe** or **TCP Socket**. |
| `server.communicationTcpPort` | 6789 | The port to use with TCP Socket. |
| `trace.server` | Off | Logs the messages between VS Code and `userver` in the Output panel's *Understand* channel. **Verbose** logs the most detail, which helps when you report a problem. |
