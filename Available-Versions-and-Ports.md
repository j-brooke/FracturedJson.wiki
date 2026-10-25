FracturedJson is available through several official tools and packages, as well as community ports and related implementations.

## Official Implementations

These are maintained as part of the FracturedJson project and track the current family version.

| Name | Platform | Package | Source | Family version |
| --- | --- | --- | --- | --- |
| [.NET Library](https://github.com/j-brooke/FracturedJson/wiki/.NET-Library) | .NET | [NuGet](https://www.nuget.org/packages/FracturedJson) | [GitHub](https://github.com/j-brooke/FracturedJson) | 5.1 |
| [fracjson CLI](https://github.com/j-brooke/FracturedJson/wiki/fracjson-CLI) | CLI | [NuGet](https://www.nuget.org/packages/fracjson) | [GitHub](https://github.com/j-brooke/FracturedJson) | 5.1 |
| [Web Formatter](https://j-brooke.github.io/FracturedJson/) | Browser | — | [GitHub](https://github.com/j-brooke/FracturedJson) | 5.1 |
| [JavaScript/TypeScript](https://github.com/j-brooke/FracturedJson/wiki/Javascript-Package) | JavaScript / TypeScript | [npm](https://www.npmjs.com/package/fracturedjsonjs) | [GitHub](https://github.com/j-brooke/FracturedJsonJs) | 5.1 |
| VS Code Extension | VS Code | [Marketplace](https://marketplace.visualstudio.com/items?itemName=j-brooke.fracturedjsonvsc) / [Open VSX](https://open-vsx.org/extension/j-brooke/fracturedjsonvsc) | [GitHub](https://github.com/j-brooke/FracturedJsonVSC) | 5.1 |

## Community Ports

Community ports are independent projects. They may lag the official packages on features, options, or bug fixes. For the latest behavior, use an official implementation. Check each port’s own repository for its current status and feature set.

If you’d like to add a project to this list, please mention it in [Discussion #52](https://github.com/j-brooke/FracturedJson/discussions/52).

| Name | Platform | Kind | Package | Source | Notes |
| --- | --- | --- | --- | --- | --- |
| [fractured-json-python](https://github.com/masaccio/fractured-json-python) | Python | pythonnet wrapper around the .NET library | [PyPI](https://pypi.org/project/fractured-json/) | [GitHub](https://github.com/masaccio/fractured-json-python) | Requires a compatible .NET runtime |
| [pyfracturedjson](https://github.com/g-b-f/pyFracturedJSON) | Python | Wrapper around the Rust crate | [PyPI](https://pypi.org/project/pyfracturedjson/) | [GitHub](https://github.com/g-b-f/pyFracturedJSON) | No .NET runtime required |
| [fracturedjson-rs](https://github.com/fcoury/fracturedjson-rs) | Rust | Independent port | [crates.io](https://crates.io/crates/fracturedjson) | [GitHub](https://github.com/fcoury/fracturedjson-rs) | Includes CLI (`fjson`) |
| [fjson-fmt](https://github.com/select/fjson-fmt) | Node.js | Wrapper around the Rust crate (WASM) | [npm](https://www.npmjs.com/package/fjson-fmt) | [GitHub](https://github.com/select/fjson-fmt) | Prettier-style check/write CLI |

Family-version / conformance status for community ports is not currently tracked on this page. Ports that later demonstrate compatibility with a particular family version (for example via the shared conformance suite) can be noted here.

## Other Implementations

These are independent projects that implement FracturedJson-style formatting. They are not ports of the official code.

| Name | Platform | Package / Source | Notes |
| --- | --- | --- | --- |
| [simdjson](https://github.com/simdjson/simdjson) | C++ | [GitHub](https://github.com/simdjson/simdjson) · [docs](https://github.com/simdjson/simdjson/blob/master/doc/builder.md) | Built-in FracturedJson-style pretty printer (API: `fractured_json`, `to_fractured_json_string`, etc.). Subset of the official feature set — no comment or blank-line preservation, trailing commas, or several layout options. See the simdjson documentation for exact options and differences. |

---

*Last reviewed: 2026-10-25*
