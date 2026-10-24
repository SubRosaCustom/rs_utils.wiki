# Versions and compatibility

These guides were checked on October 25, 2026 against [published `rs_utils` source `86abbc1`](https://github.com/SubRosaCustom/rs_utils/tree/86abbc1508d32e691fec46516eb8b5a8f0711984). A source revision identifies the implementation checked here; it does not prove which binaries a server or player runs.

The native guard checks `server.versionMajor == 38` and `server.versionMinor == 4` (38e). It does not hash the executable, check a build ID, or establish that every native offset matches an arbitrary binary reporting those numbers. Use the dedicated Linux x86-64 build for which the layout was developed.

The native item API permits slot 255; the published higher-level integration reserves custom item slots 46 through 254. These are different API bounds. Follow the integration limit when using its helpers.
