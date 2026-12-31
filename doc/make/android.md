# Native Android ARM64 build notes

This checkout was built in the AntiGem app's Termux environment on Android
ARM64 with Clang 21.1.8. Both bootstrap stage0 and source-built stage1 run
against Bionic, using `/system/bin/linker64`.

The source base is `67213c7801874adb382e3bc79551f8fe7c1dad95`.
Stage1 reports Lean `4.39.0-pre` and Lake `5.0.0-src`.

## Dependencies and environment

The build needs the normal CMake, Make, C/C++ compiler, LibUV and OpenSSL
dependencies. The upstream test harness also needs Perl. In this environment,
`cmake`, `ccache` and `perl` were installed with `pkg install`.

Termux has no `/usr/bin/env`. Run Make with Termux's Bash and the installed
`termux-exec` preload library so the existing shell-script interpreters resolve:

```bash
export LEAN_BASH="$PREFIX/bin/bash"
export LD_PRELOAD="$PREFIX/lib/libtermux-exec.so"
export LEAN_NUM_THREADS=2
```

These are session-local environment settings. No root access is needed.

## Configuration used for this build

The following configuration was used with the already adapted local bootstrap
snapshot described below:

```bash
cmake --preset release \
  -DUSE_MIMALLOC=ON \
  -DSTAGE0_CMAKE_BUILD_TYPE=Release \
  -DSTAGE0_CMAKE_C_FLAGS=--target=aarch64-linux-android37 \
  -DSTAGE0_CMAKE_CXX_FLAGS=--target=aarch64-linux-android37 \
  -DSTAGE1_CMAKE_BUILD_TYPE=Release \
  -DSTAGE1_CMAKE_C_FLAGS=--target=aarch64-linux-android37 \
  -DSTAGE1_CMAKE_CXX_FLAGS=--target=aarch64-linux-android37

make -j2 -C build/release
```

The API 37 compiler target was used because the installed Bionic headers mark
`free_sized` unavailable at the compiler's default API 24 target. The runtime
contains its own weak fallback for this function. This build configuration was
tested on this phone; it is not a claim of compatibility with every Android API
level. The version string still contains the compiler-detected `android24`
triple.

The Android source adjustments enable PIC and the ELF library/linker flags,
use copies where this app's filesystem rejects hard links, and select `-O1`
for ordinary CMake-built C++ Release/RelWithAssert targets on Android. Mimalloc
and Lake-generated C retain their existing `-O3` settings. Other platforms retain
the original optimization flags and hard-link recipes. LLVM support was disabled
in the tested build.

On Android AArch64, the runtime TLS declaration is aligned to 64 bytes. This
ensures a statically linked Lean program meets Bionic's `PT_TLS` alignment
requirement. Before this change, Lake's hello executable linked successfully
but was rejected by the Android loader with an underaligned TLS segment.

## Bootstrap snapshot status

The initial bootstrap required temporary edits to
`stage0/src/CMakeLists.txt` and `stage0/src/lean.mk.in`. Those edits remain local
bootstrap accommodations and are excluded from the portable `src/` commit.
The stage0 objects also contain different optimization levels from the
incremental bootstrap attempts. In the final stage1 build, ordinary CMake-built
C++ targets use `-O1`; mimalloc and Lake-generated C retain `-O3`.

The repository's supported way to propagate source changes into the bootstrap
snapshot is `make update-stage0`. It was not run here: it would regenerate the
entire snapshot, including hundreds of unrelated generated C files. These notes
describe the tested local build, not a fresh-checkout bootstrap recipe with an
already updated stage0 snapshot. Build directories were retained for incremental
rebuilds.

## Verification

The complete stage1 build finished with exit code 0 and 8727 Lake jobs.
Both `build/release/stage1/bin/lean --version` and
`build/release/stage1/bin/lake --version` run natively.

Thirty-six selected upstream CTests passed:

- Lake hello, including direct execution and archive pack/unpack;
- arrays, closures, floating point, natural-number shifts and tail calls;
- kernel checks, `omega`, rational/ring `grind`, `decide`, and native decide;
- dedicated concurrent tasks and task destruction;
- reverse FFI;
- the `pkg/leanchecker` export/replay test package.

The targeted tests can be run through CTest after the build:

```bash
ctest --test-dir build/release/stage1 --output-on-failure -j1 --timeout 180 \
  -R '^(elab/(kernel(1|2|AppSpine|CheapBeta|DefEqCache|ProjIdx|ProjSname|ProjType)|omega|grind_rat|grind_ring_[1-4]|decideNative|decideTactic|decideTacticKernel)\.lean|compile/(array|closure_bug[1-8]|float|nat_shiftl|nat_shiftr|tailMap|tailToArray|dedicated_tasks_concurrent|task_drop_while_resolving)\.lean|tests/lake/examples/(hello|reverse-ffi)/test\.sh|pkg/leanchecker)$'
```

A standalone Lake project also built and executed, proved a rational identity
with `grind` and a natural-number bound with `omega`, and replayed their exports
in a fresh kernel environment. An intentionally false proof was rejected. Its
executable uses `/system/bin/linker64` and has `PT_TLS` alignment `0x40`.

The full set of 5420 registered tests, non-mimalloc builds, and other Android
architectures were not tested.

Native computation in this Lean version requires explicit opt-in, for example
`set_option trustEvalAsAxioms true in` around a `decide +native` declaration.
For kernel replay, export declarations and use the current checker interface:

```bash
lake env leanexport MyModule -- myTheorem > MyModule.export
lake env leanchecker --from-export MyModule.export
```
