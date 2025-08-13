## Installation Steps

1. Install KDB-X from [KX Trial Options](https://kx.com/trial-options/).
2. Install [kdb](https://marketplace.visualstudio.com/items?itemName=KX.kdb) and [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) extensions in VS Code.
3. Create or open a workspace folder in VS Code.
4. Create or select a `Virtual Environment (venv)` through command palette:

<img width="604" height="59" alt="image" src="https://github.com/user-attachments/assets/a0f4d968-09d8-44b5-92bd-d05ca592426c" />

5. Start KX REPL:

<img width="604" height="59" alt="image" src="https://github.com/user-attachments/assets/2d7fb9fb-1fd2-4b0a-bf59-8636c48ad1b7" />

<img width="700" height="242" alt="image" src="https://github.com/user-attachments/assets/0f8a319c-c3ef-4bc4-9e31-8f87ffb1b09f" />

Selected environment's name should be prefixed to `q)` prompt. If not, delete REPL window, select the following command and repeat from step 4:

<img width="607" height="62" alt="image" src="https://github.com/user-attachments/assets/09c4c68e-4b42-4213-9024-01915195523f" />

6. Install PyKX in target environment through REPL:

```
\pip install --upgrade --pre pykx
```
```
\python -c "import pykx;pykx.install_into_QHOME(to_local_folder='$HOME/.kx')"
```

`.kx` folder is located in user's home directory by default.

This step can be carried out in a VS Code terminal as well.

7. Test your installation:

```
\l pykx.q
```

### Notes

Installing `find-libpython`and settings environment variable `PYKX_USE_FIND_LIBPYTHON="true"`may be required on some systems:

```
\pip install --upgrade find-libpython
```
 
For setting environment variables per workspace folder see [VS Code](https://code.visualstudio.com/docs/python/environments#_environment-variables) documentation.

For more information see [KDB-X](https://docs.kx.com/public-preview/kdb-x/Get_Started/kdb-x-overview.htm) and [PyKX](https://docs.kx.com/3.1/PyKX/How_to/use-PyKX-within-q.htm) documentation.