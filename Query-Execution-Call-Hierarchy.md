## Files of Interest

### .q

#### Actions

- Execute Entire File
- Execute Current Selection
- Execute Current Block
- Populate Scratchpad

Runs on [workspaceCommand.runActiveEditor()](https://github.com/KxSystems/kx-vscode/wiki/Top-Level-Error-Handling-and-User-Notification-Functions#1-workspacecommandrunactiveeditor)

### .py

#### Actions

- Execute Entire File
- Execute Current Selection

Runs on [workspaceCommand.runActiveEditor()](https://github.com/KxSystems/kx-vscode/wiki/Top-Level-Error-Handling-and-User-Notification-Functions#1-workspacecommandrunactiveeditor)

### .sql

#### Actions

- Execute Entire File
- Populate Scratchpad

Runs on [workspaceCommand.runActiveEditor()](https://github.com/KxSystems/kx-vscode/wiki/Top-Level-Error-Handling-and-User-Notification-Functions#1-workspacecommandrunactiveeditor)

### .kxnb

#### Actions

- Run code block(s)

Runs on [notebookController.execute()](https://github.com/KxSystems/kx-vscode/wiki/Top-Level-Error-Handling-and-User-Notification-Functions#2-notebookcontrollerexecute)

### .kdb.json

#### Actions

- Run
- Populate Scratchpad
- Refresh Meta

Runs on [dataSourceEditorProvider.webview.onDidReceiveMessage()](https://github.com/KxSystems/kx-vscode/wiki/Top-Level-Error-Handling-and-User-Notification-Functions#3-datasourceeditorproviderwebviewondidreceivemessage)

### .kdb.q

Same as [.q](https://github.com/KxSystems/kx-vscode/wiki/Query-Execution-Call-Hierarchy#q)

### .kdb.py

Same as [.py](https://github.com/KxSystems/kx-vscode/wiki/Query-Execution-Call-Hierarchy#py)

### .quke

No actions.

## Connections Explorer

- serverCommand.refreshGetMeta()
- serverCommand.resetScratchpad()
