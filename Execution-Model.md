# Execution Model

ptxsim is organized as a library pipeline: frontend text processing produces resolved frontend IR, lowering produces an immutable executable program, and the simulator issues that program against a caller-owned launch runtime. Each stage has a separate failure boundary. This page describes revision [`5d21d12`](https://github.com/endingly/ptxsim/tree/5d21d12e0a6dcf4ff3c80ac39c60641f45f7785a), dated 2026-09-09.

```mermaid
flowchart LR
  A[PTX text] --> B[Frontend parse and resolve]
  B --> C[exec_ir_lowering::lower]
  C --> D[ExecutableProgram]
  D --> E[Simulator]
  R[LaunchRuntime] --> E
  E --> F[Issue group, effects, commit]
```

The frontend determines whether PTX syntax and declarations resolve. `exec_ir_lowering::lower` then either returns an `ExecutableProgram` or a `LoweringError` such as an unsupported instruction, form, type, operand, or invalid entry-parameter layout. It does not execute a program or allocate launch resources. A lowered instruction can still be rejected by the execution engine if it has no executable handler or has invalid execution controls. Its public API is [here](https://github.com/endingly/ptxsim/blob/main/submod/exec_ir_lowering/include/exec_ir_lowering.hpp).

## Launch topology and issue selection

`LaunchRuntime` owns a grid made of CTAs, warps, and threads. Each thread has a program counter and is `Ready`, `Waiting`, `Exited`, or `Trapped`. The runner selects the first topology-order warp that has ready work; inside it, it selects the lowest numbered ready lane's PC and issues all ready lanes at that PC together. This is a deterministic functional scheduling policy, not a timing or hardware-scheduler model.

For a normal instruction, each issuing lane is prepared before the shared commit stage writes registers or memory and advances PCs. A false instruction predicate suppresses ordinary operand and resource reads. Lane faults trap the affected lane and are retained in the step/run report. The engine also retains collective state for CTA barriers across calls. The public [simulator API](https://github.com/endingly/ptxsim/blob/main/submod/simulator/include/simulator.hpp), [thread state](https://github.com/endingly/ptxsim/blob/main/submod/execution_model/include/thread.hpp), and [engine interface](https://github.com/endingly/ptxsim/blob/main/submod/inst_execute_engine/include/inst_execute_engine.hpp) define these boundaries.

`step()` returns `issued`, `completed`, `trapped`, or `deadlocked`. `run(maximum_issued_groups)` returns one of four terminal observations:

| Result | Meaning |
| --- | --- |
| `completed` | Every thread exited. |
| `trapped` | One or more lanes faulted. The report retains the lane faults and, when available, the faulting warp. |
| `deadlocked` | Live threads remain but no thread is ready to issue, commonly after an unsatisfied collective wait. |
| `step_limit_exhausted` | The supplied issue-group budget ended while the launch could still run. |

Use a finite `run` budget in tools and tests so an unintended loop has an observable outcome. See [the simulator implementation](https://github.com/endingly/ptxsim/blob/main/submod/simulator/src/simulator.cpp) and [integration tests](https://github.com/endingly/ptxsim/blob/main/submod/simulator/test/test_simulator.cpp).

## Named barriers

The supported `bar` operations coordinate warp and CTA participation. CTA sync
and reduction operations wait for completion; arrive operations continue after
local convergence. Explicit participant counts must be positive multiples of
the configured warp size. An explicit zero is rejected and does not mean an
omitted CTA-wide count.

The persistent instruction engine retains deferred collective effects between
issue calls. Reduction inputs are captured before waiting and results are written
before waiters resume, so retained destination resources must stay valid through
completion. Exit processing updates active barriers without reviving exited
threads or treating trapped threads as exited participants. The
[barrier pipeline tests](https://github.com/endingly/ptxsim/blob/main/submod/simulator/test/test_barrier_pipeline.cpp)
cover multi-warp waits, releases, reductions, and exit interactions.

Ordinary memory transfers complete synchronously before PC advancement. These
barrier rules rely on that functional execution contract; they do not model
asynchronous GPU memory completion.

## What the model does not imply

An executable form does not select or validate a physical GPU target. The model does not claim performance timing, occupancy, cache behavior, all PTX instructions, or all target-SM availability. Ordinary memory execution accepts only omitted or `.weak` consistency without scope or cache controls; other qualifiers are rejected. Its accepted transfers model byte access and resource checks rather than cache hierarchy or cross-thread memory-order effects. See [Supported PTX](https://github.com/endingly/ptxsim/wiki/Supported-PTX) for the exact executable instruction forms and [Parameters and Memory](https://github.com/endingly/ptxsim/wiki/Parameters-and-Memory) for resource setup.
