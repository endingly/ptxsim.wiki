# Supported PTX

This page records the executable PTX boundary at source revision [`5d21d12`](https://github.com/endingly/ptxsim/tree/5d21d12e0a6dcf4ff3c80ac39c60641f45f7785a), dated 2026-09-09. ptxsim is a functional simulator library, not a claim of full PTX ISA or GPU compatibility. Text first has to parse and resolve in the pinned frontend, then lower successfully, before the execution engine can run it. See [Running PTX](https://github.com/endingly/ptxsim/wiki/Running-PTX) for that path and [Execution Model](https://github.com/endingly/ptxsim/wiki/Execution-Model) for run behavior.

## Arithmetic and predicate instructions

| Instruction | Executable forms and limits |
| --- | --- |
| `add` | The pinned model covers nine forms and 23 type paths: `f32`, `f32x2`, `f64`, `f16`, `f16x2`, `bf16`, `bf16x2`, mixed `f32` results with `f16`/`bf16` input, scalar integer forms, and packed integer forms. Floating forms retain their declared rounding, FTZ, and saturation controls where applicable; integer and packed forms use their documented wrapping or saturation behavior. `add.cc` and `addc` are outside this scope. |
| `sub` | Eight forms and 17 type paths: `f32`, `f32x2`, `f64`, `f16`, `f16x2`, `bf16`, `bf16x2`, mixed `f32` results, scalar integer forms, and packed `u8x4`/`s8x4` forms. `sub.cc` and `subc` are outside this scope. |
| `mul` | Exactly `mul.rn.f32`, `mul.lo.u32`, `mul.hi.u32`, `mul.wide.u32`, and `mul.wide.s32`. The `f32` form takes register sources only, is round-to-nearest-even, and preserves subnormals; low/high forms select the requested half of an unsigned 32-bit product; wide forms produce 64-bit results. |
| `fma` | The pinned model covers 16 variants and 70 canonical type/control combinations: scalar `f32`/`f64`, `f32x2`, `f16`/`f16x2`, `bf16`/`bf16x2`, and mixed `f32` results from `f16` or `bf16` multiplicands. It is fused, with one final rounding, and retains the declared rounding, FTZ, saturation, and low-precision ReLU/OOB controls where applicable. |
| `setp` | Exactly five forms: `setp.lt.u32`, `setp.ge.s32`, `setp.lt.and.u32`, `setp.eq.u32` with a predicate-pair destination, and `setp.lt.and.s32` with a predicate-pair destination. Numeric inputs are register or immediate. Only the single-result unsigned AND form permits an inverted combine predicate. A bare pair writes `(t, !t)`; an AND pair writes `(t && c, !t && c)`. |
| `mov` | Scalar raw-bit copies for `b16/u16/s16`, `b32/u32/s32/f32`, and `b64/u64/s64/f64`; predicate copies; pack/unpack; and the topology sources listed below. |

The narrow `mul` contract is visible in the [semantic interface](https://github.com/endingly/ptxsim/blob/main/submod/inst_execute_engine/src/semantics/mul_semantics.hpp) and its [boundary tests](https://github.com/endingly/ptxsim/blob/main/submod/inst_execute_engine/test/test_mul_semantics.cpp); the five `setp` forms are exercised end to end in [the pipeline test](https://github.com/endingly/ptxsim/blob/main/submod/simulator/test/test_setp_pipeline.cpp).

### Add and Sub type/control boundary

Controls apply to the listed forms; this table is not permission to combine
every modifier with every type.

| Form | Add | Sub | Controls |
| --- | --- | --- | --- |
| Scalar float | `f32`, `f64` | `f32`, `f64` | Four rounding modes; `f32` also supports FTZ and saturation |
| Packed float | `f32x2` | `f32x2` | Four rounding modes and FTZ |
| Half | `f16`, `f16x2` | `f16`, `f16x2` | Round-nearest-even, FTZ, saturation |
| Bfloat | `bf16`, `bf16x2` | `bf16`, `bf16x2` | Round-nearest-even |
| Mixed float | `f32` result from an `f16`/`bf16` first input and an `f32` second input | Same type shapes | Four rounding modes and saturation |
| Wrapping scalar integers | `u16/u32/u64`, `s16/s32/s64` | `u16/u32/u64`, `s16/s32/s64` | Wrapping; optional saturation on `s32` for Sub |
| Saturating scalar integers | `s32`, `u32` | `s32` | Integer saturation |
| Packed 16-bit integers | `u16x2`, `s16x2` | Unavailable | Per-element wrapping or saturation |
| Packed 8-bit integers | `u8x4`, `s8x4` | `u8x4`, `s8x4` | Per-element wrapping or saturation |

Packed elements do not share carry or borrow. The
[ValueALU pipeline tests](https://github.com/endingly/ptxsim/blob/main/submod/simulator/test/test_value_alu_pipeline.cpp),
[Add semantic tests](https://github.com/endingly/ptxsim/blob/main/submod/inst_execute_engine/test/test_add_semantics.cpp),
and [Sub semantic tests](https://github.com/endingly/ptxsim/blob/main/submod/inst_execute_engine/test/test_sub_semantics.cpp)
provide examples and numerical boundary checks.

### FMA OOB note

For low-precision FMA OOB handling, ptxsim recognizes only a **positive** raw `0x7ff7` `f16`/`bf16` multiplicand and produces positive zero per affected lane. The accumulator does not trigger that rule, and negative `0xfff7` follows normal FMA processing. This is an explicit model choice based on available software and patent evidence; it needs hardware validation or an authoritative ISA clarification before it should be treated as a hardware guarantee. The [FMA execution adapter](https://github.com/endingly/ptxsim/blob/main/submod/inst_execute_engine/src/semantics/fma_semantics.hpp) and [pipeline contract tests](https://github.com/endingly/ptxsim/blob/main/submod/simulator/test/test_fma_pipeline.cpp) show the implemented behavior.

## Loads, stores, and control flow

Ordinary `ld` and `st` support scalar transfers of `b8/b16/b32/b64`, `u8/u16/u32/u64`, `s8/s16/s32/s64`, `f32`, and `f64`. Vector forms support `.v2` and `.v4` of these types; `.v8` requires a 32-bit element type. The complete transfer is at most 32 bytes, and a 32-byte transfer must use the generic or explicit global form. Executable resource resolution covers explicit `.global`, `.const`, `.local`, `.shared`, `.param`, and `.param::entry` forms, plus generic addresses resolving to their bound resources. Function-parameter accesses (`.param::func`) are unsupported. Loads can target wider registers; signed loads sign-extend and other loads zero-extend their transferred low bits. Vector transfers are little-endian byte transfers.

Transfer addresses must be naturally aligned to the complete scalar/vector byte
size. Stores preserve the low source bits for the memory width. Constant and
entry-parameter memory are read-only to ordinary instructions: the address-space
list above does not imply that `st` can target every listed space.
Vector destination sinks are accepted only for 32-byte loads; store sources
cannot be sinks. The
[memory preparation implementation](https://github.com/endingly/ptxsim/blob/main/submod/inst_execute_engine/src/memory_preparation.cpp)
enforces transfer shapes, widths, and span validation.

The only executable ordinary memory consistency choices are omitted and `.weak`, both without scope, MMIO, cache, eviction, or non-coherent controls. Acquire, release, relaxed, volatile, scoped, MMIO, cache-policy, eviction, and non-coherent forms are rejected; they are never silently treated as plain byte accesses. Current memory execution models byte movement, alignment, bounds, initialization, and resource bindings. The [memory family generator](https://github.com/endingly/ptxsim/blob/main/submod/inst_execute_engine/python/codegen/memory_family.py) and [the pipeline test](https://github.com/endingly/ptxsim/blob/main/submod/simulator/test/test_memory_pipeline.cpp) show the accepted transfer boundary.

Implemented topology sources for `mov` are `%tid.{x,y,z}`, `%ntid.{x,y,z}`, `%ctaid.{x,y,z}`, `%nctaid.{x,y,z}`, `%laneid`, `%warpid`, `%gridid`, and `%lanemask_{eq,le,lt,ge,gt}`. Vector topology moves are `mov.v4.u32` from `%tid`, `%ntid`, `%ctaid`, or `%nctaid`; they write x, y, z, then zero. The [MOV pipeline test](https://github.com/endingly/ptxsim/blob/main/submod/simulator/test/test_mov_pipeline.cpp) covers these values and their raw-width behavior.

MOV pack/unpack supports two or four components, including `b128` containers;
unpack can discard components with sinks when at least one destination is a real
register. Predicate-source negation is supported in bound IR, but the pinned
frontend currently rejects that MOV spelling in PTX text. Lane masks describe
32-bit positions, not the active-lane set; lane IDs above 31 fault. Physical SM
placement, timers, device capacities, and other unbacked special registers are
not fabricated from the launch topology.

Direct `bra` and `exit` are executable. CTA synchronization supports `bar.sync`/`bar.cta.sync`, `bar.arrive`/`bar.cta.arrive`, and reduction barriers `bar.red.popc.u32`, `bar.red.and.pred`, and `bar.red.or.pred`, including their CTA spellings and supported immediate/register barrier IDs and counts. `bar.warp.sync` is also supported. These are barriers, not a general implementation of `membar`, `mbarrier`, or asynchronous PTX synchronization. See [the barrier pipeline cases](https://github.com/endingly/ptxsim/blob/main/submod/simulator/test/test_barrier_pipeline.cpp).

## Reading a support result

Successful parsing alone does not establish support. A module can fail while resolving, lowering, binding resources, initializing registers or memory, or executing a lane. [Troubleshooting](https://github.com/endingly/ptxsim/wiki/Troubleshooting) maps those failures to the public error types. [Parameters and Memory](https://github.com/endingly/ptxsim/wiki/Parameters-and-Memory) explains how PTX addresses are backed by simulator-owned resources.
