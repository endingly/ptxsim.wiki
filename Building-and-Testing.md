# Building and Testing

## Supported environment

The maintained matrix is Linux with GCC and Clang, in Debug and Release, plus
GCC with AddressSanitizer and UndefinedBehaviorSanitizer. CI currently uses
Ubuntu 26.04. Other platforms are not acceptance-gated.

| Requirement | Purpose |
| --- | --- |
| CMake 3.28+ and Ninja | Configure, generate, build, and run CTest |
| C++23 compiler and standard library with `std::expected` | Public APIs and implementation |
| GCC/Clang `__int128` support | Exact integer arithmetic backend |
| Python 3.12+ and a virtual environment | Build-time C++ generators |
| Git, curl, flex, pkg-config, archive tools | Dependency retrieval and frontend build |
| vcpkg at the manifest baseline | C++ dependencies and overlay ports |

On Ubuntu:

```sh
sudo apt-get update
sudo apt-get install -y build-essential ccache clang cmake curl flex git \
  ninja-build pkg-config python3 python3-pip python3-venv tar unzip zip
git clone https://github.com/endingly/ptxsim.git
cd ptxsim
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -e .
```

The Python distribution `ptxsim-codegen` installs build-time generators. It is
not a Python binding for the simulator. Its frontend dependency comes from the
commit pinned in `setup.cfg`; C++ uses the matching `.ports/ptx-frontend` revision.
Keep both pins aligned when upgrading the frontend.

## Configure and build

For a fresh local vcpkg checkout, run from the repository root:

```sh
export VCPKG_ROOT="$PWD/.cache/vcpkg"
git clone https://github.com/microsoft/vcpkg.git "$VCPKG_ROOT"
PTXSIM_VCPKG_REVISION=$(python -c 'import json; print(json.load(open("vcpkg.json"))["builtin-baseline"])')
git -C "$VCPKG_ROOT" checkout "$PTXSIM_VCPKG_REVISION"
"$VCPKG_ROOT/bootstrap-vcpkg.sh" -disableMetrics

cmake --preset ci-linux-gcc-debug
cmake --build --preset ci-linux-gcc-debug --parallel 2
```

Reuse an existing compatible vcpkg checkout instead of cloning over it. Keep
the virtual environment active during configuration so CMake finds its Python
interpreter. Presets expect compilers at `/usr/bin/gcc`, `/usr/bin/g++`,
`/usr/bin/clang`, and `/usr/bin/clang++` as appropriate. Use a separate build
directory when changing toolchains.

Configure installs the dependencies declared in `vcpkg.json`, including the local
overlay ports. Generated C++ headers and sources are built automatically; manual
generator invocation is not required. A cold build can spend substantial time
in dependencies. Start with two build workers if memory is limited.

## C++ tests and presets

Run the package integration checks first, or run the entire suite:

```sh
ctest --preset ci-linux-gcc-debug --output-on-failure --no-tests=error \
  -R '^ptxsim_arith_(build-tree|installed)_consumer$'
ctest --preset ci-linux-gcc-debug --output-on-failure --no-tests=error
```

The first command checks both build-tree and installed CMake consumption. The
test-owned installation is isolated under the build directory. The client also
exercises PTX resolution, lowering, argument packing, memory output, and FMA.

| Preset | Configuration |
| --- | --- |
| `ci-linux-gcc-debug` | GCC Debug |
| `ci-linux-gcc-release` | GCC Release |
| `ci-linux-clang-debug` | Clang Debug |
| `ci-linux-clang-release` | Clang Release |
| `ci-linux-gcc-asan-ubsan` | GCC Debug with ASan and UBSan |

Each name is available as a configure, build, test, and workflow preset. A
workflow executes configure, build, and the full C++ test suite. For example:

```sh
cmake --workflow --preset ci-linux-clang-debug
```

For explicit sanitizer execution:

```sh
cmake --preset ci-linux-gcc-asan-ubsan
cmake --build --preset ci-linux-gcc-asan-ubsan --parallel 2
ASAN_OPTIONS=detect_leaks=1:halt_on_error=1 UBSAN_OPTIONS=halt_on_error=1 \
  ctest --preset ci-linux-gcc-asan-ubsan --output-on-failure --no-tests=error
```

Test presets use four workers; override with `ctest --parallel 1` when needed.
For raw CMake configuration outside the presets, `BUILD_TESTING` defaults to
`OFF`. Enable it and the vcpkg `tests` manifest feature together for test builds.

## Python generators

Run the four suites serially from the repository root:

```sh
.venv/bin/python -m unittest discover -s submod/exec_ir/python/tests -v
.venv/bin/python -m unittest discover -s submod/exec_ir_lowering/python/tests -v
.venv/bin/python -m unittest discover -s submod/inst_execute_engine/python/tests -v
.venv/bin/python -m unittest discover -s python/tests -v
```

The dedicated CI Python job runs these separately from the compiler matrix.
See the [generator guide](https://github.com/endingly/ptxsim/blob/main/python/README.md)
for generator commands, packaged templates, editable-install migration, and
wheel validation. C++ tests do not replace generator tests when Python sources
or templates change.

## Installation and client projects

Install the GCC Debug build using its preset's prefix:

```sh
cmake --install out/build/ci-linux-gcc-debug
```

This installs ptxsim under `out/install/ci-linux-gcc-debug`. It does not copy all
third-party dependencies into that prefix. On Linux x86-64, a client can find
both ptxsim and the dependencies built by the default triplet using:

```sh
cmake -S /path/to/client -B /path/to/client/build -G Ninja \
  -DCMAKE_CXX_COMPILER=/usr/bin/g++ \
  -DCMAKE_PREFIX_PATH="$PWD/out/install/ci-linux-gcc-debug;$PWD/out/build/ci-linux-gcc-debug/vcpkg_installed/x64-linux"
cmake --build /path/to/client/build --parallel 2
```

Run those commands from the ptxsim root and replace the client paths. Adjust the
triplet directory for another architecture. Match the producer's compiler,
standard library, architecture, and sanitizer settings. The
[Getting Started](https://github.com/endingly/ptxsim/wiki/Getting-Started) page
contains a complete client project.

Public targets are `ptxsim::common`, `ptxsim::arith`,
`ptxsim::execution_model`, `ptxsim::memory`, `ptxsim::runtime`,
`ptxsim::exec_ir`, `ptxsim::exec_ir_lowering`,
`ptxsim::inst_execute_engine`, and `ptxsim::simulator`.
`ptxsim::arith_validation` is an optional diagnostic target. Link the components
your client uses; exported targets carry their public transitive dependencies.

## Build references

- [Project configuration](https://github.com/endingly/ptxsim/blob/main/CMakeLists.txt)
- [Presets](https://github.com/endingly/ptxsim/blob/main/CMakePresets.json)
- [C++ dependencies](https://github.com/endingly/ptxsim/blob/main/vcpkg.json)
- [Python metadata](https://github.com/endingly/ptxsim/blob/main/setup.cfg)
- [CI setup](https://github.com/endingly/ptxsim/blob/main/.github/actions/setup-linux/action.yml)
- [CI policy and cache notes](https://github.com/endingly/ptxsim/blob/main/.github/CONTRIBUTING.md)
