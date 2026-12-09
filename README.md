# marvelous-designer-mcp

An MCP server (FastMCP, stdio) that drives Marvelous Designer 2026 (or CLO 2026, same Python API) by running code in
MD's embedded Python 3.11. No C++ SDK or API key. Bridge: JSON per line over TCP `127.0.0.1:7421` to a listener
inside MD, which `exec()`s against `import_api`, `export_api`, `fabric_api`, `pattern_api`, `utility_api` and the rest.
Same machine only.

## Setup

```powershell
git clone https://github.com/ysk424/marvelous-designer-mcp.git
cd marvelous-designer-mcp
uv sync
uv run python -m marvelous_designer_mcp   # the server; or let the MCP client start it
```

Client config: `"marvelous-designer": {"command": "uv", "args": ["run", "--directory", "<repo>", "python", "-m",
"marvelous_designer_mcp"]}`.

## Listeners inside MD

**Pump (`md_addon/md_pump.py`, use this):** never blocks MD. A message-only window gets a `WM_TIMER` from MD's own
event loop every 30 ms; each tick answers waiting requests and runs at most one queued job.

- Starts at launch with no click: `python scripts/install_autostart.py` adds
  `Configuration/python311/Lib/site-packages/md_mcp_autostart.pth` to MD's Python. It acts only when MD starts with
  `MD_MCP_AUTOSTART=1` and `MD_MCP_ADDON=<repo>/md_addon`. Log `%USERPROFILE%\md_mcp\pump.log` (`MD_MCP_LOGDIR`).
- Jobs: `job_submit` (script path or code, `env`, `args`) returns at once; `job_status`, `job_list`, `job_cancel`.
- Dialogs: a dialog's event loop still fires the timer, so during a call or job a new dialog is saved as a BMP to
  `<logdir>/dialogs/`, logged, and closed after `MD_MCP_DIALOG_GRACE` s (3) by `WM_CLOSE`, then Esc, then Enter.
  `MD_MCP_DIALOGS=report` only reports. Nested ticks answer `ping`, `status`, `dialogs`, `dismiss_dialogs`, `job_*`,
  `quit`.
- Typed operations (`md_addon/md_ops.py`, MCP tools of the same names): `import_avatar_fbx`, `import_avatar_alembic`,
  `pose_frame`, `import_garment` (uses the .zpac inside a .zprj so the avatar's animation survives), `open_project`,
  `record_animation`, `export_alembic`, `export_obj`, `new_project`. `quit` ends MD with no save prompt.
- Pure Python that never lets MD pump messages holds the thread; requests wait in the backlog, so give clients a
  timeout longer than the call.

**Blocking listener (`md_addon/md_listener.py`, upstream):** a plain accept loop on MD's GUI thread, because MD's
Python never runs background threads (they report alive but never execute). MD's window freezes while it runs; API
calls still work. Start it with `uv run python scripts/install_md_plugin.py` (adds `Plugins ▸ Plug-in ▸
md_start_listener` on next launch), or add `scripts/md_start_listener.py` via `Plug-in Manager ▸ +ADD`, or paste
that whole file into `Plugins ▸ Python Editor` in one go. Log `~\md_mcp_listener.log`. Stop with `shutdown_listener`.
Any call that opens a modal dialog hangs it until MD is closed.

## Tools

- `ping`; `shutdown_listener()`.
- `execute_python(code)`: run code in MD; `import` the `*_api` modules (not globals) and bind output to `result`.
  Returns `{stdout, stderr, result, error}`.
- `scene_info()`, `list_patterns()`, `list_fabrics()`.
- `assign_fabric(fabric_index, pattern_index, face=2)`, `import_project(path)` (absolute path), `export_project(path)`
  (`.zprj`), `simulate(steps=1)`.
- `md_api(module, contains="")`: list a module's functions. The API is pybind11: find a signature by calling with
  wrong args and reading the `TypeError`.
- Pump only: the job, dialog and typed-operation tools above.

## Config

`MD_MCP_HOST` (`127.0.0.1`), `MD_MCP_PORT` (`7421`), `MD_MCP_TIMEOUT` (`120` s; raise it for big `.zprj` exports,
simulation or renders). The blocking listener's host and port are constants in `md_addon/md_listener.py`; keep them
in sync.

The C++ plugin route doesn't load in MD: `cpp_plugin/README.md`. MIT licence.
