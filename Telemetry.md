## Proposed

| Telemetry                      | Where                                |
| :----------------------------- | :----------------------------------- |
| Extension.Activated            | extension.activate                   |
| Extension.CustomAuth.Activated | extension.activate                   |
|                                |                                      |
| Run.Workbook.repl.q            |                                      |
| Run.Workbook.repl.py           |                                      |
| Run.Workbook.repl.sql          |                                      |
| Run.File.repl.q                |                                      |
| Run.File.repl.py               |                                      |
| Run.File.repl.sql              |                                      |
| Run.Cell.repl.q                |                                      |
| Run.Cell.repl.py               |                                      |
| Run.Cell.repl.sql              |                                      |
|                                |                                      |
| Run.Workbook.kdb.q             |                                      |
| Run.Workbook.kdb.py            |                                      |
| Run.Workbook.kdb.sql           |                                      |
| Run.File.kdb.q                 |                                      |
| Run.File.kdb.py                |                                      |
| Run.File.kdb.sql               |                                      |
| Run.Cell.kdb.q                 |                                      |
| Run.Cell.kdb.py                |                                      |
| Run.Cell.kdb.sql               |                                      |
|                                |                                      |
| Run.Workbook.kdb.quick.q       |                                      |
| Run.Workbook.kdb.quick.py      |                                      |
| Run.Workbook.kdb.quick.sql     |                                      |
| Run.File.kdb.quick.q           |                                      |
| Run.File.kdb.quick.py          |                                      |
| Run.File.kdb.quick.sql         |                                      |
| Run.Cell.kdb.quick.q           |                                      |
| Run.Cell.kdb.quick.py          |                                      |
| Run.Cell.kdb.quick.sql         |                                      |
|                                |                                      |
| Run.Workbook.ie.q              |                                      |
| Run.Workbook.ie.py             |                                      |
| Run.Workbook.ie.sql            |                                      |
| Run.File.ie.q                  |                                      |
| Run.File.ie.py                 |                                      |
| Run.File.ie.sql                |                                      |
| Run.Cell.ie.q                  |                                      |
| Run.Cell.ie.py                 |                                      |
| Run.Cell.ie.sql                |                                      |
|                                |                                      |
| Run.Workbook.ie.dap.q          |                                      |
| Run.Workbook.ie.dap.py         |                                      |
| Run.File.ie.dap.q              |                                      |
| Run.File.ie.dap.py             |                                      |
| Run.Cell.ie.dap.q              |                                      |
| Run.Cell.ie.dap.py             |                                      |
|                                |                                      |
| Run.Datasource.api             |                                      |
| Run.Datasource.q               |                                      |
| Run.Datasource.sql             |                                      |
| Run.Datasource.uda             |                                      |
|                                |                                      |
| Populate.Datasource.api        |                                      |
| Populate.Datasource.q          |                                      |
| Populate.Datasource.sql        |                                      |
| Populate.Datasource.uda        |                                      |
|                                |                                      |
| Populate.Workbook.q            |                                      |
| Populate.Workbook.py           |                                      |
| Populate.Workbook.sql          |                                      |
| Populate.File.q                |                                      |
| Populate.File.py               |                                      |
| Populate.File.sql              |                                      |
| Populate.Cell.q                |                                      |
| Populate.Cell.py               |                                      |
| Populate.Cell.sql              |                                      |
|                                |                                      |
| Connection.Export.All          |                                      |
| Connection.Export.Single       |                                      |
| Connection.Import              |                                      |
|                                |                                      |
| Install.kdbx                   |                                      |
| Install.kdbx.workspace         |                                      |
| Labels.Add                     |                                      |
| Labels.Used                    |                                      |
| Debugger.Start                 |                                      |
| Repl.Start                     |                                      |
| Scratchpad.Reset               |                                      |
| Graphics.Shown.kdb.q           |                                      |
| Graphics.Shown.kdb.py          |                                      |
| Graphics.Shown.ie.q            |                                      |
| Graphics.Shown.ie.py           |                                      |
|                                |                                      |
| Help.Open.Documentation        | command kdb.help.openDocumentation   |
| Help.Open.ReportBug            | command kdb.help.reportBug           |
| Help.Open.SuggestFeature       | command kdb.help.suggestFeature      |
| Help.Open.Survey               | command kdb.help.provideFeedback     |
| Help.Hide.Survey               | feedbackSurveyUtils.showSurveyDialog |

## Existing

| Telemetry                                    | Where                                            |
| :------------------------------------------- | :----------------------------------------------- |
| Extension.Activated                          | extension.activate                               |
| CustomAuth.Extension.Actived                 | extension.activate                               |
| Connection.Created.Insights                  | serverCommand.updateInsights                     |
| Connection.Created.QProcess                  | serverCommand.updateServers                      |
| Connection.Edited.Insights                   | serverCommand.editInsightsConnection             |
| Connection.Edited.KDB                        | serverCommand.editKdbConnection                  |
| Scratchpad.Execute.Python                    | serverCommand.executeQuery                       |
| Scratchpad.Execute.Python.Error              | serverCommand.executeQuery                       |
| Scratchpad.Execute.q                         | serverCommand.executeQuery                       |
| Scratchpad.Execute.q.Error                   | serverCommand.executeQuery                       |
| Workbook.Execute.Python                      | serverCommand.executeQuery                       |
| Workbook.Execute.Python.Error                | serverCommand.executeQuery                       |
| Workbook.Execute.q                           | serverCommand.executeQuery                       |
| Workbook.Execute.q.Error                     | serverCommand.executeQuery                       |
| GGPLOT.Display.Python                        | serverCommand.executeQuery                       |
| GGPLOT.Display.q                             | serverCommand.executeQuery                       |
| Workbook.Create.Python                       | workspace.addWorkspaceFile                       |
| Workbook.Create.q                            | workspace.addWorkspaceFile                       |
| Datasource.Created                           | dataSource.addDSToLocalFolder                    |
| Datasource.API.Run                           | dataSourceCommand.runDataSource                  |
| Datasource.QSQL.Run                          | dataSourceCommand.runDataSource                  |
| Datasource.SQL.Run                           | dataSourceCommand.runDataSource                  |
| Datasource.UDA.Run                           | dataSourceCommand.runDataSource                  |
| Datasource.API.Run.Error                     | dataSourceCommand.runDataSource                  |
| Datasource.QSQL.Run.Error                    | dataSourceCommand.runDataSource                  |
| Datasource.SQL.Run.Error                     | dataSourceCommand.runDataSource                  |
| Datasource.UDA.Run.Error                     | dataSourceCommand.runDataSource                  |
| Datasource.API.Scratchpad.Populated          | insightsConnection.importScratchpad              |
| Datasource.QSQL.Scratchpad.Populated         | insightsConnection.importScratchpad              |
| Datasource.SQL.Scratchpad.Populated          | insightsConnection.importScratchpad              |
| Datasource.UDA.Scratchpad.Populated          | insightsConnection.importScratchpad              |
| Datasource.API.Scratchpad.Populated.Errored  | insightsConnection.importScratchpad              |
| Datasource.QSQL.Scratchpad.Populated.Errored | insightsConnection.importScratchpad              |
| Datasource.SQL.Scratchpad.Populated.Errored  | insightsConnection.importScratchpad              |
| Datasource.UDA.Scratchpad.Populated.Errored  | insightsConnection.importScratchpad              |
| Scratchpad.Reseted                           | insightsConnection.resetScratchpad               |
| Connection.Connected.Active                  | ConnectionManagementService.setActiveConnection  |
| Connection.Connected.CustomAuth.KDB+         | ConnectionManagementService.connect              |
| Connection.Connected.CustomAuth.KDB+.Local   | ConnectionManagementService.connect              |
| Connection.Connected.Insights                | ConnectionManagementService.connect              |
| Connection.Connected.KDB+                    | ConnectionManagementService.connect              |
| Connection.Connected.KDB+.Local              | ConnectionManagementService.connect              |
| Connection.Failed.CustomAuth.KDB+            | ConnectionManagementService.connectFailBehaviour |
| Connection.Failed.CustomAuth.KDB+.Local      | ConnectionManagementService.connectFailBehaviour |
| Connection.Failed.Insights                   | ConnectionManagementService.connectFailBehaviour |
| Connection.Failed.KDB+                       | ConnectionManagementService.connectFailBehaviour |
| Connection.Failed.KDB+.Local                 | ConnectionManagementService.connectFailBehaviour |
| Connection.Disconnected.Insights             | ConnectionManagementService.disconnectBehaviour  |
| Connection.Disconnected.KDB                  | ConnectionManagementService.disconnectBehaviour  |
| Connections.Export.All                       | command kdb.connections.export.all               |
| Connections.Export.Single                    | command kdb.connections.export.single            |
| Connections.Import                           | command kdb.connections.import                   |
| Help&Feedback.Open.ExtensionDocumentation    | command kdb.help.openDocumentation               |
| Help&Feedback.Open.ReportBug                 | command kdb.help.reportBug                       |
| Help&Feedback.Open.SuggestFeature            | command kdb.help.suggestFeature                  |
| Help&Feedback.Open.Survey                    | command kdb.help.provideFeedback                 |
| Help&Feedback.Hide.Survey                    | feedbackSurveyUtils.showSurveyDialog             |
| Label.Assign.Connection                      | connLabel.addConnToLabel                         |
| Label.Cleanup.NoLabels                       | connLabel.clearWorkspaceLabels                   |
| Label.Cleanup.OrphanedMappings               | connLabel.clearWorkspaceLabels                   |
| Label.Create                                 | connLabel.createNewLabel                         |
| Label.Create.Exists                          | connLabel.createNewLabel                         |
| Label.Delete                                 | connLabel.deleteLabel                            |
| Label.Remove.Connection                      | connLabel.removeConnFromLabels                   |
| Label.Rename.Exists                          | connLabel.renameLabel                            |
| OpenSSL (Actual Error)                       | core.checkOpenSslInstalled                       |
