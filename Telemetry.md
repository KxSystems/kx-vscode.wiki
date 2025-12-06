## Items

| Telemetry                                  | Where                                            |
| :----------------------------------------- | :----------------------------------------------- |
| Extension.Activated                        | extension.activate                               |
| CustomAuth.Extension.Actived               | extension.activate                               |
| Connection.Created.Insights                | serverCommand.updateInsights                     |
| Connection.Created.QProcess                | serverCommand.updateServers                      |
| Connection.Edited.Insights                 | serverCommand.editInsightsConnection             |
| Connection.Edited.KDB                      | serverCommand.editKdbConnection                  |
| Scratchpad.Execute.Python                  | serverCommand.executeQuery                       |
| Scratchpad.Execute.Python.Error            | serverCommand.executeQuery                       |
| Scratchpad.Execute.q                       | serverCommand.executeQuery                       |
| Scratchpad.Execute.q.Error                 | serverCommand.executeQuery                       |
| Workbook.Execute.Python                    | serverCommand.executeQuery                       |
| Workbook.Execute.Python.Error              | serverCommand.executeQuery                       |
| Workbook.Execute.q                         | serverCommand.executeQuery                       |
| Workbook.Execute.q.Error                   | serverCommand.executeQuery                       |
| GGPLOT.Display.Python                      | serverCommand.executeQuery                       |
| GGPLOT.Display.q                           | serverCommand.executeQuery                       |
| Workbook.Create.Python                     | workspace.addWorkspaceFile                       |
| Workbook.Create.q                          | workspace.addWorkspaceFile                       |
| Datasource.Created                         | dataSource.addDSToLocalFolder                    |
| Connection.Connected.Active                | ConnectionManagementService.setActiveConnection  |
| Connection.Connected.CustomAuth.KDB+       | ConnectionManagementService.connect              |
| Connection.Connected.CustomAuth.KDB+.Local | ConnectionManagementService.connect              |
| Connection.Connected.Insights              | ConnectionManagementService.connect              |
| Connection.Connected.KDB+                  | ConnectionManagementService.connect              |
| Connection.Connected.KDB+.Local            | ConnectionManagementService.connect              |
| Connection.Failed.CustomAuth.KDB+          | ConnectionManagementService.connectFailBehaviour |
| Connection.Failed.CustomAuth.KDB+.Local    | ConnectionManagementService.connectFailBehaviour |
| Connection.Failed.Insights                 | ConnectionManagementService.connectFailBehaviour |
| Connection.Failed.KDB+                     | ConnectionManagementService.connectFailBehaviour |
| Connection.Failed.KDB+.Local               | ConnectionManagementService.connectFailBehaviour |
| Connection.Disconnected.Insights           | ConnectionManagementService.disconnectBehaviour  |
| Connection.Disconnected.KDB                | ConnectionManagementService.disconnectBehaviour  |
| Connections.Export.All                     | command kdb.connections.export.all               |
| Connections.Export.Single                  | command kdb.connections.export.single            |
| Connections.Import                         | command kdb.connections.import                   |
| Help&Feedback.Open.ExtensionDocumentation  | command kdb.help.openDocumentation               |
| Help&Feedback.Open.ReportBug               | command kdb.help.reportBug                       |
| Help&Feedback.Open.SuggestFeature          | command kdb.help.suggestFeature                  |
| Help&Feedback.Open.Survey                  | command kdb.help.provideFeedback                 |
| Help&Feedback.Hide.Survey                  | feedbackSurveyUtils.showSurveyDialog             |
| Label.Assign.Connection                    | connLabel.addConnToLabel                         |
| Label.Cleanup.NoLabels                     | connLabel.clearWorkspaceLabels                   |
| Label.Cleanup.OrphanedMappings             | connLabel.clearWorkspaceLabels                   |
| Label.Create                               | connLabel.createNewLabel                         |
| Label.Create.Exists                        | connLabel.createNewLabel                         |
| Label.Delete                               | connLabel.deleteLabel                            |
| Label.Remove.Connection                    | connLabel.removeConnFromLabels                   |
| Label.Rename.Exists                        | connLabel.renameLabel                            |
| OpenSSL (Actual Error)                     | core.checkOpenSslInstalled                       |
