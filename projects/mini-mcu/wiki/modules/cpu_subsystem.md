# CPU Subsystem

`cpu_subsystem` holds the pipeline of the core and its two L1 caches, and gives the rest of the system one AXI4 master port.

## Purpose

The synthesized block of the project, [top_esa_core](top_esa_core.md), is the pipeline without caches. This subsystem puts the caches next to it and connects the two. Both blocks are vendored: the pipeline from our own CVA6 repository, the caches from OpenHW CVA6 and HPDcache.

| Block                     | Origin                | Role                                                                      |
| ------------------------- | --------------------- | ------------------------------------------------------------------------- |
| `top_esa_core`            | our CVA6 repository   | The pipeline, from fetch to commit                                        |
| `cva6_hpdcache_subsystem` | OpenHW CVA6, HPDcache | Instruction cache, data cache, and the arbiter that merges them onto AXI4 |

## Parameters

None. The configuration comes from the package of the core, `top_esa_core_pkg`, through the defines `XLEN`, `DUAL_ISSUE`, `FPU` and `CVXIF`; see [knobs](../references/knobs.md).

## Interface

| Signal        | Dir | Width  | Description                                           |
| ------------- | --- | ------ | ----------------------------------------------------- |
| `clk_i`       | in  | 1      | Clock                                                 |
| `rst_ni`      | in  | 1      | Asynchronous reset, active low                        |
| `boot_addr_i` | in  | `VLEN` | Address of the first instruction after reset          |
| `irq_i`       | in  | 2      | External interrupt, from the PLIC; only bit 0 is used |
| `ipi_i`       | in  | 1      | Software interrupt, from the CLINT                    |
| `time_irq_i`  | in  | 1      | Timer interrupt, from the CLINT                       |
| `debug_req_i` | in  | 1      | Request to enter debug mode, from the debug module    |
| `axi_req_o`   | out | struct | AXI4 master port, request (`axi_mst_req_t`)           |
| `axi_resp_i`  | in  | struct | AXI4 master port, response (`axi_mst_resp_t`)         |

## Instantiation

```systemverilog
cpu_subsystem cpu_subsystem_i (
    .clk_i      (clk_i),
    .rst_ni     (sys_rst_n),
    .boot_addr_i(boot_addr),
    .irq_i      (irq),
    .ipi_i      (ipi),
    .time_irq_i (time_irq),
    .debug_req_i(debug_req),
    .axi_req_o  (cpu_req),
    .axi_resp_i (cpu_resp)
);
```

## Internal logic

The module is structural. The pipeline and the cache subsystem are connected by six request and response buses, called YPB buses in CVA6, and by a few control and status signals.

| Bus between pipeline and caches | Use                                          |
| ------------------------------- | -------------------------------------------- |
| `ypb_fetch`                     | Instruction fetch                            |
| `ypb_load`                      | Loads                                        |
| `ypb_store`                     | Stores                                       |
| `ypb_amo`                       | Atomic operations                            |
| `ypb_mmu_ptw`                   | Page-table walk; unused, the core has no MMU |
| `ypb_zcmt`                      | Table jumps of Zcmt; unused                  |

| Control or status               | Direction        | Meaning                                     |
| ------------------------------- | ---------------- | ------------------------------------------- |
| `icache_enable`, `icache_flush` | pipeline → cache | Enable and flush of the instruction cache   |
| `dcache_enable`, `dcache_flush` | pipeline → cache | Enable and flush of the data cache          |
| `dcache_flush_ack`              | cache → pipeline | The flush of the data cache has ended       |
| `icache_miss`, `dcache_miss`    | cache → pipeline | A miss, for the performance counters        |
| `dcache_wbuffer_empty`          | cache → pipeline | The write buffer of the data cache is empty |

What is tied off: the hart number is 0, the CV-X-IF coprocessor interface has no coprocessor, the RVFI probes of the pipeline are left open here (the testbench reads them through the hierarchy), and the registers of the hardware prefetcher of the data cache are not driven.

### The caches

Both caches are 16 KiB, 4 ways, with 64-byte lines. The data cache is write-through with a write buffer: a store updates the line if it is in the cache and always goes to the bus. Their memory arrays are behavioural.

What they put on the AXI4 port:

| Event in the core                                | On the bus                                             |
| ------------------------------------------------ | ------------------------------------------------------ |
| Miss on a fetch or a load                        | One read burst of 8 words: a whole line                |
| Store                                            | One single-word write                                  |
| Access outside the RAM (ROM, debug, peripherals) | One single-word read or write, not cached              |
| Atomic operation, `lr`, `sc`                     | One write marked atomic, or an access marked exclusive |

The bus is 64 bits wide for address and data also with the 32-bit core. The top bit of the AXI ID is 0 for the reads of the instruction cache and 1 for every access of the data cache; the [memory latency model](mem_latency_model.md) uses it to tell them apart.

A `fence` instruction empties the data cache: the core waits for the write buffer and invalidates every line. The [DMA](dma_subsystem.md) relies on it, because it writes the RAM behind the cache.

## Verification

Covered by every program run on [tb_top_mini_mcu](../testbenches/tb_top_mini_mcu.md); the ISA tests check the pipeline instruction by instruction against Spike, see [verification](../concepts/verification.md).

Source: [cpu_subsystem.sv](../../rtl/cpu_subsystem.sv)
