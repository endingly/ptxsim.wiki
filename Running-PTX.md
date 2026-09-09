# Running PTX

Use [Getting Started](https://github.com/endingly/ptxsim/wiki/Getting-Started)
for a complete program. This page explains the execution contract behind it.

## Program preparation

```text
PTX text
  → PtxSyntaxParser::parseModule()
  → resolved_ir::resolveModule()
  → exec_ir_lowering::lower()
  → ExecutableProgram
  → Simulator(program, runtime, entry_function, arithmetic, packed_arguments)
```

Check the result at every stage. Syntax acceptance, semantic resolution, binding
to executable identities, and instruction execution are distinct checks. An
instruction may be representable in the IR but unavailable in the engine.

`Simulator` takes an already-lowered program, not a PTX string or a file path.
The application owns source loading and entry selection. `FunctionId{0}` is
sufficient for the tutorial's one-function module; general clients must identify
the intended function and inspect its layout. The current runner uses that one
entry function for all threads; device call/return is not implemented.

The executable program owns its lowered values and bindings. It does not require
the parser, source text, AST, or resolved module to stay alive during execution.
Its canonical textual representation is a diagnostic view of executable
identities, not a reconstruction of the input PTX.

## Launch setup and ownership

Create a `runtime::LaunchRuntime` with a grid identity and launch dimensions.
`cta_dim` gives the number of CTAs along each grid axis; `thread_dim` gives the
threads along each CTA axis. Allocate, bind, and initialize the memory resources
needed by your kernel before issuing instructions.

Pack source-ordered entry arguments with `simulator::pack_entry_arguments` before
moving the program into the simulator. Pointer values must refer to simulated
memory. See [Parameters and Memory](https://github.com/endingly/ptxsim/wiki/Parameters-and-Memory)
for ABI and address-space details.

| Object | Lifetime contract |
| --- | --- |
| Executable program | Owned by `Simulator`; immutable during its run |
| Packed entry bytes | Owned by `Simulator`, copied into entry-parameter memory during initialization |
| Launch runtime | Borrowed by `Simulator`; must outlive it |
| Arithmetic context | Borrowed by `Simulator`; must outlive it |
| Runtime resources used by pending collectives | Must remain valid until their deferred effects complete |

Initialization occurs on the first `step()` or `run()`. The simulator provisions
missing entry-register frames and binds packed entry-parameter storage. It does
not allocate arbitrary symbolic global/shared/local PTX declarations for you.
An initialization error is cached; construct a correctly configured new simulator
rather than relying on a retry of the failed instance.

## Stepping and bounded execution

`step()` attempts at most one deterministic same-PC issue group. Its report
contains the selected warp and lane group when an issue took place. A final
instruction can both issue and produce a terminal report.

`run(maximum_issued_groups)` repeats that process up to the supplied budget. The
`issued_groups` counter covers only the current call and includes an issued group
that faults. The budget counts groups, not individual lanes, PTX source lines,
or hardware cycles. A further call can continue a still-runnable simulator after
budget exhaustion; it does not restart the program or clear memory.

`step()` returns `StepTermination::issued`, `completed`, `trapped`, or `deadlocked`.
`run()` returns the following terminal or bounded outcomes:

| `RunTermination` | Meaning | What to inspect |
| --- | --- | --- |
| `completed` | All threads have exited | Output registers/memory |
| `trapped` | The launch contains a trapped thread | `faults` and `faulting_warp` when this run observed the faulting issue |
| `deadlocked` | Live threads remain, with no ready group to issue | Waiting state and collective participation |
| `step_limit_exhausted` | The call consumed its budget while work remains | Loop progress, divergence, and whether more budget is intended |

Do not treat a value-containing `std::expected` as proof of kernel completion:
`trapped`, `deadlocked`, and `step_limit_exhausted` are valid run reports too.

## Errors and lane faults

Both entry points return `std::expected<Report, RunError>`. A failed expected
reports a setup, program, resource-binding, or engine-level error. Inspect
`RunError::code` and its associated optional diagnostic. Categories include
entry-parameter size mismatch, program lookup, register allocation, address-space
setup, runtime binding, and instruction execution errors.

Lane-local faults instead appear in a trap report. Ordinary operand reads occur
after predicate gating, so a disabled lane does not need unused register or
memory resources. However, predication does not make unsupported frontend
bindings acceptable to lowering, or make malformed IR valid.

The engine prepares issued lanes before committing their effects. Do not infer
a whole-kernel rollback or cross-lane transaction: other lanes can have committed
effects when a run stops. Inspect output only according to your application's
termination and error-handling policy.

## Source references

- [Simulator API and reports](https://github.com/endingly/ptxsim/blob/main/submod/simulator/include/simulator.hpp)
- [Runner implementation](https://github.com/endingly/ptxsim/blob/main/submod/simulator/src/simulator.cpp)
- [Executable program API](https://github.com/endingly/ptxsim/blob/main/submod/exec_ir/include/exec_ir.hpp)
- [Lowering API](https://github.com/endingly/ptxsim/blob/main/submod/exec_ir_lowering/include/exec_ir_lowering.hpp)
- [Runner tests](https://github.com/endingly/ptxsim/blob/main/submod/simulator/test/test_simulator.cpp)
