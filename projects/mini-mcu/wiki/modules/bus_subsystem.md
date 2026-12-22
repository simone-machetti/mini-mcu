# Bus Subsystem

`bus_subsystem` is the AXI4 crossbar of the system: it connects every master to every slave and routes each access by its address.

## Purpose

The masters are the CPU, the debug module and, when it is in the design, the DMA. The slaves are the debug memory, the boot ROM, the peripherals (behind one port) and one port per RAM bank. The crossbar is the `axi_xbar` of the PULP `axi` library, vendored unmodified; this module configures it and builds its address rules from the [memory map](../concepts/memory_map.md).

## Parameters

None. The number of masters, slaves and rules follows [top_mini_mcu_pkg](top_mini_mcu_pkg.md).

## Interface

| Signal       | Dir | Width                 | Description                                 |
| ------------ | --- | --------------------- | ------------------------------------------- |
| `clk_i`      | in  | 1                     | Clock                                       |
| `rst_ni`     | in  | 1                     | Asynchronous reset, active low              |
| `mst_req_i`  | in  | `NUM_MASTERS` structs | Requests of the masters (`axi_mst_req_t`)   |
| `mst_resp_o` | out | `NUM_MASTERS` structs | Responses to the masters (`axi_mst_resp_t`) |
| `slv_req_o`  | out | `NUM_SLAVES` structs  | Requests to the slaves (`axi_slv_req_t`)    |
| `slv_resp_i` | in  | `NUM_SLAVES` structs  | Responses of the slaves (`axi_slv_resp_t`)  |

The slave side has a wider ID than the master side: the crossbar adds the bits that tell the masters apart.

## Instantiation

```systemverilog
bus_subsystem bus_subsystem_i (
    .clk_i     (clk_i),
    .rst_ni    (sys_rst_n),
    .mst_req_i (mst_req),
    .mst_resp_o(mst_resp),
    .slv_req_o (slv_req),
    .slv_resp_i(slv_resp)
);
```

## Internal logic

### Address rules

One rule per region of the memory map. The three peripherals, and the registers of the DMA, share the APB slave port; each RAM bank has its own port.

| Rule          | Slave port                     |
| ------------- | ------------------------------ |
| Debug memory  | `SLAVE_DEBUG`                  |
| Boot ROM      | `SLAVE_BOOT_ROM`               |
| CLINT         | `SLAVE_APB`                    |
| PLIC          | `SLAVE_APB`                    |
| UART          | `SLAVE_APB`                    |
| RAM bank `i`  | `SLAVE_RAM + i`                |
| DMA registers | `SLAVE_APB`, only with the DMA |

An access to an address without a rule is answered with a bus error by the error slave inside the crossbar. The rule of the DMA is left out when the DMA is not in the design, so its region gives a bus error too.

### Configuration

| Setting       | Value        | Meaning                                                               |
| ------------- | ------------ | --------------------------------------------------------------------- |
| `LatencyMode` | `NO_LATENCY` | No register on the five channels: a request crosses in the same cycle |
| `MaxMstTrans` | 8            | Accesses a master may have open at a time, per ID and direction       |
| `MaxSlvTrans` | 1            | The same limit towards a slave                                        |
| `ATOPs`       | 1            | Atomic operations are supported                                       |
| `UniqueIds`   | 0            | A master may use the same ID for several accesses                     |

### Open accesses

The crossbar counts, for each master and ID, the reads and the writes that are open. It holds a write address back while the read counter of that master is full, since an atomic operation is a write that also returns read data. With `MaxMstTrans` at 8 the counter has 3 bits and is full at 7 open reads.

## Verification

Every program crosses the crossbar. The DMA test exercises a master that reads and writes at the same time; a test built without the DMA checks that its region gives a bus error. See [verification](../concepts/verification.md).

Source: [bus_subsystem.sv](../../rtl/bus_subsystem.sv)
