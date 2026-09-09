# Architecture and Development

ptxsim is a C++23 library with CMake, generated execution-IR integration, and Python code generators. This page is based on revision [`5d21d12`](https://github.com/endingly/ptxsim/tree/5d21d12e0a6dcf4ff3c80ac39c60641f45f7785a), dated 2026-09-09.

## Module boundaries

The installed project exports focused libraries. Public targets and include roots are declared in [the root CMake file](https://github.com/endingly/ptxsim/blob/main/CMakeLists.txt).

| Module | Responsibility |
| --- | --- |
| `common` | Shared program/storage IDs, raw bit values, and small common contracts. |
| `arith` | Instruction-independent numerical semantics and controls; no PTX, register, memory, or scheduler dependency. |
| `exec_ir` | Owns the immutable, validated executable program and its instruction model. |
| `exec_ir_lowering` | Converts resolved frontend IR into executable IR; it neither runs a program nor allocates launch resources. |
| `execution_model` | Owns grid/CTA/warp/thread topology and scheduler-visible thread state. |
| `memory` | Owns register and address-space storage, typed handles, and memory access rules. |
| `runtime` | Composes a launch topology and memory managers; binds storage handles to topology IDs. |
| `inst_execute_engine` | Validates an issue, prepares lane effects, and commits executable instruction behavior. |
| `simulator` | Owns one executable program and drives it against borrowed runtime and arithmetic state. |

## Executable identity and generated structure

A static code location is `FunctionId` plus a function-local `ProgramCounter`.
The immutable program may store instructions in one flat array, but a flat index
is a derived storage/diagnostic address. Lowering replaces frontend symbols,
labels, and register identities with executable bindings such as local PCs and
`RegisterSlot`s. A register slot describes a function's static layout; its bytes
belong to runtime register frames.

The engine consumes an already-fetched instruction and a selected warp issue
group. Scheduling and program ownership remain in the simulator. Thread nodes
own dynamic control state; memory managers own storage. The current runner uses
one entry function, so device call/return would require explicit activation and
call-stack support before this layout can represent reentrant execution.

Generated preparation derives operand paths and types from the frontend model.
Handwritten execution-family templates render the repeated preparation flow;
semantic adapters interpret arithmetic controls, while shared C++ stages handle
resource access and commit. Adding an opcode should reuse an appropriate family
without introducing a second independent specification of its operands.

## Extending the simulator

Start with the pinned frontend form and its executable-IR projection, then trace lowering, the execution family, semantics, and an end-to-end test. Lowering success is not proof that an instruction has an executor; an unhandled executable instruction can reach the engine and be rejected there. Keep public ownership explicit—`Simulator` owns its program but borrows runtime and arithmetic state—and preserve the resource model in [Parameters and Memory](https://github.com/endingly/ptxsim/wiki/Parameters-and-Memory).

The C++ frontend port and Python generator dependency use the same commit-aligned frontend pin. Update them together when changing the frontend contract: [the vcpkg port](https://github.com/endingly/ptxsim/blob/main/.ports/ptx-frontend/portfile.cmake) and [the Python package metadata](https://github.com/endingly/ptxsim/blob/main/setup.cfg) identify the pin. Edit the generator sources/templates or handwritten semantic adapters; do not hand-edit generated build artifacts. CMake tracks the generator inputs and recreates those artifacts. [The generator guide](https://github.com/endingly/ptxsim/blob/main/python/README.md) describes the package layout and commands.

Finish an extension with generator checks and a parse/resolve/lower/execute test for the new behavior. [The FMA pipeline test](https://github.com/endingly/ptxsim/blob/main/submod/simulator/test/test_fma_pipeline.cpp) is one example. For dependency setup, CMake presets, build, and test commands, see [Building and Testing](https://github.com/endingly/ptxsim/wiki/Building-and-Testing). Review [Supported PTX](https://github.com/endingly/ptxsim/wiki/Supported-PTX) before assuming adjacent forms are executable.
