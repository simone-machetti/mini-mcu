# DMA Subsystem

`dma_subsystem` is a DMA: it copies a block of memory from one address to another on its own AXI4 master port, without the core. It is optional and is in the design only with `DMA=1`.

## Purpose

The DMA is the iDMA of the PULP platform, release 0.6.5, vendored unmodified, in its simplest form: one-dimensional copies between two addresses of any alignment. This module wraps it with the register bridge, a queue and an interrupt.

| Block           | Module                     | Origin    | Role                                                                     |
| --------------- | -------------------------- | --------- | ------------------------------------------------------------------------ |
| Register bridge | `apb_to_reg`               | PULP      | APB to the register interface of the frontend                            |
| Frontend        | `idma_reg64_1d`            | PULP iDMA | Registers: source, destination, length, start, status                    |
| Queue           | `stream_fifo_optimal_wrap` | PULP      | Holds two copies that wait                                               |
| Backend         | `idma_backend_rw_axi`      | PULP iDMA | Splits a copy into AXI4 bursts and moves the data                        |
| Join            | `axi_rw_join`              | PULP axi  | Merges the read and write ports of the backend into one AXI4 master port |
| Copy numbering  | `idma_transfer_id_gen`     | PULP iDMA | Numbers the copies: the next to start, the last completed                |
| Interrupt       | a few lines in this module | ours      | Raises `irq_o` when a copy completes                                     |

## Parameters

None. The settings of the backend are constants of the module:

| Constant         | Value | Meaning                                                  |
| ---------------- | ----- | -------------------------------------------------------- |
| `QUEUE_DEPTH`    | 2     | Copies that can wait while one runs                      |
| `BUFFER_DEPTH`   | 3     | Words the backend holds between its read and write sides |
| `BURSTS_PENDING` | 3     | Bursts the backend opens ahead                           |
| `LENGTH_WIDTH`   | 32    | Width of the length of a copy, in bits                   |

## Interface

| Signal       | Dir | Width  | Description                                       |
| ------------ | --- | ------ | ------------------------------------------------- |
| `clk_i`      | in  | 1      | Clock                                             |
| `rst_ni`     | in  | 1      | Asynchronous reset, active low                    |
| `apb_req_i`  | in  | struct | APB port of the registers, request (`apb_req_t`)  |
| `apb_rsp_o`  | out | struct | APB port of the registers, response (`apb_rsp_t`) |
| `axi_req_o`  | out | struct | AXI4 master port, request (`axi_mst_req_t`)       |
| `axi_resp_i` | in  | struct | AXI4 master port, response (`axi_mst_resp_t`)     |
| `irq_o`      | out | 1      | Interrupt: a copy has completed                   |

## Instantiation

```systemverilog
if (DMA_EN) begin : gen_dma
    dma_subsystem dma_subsystem_i (
        .clk_i     (clk_i),
        .rst_ni    (sys_rst_n),
        .apb_req_i (dma_apb_req),
        .apb_rsp_o (dma_apb_rsp),
        .axi_req_o (mst_req[MASTER_DMA]),
        .axi_resp_i(mst_resp[MASTER_DMA]),
        .irq_o     (dma_irq)
    );
end
```

## Internal logic

```
APB → apb_to_reg → frontend → queue → backend → join → crossbar
```

### Registers

On the APB bus of the peripherals, at the `DMA` region of the [memory map](../concepts/memory_map.md). The ones the driver uses:

| Offset         | Register   | Use                                               |
| -------------- | ---------- | ------------------------------------------------- |
| `0x04`         | `status`   | Busy flag                                         |
| `0x44`         | `next_id`  | Reading it starts the copy and returns its number |
| `0x84`         | `done_id`  | Number of the last copy completed                 |
| `0xD0`, `0xD4` | `dst_addr` | Destination address, low and high half            |
| `0xD8`, `0xDC` | `src_addr` | Source address, low and high half                 |
| `0xE0`, `0xE4` | `length`   | Length in bytes, low and high half                |

A read of `next_id` has a side effect, so the configuration of the core lists the region among those never read speculatively.

### A copy

1. The program writes source, destination and length, then reads `next_id`.
2. The frontend hands the copy to the queue. A second copy can be started while the first runs.
3. The backend splits the copy into bursts that do not cross a 4 KiB page, reads the source and writes the destination. Its read and write sides run together: it has room for only 3 words, so the write must go on while the read burst is open.
4. When the last write is acknowledged, the copy is done: `done_id` takes its number.

A copy of length 0 completes without moving any data.

### Interrupt

iDMA has no interrupt output. This module adds one:

```systemverilog
always_ff @(posedge clk_i or negedge rst_ni) begin
    if (!rst_ni) begin
        irq_o <= 1'b0;
    end else if (retire) begin
        irq_o <= 1'b1;
    end else if (done_id_read) begin
        irq_o <= 1'b0;
    end
end
```

`retire` is the completion of a copy in the backend; `done_id_read` is a read of the `done_id` register, which the handler does anyway to learn which copy completed. The line goes to source `DMA_IRQ` of the PLIC. It rises at every completion, enabled or not, so the PLIC driver drops a stale interrupt when a source is enabled.

### Data cache

The DMA reads and writes the RAM behind the data cache of the core. The driver executes a `fence` before a copy, so what the program wrote has reached the RAM, and after it, so the program reads the new contents: a `fence` empties the data cache.

## Verification

`tests/dma`, on a system built with `DMA=1`: seven copies of several lengths and alignments (also of length 0 and across a page), two copies queued one behind the other, and a copy completed by the interrupt. Built without the DMA, the same program ends in a bus-error trap. See [verification](../concepts/verification.md).

Source: [dma_subsystem.sv](../../rtl/dma_subsystem.sv) — Driver: [dma.h](../../sw/drivers/dma.h)
