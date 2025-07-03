## 1. workspaceCommand.runActiveEditor()

- serverCommand.runQuery() (1)
  - serverCommand.executeQuery() (4)
  - dataSourceCommand.runDataSource() (4)
  - dataSourceCommand.populateScratchpad() (3)

## 2. notebookController.execute()

- serverCommand.executeQuery()
- dataSourceCommand.runDataSource()
- dataSourceCommand.populateScratchpad()

## 3. dataSourceEditorProvider.webview.onDidReceiveMessage()

- connectionManagerService.instance.refreshGetMeta()
- dataSourceCommand.runDataSource()
- dataSourceCommand.populateScratchpad()

## 4. serverCommand.rerunQuery()

- serverCommand.executeQuery()
- dataSourceCommand.runDataSource()
