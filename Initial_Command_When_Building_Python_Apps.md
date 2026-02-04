When building new code for Python projects, We need to setup the environment, this is the command to run.

```sh
python3 -m venv $ENVNAME
source $ENVNAME/bin/activate
```

Alternatively, since modern developers use uv and even Tiango, the developer of FastApi recommend it, I had chosen to use uv with ruff
[Creator of FastApi enforcing uv](https://x.com/tiangolo/status/2010121476536709453)

Initialize a project with uv.

```sh
uv init $folderName
cd $folderName
uv add ruff
uv run ruff check
uv lock
uv sync

```
