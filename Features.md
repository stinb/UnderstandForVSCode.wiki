This page tours everything Understand for VS Code does. The features are grouped by what you're trying to get done. A <img src="icons/lock.svg" width="14" height="14" alt="needs a license feature"> marks a feature that needs a particular license. See [Licensing and Features](Licensing-and-Features) for the details.

Every command starts with **Understand:** in the Command Palette. You'll also find most of them in the right-click menus and in the **Understand** view in the Activity Bar.

---

## Navigate your code

![Peeking at every reference to a function](images/references.png)

You can move through a large or unfamiliar codebase using *Understand*'s resolved references. These are not text matches.

* **Go to and peek at** definitions, declarations, type definitions, implementations and references.
* **The References view** lists everything that refers to the entity under your cursor. You can pin entities to keep them in the view and dismiss the ones you've finished with. For a heavily used entity, each file shows how many references it has and lists them when you expand it *(next release)*.
* **Hover** over a name to see its declaration, its comments and its annotations. You can change the declaration part for each kind of entity.
* **Inlay hints** write the type after a declared name when the source leaves it out, such as a C++ `auto` variable, and the parameter's name before each argument of a call: `resize(width: 3, height: 4)`. Both come from *Understand*'s analysis, not from the text, and each has its own setting. If the hints are hard to see, you can make them stand out; see [Settings](Settings#make-inlay-hints-stand-out) *(next release)*.
* **File badges** in the Explorer and on editor tabs show which files are analyzed, which need analysis, and which ones CodeCheck skips.
![A hover with the declaration, its comment and its AI overview](images/hover.png)
![The inferred types after declared names and parameter names before arguments](images/inlay-hints.png)

* **17+ languages** are supported, including C/C++, C#, Java, Python, Ada, Fortran, JOVIAL, Pascal, VHDL, Visual Basic and the web languages.

## Visualize with graphs

You can open *Understand*'s interactive graphs in an editor tab, next to your code.

![A control flow graph with its toolbar and options](images/graph-control-flow.png)

* **Entity graphs** show what the entity under your cursor calls, includes, inherits or depends on. Every license includes call trees and control flow. Butterflies, dependencies, UML class diagrams and the other graphs need GUI Access <img src="icons/lock.svg" width="14" height="14" alt="needs a license feature">.
* **Project and architecture graphs** <img src="icons/lock.svg" width="14" height="14" alt="needs a license feature"> show the shape of the whole system. To change an architecture, use *Understand*.
* **The Metrics Treemap** <img src="icons/lock.svg" width="14" height="14" alt="needs a license feature"> draws the project's files, classes or functions sized and colored by any two metrics.
* **Plugin graphs** <img src="icons/lock.svg" width="14" height="14" alt="needs a license feature"> are the graph plugins that you've turned on in *Understand*. They appear in VS Code too.
* **Explore the graph:** you can pan, zoom, search and select. You can expand or hide edges, highlight paths, and use the mini-map and the legend. Undo and Redo work too.
* **Peek at a node:** with the toolbar's Peek on, a click on a node shows its source in the graph, with the node's own lines marked, and its Information or AI overview. A second click on the same node closes it.
* **Source text is colored** as in *Understand*'s editor: comments green, and keywords, strings, numbers and preprocessor lines in VS Code's theme colors. A Control Flow graph shows the most text. Switching VS Code's theme recolors an open graph without redrawing it.
* **Make the graph yours:** you can choose variants and options, and you can restyle the nodes and edges from the legend. Themes are shared with *Understand*.
* **Keep and share graphs:** you can save a graph's state to come back to later. You can also save the graph as PNG, JPG, SVG, Visio, DOT or PlantUML, copy it to the clipboard, or print it.
* **Sync** keeps an open graph following the entity under your cursor.
* **Whole-project graphs ask first.** A graph on the root of an architecture covers the whole project and can take minutes, so VS Code asks before it draws one. A graph on a sub-architecture covers less, so VS Code draws it without asking.
* **Keyboard shortcuts in a graph tab:**

  | Keys (Windows and Linux) | Keys (macOS) | Action |
  |---|---|---|
  | Ctrl+= / Ctrl+- | Cmd+= / Cmd+- | Zoom in / out |
  | Ctrl+S | Cmd+S | Save the graph as an image or file |
  | Ctrl+C | Cmd+C | Copy the graph image |
  | Ctrl+F | Cmd+F | Find, or find the next match |
  | Ctrl+Shift+F | Cmd+Shift+F | Find the previous match |
  | Ctrl+Z | Cmd+Z | Undo |
  | Ctrl+Shift+Z or Ctrl+Y | Cmd+Shift+Z or Cmd+Y | Redo |
  | Ctrl+A | Cmd+A | Select all |
  | Delete | Delete | Hide the selected nodes |
  | Arrow keys or W A S D | Arrow keys or W A S D | Scroll |
  | Esc | Esc | Close menus and clear the search |

![A UML class diagram for one folder of the project](images/graph-uml.png)

![The Metrics Treemap: files sized by lines and colored by complexity](images/treemap.png)

## Check against standards

![A CodeCheck violation in the editor, with its description and fixes, and the Violations view](images/violations.png)

You can see problems as you write code: the errors and warnings that analysis finds, and the violations from the same CodeCheck configurations that your team runs in *Understand*. Analysis errors and warnings come with every license *(next release)*. CodeCheck violations need CodeCheck <img src="icons/lock.svg" width="14" height="14" alt="needs a license feature">.

* **Problems appear where you work:** in the editor, in the Problems panel and in the Explorer. Each one has the severity that its check sets.
* **The Violations view** has two sections *(next release)*. **CodeCheck** lists the violations that the background checks found, and **Analysis** lists the analysis errors and warnings. Each section shows up to 20,000 rows and says *N of M (truncated)* when a project has more. You can group the view by file, check, severity or entity, and you can filter it to the current file.
* **Act on a violation:** you can read the check's full description, apply a quick fix where one exists, or ignore the violation with a reason that your team can review.
* **Standards** include MISRA, AUTOSAR, CERT and others, plus your own custom checks.
* **Keep checks out** of third-party or generated code by excluding a file or folder from CodeCheck.
* **Configuration cards** show how each configuration runs and which checks it includes.

## Measure with metrics

* **The Metrics view** <img src="icons/lock.svg" width="14" height="14" alt="needs a license feature"> shows the metrics for the current file, class or function as you move through the code.
* You choose which metrics to show. Git history metrics are off by default *(next release)* so that large repositories stay fast.
* You can copy a metric's name and value, or its API name for use in scripts.

![The Metrics view for the function under the cursor](images/metrics.png)

## Annotate your code

You can capture what you know about your code, right next to it.

![An annotation open beside the line it belongs to, and the Annotations view](images/annotations.png)

* **Annotate a line, an entity or an architecture node.** Annotations are marked in the gutter and on the scrollbar.
* **Templates** give annotations structured fields. You can also attach files to an annotation.
* **The Annotations view** lists every annotation in the project. It can show you the ones that are missing a required field.
* Annotations are shared with *Understand* and with your team.

## Ask AI

* **AI Overview** <img src="icons/lock.svg" width="14" height="14" alt="needs a license feature"> explains the entity under your cursor in plain language. The view's title bar can switch it to generate an overview for every card it shows, as *Understand*'s window does; it waits for a click by default *(next release)*.
* **Chat** <img src="icons/lock.svg" width="14" height="14" alt="needs a license feature"> about your code with the AI provider that you choose. You can save the chat or copy it.

## Analyze automatically

![Analysis progress in the status bar](images/analysis.png)

* The project is analyzed when you open it and again whenever you save, create or delete a file. You can turn this off and analyze when you choose instead.
* You can analyze everything, only the files that changed, or only the current file.
* The status bar shows the progress of an analysis, and the state of the current file between analyses.

## Work alongside Understand

![Understand](https://raw.githubusercontent.com/stinb/UnderstandForVSCode/main/res/screenshotUnderstand.png)

* **Explore in Understand** opens the current file in *Understand*. Use it for the full set of graphs, reports, metrics and the API.
* **Shared project:** both tools read the same database, so they agree on references, violations, annotations and graph settings.
* **API Info view** <img src="icons/lock.svg" width="14" height="14" alt="needs a license feature"> shows the current entity the way the [Python API](https://docs.scitools.com/python/index.html) reads it. It helps when you write scripts and plugins.
* **Containers and devcontainers:** you can give the extension a license code in its settings. The license is released when the server stops, and `understand.license.deregisterOnExit` also deregisters the container's installation.
* **Your language:** the extension shows its text in VS Code's display language where a translation exists, Japanese and Simplified Chinese today, and the language server follows it, so AI overviews come back in that language when Understand's translation files for it are installed. Strings without a translation stay English.
