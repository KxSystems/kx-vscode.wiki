## Installation Steps

1. Install [kdb](https://marketplace.visualstudio.com/items?itemName=KX.kdb) and [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) extensions in VS Code.
2. Install [KDB-X](https://code.kx.com/kdb-x/get_started/kdb-x-install.html) from welcome page.
3. Open a [workspace](https://code.visualstudio.com/docs/editing/workspaces/workspaces) folder in VS Code.
4. Create or select a `Virtual Environment (venv)` through command palette:

<img width="604" height="59" alt="image" src="https://github.com/user-attachments/assets/a0f4d968-09d8-44b5-92bd-d05ca592426c" />

5. Start a VS Code terminal and install PyKX and q integration in the selected environment:

```
pip install --upgrade --pre pykx
```
```
python -c "import pykx;pykx.install_into_QHOME(to_local_folder='$HOME/.kx')"
```

6. Start KX REPL and test your installation:

```
\l pykx.q
```

<img width="604" height="59" alt="image" src="https://github.com/user-attachments/assets/2d7fb9fb-1fd2-4b0a-bf59-8636c48ad1b7" />

<img width="700" height="242" alt="image" src="https://github.com/user-attachments/assets/0f8a319c-c3ef-4bc4-9e31-8f87ffb1b09f" />


### Note

Installing `find-libpython` and setting environment variable `PYKX_USE_FIND_LIBPYTHON="true"`may be required on some systems:

```
pip install --upgrade find-libpython
```

For per workspace environment variables, a `.env` file can be added to the root of the workspace which contains workspace specific environment variables. For more information see [VS Code](https://code.visualstudio.com/docs/python/environments#_environment-variables) documentation.

For more information see [KDB-X](https://code.kx.com/kdb-x) and [PyKX](https://code.kx.com/kdb-x/get_started/kdb-x-python-install.html#make-kdb-x-python-available-within-kdb-x) documentation.