> **Understand for VS Code** puts Understand's analysis inside your editor. You can see how your code fits together, check it against coding standards, and measure it, all without leaving VS Code.

![Understand for VS Code: the source, a control flow graph, and the AI Overview, Graphs, Metrics and References views](images/hero.png)

**[Getting started video](https://youtu.be/4Unt2SXtkrE)** (2024): install, set up and navigate

The extension connects to *Understand*'s language server, which reads the same project database that *Understand* uses. Graphs, violations, annotations and themes are shared between the two. A change you make in one shows up in the other.

## What you can do

| | |
|---|---|
| <img src="icons/browse-on.svg" width="20" height="20" alt=""> **[Navigate](Features#navigate-your-code)** | You can go to definitions, declarations, implementations and every reference, in 17+ languages. |
| <img src="icons/graph.svg" width="20" height="20" alt=""> **[Visualize](Features#visualize-with-graphs)** | You can open *Understand*'s interactive graphs in an editor tab: call trees, dependencies, UML, control flow, architectures and treemaps. |
| <img src="icons/alert.svg" width="20" height="20" alt=""> **[Check standards](Features#check-against-standards)** | You can see CodeCheck violations as you work, for MISRA, AUTOSAR, CERT and your own checks. You can also ignore them, group them and fix them. |
| <img src="icons/metrics.svg" width="20" height="20" alt=""> **[Measure](Features#measure-with-metrics)** | You can see the metrics for the current file, class or function, and you can draw the whole project as a treemap. |
| <img src="icons/annotation.svg" width="20" height="20" alt=""> **[Annotate](Features#annotate-your-code)** | You can attach notes, fields and files to lines, entities and architectures, and you share them with your team. |
| <img src="icons/ai.svg" width="20" height="20" alt=""> **[Ask AI](Features#ask-ai)** | You can get an AI overview of any entity, and you can chat about it with the AI provider you choose. |
| <img src="icons/understand.svg" width="20" height="20" alt=""> **[Stay in sync](Features#work-alongside-understand)** | You can follow your cursor in an open graph, and you can open any file in *Understand* for the full experience. |

See **[Features](Features)** for the full tour. See **[Recent Improvements](Recent-Improvements)** for what changed lately.

## Get started

1. **Install *Understand*.** It includes `userver`, the language server that the extension talks to.
2. **Install the extension.** Search for `scitools.understand` in the Extensions view. See [Installing the Extension](Installing-the-Extension) for other ways to install it.
3. **Open a folder that has a `.und` project in it.** The extension starts by itself and analyzes your code. If you don't have a project yet, run **Understand: Explore in Understand: New Project**.

The extension needs an *Understand* license. Which views you see depends on what your license includes. See **[Licensing and Features](Licensing-and-Features)**.

## Requirements

* An operating system that *Understand* supports. See [System requirements](https://docs.scitools.com/help/getting-started/supported-languages.html#operating-systems).
* VS Code 1.85 or later
* *Understand*, installed on the same machine
* An *Understand* license that includes the VS Code Plugin feature

## More

* **[Features](Features)**: everything the extension does.
* **[Licensing and Features](Licensing-and-Features)**: which feature needs which license.
* **[Settings](Settings)**: every setting and what it does.
* **[FAQ](FAQ)**: common questions and fixes.
* **[Release notes](https://github.com/stinb/UnderstandForVSCode/blob/main/CHANGELOG.md)**: what changed in each version.
* **[Supported languages](https://docs.scitools.com/help/getting-started/supported-languages.html#languages)**
* **For developers:** [Building](Building-the-Extension) · [Configuring VS Code](Configuring-VS-Code) · [Publishing](Updating-the-VSIX)
