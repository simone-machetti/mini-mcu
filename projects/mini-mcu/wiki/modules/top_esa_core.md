# Core Pipeline

`top_esa_core` is the pipeline of the OpenHW CVA6 core, from fetch to commit, without caches. It is the block under exploration and the only one of the system that is synthesized.

## Purpose

The core lives in its own repository and is vendored here unmodified, under `rtl/vendor/cva6/`. This page stops at its top level: what it is, how it is configured and what it connects to. Its internals are documented in the core repository.

CVA6 is a RISC-V core with a six-stage pipeline: instructions are issued in order, may complete out of order, and commit in order. Here it is configured as an embedded core that runs in machine mode only.

| Stage         | What it does                                                             |
| ------------- | ------------------------------------------------------------------------ |
| PC generation | Chooses the next fetch address; predicts branches and returns            |
| Fetch         | Reads instructions from the instruction cache into a queue               |
| Decode        | Expands compressed instructions and decodes them                         |
| Issue         | Reads the registers, forwards results, sends instructions to their units |
| Execute       | ALU, branch unit, multiplier, divider, load and store unit, optional FPU |
| Commit        | Retires in order, writes registers and memory, takes exceptions          |

## Parameters

The module takes its configuration from its package, `top_esa_core_pkg`, which reads these defines:

| Define       | Default | Meaning                                                 |
| ------------ | ------- | ------------------------------------------------------- |
| `XLEN`       | `32`    | Width of the core: `32` or `64`                         |
| `DUAL_ISSUE` | `0`     | `1` issues and commits up to two instructions per cycle |
| `FPU`        | `0`     | `1` adds the FPU: F at 32 bits, F and D at 64 bits      |
| `CVXIF`      | `0`     | `1` enables the CV-X-IF coprocessor interface           |

What the configuration fixes:

| Topic          | Setting                                                                                                         |
| -------------- | --------------------------------------------------------------------------------------------------------------- |
| Extensions     | A, C, B (Zba, Zbb, Zbc, Zbs), Zcb, Zicntr, Zifencei; F and D with the FPU                                       |
| Privilege      | Machine mode only: no supervisor or user mode, no MMU, no PMP                                                   |
| Traps          | Direct mode only; `mtval` is always zero; `misa` is read-only                                                   |
| Debug          | Supported, with the debug memory at address 0; no trigger module                                                |
| Caches         | 16 KiB instruction and data caches, 4 ways, 64-byte lines, data cache write-through                             |
| `fence`        | Flushes and invalidates the data cache                                                                          |
| Bus            | AXI4 with 64-bit address, 64-bit data and 5-bit ID                                                              |
| Memory regions | Must match [top_mini_mcu_pkg](top_mini_mcu_pkg.md); checked by [top_mini_mcu](../architectures/top_mini_mcu.md) |

## Interface

| Signal group                                            | Dir    | Description                                                          |
| ------------------------------------------------------- | ------ | -------------------------------------------------------------------- |
| `clk_i`, `rst_ni`                                       | in     | Clock and asynchronous active-low reset                              |
| `boot_addr_i`                                           | in     | Address of the first instruction after reset                         |
| `hart_id_i`                                             | in     | Hart number; 0 here                                                  |
| `irq_i[1:0]`                                            | in     | External interrupt, from the PLIC                                    |
| `ipi_i`                                                 | in     | Software interrupt, from the CLINT                                   |
| `time_irq_i`                                            | in     | Timer interrupt, from the CLINT                                      |
| `debug_req_i`                                           | in     | Request to enter debug mode                                          |
| `ypb_fetch_*`, `ypb_load_*`, `ypb_store_*`, `ypb_amo_*` | out/in | Request and response buses to the caches                             |
| `ypb_mmu_ptw_*`, `ypb_zcmt_*`                           | out/in | Buses of features that are off here                                  |
| `icache_*`, `dcache_*`                                  | out/in | Cache enable, flush, flush acknowledge, miss and write-buffer status |
| `rvfi_probes_o`                                         | out    | Probes for the instruction trace; see [trace](../concepts/trace.md)  |
| `cvxif_req_o`, `cvxif_resp_i`                           | out/in | CV-X-IF coprocessor interface                                        |

## Instantiation

Instantiated once, in [cpu_subsystem](cpu_subsystem.md), next to the cache subsystem.

## Internal logic

Not described here: see the core repository. Two points matter for the system around it:

- **The caches are outside.** The pipeline reaches memory only through the cache buses. Accesses outside the RAM go through the same caches without being stored in them.
- **One debug wire.** `debug_req_i` is the only signal from the debug module. Once halted, the core runs code from the debug memory over the normal bus; see [debug](../concepts/debug.md).

## Verification

The RISC-V ISA tests run on the whole system for eight configurations (32 and 64 bits, single and dual issue, with and without FPU), and the trace of each test is compared with the Spike reference simulator; see [verification](../concepts/verification.md).

Source: [top_esa_core.sv](../../rtl/vendor/cva6/rtl/top_esa_core.sv) — Configuration: [top_esa_core_pkg.sv](../../rtl/vendor/cva6/rtl/top_esa_core_pkg.sv)
