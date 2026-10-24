# Installation

## Requirements

These repositories and their wikis are private at the checked baseline. Sign in with an account that has repository access to view source, wiki pages, or release downloads. A signed-out browser can show 404 even when the link is correct.


- Linux x86-64.
- A working Sub Rosa `38e` dedicated server.
- RosaServer.
- Access to the server start script.

## Steps

1. Download the [latest `rs_utils` release](https://github.com/SubRosaCustom/rs_utils/releases/latest).
2. Extract the release ZIP.
3. Put `librosaserver_src_integration.so` and `libminiz.so` beside `librosaserver.so`.
4. Put `libluajit.so` beside the server files if it is not already there.
5. Update the server start script.

Your server directory should contain:

```text
libluajit.so
libminiz.so
librosaserver.so
librosaserver_src_integration.so
subrosadedicated.x64
```

## Start command

Preload all four shared libraries:

```bash
LD_PRELOAD="$(pwd)/libluajit.so $(pwd)/libminiz.so $(pwd)/librosaserver_src_integration.so $(pwd)/librosaserver.so" ./subrosadedicated.x64
```

Use this order so the Lua and SRC helper symbols are ready before RosaServer loads.

## Load the Lua modules

`LD_PRELOAD` puts the shared libraries into the process. It does not run their Lua entry points.

Lua must still load both modules:

```lua
require("librosaserver_src_integration")
require("libminiz")
```

`rs_integration` does this while it starts. You only need the calls in your own entry point when you use `rs_utils` without the normal integration runtime.

## Check the installation

Start the server and check that it does not print a missing library, missing symbol, or unsupported game version error.

Then check Lua:

```lua
local native = require("librosaserver_src_integration")
local zip = require("libminiz")

print(type(native.sendPacket))
print(type(zip.createZip))
```

Both lines should print `function`.

After this works, continue with the [`rs_integration` installation guide](https://github.com/SubRosaCustom/rs_integration/wiki/Installation).
