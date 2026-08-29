# Native model and type API

Load the module first:

```lua
local native = require("librosaserver_src_integration")
```

The module also sets `srcIntegrationNative` to the same table.

## Load an ITM

```lua
native.loadITM(46, "subrosacustom/assets/data/model/custom_item.itm")
```

The first argument is an item type index from `0` through `255`. The second argument is a server file path.

The item type must exist before you load its model data. Normal SRC plugins should use `src.setItemTypeITM`, which checks the path and sends the result to clients.

## Load an IT3

```lua
native.loadIT3(46, "subrosacustom/assets/data/model/custom_item.it3")
```

The arguments follow the same rules as `loadITM`.

## Load an SBV

```lua
native.loadSBV(17, "custom_vehicle")
```

Vehicle indexes use `0` through `127`. The model name must not be empty.

Normal SRC plugins should use `vehicleTypes.new`, `vehicleTypes.clone`, and `src.setVehicleTypeModel`.

## Clear custom vehicle slots

```lua
native.clearCustomVehicleTypeSlots()
```

This zeroes slots `17` through `127`. Any Lua references to the old definitions now point at cleared native memory.

Call it during controlled startup or reset work. Do not call it while active vehicles still depend on those types.

## Set up a new vehicle type

```lua
native.setupVehicleTypeNew(
	17,
	initial_wheel_flags,
	0.32,
	20.0
)
```

The arguments are vehicle index, initial wheel flags, wheel radius, and wheel mass.

This calls the Sub Rosa native vehicle setup function. It does not fill the whole `VehicleType` definition for you.

## Set up object weight

```lua
native.setupObjectTypeWeight(17)
```

This calls the native object weight setup for one vehicle type index.

## Extended item type access

After the module loads, normal RosaServer access includes extended slots:

```lua
print(#itemTypes)

for _, item_type in ipairs(itemTypes.getAll()) do
	print(item_type.index, item_type.name, item_type.mass)
end

local item_type = itemTypes.getByName("Custom Item")
local by_index = itemTypes[46]
```

An extended item slot is valid when its mass is above zero. Reading an empty extended slot by index throws an error.

## Extended vehicle type access

```lua
print(#vehicleTypes)

for _, vehicle_type in ipairs(vehicleTypes.getAll()) do
	print(vehicle_type.index, vehicle_type.name, vehicle_type.mass)
end

local vehicle_type = vehicleTypes.getByName("Custom Vehicle")
local by_index = vehicleTypes[17]
```

An extended vehicle slot is valid when its mass is above zero.

## Version check

The module requires Sub Rosa `38e`:

```lua
assert(server.versionMajor == 38)
assert(server.versionMinor == 4)
```

The module checks this itself before it reads native memory. Do not bypass the check.
