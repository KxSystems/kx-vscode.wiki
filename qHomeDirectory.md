`QHOME` environment variable and `kdb.qHomeDirectory` setting are identical from the viewpoint of VS Code and they are used to locate the q executable for:

- REPL
- Bundled q connections

When `QHOME` is set through operating system, `QHOME` will always be used instead of `kdb.qHomeDirectory` for both use cases. 

`kdb.qHomeDirectory` setting is in `machine-overridable` scope which means it can be set differently per remote machine or per workspace (`.vscode/settings.json`). 

Settings for remote machine can be accessed with the following command after the remote connection is established:

<img width="617" height="115" alt="image" src="https://github.com/user-attachments/assets/0d032c0e-65cb-4462-8596-382e0e8901a3" />

If not set on a remote machine, user settings take precedence (It can be set to an empty string in remote settings to prevent overriding with user settings). For more information see VS Code [documentation](https://code.visualstudio.com/docs/configure/settings#_settings-precedence).

For REPL, a workspace `.env` [file](https://code.visualstudio.com/docs/python/environments#_environment-variables) can also be used to set `QHOME` environment variable and if neither `QHOME` nor `qHomeDirectory` is set in any scope, path is searched for a KDB-X installation.
