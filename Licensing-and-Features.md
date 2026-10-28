The extension uses your *Understand* license. You don't need a separate one. You can get a free trial, and students and teachers can get a free educational license. See [scitools.com/pricing](https://scitools.com/pricing).

What you see in VS Code depends on what your license includes. A view that your license doesn't cover stays hidden, so you only see the features that you can use.

| Feature | What your license needs |
|---|---|
| Navigation, hover, references, file badges | VS Code |
| Analysis, and its errors and warnings in the editor, the Problems panel and the Violations view's Analysis section | VS Code |
| Annotations | VS Code |
| The Calls and Control Flow graphs | VS Code |
| Every other graph: dependencies, UML, architectures, project graphs and plugin graphs | VS Code + GUI Access |
| CodeCheck violations: in the editor, the Problems panel and the Violations view's CodeCheck section, plus ignoring them, fixing them and the CodeCheck commands | VS Code + CodeCheck |
| Metrics view | VS Code + Export & Share Reports/Metrics |
| Metrics Treemap | VS Code + GUI Access + Export & Share Reports/Metrics |
| API Info view | VS Code + API |
| AI Overview and chat | VS Code + AI |

To see what your license includes, open *Understand* and go to **Help > Licensing**.

## Licenses in containers

In a devcontainer, a Docker container or a CI machine, you might not be able to register a license with *Understand* first. In that case, set the license code in the extension's settings:

* `understand.license.code` gives the language server its license. The code stays with the server's own process. It is never written to the machine's shared license settings.
* `understand.license.deregisterOnExit` releases the license when the server stops. A container that exits doesn't leave a license registered.
