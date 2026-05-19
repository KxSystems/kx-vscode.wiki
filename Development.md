## Clone Repo

```sh
git clone https://github.com/KxSystems/kx-vscode.git
```

## Recommended Extensions

- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
- [lit-plugin](https://marketplace.visualstudio.com/items?itemName=runem.lit-plugin)
- [Debug Configuration Launcher](https://marketplace.visualstudio.com/items?itemName=ecmel.vscode-launcher)

## Scripts

| Script        | Description                                 |
| :------------ | :------------------------------------------ |
| `update-deps` | Update dependencies to latest patch version |
| `format`      | Format all `ts` files                       |
| `lint`        | Lint all `ts` files                         |
| `package`     | Produce `vsix`                              |
| `test`        | Perform [Unit Tests](https://github.com/KxSystems/kx-vscode/tree/dev/test/suite)|
| `coverage`    | Produce coverage reports|
| `ui-test`     | Perform [UI Tests](https://github.com/KxSystems/kx-vscode/tree/dev/test/ui)|
| `q-test`     | Perform [q Tests](https://github.com/KxSystems/kx-vscode/tree/dev/test/q/tests)|

## Debugging


Extension [Unit Tests](https://github.com/KxSystems/kx-vscode/tree/dev/test/suite) can be debugged by selecting `Extension Tests` target from run and debug tab. 

Extension [UI Tests](https://github.com/KxSystems/kx-vscode/tree/dev/test/ui) can be debugged by selecting `Extension UI Tests` target from run and debug tab. UI Tests use [Page Object APIs](https://github.com/redhat-developer/vscode-extension-tester/wiki/Page-Object-APIs).

Testing will stop at any breakpoint set in test or source file.

<img width="356" height="411" alt="image" src="https://github.com/user-attachments/assets/f8f39b88-43a0-44a5-b26a-6a9141a13f47" />

Single test file can also be debugged by clicking run button from the editor toolbar:

<img width="935" height="247" alt="image" src="https://github.com/user-attachments/assets/f9708542-583b-41d1-a941-97abcb6cb14b" />

## q Testing

For q testing to work, a local PyKX enabled `kdb+` installation is needed (instructions are [here](code.kx.com/pykx/pykx-under-q/intro.html)) and `q` executable should be in system path. Also [AxLibraries](https://code.kx.com/developer/getting-started/) should be installed.

Tests can be run with `npm run q-test`.

To debug the tests, create a file with a username and password to secure the q process
```
$ echo "myusername:mypassword" >> users.txt
$ q -u users.txt -p 1234
KDB-X 5.0 2026.01.22 Copyright (C) 1993-2026 Kx Systems
l64/ 16()core 15644MB myusername hostname 127.0.1.1 EXPIRE 2027.01.13 email@example.com

q)\l qcumber.q
q)\l test/q/main.q
```

Then you can connect to the process on port 1234 and step through the tests

## Restart Extension Host

`ctrl`/`⌘`+`r` will restart extension host.

## Dependencies

List outdated dependencies:

```sh
npm exec ncu
```
