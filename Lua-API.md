# Lua API

Use these pages for full examples:

- [Native model and type API](Native-model-and-type-API)
- [UDP API](UDP-API)
- [ZIP API](ZIP-API)

## Load the modules

```lua
local native = require("librosaserver_src_integration")
local zip = require("libminiz")
```

The first module also sets the global `srcIntegrationNative`. The second sets the global `miniz`.

Use the returned local values in new code.

## Model loading

```lua
native.loadITM(item_type_index, path)
native.loadIT3(item_type_index, path)
native.loadSBV(vehicle_type_index, model_name)
```

`loadITM` and `loadIT3` accept item indexes from `0` through `255`. The path must not be empty.

`loadSBV` accepts vehicle indexes from `0` through `127`. The model name must not be empty.

`rs_integration` supplies checked paths and syncs the matching client data. Server plugins should normally call the higher-level `src` API instead of these functions.

## Vehicle setup

```lua
native.clearCustomVehicleTypeSlots()
native.setupVehicleTypeNew(index, initial_wheel_flags, wheel_radius, wheel_mass)
native.setupObjectTypeWeight(index)
```

`clearCustomVehicleTypeSlots` clears slots `17` through `127`.

The setup functions call Sub Rosa native functions. Use them only while you create or reset a vehicle type definition.

## UDP functions

```lua
local token = native.randomToken()
local sent_bytes = native.sendPacket(address, port, bytes)
local result = native.drainSrcPackets()
local endpoint = native.currentPacketEndpoint()
```

`randomToken()` returns 32 lowercase hexadecimal characters.

`sendPacket` accepts an IPv4 address, a port from `1` through `65535`, and a payload from `1` through `1200` bytes. It returns the sent byte count. It can return `0` when the non-blocking socket cannot send yet.

`drainSrcPackets` drains up to 32 SRC packets per call. It stops before a normal Sub Rosa packet so RosaServer can process that packet.

The result has this shape:

```lua
local result = {
	packets = {
		{
			address = "127.0.0.1",
			port = 26903,
			data = "...",
		},
	},
	vanillaPending = false,
	drained = 1,
}
```

`currentPacketEndpoint` returns the IPv4 address and port of the packet that RosaServer currently processes.

## ZIP functions

```lua
local archive = zip.createZip({
	["scripts/test.lua"] = "print('hello')",
	["assets/test.txt"] = "abc",
})

local files = zip.extractZip(archive)
print(files["assets/test.txt"])
```

`createZip` accepts a table that maps archive paths to byte strings. `extractZip` returns the same shape and skips directory entries.

Do not extract an untrusted archive directly to disk. Check each returned path before you write a file.

## Function list

| Function | Use |
| --- | --- |
| `loadITM()` | Load an ITM definition into an item type slot. |
| `loadIT3()` | Load an IT3 definition into an item type slot. |
| `loadSBV()` | Load an SBV model into a vehicle type slot. |
| `clearCustomVehicleTypeSlots()` | Clear vehicle type slots `17` through `127`. |
| `setupVehicleTypeNew()` | Run the native vehicle type setup function. |
| `setupObjectTypeWeight()` | Run native object weight setup. |
| `randomToken()` | Create a 32-character hexadecimal token. |
| `sendPacket()` | Send one SRC UDP datagram. |
| `drainSrcPackets()` | Drain pending SRC UDP datagrams. |
| `currentPacketEndpoint()` | Read the sender of the current game packet. |
| `miniz.createZip()` | Create a ZIP byte string from a Lua table. |
| `miniz.extractZip()` | Extract a ZIP byte string into a Lua table. |

Native model loaders validate index/nonempty arguments before entering game code; they do not validate file contents or return proof of a successful load. See [Native model and type API](Native-model-and-type-API).
