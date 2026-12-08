# Assetto Corsa Telemetry JS

A Node.js native addon (N-API) that reads live telemetry from **Assetto Corsa** via its Windows shared memory pages (`Local\acpmf_physics`, `Local\acpmf_static`). Struct layouts are parsed from the C++ headers (`AcPhysics.h`, `AcStatic.h`) at runtime, so fields can be queried by name from JavaScript.

> **Status:** early work in progress. Only the `physics` and `static` pages are supported, and values are currently returned as strings.

## Requirements

- Windows (the addon uses `OpenFileMapping` / `MapViewOfFile`)
- Assetto Corsa running (so the shared memory exists)
- Node.js 18+
- C++ build tools (Visual Studio Build Tools with "Desktop development with C++") and Python for `node-gyp`
- The [cppparser](https://github.com/satya-das/cppparser) sources under `external/cppparser` (required by `binding.gyp`)

## Installation

```bash
npm install
npx node-gyp configure
npx node-gyp build
```

This produces `build/Release/addon.node`.

## Usage

```js
const addon = require("./build/Release/addon.node");

// GetValue(structName, fieldName) -> string
console.log(addon.GetValue("static", "acVersion"));
console.log(addon.GetValue("physics", "speedKmh"));
```

`structName` is `"static"` or `"physics"`; `fieldName` is any field defined in the matching header. The included example polls every 200 ms:

```bash
node index.js
```

## Project layout

| Path | Description |
| --- | --- |
| `addon.cpp` | N-API entry point; maps shared memory and exposes `GetValue` |
| `StructParser.cpp/.h` | Parses the AC headers to compute field offsets and types |
| `AcPhysics.h`, `AcStatic.h` | Assetto Corsa shared memory struct definitions |
| `util.h` | Shared state and type helpers |
| `parseStruct.py` | Python (pycparser) prototype for struct parsing |
| `index.js` | Example polling script |
| `binding.gyp` / `CMakeLists.txt` | Build configuration |

## TODO

- Load metadata from a text file (for now).
- Return typed values instead of strings.
- Support the `graphics` page.

## License

ISC
