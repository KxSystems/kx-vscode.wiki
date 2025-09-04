`QHOME` environment variable and `kdb.qHomeDirectory` setting are identical from the viewpoint of VS Code and they are used in:

- REPL
- Bundled q connections

to locate the q executable.

When `QHOME` is set through operating system, `QHOME` will always be used instead of `kdb.qHomeDirectory` for both use cases. 

`kdb.qHomeDirectory` setting is in `machine-overridable` scope which means it can be set differently per remote machine or per workspace (`.vscode/settings.json`). Settings for remote machine can be accessed with the following command:

<img width="617" height="69" alt="image" src="https://github.com/user-attachments/assets/1ff49b91-5490-4028-97a9-0d071c5fa239" />

If not set on a remote machine, user settings take precedence. For more information see VS Code [documentaion](https://code.visualstudio.com/docs/configure/settings#_settings-precedence).

For REPL, a workspace .env file can also be used to set `QHOME` environment variable.

