## Commands

| Command Palette           |                                     |
| :------------------------ | ----------------------------------- |
| KX: Welcome to KDB-X      | KX: Focus on Connections view       |
| KX: Install KDB-X         | KX: Focus on Datasources view       |
| KX: Start REPL            | KX: Focus on Workbooks view         |
| KX: New Connection        | KX: Focus on Query History view     |
| KX: New Notebook          | KX: Focus on Help and Feedback view |
| KX: New Workbook (q)      | KX: Import connections              |
| KX: New Workbook (Python) | KX: Export connections              |
| KX: New Datasource        |                                     |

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

### REPL

| Shortcut       | Action                                    |
| -------------- | ----------------------------------------- |
| `RETURN`       | Execute command line                      |
| `BACKSPACE`    | Delete left of cursor                     |
| `DEL`          | Delete right of cursor                    |
| `LEFT`         | Move cursor left                          |
| `RIGHT`        | Move cursor right                         |
| `↑`            | History                                   |
| `↓`            | History                                   |
| `HOME`         | Move cursor to start                      |
| `END`          | Move cursor to end                        |
| `shift`+`←`    | Move cursor left                          |
| `shift`+`→`    | Move cursor right                         |
| `shift`+`UP`   | Move cursor up                            |
| `shift`+`DOWN` | Move cursor down                          |
| `ctrl`/`⌘`+`V` | Paste code                                |
| `ctrl`+`C`     | Stop execution (Restarts REPL on Windows) |
| `ctrl`+`D`     | Restart REPL                              |

## Settings

| Setting                                                                                   | Scope    | Type      | Default       |
| :---------------------------------------------------------------------------------------- | :------- | :-------- | :------------ |
| [kdb.qHomeDirectory](https://github.com/KxSystems/kx-vscode/wiki/qHomeDirectory)          | machine  | `string`  | `""`          |
| kdb.servers                                                                               | machine  | `object`  | `{}`          |
| kdb.insightsEnterpriseConnections                                                         | machine  | `object`  | `{}`          |
| kdb.connectionLabels                                                                      | machine  | `array`   | `[]`          |
| kdb.labelsConnectionMap                                                                   | machine  | `array`   | `[]`          |
| kdb.hideSurvey                                                                            | machine  | `boolean` | `false`       |
| kdb.hideSourceExpressions                                                                 | machine  | `boolean` | `true`        |
| kdb.hideSubscribeRegistrationNotification                                                 | machine  | `boolean` | `false`       |
| kdb.neverShowQInstallAgain                                                                | machine  | `boolean` | `false`       |
| kdb.autoFocusOutputOnEntry                                                                | machine  | `boolean` | `true`        |
| [kdb.qHomeDirectoryWorkspace](https://github.com/KxSystems/kx-vscode/wiki/qHomeDirectory) | resource | `string`  | `""`          |
| kdb.connectionMap                                                                         | resource | `object`  | `{}`          |
| kdb.targetMap                                                                             | resource | `object`  | `{}`          |
| kdb.linting                                                                               | resource | `boolean` | `false`       |
| kdb.refactoring                                                                           | resource | `string`  | `"Workspace"` |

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

Note: `REPL` and `My q` requires [PyKX](https://github.com/KxSystems/kx-vscode/wiki/Use-PyKX-Within-REPL) for Python support.

## Examples

Example notebooks are on [wiki](https://github.com/KxSystems/kx-vscode/wiki/Sample-KX-Notebooks).
