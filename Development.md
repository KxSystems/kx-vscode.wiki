## Clone Repo

```sh
git clone https://github.com/KxSystems/kx-vscode.git
```

## Debugging

<img width="356" height="411" alt="image" src="https://github.com/user-attachments/assets/f8f39b88-43a0-44a5-b26a-6a9141a13f47" />

Extension [Unit Tests](https://github.com/KxSystems/kx-vscode/tree/dev/test/suite) can be debugged by selecting `Extension Tests` target from run and debug tab. Testing will stop at in any breakpoint set in test or source file.

Extension [UI Tests](https://github.com/KxSystems/kx-vscode/tree/dev/test/ui) can be debugged by selecting `Extension UI Tests` target from run and debug tab. 

## NPM Scripts

| Script      | Description                                 |
| :---------- | :------------------------------------------ |
| update-deps | Update dependencies to latest patch version |
| format      | Format all `ts` files                       |
| lint        | Lint all `ts` files                         |
| package     | Produce `vsix`                              |
| test        | Test all code                               |
| coverage    | Test and prepare coverage reports           |
| ui-test     | Perform Selenium tests                      |


