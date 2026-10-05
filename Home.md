# Ludus engine wiki

Ludus is a modular C++23 engine for rendering research, engine architecture experiments, and small game development. The repository now contains portable foundation modules, native and browser graphics, game-world storage, audio/content systems, a native GameHost, and an optional Qt editor.

## Start here

- **Engine contributors:** read [AGENTS.md](https://github.com/Alegruz/Ludus/blob/d6bce63/AGENTS.md), then the [build guide](https://github.com/Alegruz/Ludus/blob/d6bce63/docs/development/building.md).
- **Game developers:** start with the [project and SDK workflow](https://github.com/Alegruz/Ludus/blob/d6bce63/docs/development/project-sdk-workflow.md).
- **Architecture readers:** begin with [Engine Architecture](https://github.com/Alegruz/Ludus/wiki/Engine-Architecture), then follow the subsystem guides below.

## Engine architecture guides

| Guide | What it explains |
| --- | --- |
| [Engine Architecture](https://github.com/Alegruz/Ludus/wiki/Engine-Architecture) | Module boundaries, ownership, dependency direction, and implementation status |
| [Foundation Architecture](https://github.com/Alegruz/Ludus/wiki/Foundation-Architecture) | Base vocabulary, memory, containers, parsing, diagnostics, and bounded jobs |
| [Platform and Rendering](https://github.com/Alegruz/Ludus/wiki/Platform-and-Rendering) | Input, windows/canvas, Vulkan/WebGPU/WebGL 2, and resource lifetime |
| [World and Frame Updates](https://github.com/Alegruz/Ludus/wiki/World-and-Frame-Updates) | Entity identity, level publication, fixed simulation ticks, and presentation |
| [Content and Audio](https://github.com/Alegruz/Ludus/wiki/Content-and-Audio) | Catalogs, typed audio loading, authoring boundaries, and runtime ownership |
| [Runtime and Editor](https://github.com/Alegruz/Ludus/wiki/Runtime-and-Editor) | GameHost, gameplay ABI, reload transactions, configuration, SDKs, and tools |

## Development entry points

The native reference toolchain is Clang/LLVM 18 on Ubuntu 24.04. Browser builds use a separate pinned Emscripten toolchain. Tool versions live in [native configuration](https://github.com/Alegruz/Ludus/blob/d6bce63/config/tool_versions.json) and [web configuration](https://github.com/Alegruz/Ludus/blob/d6bce63/config/web_toolchain.json).


git clone and enter the repository, then run:

```bash
./init.sh --cli
./scripts/build linux-clang-development
```

Tests are an explicit setup choice; see the build guide for `--with-tests`, `--run-tests`, and full validation. Editor setup is optional through `./init.sh --cli --with-editor`. Browser setup uses `./init.sh --cli --persona browser`.

Before reviewing production code changes, follow the repository's pinned warning-clean build, unit tests, ASan/UBSan, and format/tidy requirements. The wiki itself does not establish runtime or performance acceptance.

## Documentation policy

These guides summarize source inspected at **d6bce63, October 5, 2026**. Source links are pinned to that revision for traceability. Module CMake files and public headers establish what exists; design documents may contain future phases. Follow each guide's status notes and the [architecture decision records](https://github.com/Alegruz/Ludus/tree/d6bce63/docs/decisions) for rationale. No universal performance, platform, or feature-completeness claims are implied.
