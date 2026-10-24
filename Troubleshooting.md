# Troubleshooting

## The loader cannot find a `.so` file

Use full paths in `LD_PRELOAD`, or start the server from the directory that contains the shared libraries.

Check the names with:

```bash
ls -l libluajit.so libminiz.so librosaserver.so librosaserver_src_integration.so
```

## `require` cannot find the module

`LD_PRELOAD` and Lua `require` do different jobs. The library must be preloaded, and Lua must call:

```lua
require("librosaserver_src_integration")
require("libminiz")
```

Do not add `.so` to the Lua module name.

## Unsupported game version

The error prints the detected version and the required version. Install the Sub Rosa `38e` server build or use an `rs_utils` release that supports your game build.

Do not remove the version check.

## Game base address is unavailable

Load RosaServer correctly and check that `memory.getBaseAddress()` works. `rs_utils` cannot find the native arrays or functions without the game base address.

## Game UDP socket is unavailable

The Sub Rosa server must open its UDP socket before UDP helper functions run. Check the server port and startup order.

If `sendPacket` returns `0`, the non-blocking socket could not send at that moment. Retry through the normal `rs_integration` event queue instead of making a tight Lua loop.

## A custom type is missing from `getAll()`

Set a positive `mass` after you initialize the custom type. Extended item and vehicle slots with zero or negative mass count as empty.

Also check the index. Item indexes stop at `255`, and vehicle indexes stop at `127`.

## ZIP extraction fails

Check that the input is a complete ZIP byte string. Do not pass a file path to `extractZip`. Read the file data first.

The thrown error includes the miniz error text. Keep that text when you report the problem.

## A build says Release but uses unexpected flags

For Unix Makefiles, configure with `-DCMAKE_BUILD_TYPE=Release`; `--config Release` alone is insufficient. See [Building and testing](Building-and-testing).
