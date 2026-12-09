This page covers what changed in Understand for VS Code since mid-2026. Most of the work brings *Understand*'s graphs, CodeCheck results and annotations into VS Code, so you can switch to *Understand* less often. A *(next release)* mark means the change ships in the next release. For every change, see the [release notes](https://github.com/stinb/UnderstandForVSCode/blob/main/CHANGELOG.md).

The screenshots show [leveldb](https://github.com/google/leveldb), analyzed with *Understand*.

![The Understand view with the AI Overview, Annotations, Graphs, API Info, Metrics, References and Violations views](images/recent-sidebar.png)

---

## Graphs work like Understand's graph window

A graph tab now has the same controls as *Understand*'s graph window. See [Visualize with graphs](Features#visualize-with-graphs) for the full list.

![A Butterfly graph of DBImpl::Write with the toolbar, the legend and the options panel](images/recent-graph-toolbar.png)

* **The toolbar** has the graph's variants, zoom with Fit Width, Fit Height and Fit Page, and Find. It also has Undo and Redo, Save and Load Graph State, Copy Image to Clipboard, the mini-map, the legend and Sync.
* **Pan and zoom:** drag the graph to pan it, and use the mouse wheel to zoom. The options panel on the right is the same one *Understand* has.
* **Node menu:** right-click a node for *Understand*'s node menu. It has Hide, Show and Highlight Edges In and Out, Highlight Path, Show Children and more. It also has the entity's actions, such as Go To Definition, Find References, AI Overview and Explore in Understand.
* **Edges:** right-click an edge to list the references it stands for.
* **Double-click** does what your *On node/cluster doubleclick* preference in *Understand* says.
* **Architecture graph:** drag entities onto an architecture to move them there. Hold Ctrl to copy them instead.
* **Legend:** right-click an entry to change its shape, colors, arrow heads or line style. You can also switch, create, rename, export and import themes. Themes are shared with *Understand*.
* **Remembered options:** a graph opens with the options *Understand* last used for it. An option you change in VS Code is remembered in both tools.
* **The Graphs view** lists the Project Graphs, each architecture's graphs, your Saved Graphs and the Metrics Treemap.
* **Large graphs:** a graph with more than 1,000 nodes redraws without animation. A slow layout shows *Calculating ideal graph layout* with a Cancel button.

## CodeCheck results in the editor

See [Check against standards](Features#check-against-standards) for how violations work in VS Code.

* **The Violations view** lists the violations that your background CodeCheck configurations found. You can group them with **Group Violations By...**. An **Analysis** section lists the analysis errors and warnings *(next release)*.
* **Quick fixes:** on a line with a violation, the lightbulb and the CodeLens offer **Ignore** and **Ignore Inline** for each check. **Ignore** stores an annotation, so you can record why. **Ignore Inline** writes an `UndCC_Line` comment.

![The Quick Fix menu on a Magic Numbers violation](images/recent-quick-fix.png)

* **Check cards:** **Show Check** opens the check as a card beside your code. The card has the check's description and the configuration it runs in. It also has the severity and options that configuration sets. You can also open a card from the check ID in the Problems panel or the hover.

![The card for the Magic Numbers check, RECOMMENDED_08, beside the code it flagged](images/recent-check-card.png)

* **Configuration cards:** **Show CodeCheck Configuration Checks** is in the Violations view's title bar. It opens a configuration as a card that shows how it runs, the paths it excludes and every check in it. Each check links to its own card.

![The card for the Background configuration and its 20 checks](images/recent-configuration-card.png)

* **Excluded paths:** a file the checks skip has an **X** badge in the Explorer and on its tab. An excluded path matches with either slash, as a full path or a project-relative one. It only matches a whole folder or file name, so excluding `Searches` no longer excludes `Searches_old`.
* **Removing an exclusion** queues the files it was hiding. **Analyze Changed Files** then brings their violations back.

## Annotations

See [Annotate your code](Features#annotate-your-code) for more.

* **Templates on the form:** a new annotation's form has a **Template** list. It starts on the project's default template. When you switch templates, fields that both templates have keep their values.
* **Metadata:** a template's Metadata is added to every annotation that you create in VS Code. You can't edit it.

![The New annotation form and its Template list](images/recent-annotation-form.png)

* **Hover:** hover over an annotated entity to see its annotations, with the author and date. You can open or delete an annotation from the hover.
* **Delete in the Annotations view:** select one or more annotations and click the Delete button in the title bar.
* **Colors:** an annotation that is missing a required field is red in the gutter, the Annotations view and the scrollbar. An annotation that ignores a violation is yellow.
* **Settings:** `understand.annotations.gutterIcons` hides the gutter icons and scrollbar marks. `understand.annotations.enabled` turns annotations off.

![The hover for MakeRoomForWrite showing its Tech Debt annotation](images/recent-annotation-hover.png)

## Views and the hover

* **API Info** shows the same rows as *Understand*'s API Info report. Each row has the API's own name, such as `kindname` and `parameters`, so you can see what a script will get.
* **Hidden views wait:** the References, Violations, Metrics and API Info views stop updating while they are hidden. They catch up when you show them, which speeds up large projects.
* **References** for a heavily used entity show a count for each file and load when you expand the file *(next release)*.
* **Custom hover:** `understand.hover` replaces the declaration in the hover with your own text for each kind of entity. See [Settings](Settings#editor).
* **Status bar:** it shows whether the current file is in the project, analyzed, or needs analysis.

![The API Info, Metrics and References views for VersionSet::LogAndApply. The red gutter icon marks an annotation that is missing a required field.](images/recent-api-info.png)

## AI

* **Edit Understand AI Provider Settings** sets up the AI provider from VS Code. It can fetch the provider's list of models.
* **Generate AI Overviews Automatically** is in the AI Overview view's title bar. It generates an overview for every card the view shows, like *Understand*'s AI Overview window does *(next release)*. It is off by default. The setting is `understand.aiView.automaticallyGenerate`.

## Other changes

* **Your language:** the extension follows VS Code's display language. Japanese and Simplified Chinese are partly translated.
* **License code:** you can give the extension a license code for containers and other places where you can't use the license dialog. See [Work alongside Understand](Features#work-alongside-understand).
* **Version check:** if your *Understand* is older than the extension needs, the extension tells you and offers a **Download Understand** button.
* **Zip and jar files:** you can open files inside a project's zip and jar files, such as the JDK's `src.zip`. They open read-only.
* **Turn off views** that you don't use, to speed up large projects. See [Settings](Settings#views).

## Coming next

* **Inlay hints** show the type after a declared name when the source leaves it out, such as a C++ `auto` variable. They also show the parameter name before each argument of a call. See [Navigate your code](Features#navigate-your-code) *(next release)*.
