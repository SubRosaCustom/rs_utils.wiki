# Limits and behavior

## Game version

The native offsets support Sub Rosa `38e` only.

`require("librosaserver_src_integration")` checks `server.versionMajor` and `server.versionMinor` before it reads game memory. It stops with an error on another version.

## Item types

Stock RosaServer exposes 46 item type slots. `rs_utils` extends indexed access through slot `255`.

An extended item type counts as valid when its `mass` is greater than zero. Empty extended slots do not appear in `itemTypes.getAll()` and cannot be read by index.

The module replaces these `itemTypes` operations:

```text
#itemTypes
itemTypes[index]
itemTypes.getCount()
itemTypes.getAll()
itemTypes.getByName(name)
```

## Vehicle types

Stock RosaServer exposes 17 vehicle type slots. `rs_utils` extends indexed access through slot `127`.

An extended vehicle type counts as valid when its `mass` is greater than zero. Empty extended slots do not appear in `vehicleTypes.getAll()` and cannot be read by index.

The module replaces the matching length, indexed access, count, list, and name lookup operations on `vehicleTypes`.

`clearCustomVehicleTypeSlots()` zeroes slots `17` through `127`. It does not clear stock vehicle types.

## UDP packet rules

`sendPacket` uses the UDP socket already opened by Sub Rosa. It does not open another UDP port.

The maximum payload is 1200 bytes. This limit keeps one SRC packet within the expected datagram size.

`drainSrcPackets` recognizes packets that start with the SRC magic bytes. It does not consume the first pending normal game packet.

## ZIP data

`miniz.createZip` and `miniz.extractZip` keep the full archive and file data in memory. Do not use them for files that are too large for the server's available memory.

The version guard checks reported numbers, not binary identity. Native loaders do not validate file contents or report load success; see [Native model and type API](Native-model-and-type-API). Integration intentionally uses item slots only through 254, while this lower-level helper permits 255.
