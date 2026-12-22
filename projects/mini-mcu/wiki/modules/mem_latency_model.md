# Memory Latency Model

`mem_latency_model` models the memory hierarchy behind the L1 caches of the core, a second-level memory (L2), a third-level memory (L3) and a main memory (DRAM), as latency only. It is optional and is in the design only with `MEM_MODEL=1`. It is for simulation only.

## Purpose

The L1 caches of the [CPU subsystem](cpu_subsystem.md) are real. What is behind them in a larger system is not built here: this block stands in for it. It sits on the AXI4 bus between the CPU subsystem and the crossbar and holds no data. Every access still reads and writes the RAM, and the model only decides after how many clock cycles the answer goes back to the core.

## Parameters

The mode is a define, fixed when the simulator is built:

| `MEM_MODE`    | Mode  | L2 and L3                                                                                                           |
| ------------- | ----- | ------------------------------------------------------------------------------------------------------------------- |
| `0` (default) | flat  | None: the bus is passed through unchanged and the accesses are only counted                                         |
| `1`           | cache | Caches shared by instructions and data: an access waits for the levels searched, up to the first that has its line  |
| `2`           | warm  | As cache, but the first access to a line takes the latency of L2: without the cost of the empty caches at the start |
| `3`           | spm   | Scratchpads that always have what is asked: a data access takes the latency of L2, an instruction fetch that of L3  |

The sizes and latencies are constants of [top_mini_mcu_pkg](top_mini_mcu_pkg.md):

| Constant                 | Value      | Meaning                                                      |
| ------------------------ | ---------- | ------------------------------------------------------------ |
| `L2_SIZE`, `L2_WAYS`     | 512 KiB, 8 | Size and ways of L2                                          |
| `L3_SIZE`, `L3_WAYS`     | 1 MiB, 16  | Size and ways of L3                                          |
| `MEM_LINE_SIZE`          | 64         | Bytes of a line, as in the L1 caches                         |
| `L2_LATENCY`             | 10         | Clock cycles of L2                                           |
| `L3_LATENCY`             | 35         | Clock cycles of L3                                           |
| `DRAM_LATENCY`           | 100        | Clock cycles of the DRAM                                     |
| `MEM_LATENCY_CUMULATIVE` | 1          | An access to a cache also pays the levels searched before it |

With `MEM_LATENCY_CUMULATIVE`, an access answered by L3 waits 45 cycles and one answered by the DRAM 145, because caches are searched in order. Scratchpads are addressed, not searched, so they pay their own latency only.

## Interface

| Signal       | Dir | Width  | Description                                           |
| ------------ | --- | ------ | ----------------------------------------------------- |
| `clk_i`      | in  | 1      | Clock                                                 |
| `rst_ni`     | in  | 1      | Asynchronous reset, active low                        |
| `cpu_req_i`  | in  | struct | Bus of the CPU subsystem, request (`axi_mst_req_t`)   |
| `cpu_resp_o` | out | struct | Bus of the CPU subsystem, response (`axi_mst_resp_t`) |
| `bus_req_o`  | out | struct | Bus to the crossbar, request (`axi_mst_req_t`)        |
| `bus_resp_i` | in  | struct | Bus to the crossbar, response (`axi_mst_resp_t`)      |

## Instantiation

```systemverilog
if (MEM_MODEL_EN) begin : gen_mem_model
    mem_latency_model mem_latency_model_i (
        .clk_i     (clk_i),
        .rst_ni    (sys_rst_n),
        .cpu_req_i (cpu_req),
        .cpu_resp_o(cpu_resp),
        .bus_req_o (mst_req[MASTER_CPU]),
        .bus_resp_i(mst_resp[MASTER_CPU])
    );
end
```

## Internal logic

### What is delayed

Requests go to the bus at once, so the RAM is always up to date. The answers of the bus wait in the model until they are due:

- **A read:** its first beat is valid at the port of the core `latency` cycles after the cycle of its address handshake. The other beats of the burst follow as the bus gives them.
- **A write:** its response is valid `latency` cycles after its address handshake.
- **An atomic operation,** which is a write that also returns data, waits on both.

Only accesses to the RAM have a latency. Those to the boot ROM, the debug memory and the peripherals keep their timing. With flat, the bus is a plain wire.

### Which level answers

The level is found with the address of the first beat, when the address is accepted:

| Mode        | Level                                             |
| ----------- | ------------------------------------------------- |
| cache, warm | The first of L2, L3, DRAM that holds the line     |
| spm         | L2 for a data access, L3 for an instruction fetch |
| flat        | Counted as RAM                                    |

An access is an instruction fetch when the top bit of its AXI ID is 0; the cache subsystem of the core sets that bit.

### The cache model

L2 and L3 keep only line numbers, per set, with the order of their last use. A line that is not in a level is put there, in place of the line of its set that was unused for longest. Neither level is told what the other drops. With warm, a line asked for the first time since the reset is charged the latency of L2.

### Waiting answers

The moment an answer is due is kept per AXI ID. The caches of the core must not have two reads, or two writes, with the same ID under way: the simulation stops with an error if they do.

- **Read data** waits in two queues of 32 beats, one for instruction fetches and one for data reads, and leaves a queue in the order the bus gave it. A burst that has started at the port of the core is not interrupted by the other queue. When both have data that is due, the data read goes first.
- **Write responses** go back as soon as each is due, the one with the lowest ID first.

Whether a beat is the first of its read is tracked per ID, not per queue: the crossbar can interleave the data of two bursts that come from two slaves.

### Statistics

`stat_q` counts the accesses to the RAM by kind and by level, and `first_q` those that were the first to their line. [tb_top_mini_mcu](../testbenches/tb_top_mini_mcu.md) prints them at the end of a run, as a table with one row per kind:

| Mode        | Columns                 |
| ----------- | ----------------------- |
| flat        | RAM                     |
| cache, warm | L2, L3, DRAM, first use |
| spm         | L2, L3                  |

The kinds are instruction reads, data reads and data writes. With cache the first accesses are part of the DRAM count, with warm of the L2 count.

### What the model covers

- **Only the bus of the CPU subsystem.** The DMA and the debug module have their own bus ports: the model neither delays nor counts them.
- **Reads and writes.** The L1 data cache writes every store through to the bus, so stores are delayed too.

## Verification

Each mode runs hello world, the peripheral tests and the DMA test; the cache mode also runs the ISA suite with the comparison against Spike. See [verification](../concepts/verification.md).

Source: [mem_latency_model.sv](../../rtl/mem_latency_model.sv)
