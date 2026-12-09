# C++ plugin (CLO 3D only, untested)

A `LibraryWindowInterface` plugin DLL whose `DoFunctionStartUp()` starts a worker-thread socket server and runs each
request on the main thread via `Qt::BlockingQueuedConnection`, speaking the same JSON-line protocol as the Python
listener.

**It does not load in Marvelous Designer:** MD's plugin loader scans only `.py` files (the `+ADD` dialog filters to
`*.py`). `probe.cpp`, a zero-dependency DLL logging from `DllMain`, never loaded from MD's Plugins folder. Embedding
Python in a DLL is blocked by the same thing. Kept for CLO 3D, which has the C++ loader; never run there.

## Files

- `CMakeLists.txt`: `QTDIR` and `CLO_SDK` paths, override on the command line.
- `MdMcpPlugin.{h,cpp}`: the plugin; library-UI hooks stubbed, `IsPluginEnabled() = true`.
- `MdMcpServer.{h,cpp}`: WinSock accept loop plus `handleRequestOnMain`, calling `APICommand::getInstance().Get<*>API()`.
- `probe.cpp`: the load probe (`~/md_mcp_probe.log`).
- `build.bat`: `vcvars64.bat` + `cmake` Release build.

## Build

VS2022 (Desktop C++), Qt 6.10.x msvc2022_64, the CLO C++ SDK.

```powershell
.\build.bat
# or
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DQTDIR=... -DCLO_SDK=...
cmake --build build --config Release
```

Copy `build\Release\MdMcpPlugin.dll` to `C:\Users\Public\Documents\CLO\Plugins\` and restart CLO.
