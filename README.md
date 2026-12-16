# cmake

Shared CMake modules for others projects (e.g. [RVINST](https://github.com/BaiLei27/RVINST), [RVOS](https://github.com/BaiLei27/RVOS)).

## Layout

```text
Modules/
  CodeCheck.cmake
  CustomTarget.cmake
  FindClangFormat.cmake
  FindClangTidy.cmake
  ToolsChainConf.cmake
```

## Usage

```cmake
set(customModulesPath "${CMAKE_CURRENT_LIST_DIR}/cmake/Modules" CACHE PATH "custom modules directory")
list(APPEND CMAKE_MODULE_PATH "${customModulesPath}")

include(CodeCheck)
# include(CustomTarget)   # optional; needs rootPath for script helpers
# include(ToolsChainConf) # optional; RISC-V cross toolchain (toolchain file style)
```

As a git submodule at `cmake/`:

```bash
git submodule add https://github.com/BaiLei27/cmake.git cmake
# or already cloned:
git submodule update --init --recursive
```

---

## Modules

### `CodeCheck.cmake`

Collects sources (including `FILE_SET` headers) from given targets and wires **clang-format** / **clang-tidy** check targets.

| API | Role |
| --- | --- |
| `SetupCodeChecks(<targets>...)` | Register each target's sources into the global format/tidy file lists |
| `DefineCodeChecksTargets(<fmtName> <tidyName>)` | Create custom targets (e.g. `fmt`, `tidy`) that run the tools |
| `FormatCode` / `TidyCode` | Per-target helpers used by `SetupCodeChecks` |

Depends on `FindClangFormat` and `FindClangTidy`. Skips missing tools with a warning. Typical exclude extensions: `.ld`, `.s`.

```cmake
include(CodeCheck)
SetupCodeChecks(${PROJECT_NAME}_cli ${backend} ${PROJECT_NAME}_gui)
DefineCodeChecksTargets("fmt" "tidy")
# then: cmake --build <builddir> -t fmt / tidy
```

### `CustomTarget.cmake`

Project helper targets for QEMU run/debug, disassembly dumps, and merging `compile_commands.json`.

Expects the consuming project to set `rootPath` (and provide `scripts/` where noted).

| API | Role |
| --- | --- |
| `RunInQEMU(<target> [BIOS <name>])` | `run-<target>` / `dbg-<target>`; for `RVOS` also aliases `run` / `dbg` |
| `GenerateASMFile(<target> <objdump-args>)` | `objdump` text + selected section dump → `<target>.asm` |
| `MergeCompileCmdFiles(<build-dirs>...)` | Merge per-subdir `compile_commands.json` via a Python helper under `${rootPath}/scripts` |

`BIOS` defaults to `none`. Pass `BIOS default` for QEMU's built-in firmware (or any firmware path).

```cmake
set(rootPath ${CMAKE_SOURCE_DIR})
include(CustomTarget)

RunInQEMU(my_kernel)              # -bios none
RunInQEMU(my_kernel BIOS default) # -bios default
```

`dbg-*` runs `${rootPath}/scripts/shell/qemu_debug.sh`.
`MergeCompileCmdFiles` runs `${rootPath}/scripts/python/mg_compile_cmd_files.py`.

### `FindClangFormat.cmake`

`find_package(ClangFormat)` module: locates the `clang-format` executable (PATH, and common VS Code / C++ extension LLVM bins on Windows).

Exports: `ClangFormat_FOUND`, `clangFormatExe`, `ClangFormat_VERSION_STRING`, imported target `ClangFormat::ClangFormat`.

### `FindClangTidy.cmake`

`find_package(ClangTidy)` module: same discovery pattern for `clang-tidy`.

Exports: `ClangTidy_FOUND`, `clangTidyExe`, version string, imported target `ClangTidy::ClangTidy`.

### `ToolsChainConf.cmake`

RISC-V **cross-compilation** setup (include as a toolchain / early config, not a normal `include` after `project()` in all cases).

- Sets `CMAKE_SYSTEM_NAME` / `CMAKE_SYSTEM_PROCESSOR` for bare-metal style builds
- Probes prefixes: `riscv64-unknown-elf`, `riscv64-elf`, `riscv64-linux-gnu`
- Forces C/C++ compiler discovery, enables `compile_commands`, section GC, Debug/Release macros
- CXX: `-fno-rtti`, `-fno-exceptions`, `-fno-threadsafe-statics`

```bash
cmake -B build -DCMAKE_TOOLCHAIN_FILE=cmake/Modules/ToolsChainConf.cmake
# or include early from a project that owns the cross build
```
