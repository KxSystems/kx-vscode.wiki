## Commands

| Command Palette                     |
| :---------------------------------- |
| KX: Welcome to KDB-X                |
| KX: Install KDB-X                   |
| KX: Start REPL                      |
| -                                   |
| KX: New Connection                  |
| KX: New Notebook                    |
| KX: New Workbook (q)                |
| KX: New Workbook (Python)           |
| KX: New Datasource                  |
| -                                   |
| KX: Focus on Connections view       |
| KX: Focus on Datasources view       |
| KX: Focus on Workbooks view         |
| KX: Focus on Query History view     |
| KX: Focus on Help and Feedback view |
| -                                   |
| KX: Import connections              |
| KX: Export connections              |

## Keybindings

| Command                       | When           | Shortcut                 | MacOS                 |
| :---------------------------- | :------------- | :----------------------- | :-------------------- |
| KX: Execute Current Selection | `q` `py` `sql` | `ctrl`+`d`               | `⌘`+`d`               |
| KX: Execute Entire File       | `q` `py` `sql` | `ctrl`+`shift`+`d`       | `⌘`+`shift`+`d`       |
| KX: Execute Current Block     | `q`            | `ctrl`+`shift`+`e`       | `⌘`+`shift`+`e`       |
| KX: Populate Scratchpad       | `q` `py` `sql` | `ctrl`+`shift`+`alt`+`p` | `⌘`+`shift`+`alt`+`p` |
| KX: Choose Execution Target   | `q` `py` `sql` | `ctrl`+`alt`+`t`         | `⌘`+`alt`+`t`         |
| KX: Toggle Parameter Cache    | `q`            | `ctrl`+`shift`+`y`       | `⌘`+`shift`+`y`       |
| KX: Reset Scratchpad          | `q` `py` `sql` | `ctrl`+`shift`+`delete`  | `⌘`+`shift`+`delete`  |

## Settings

| Setting                                   | Scope    | Type      | Default       |
| :---------------------------------------- | :------- | :-------- | :------------ |
| kdb.qHomeDirectory                        | machine  | `string`  | `""`          |
| kdb.servers                               | machine  | `object`  | `{}`          |
| kdb.insightsEnterpriseConnections         | machine  | `object`  | `{}`          |
| kdb.connectionLabels                      | machine  | `array`   | `[]`          |
| kdb.labelsConnectionMap                   | machine  | `array`   | `[]`          |
| kdb.hideSurvey                            | machine  | `boolean` | `false`       |
| kdb.hideSourceExpressions                 | machine  | `boolean` | `true`        |
| kdb.hideSubscribeRegistrationNotification | machine  | `boolean` | `false`       |
| kdb.neverShowQInstallAgain                | machine  | `boolean` | `false`       |
| kdb.autoFocusOutputOnEntry                | machine  | `boolean` | `true`        |
| kdb.qHomeDirectoryWorkspace               | resource | `string`  | `""`          |
| kdb.connectionMap                         | resource | `object`  | `{}`          |
| kdb.targetMap                             | resource | `object`  | `{}`          |
| kdb.linting                               | resource | `boolean` | `false`       |
| kdb.refactoring                           | resource | `string`  | `"Workspace"` |

## Execution

| Type       | REPL | My q | IE SP | IE q/SQL | IE API | IE UDA | IE Populate SP |
| :--------- | :--: | :--: | :---: | :------: | :----: | :----: | :------------: |
| File `q`   |  ✓   |  ✓   |   ✓   |    ✓     |        |        |       ✓        |
| File `py`  |  ✓   |  ✓   |   ✓   |    ✓     |        |        |       ✓        |
| File `sql` |  ✓   |      |       |    ✓     |        |        |       ✓        |
| Cell `q`   |  ✓   |  ✓   |   ✓   |    ✓     |        |        |       ✓        |
| Cell `py`  |  ✓   |  ✓   |   ✓   |    ✓     |        |        |       ✓        |
| Cell `sql` |  ✓   |      |       |    ✓     |        |        |       ✓        |
| Datasource |      |      |       |    ✓     |   ✓    |   ✓    |       ✓        |
