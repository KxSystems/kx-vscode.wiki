## Clone Repo

```sh
git clone https://github.com/KxSystems/kx-vscode.git
```

## Recommended Extensions

- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
- [lit-plugin](https://marketplace.visualstudio.com/items?itemName=runem.lit-plugin)
- [Inline HTML](https://marketplace.visualstudio.com/items?itemName=pushqrdx.inline-html)
- [esbuild Problem Matchers](https://marketplace.visualstudio.com/items?itemName=connor4312.esbuild-problem-matchers)
- [Debug Configuration Launcher](https://marketplace.visualstudio.com/items?itemName=ecmel.vscode-launcher)

## NPM Scripts

| Script        | Description                                 |
| :------------ | :------------------------------------------ |
| `update-deps` | Update dependencies to latest patch version |
| `format`      | Format all `ts` files                       |
| `lint`        | Lint all `ts` files                         |
| `package`     | Produce `vsix`                              |
| `test`        | Test all code                               |
| `coverage`    | Test and prepare coverage reports           |
| `ui-test`     | Perform Selenium tests                      |

## Debugging


Extension [Unit Tests](https://github.com/KxSystems/kx-vscode/tree/dev/test/suite) can be debugged by selecting `Extension Tests` target from run and debug tab. Testing will stop at in any breakpoint set in test or source file.

Extension [UI Tests](https://github.com/KxSystems/kx-vscode/tree/dev/test/ui) can be debugged by selecting `Extension UI Tests` target from run and debug tab. 

<img width="356" height="411" alt="image" src="https://github.com/user-attachments/assets/f8f39b88-43a0-44a5-b26a-6a9141a13f47" />

Single test files can also be debugged by clicking run button from the editor toolbar:

<img width="1276" height="226" alt="image" src="https://github.com/user-attachments/assets/26d7af9f-b28a-4f8e-b5aa-136d8daa9013" />
