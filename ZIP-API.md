# ZIP API

`libminiz` creates and extracts ZIP archives in memory.

```lua
local miniz = require("libminiz")
```

The module also sets the global `miniz` table.

## Create an archive

```lua
local archive = miniz.createZip({
	["scripts/main.lua"] = "print('hello')",
	["assets/data.txt"] = "abc",
})
```

The table keys become ZIP entry paths. The values become file byte strings.

Write the returned bytes when you need a file:

```lua
local file = assert(io.open("bundle.zip", "wb"))
file:write(archive)
file:close()
```

`rs_integration` normally keeps the archive in memory and sends it to SRC clients.

## Extract an archive

```lua
local files = miniz.extractZip(archive)

for path, bytes in pairs(files) do
	print(path, #bytes)
end
```

Directory entries are skipped. File entries return as path and byte string pairs.

## Read an archive file from disk

```lua
local file = assert(io.open("bundle.zip", "rb"))
local archive_bytes = file:read("*all")
file:close()

local files = miniz.extractZip(archive_bytes)
```

Pass ZIP bytes to `extractZip`, not a file path.

## Check extracted paths

Do not write an untrusted path without checking it:

```lua
local function is_safe_path(path)
	if path:sub(1, 1) == "/" then
		return false
	end

	if path:find("..", 1, true) then
		return false
	end

	if path:find("\\", 1, true) then
		return false
	end

	return true
end

for path, bytes in pairs(files) do
	assert(is_safe_path(path), "Unsafe ZIP path")
	-- Write the checked file under a fixed root.
end
```

The example is a minimum path check. The `rs_integration` sync path code applies its own stricter rules.

## Errors

Both functions throw a Lua error when miniz rejects the archive operation.

Keep the full error text. It includes the failed miniz function and the miniz error name.

Use `pcall` only at an untrusted archive boundary:

```lua
local ok, result = pcall(miniz.extractZip, archive_bytes)
if not ok then
	print("ZIP extraction failed: " .. tostring(result))
	return
end

local files = result
```

## Memory use

The input archive, output archive, and extracted file strings stay in memory during the operation. Set file and bundle limits before you accept data from an untrusted source.
