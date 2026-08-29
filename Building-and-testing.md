# Building and testing

## Requirements

- CMake
- A C++17 compiler
- GNU Make
- Git

Clone the submodules with the repository:

```bash
git clone --recursive https://github.com/SubRosaCustom/rs_utils.git
cd rs_utils
```

If you already cloned without submodules, run:

```bash
git submodule update --init --recursive
```

## Build

Build MoonJIT first:

```bash
make -C deps/moonjit/src XCFLAGS+="-DLUAJIT_ENABLE_LUA52COMPAT -DLUAJIT_ENABLE_GC64"
```

Then build `rs_utils`:

```bash
cmake -S . -B build
cmake --build build --config Release
```

The Linux build creates:

```text
build/librosaserver_src_integration.so
build/libminiz.so
```

## Test

Run the RosaServer test suite after the build:

```bash
cd test
./test
```

The test starts a Sub Rosa server with the current shared libraries. It checks Lua module loading, custom type access, ZIP functions, and the game UDP socket.

The test script uses GNU `timeout`. Install it before you run the test on a system that does not provide it.

## Before a release

Run the test against the same Release build that you plan to package. A library that links on the build machine can still fail on the server if its runtime dependencies differ.

The release ZIP must contain:

```text
librosaserver_src_integration.so
libminiz.so
libluajit.so
```
