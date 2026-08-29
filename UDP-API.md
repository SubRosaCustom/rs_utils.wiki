# UDP API

The UDP helpers use the socket already opened by Sub Rosa. They do not open a second UDP port.

```lua
local native = require("librosaserver_src_integration")
```

Normal server plugins should use the event functions in `rs_integration`. Use this API when you work on the SRC transport itself.

## Create a token

```lua
local token = native.randomToken()
print(token)
```

The result contains 32 lowercase hexadecimal characters. It represents 16 random bytes.

## Send a packet

```lua
local sent_bytes = native.sendPacket(
	"127.0.0.1",
	26903,
	"7DFPSRCU" .. payload
)
```

Rules:

- The address must be IPv4 text.
- The port must use `1` through `65535`.
- The payload must contain `1` through `1200` bytes.

The function returns the sent byte count. It returns `0` when the non-blocking socket cannot send at that moment.

Do not retry in a tight loop. Queue the packet and retry on a later server tick.

## Drain SRC packets

```lua
local result = native.drainSrcPackets()

for _, packet in ipairs(result.packets) do
	print(packet.address, packet.port, #packet.data)
	process_src_packet(packet)
end
```

The result contains:

```lua
local result = {
	packets = {},
	vanillaPending = false,
	drained = 0,
}
```

Each packet contains `address`, `port`, and `data`.

The function drains at most 32 SRC packets per call. It stops when the next datagram is a normal Sub Rosa packet. In that case, `vanillaPending` is `true`.

Packets larger than 1200 bytes are consumed and skipped. Invalid IPv4 packets are also skipped.

## Read the current packet endpoint

Call this while RosaServer processes a game packet:

```lua
local endpoint = native.currentPacketEndpoint()
print(endpoint.address, endpoint.port)
```

The result contains an IPv4 address string and a port number.

Do not store this as the permanent player endpoint. Read it for the current packet, then use the normal SRC binding and token checks.

## Packet handling order

The intended order is:

1. Peek at the game socket.
2. Drain only packets that start with the SRC magic bytes.
3. Stop before the first normal game packet.
4. Let RosaServer process that normal packet.

This order prevents the SRC transport from stealing game packets.
