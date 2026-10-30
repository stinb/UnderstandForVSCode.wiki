The extension uses your *Understand* license. You don't need a separate one. You can get a free trial. Students and teachers, and qualifying open-source projects, can use *Understand* for free. See [scitools.com/pricing](https://scitools.com/pricing).

What you see in VS Code depends on what your license includes. A view that your license doesn't cover stays hidden, so you only see the features that you can use.

| Feature | What your license needs |
|---|---|
| Navigation, hover, references, file badges | VS Code Plugin |
| Analysis, and its errors and warnings in the editor, the Problems panel and the Violations view's Analysis section *(next release)* | VS Code Plugin |
| Annotations | VS Code Plugin |
| The Calls and Control Flow graphs | VS Code Plugin |
| Every other graph: dependencies, UML, architectures, project graphs and plugin graphs | VS Code Plugin + GUI Access |
| CodeCheck violations: in the editor, the Problems panel and the Violations view's CodeCheck section, plus ignoring them, fixing them and the CodeCheck commands | VS Code Plugin + CodeCheck |
| Metrics view, and the metric colors in graphs | VS Code Plugin + Export & Share Reports/Metrics |
| Metrics Treemap | VS Code Plugin + GUI Access + Export & Share Reports/Metrics |
| API Info view | VS Code Plugin + API Access |
| AI Overview and chat | VS Code Plugin + AI Features |

To see what your license includes, run `und license` in a terminal. It lists the license's *Enabled Options*.

## Licenses in containers

In a devcontainer, a Docker container or a CI machine, you might not be able to register a license with *Understand* first. In that case, set the license code in the extension's settings:

* `understand.license.code` gives the language server its license. The code stays with the server's own process. It is never written to the machine's shared license settings.
* `understand.license.deregisterOnExit` deregisters the container's installation when the server stops. A container that exits doesn't leave an installation registered.
