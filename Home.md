# rs_utils

`rs_utils` adds native functions that `rs_integration` needs but RosaServer does not provide.

It builds two Lua modules:

- `librosaserver_src_integration.so` loads custom item and vehicle model data, extends type limits, and uses the Sub Rosa UDP socket.
- `libminiz.so` creates and extracts ZIP archives in memory.

You need both modules to host a normal SRC server.

## Supported game version

The current native layout supports Sub Rosa `38e`. RosaServer reports this as:

```lua
assert(server.versionMajor == 38)
assert(server.versionMinor == 4)
```

The main module refuses to load on another version. Do not bypass this check. Native offsets from the wrong game build can crash the server or corrupt game state.

## Start here

Most server owners only need [Installation](Installation).

Developers can also read:

- [Lua API](Lua-API)
- [Building and testing](Building-and-testing)
- [Limits and behavior](Limits-and-behavior)
- [Troubleshooting](Troubleshooting)

## Relationship to `rs_integration`

`rs_utils` does not start the SRC network runtime by itself. It gives Lua the native functions. [`rs_integration`](https://github.com/SubRosaCustom/rs_integration) uses those functions for synchronization, custom types, and event transport.

Loading these shared libraries without `rs_integration` does not make a server SRC-compatible.

See [Versions and compatibility](Versions-and-compatibility) for the checked source revision and deployment limits.
