# MPC SERVER MODULE - Workflow ljrseals-dev/game-engine-docs 

// MPC SERVER toolset: lets an MCP client (cloud or offline model) build and tune a
// 2.5D lit-pixel scene and render it. All edits are transactional: a failed edit changes
// nothing, a successful edit can be undone.

**"GPU shader ports are next"** means the Modern Cinema pipeline currently runs on the CPU, about 1 second per frame. The next step is rewriting each stage as shader programs (HLSL, GLSL, WGSL) that run on the graphics card, so it can render in real time. The CPU code stays as the reference the shaders get checked against.

**Unreal MCP** (Experimental, per Epic's docs) puts an MCP server inside the Unreal Editor. Any MCP-compatible AI agent can connect over local HTTP at `127.0.0.1:8000/mcp` and call tools. Those tools spawn actors, build Blueprints, author materials, and run tests. Tools are grouped into toolsets, and you can add your own. Read, Write and Execute flags mark what each tool can change. There is no authentication, so it is local-only.

**Can I build an Unreal-type engine where AI, including offline models, edits a game-engine-docs project into a complete game?** I can't build an Unreal-class engine, but I can build the equivalent slice, and it fits your repo:

- **`engine-mcp` module:** a JSON-RPC server with `initialize`, `tools/list` and `tools/call`. It would expose your existing modules as tools: create and edit entities, place layers, lights and sprites, change Modern Cinema parameters, render a frame and return the image, and run tests. It would use Read/Write/Execute flags and an undo log so a bad AI edit can be reverted.
- **Offline models:** MCP doesn't care which model is on the other end. A local runner such as llama.cpp or Ollama can connect, or a small adapter can feed tool calls to its local endpoint. Small local models are noticeably worse at reliable tool calling, so I'd add strict argument validation and constrained output.
- **What I can't promise:** that a model turns this into a complete game. The engine gives the model safe hands. Design quality and finishing still depend on the model and on you. I also can't test against real models from here, only against scripted tool calls.

Should the first version talk over stdio (simplest, dependency-free, works with local agents) or loopback HTTP like Unreal's?

Going with stdio. Building `engine-mcp` now: JSON, MCP server, Modern Cinema tools, tests, docs.

Tests found a mistake in my test, not the encoder: the IEND CRC is the last four bytes of the PNG, and I indexed the wrong offset. Fixing that and continuing.

Tests pass under the sanitizers. Now wiring it into CMake and the docs.

I built `engine-mcp`, an MCP server that lets an AI agent build and render Modern Cinema scenes. It works over stdio. HTTP is not built.

**What it does:** `engine_mcp_server` exposes 13 `cinema_*` tools. An agent can add parallax layers and lights, move the camera, tune any pipeline parameter, undo edits, and render. A render returns a PNG, so a vision-capable model can look at its own result and iterate.

**Safety:**
- Every tool is Read, Write or Execute, and `--read-only` / `--no-execute` block the others.
- Arguments are checked against each tool's schema before anything runs, and out-of-range values are refused.
- Failed edits change nothing.
- File writes only happen with `--out`, to fixed filenames.
- There is no authentication, so keep it on stdio.

**Offline models:** the server doesn't care which model drives it. Any local MCP client can connect, or you can write a small loop that sends `tools/list` to a local model and runs its tool calls. Small local models call tools less reliably, so `--tool-search` shrinks the tool list for them. `docs/MCP.md` covers this.

**Verification (GCC only, no CMake):**
- The new files compile without warnings under the repo's strict flags.
- Both test suites (cinema and MCP) pass under AddressSanitizer and UndefinedBehaviorSanitizer.
- A scripted client drove the real executable over stdio: initialize, tool list, scene edits, a rejected out-of-range value, render, and undo. The returned PNG decoded correctly.
- Not run: CMake targets, CI, Clang or MSVC, a production MCP client, or any language model.

**Limits:** this edits a look, not a game. It has no tools for the ECS, physics, assets or gameplay logic, so "AI turns this into a complete game" is not something it does yet. The next step would be those toolsets, then HTTP.

Files are in `/mnt/user-data/outputs`:
- game-engine-docs-cinema-mcp.zip (full repo, includes Modern Cinema and `engine-mcp`)
- engine-mcp-module-only.zip (just the new MCP files)

I removed the earlier `game-engine-docs-cinema.zip` and `engine-cinema-module-only.zip` from outputs because the new full zip supersedes them.

No in principle, but today the answer is mostly yes, because I haven't built saving yet.

- **What exists now:** the scene lives only in memory while `engine_mcp_server` runs. When it stops, the layers, lights, camera and parameters are gone. The PPMs and PNGs it writes are just pictures, not reloadable maps. Undo history is lost too.
- **What a "map" is here:** a short list of layers, lights, camera and settings. It isn't a tile map or a level with gameplay. That is small enough to save as a single JSON file and reuse across games.
- **The fix:** add `cinema_save_scene` and `cinema_load_scene`, with scenes stored in one folder you choose, so one scene can be reused or used as a template in other games. Loads would be validated the same way as edits, so a bad file can't corrupt anything.

Say **go** and I'll build it with tests and send a new zip.

A modular C++20 3D game-engine foundation with a headless, deterministic development path. The repository is deliberately documented so offline LLMs and coding agents can continue engineering work without network access or prior conversation history. The current build includes ten compiled engine modules and a deterministic Null rendering backend; it is not yet a complete desktop or GPU-rendering engine.

- **Project version:** 0.1.0
- **Language:** C++20
- **Build system:** CMake 3.20+ (CMake Presets require 3.21+)
- **Primary workflow:** GCC/Clang, CTest, optional AddressSanitizer and UndefinedBehaviorSanitizer
- **Runtime posture:** headless-capable; no telemetry subsystem or runtime LLM dependency

## Current implementation status

| Module | Current implementation | Boundary |
|---|---|---|
| `engine-core` | Math, linear/pool/ring allocators, worker job system, fixed-step clock | Core foundation |
| `engine-ecs` | Generational entities, sparse-set component storage, transform hierarchy/propagation | ECS foundation |
| `engine-rhi` | Resource descriptions, host-visible buffers/textures, command recording, swapchain state, device API, deterministic Null backend | Null backend only; no native GPU backend |
| `engine-renderer` | Camera matrices, dependency-ordered render graph, frame recording and RHI submission | Headless submission; no visible rendering |
| `engine-physics` | AABB overlap/ray tests, median-split BVH broad-phase queries, basic force/velocity integration | No full collision solver |
| `engine-assets` | Validated mesh data and versioned, checksummed little-endian binary mesh serialization | No glTF/OBJ/other interchange importer |
| `engine-editor` | Panel state, generational entity selection, profiler sample aggregation | State/model layer; no graphical editor UI |
| `engine-sprites` | RGBA and Indexed4 textures, palette cycling, sprite atlases/animation, CPU compositing, lossy character-art baking | CPU reference compositor; no GPU sprite backend |
| `engine-cinema` | "Modern Cinema" nine-stage CPU pipeline: texel-snapped multiplane parallax with sky-row atmosphere, G-buffer from alpha edges, normal-mapped deferred lighting, raymarched HG volumetric fog, anamorphic bloom, golden-angle DOF, 8x8 block-mapped System-G warp, film grain; procedural plates | CPU reference only; no GPU shader backend, single-threaded |
| `engine-mcp` | Model Context Protocol server core (JSON-RPC over newline-delimited messages), schema-validated tools with Read/Write/Execute access control, and a `cinema_*` toolset that lets any MCP client, including local/offline models, build and render Modern Cinema scenes with undo | stdio transport only; no HTTP, no authentication, no resources or prompts; cloud and offline-model behaviour not tested against real models |

These modules are compiled targets, not merely roadmap labels. The repository also includes independent CTest executables, a 120-frame headless scene integration test with CSV diagnostics, and a headless smoke sample. The sprite test verifies pixel output and lossy Indexed4 character-art conversion.

## Build and test

### Recommended: CMake Presets

CMake 3.21 or newer is required for the checked-in presets. With Ninja installed:

```sh
cmake --preset debug
cmake --build --preset debug --parallel
ctest --preset debug
```

The other supported presets are:

| Preset | Purpose |
|---|---|
| `debug` | Debug build, tests and headless sample enabled |
| `debug-sanitized` | Debug build with AddressSanitizer and UndefinedBehaviorSanitizer |
| `release` | Optimized Release build, tests and headless sample enabled |

Run the same configure/build/test sequence with `debug-sanitized` and `release` as the preset name.

### Direct CMake configuration

For CMake 3.20 or newer, configure without presets:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

Enable sanitizers through the project options when using a compatible compiler:

```sh
cmake -S . -B build-sanitized -DCMAKE_BUILD_TYPE=Debug \
  -DENGINE_ENABLE_ASAN=ON -DENGINE_ENABLE_UBSAN=ON
cmake --build build-sanitized --parallel
ctest --test-dir build-sanitized --output-on-failure
```

Useful options:

- `ENGINE_BUILD_TESTS` (default: `ON`)
- `ENGINE_BUILD_SAMPLES` (default: `ON`)
- `ENGINE_ENABLE_ASAN` (default: `OFF`)
- `ENGINE_ENABLE_UBSAN` (default: `OFF`)
- `ENGINE_ENABLE_TSAN` (default: `OFF`)

See [Build Configuration](docs/BUILD_CONFIGURATION.md) for the preset workflow and [Implementation Status](docs/IMPLEMENTATION_STATUS.md) for verification evidence and limitations.

## CI

The GitHub Actions engine workflow exercises Debug, Debug + ASan/UBSan, and Release configurations. Each configuration configures, builds, and runs CTest. A separate README validation workflow checks the documentation and offline-agent contract.

The main-branch verification recorded in [Implementation Status](docs/IMPLEMENTATION_STATUS.md) passed all three engine configurations and README validation. CI results are tied to the recorded commit and should not be interpreted as proof of features outside the implemented scope.

## Offline LLM and Coding-Agent Hardening

The LLM is a development agent operating against an explicit repository contract; it is not a required runtime subsystem of the engine. The project keeps the information needed for safe continuation in version-controlled files rather than relying on hidden conversation context or network services.

- [`llms.txt`](llms.txt) is the machine-readable entry index and reading order.
- [`AGENTS.md`](AGENTS.md) defines agent hard rules, module workflow, and verification requirements.
- [`docs/HEURISTICS.md`](docs/HEURISTICS.md) records offline engineering heuristics and failure modes.
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) is the source of truth for module boundaries, phase gates, and locked conventions.
- Public headers and tests define the implementation contracts.

The hardening contract requires complete compilable changes, no stubs or TODO placeholders, data-oriented design on hot paths, strict compiler warnings, no unapproved heavy dependencies, offline operation, and tests at each phase gate. Agents must inspect the relevant headers and tests before changing a module, preserve the right-handed Y-up and [0, 1] depth conventions, and update documentation when implementation status changes.

This describes the existing development workflow. It does not claim that a hosted or local LLM runtime, model connector, or automatic code-writing service is shipped in the engine.

## Current limitations and next engineering gates

This repository is a **headless engine foundation**, not a completed desktop-rendering game engine. In particular:

- Only `Backend::Null` is available. Vulkan, Direct3D 12, Metal, and WebGPU backends are not implemented.
- There is no OS window creation, native presentation surface, GPU execution, visible triangle, shader pipeline, PBR lighting, cascaded shadows, or GPU culling.
- The renderer records/submits through the Null RHI path; it does not display graphics.
- The asset module serializes the engine's own binary mesh representation; interchange importers/exporters are not implemented.
- The editor is a state/model layer, not a dockable graphical application. Scene serialization and live code hot reload are not implemented.
- Physics provides broad-phase spatial queries and basic integration, not a full collision solver or production rigid-body simulation.

The next substantial engineering gates are a real platform/windowing layer, at least one native graphics backend with an end-to-end rendered frame, asset interchange import with hostile-input coverage, and deeper physics/editor implementations. Each gate must retain the offline-agent hardening rules and be marked complete only after implementation and repeatable tests demonstrate it.

## Project documentation

- [Architecture and implementation contract](docs/ARCHITECTURE.md)
- [Build configuration](docs/BUILD_CONFIGURATION.md)
- [Implementation and verification status](docs/IMPLEMENTATION_STATUS.md)
- [Sprite system contracts and bake pipeline](docs/SPRITE_SYSTEM.md)
- [Headless scene integration test](docs/SCENE_INTEGRATION_TEST.md)
- [Offline agent heuristics](docs/HEURISTICS.md)

## License

This project is licensed under the [MIT License](LICENSE).
