# Getting Started

This tutorial runs a small PTX kernel that writes `42` into simulated global
memory. It uses the public C++ interface and checks the result without requiring
a GPU or a CUDA application runtime.

## 1. Build ptxsim

Follow [Building and Testing](https://github.com/endingly/ptxsim/wiki/Building-and-Testing)
through the GCC Debug build. Keep the Python environment activated and
`VCPKG_ROOT` set in the same shell. From the ptxsim repository root, install the
package and record its paths:

```sh
cmake --install out/build/ci-linux-gcc-debug
export PTXSIM_INSTALL_PREFIX="$PWD/out/install/ci-linux-gcc-debug"
export PTXSIM_DEPENDENCY_PREFIX="$PWD/out/build/ci-linux-gcc-debug/vcpkg_installed/x64-linux"
mkdir -p out/tutorial
```

The dependency path above assumes Linux x86-64 and the default vcpkg triplet.
Use your actual triplet directory on another architecture. The ptxsim install
does not bundle its third-party dependency packages.

## 2. Write the client

Save this as `out/tutorial/main.cpp`:

```cpp
#include <ptxsim/arith/context.hpp>
#include <ptxsim/exec_ir_lowering/exec_ir_lowering.hpp>
#include <ptxsim/runtime/runtime.hpp>
#include <ptxsim/simulator/simulator.hpp>
#include <ptx_frontend/resolved_ir/ptx_resolved_ir.hpp>
#include <ptx_frontend/syntax/ptx_syntax_parser.hpp>

#include <array>
#include <cstddef>
#include <iostream>
#include <span>
#include <utility>
#include <vector>

/** @brief Execute a PTX store and verify its simulated output bytes. */
int main() {
  using namespace ptxsim;

  ptx_frontend::PtxSyntaxParser parser(R"ptx(
.entry store_value(.param .u64 output, .param .u32 value) {
  .reg .u64 %address;
  .reg .u32 %value;
  ld.param.u64 %address, [output];
  ld.param.u32 %value, [value];
  st.global.u32 [%address], %value;
  exit;
}
)ptx");
  const auto ast = parser.parseModule();
  if (!ast) { std::cerr << "PTX parse failed\n"; return 1; }
  const auto resolved = ptx_frontend::resolved_ir::resolveModule(*ast);
  if (!resolved) { std::cerr << "PTX resolution failed\n"; return 1; }
  auto program = exec_ir_lowering::lower(*resolved);
  if (!program) { std::cerr << "Lowering failed\n"; return 1; }

  // This module has exactly one function, so its entry ID is zero.
  const common::FunctionId entry{0};
  // Encode offset 8 and value 42 as PTX little-endian argument bytes.
  const std::array address{std::byte{8}, std::byte{0}, std::byte{0},
                           std::byte{0}, std::byte{0}, std::byte{0},
                           std::byte{0}, std::byte{0}};
  const std::array value{std::byte{42}, std::byte{0}, std::byte{0}, std::byte{0}};
  const std::array arguments{std::span<const std::byte>{address},
                             std::span<const std::byte>{value}};
  auto packed = simulator::pack_entry_arguments(*program, entry, arguments);
  if (!packed) { std::cerr << "Argument packing failed\n"; return 1; }

  // One CTA, one thread; these owners must outlive the simulator.
  runtime::LaunchRuntime launch{
      execution_model::GridId{1},
      {.cta_dim = {1, 1, 1}, .thread_dim = {1, 1, 1}, .warp_size = 32}};
  const arith::context arithmetic;
  const auto global = launch.address_spaces().create_global({16});
  if (!launch.bind_global(global)) {
    std::cerr << "Global memory binding failed\n"; return 1;
  }

  simulator::Simulator runner{std::move(*program), launch, entry, arithmetic,
                              std::move(*packed)};
  const auto report = runner.run(16);
  if (!report || report->termination != simulator::RunTermination::completed) {
    std::cerr << "Simulation did not complete\n"; return 1;
  }
  const auto region = launch.address_spaces().view(global);
  if (!region) { std::cerr << "Memory lookup failed\n"; return 1; }
  const auto output = region->snapshot(memory::Address{8}, 4);
  if (!output || *output != std::vector<std::byte>(value.begin(), value.end())) {
    std::cerr << "Unexpected output bytes\n"; return 1;
  }
  std::cout << "output = 42; issued groups = " << report->issued_groups << '\n';
}
```

The address `8` is an offset in the global region bound to this launch. It is not
the address of the host `value` array. The store initializes the four output
bytes before the client reads them. The example uses a one-function module;
do not assume function zero is the desired entry for an arbitrary module.

## 3. Build and run the client

Save this as `out/tutorial/CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.28)
project(ptxsim_tutorial LANGUAGES CXX)
set(CMAKE_CXX_SCAN_FOR_MODULES OFF)
find_package(ptxsim CONFIG REQUIRED COMPONENTS simulator exec_ir_lowering)
add_executable(ptxsim_tutorial main.cpp)
target_link_libraries(ptxsim_tutorial PRIVATE
    ptxsim::simulator ptxsim::exec_ir_lowering)
```

The exported targets propagate the C++23 requirement and their public
dependencies. From the ptxsim repository root:

```sh
cmake -S out/tutorial -B out/tutorial/build -G Ninja \
  -DCMAKE_CXX_COMPILER=/usr/bin/g++ \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_PREFIX_PATH="$PTXSIM_INSTALL_PREFIX;$PTXSIM_DEPENDENCY_PREFIX"
cmake --build out/tutorial/build --parallel 2
./out/tutorial/build/ptxsim_tutorial
```

Expected output:

```text
output = 42; issued groups = 4
```

Those four groups execute the two parameter loads, the store, and the exit.
They are functional issue steps, not simulated GPU cycles. The budget of `16`
is an upper bound for this call to `run()`.

## Next steps

- Read [Running PTX](https://github.com/endingly/ptxsim/wiki/Running-PTX) for
  stepping and structured diagnostics.
- Read [Parameters and Memory](https://github.com/endingly/ptxsim/wiki/Parameters-and-Memory)
  before adding pointer arguments or more address spaces.
- Check [Supported PTX](https://github.com/endingly/ptxsim/wiki/Supported-PTX)
  before expanding the kernel.
- Compare the tutorial with the
  [external consumer](https://github.com/endingly/ptxsim/blob/main/submod/arith/test/consumer/main.cpp),
  which additionally validates fused arithmetic and installed frontend metadata.
