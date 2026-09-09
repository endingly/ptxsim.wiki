# ptxsim Wiki

ptxsim is a C++23 library for functional PTX simulation. It turns resolved PTX
into an executable program and runs supported instructions on a simulated launch
topology, with explicit memory resources and structured execution reports.

These pages describe the implementation on `main`, initially checked against
[5d21d12](https://github.com/endingly/ptxsim/commit/5d21d12) on September 9, 2026.
The package version is `0.0.1`; instruction and API support is still evolving.
When reproducing a result, record the source commit as well as the package version.

## Start here

| Goal | Read |
| --- | --- |
| Build and run your first PTX kernel | [Getting Started](https://github.com/endingly/ptxsim/wiki/Getting-Started) |
| Install dependencies or consume the CMake package | [Building and Testing](https://github.com/endingly/ptxsim/wiki/Building-and-Testing) |
| Load a program, step it, or interpret a run report | [Running PTX](https://github.com/endingly/ptxsim/wiki/Running-PTX) |
| Pass arguments and bind simulated memory | [Parameters and Memory](https://github.com/endingly/ptxsim/wiki/Parameters-and-Memory) |
| Check whether an instruction form can execute | [Supported PTX](https://github.com/endingly/ptxsim/wiki/Supported-PTX) |
| Understand scheduling and collective execution | [Execution Model](https://github.com/endingly/ptxsim/wiki/Execution-Model) |
| Work on the implementation | [Architecture and Development](https://github.com/endingly/ptxsim/wiki/Architecture-and-Development) |
| Diagnose a failed build or run | [Troubleshooting](https://github.com/endingly/ptxsim/wiki/Troubleshooting) |

## What the simulator models

The simulator executes functional instruction effects: register results, memory
bytes, thread control state, and supported collective operations. It exposes a
deterministic issue loop through a C++ API. Instruction issue counts are not GPU
cycles, latency estimates, or performance predictions.

There are three separate capability boundaries: the frontend accepts and resolves
PTX, lowering binds it into ptxsim's executable identities, and the engine executes
supported forms against available runtime resources. Passing one boundary does
not imply passing the next. Read the support page before choosing a kernel.

## Source references

- [Repository and quick start](https://github.com/endingly/ptxsim)
- [Public simulator API](https://github.com/endingly/ptxsim/blob/main/submod/simulator/include/simulator.hpp)
- [Public runtime API](https://github.com/endingly/ptxsim/blob/main/submod/runtime/include/runtime.hpp)
- [Tested external client](https://github.com/endingly/ptxsim/blob/main/submod/arith/test/consumer/main.cpp)
- [Code-generation guide](https://github.com/endingly/ptxsim/blob/main/python/README.md)

Header comments define precise API contracts. The Wiki explains how to use them;
examples and support descriptions should be updated alongside implementation
changes. The project is distributed under the
[MIT license](https://github.com/endingly/ptxsim/blob/main/LICENSE).
