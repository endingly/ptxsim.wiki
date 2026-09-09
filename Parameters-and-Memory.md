# Parameters and Memory

ptxsim stores simulated data in `LaunchRuntime`-owned managers. Addresses and handles refer to that simulated state; they are never host pointers. This page applies to source revision [`5d21d12`](https://github.com/endingly/ptxsim/tree/5d21d12e0a6dcf4ff3c80ac39c60641f45f7785a), dated 2026-09-09.

## Entry parameters

Lowering obtains an entry function's parameter declarations from the resolved module. Use `pack_entry_arguments` when the host has one byte span per source-order parameter, check its `std::expected` result, and only then pass the returned vector to `Simulator`. The entry ABI covers scalar parameters and sized one-dimensional arrays.

Each input span must contain the complete parameter value or array in **PTX little-endian byte order**. The packer validates argument count and each exact byte size before copying, owns its resulting byte vector, and inserts zero-filled ABI alignment padding. It does not use host-object padding or alignment. A pointer parameter must contain a simulator address, not an address of host memory; the packer does not validate its pointee space or alignment, and no symbolic global/shared/local allocation happens automatically.

On the simulator's first `step()` or `run()`, it checks the packed size, creates and initializes the entry-parameter region when the ABI size is nonzero, binds that region to the runtime, and creates missing register frames. A failed initialization is retained and returned on later attempts; it is not retried with partly changed runtime state. The contract and error types are in [the simulator header](https://github.com/endingly/ptxsim/blob/main/submod/simulator/include/simulator.hpp), with packing and alignment cases in [the entry-argument tests](https://github.com/endingly/ptxsim/blob/main/submod/simulator/test/test_entry_arguments.cpp).

## Resource ownership and binding

`LaunchRuntime` owns its grid, register manager, address-space manager, tensor-memory manager, and asynchronous-memory engine. It binds typed manager-owned handles to the matching grid, CTA, or thread/function identity. Keep the `LaunchRuntime` alive for every `Simulator` and `InstExecuteEngine` that borrows it; keep the `arith::context` passed to those objects alive as well. `LaunchRuntime` and `InstExecuteEngine` are noncopyable and nonmovable.

The presence of tensor/async managers does not establish support for PTX tensor
or asynchronous instructions in the current simulator loop.

Create storage through `runtime.address_spaces()`, retain its typed handle, then bind it before PTX accesses it. For example, a global region must be created and bound with `bind_global`; a shared region is bound per CTA with `bind_shared`; a local frame is bound per thread and function with `bind_local_frame`. The public [runtime interface](https://github.com/endingly/ptxsim/blob/main/submod/runtime/include/runtime.hpp) defines the ownership and binding methods, and [the address-space manager interface](https://github.com/endingly/ptxsim/blob/main/submod/memory/include/address_space/address_space_manager.hpp) defines creation, views, allocation, and access.

Memory handles are opaque and typed, so a global handle cannot be passed where a shared handle is required. Views are manager-backed access objects: use `initialize` to seed bytes, `read`/`write` for normal access, and `snapshot` to inspect state. Reads require initialized bytes by default. Constant and entry-parameter spaces are initialized through the setup API but do not accept ordinary writes; shared, function-parameter, local, and global space have their own access rules. Stale, foreign, missing, misaligned, out-of-bounds, or uninitialized accesses report structured errors rather than accessing host memory. [Address-space tests](https://github.com/endingly/ptxsim/blob/main/submod/memory/test/test_address_space_manager.cpp) cover these contracts.

## Simulated addresses

An `Address` is a 64-bit byte offset inside one resolved region. A generic address is a separate 64-bit value with fixed windows: global starts at `0`, then constant, entry parameter, local, and shared each occupy a `2^60`-byte window. Generic resolution selects a bound simulated resource and then produces the region-relative offset. It cannot infer missing resources, validate stale handles, or convert a host pointer into a simulated address. See [the generic-address API](https://github.com/endingly/ptxsim/blob/main/submod/memory/include/address_space/generic_address.hpp) and [its resolution tests](https://github.com/endingly/ptxsim/blob/main/submod/memory/test/test_generic_address.cpp).

For `ld` and `st`, the engine serializes and reconstructs bytes in little-endian order. Signed loads sign-extend into a wider destination register; other loads zero-extend. Check [Supported PTX](https://github.com/endingly/ptxsim/wiki/Supported-PTX) for the accepted instruction forms and [Getting Started](https://github.com/endingly/ptxsim/wiki/Getting-Started) for a complete argument-packing and memory-output example.
