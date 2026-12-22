# Mini-MCU System

`top_mini_mcu` is the top level of the project: a small RISC-V microcontroller built around the pipeline of the OpenHW CVA6 core. It exists to run and debug bare-metal programs on that pipeline in simulation. Only the pipeline, [top_esa_core](../modules/top_esa_core.md), is meant for synthesis.

## Purpose

The system gives the core everything a program needs: memories, a bus, a timer, an interrupt controller, a serial port and a debug port. It is made of five subsystems around an AXI4 crossbar, plus two optional blocks:

| Block                                                      | Content                                                      | In the design      |
| ---------------------------------------------------------- | ------------------------------------------------------------ | ------------------ |
| [cpu_subsystem](../modules/cpu_subsystem.md)               | The pipeline and its instruction and data caches             | always             |
| [bus_subsystem](../modules/bus_subsystem.md)               | The AXI4 crossbar                                            | always             |
| [memory_subsystem](../modules/memory_subsystem.md)         | The boot ROM and the RAM, in two single-port banks           | always             |
| [peripheral_subsystem](../modules/peripheral_subsystem.md) | CLINT, PLIC and UART on an APB bus                           | always             |
| [debug_subsystem](../modules/debug_subsystem.md)           | The RISC-V debug module behind JTAG                          | always             |
| [dma_subsystem](../modules/dma_subsystem.md)               | A DMA that copies memory on its own bus port                 | with `DMA=1`       |
| [mem_latency_model](../modules/mem_latency_model.md)       | A latency model of the memory hierarchy behind the L1 caches | with `MEM_MODEL=1` |

The addresses of every block are in the [memory map](../concepts/memory_map.md). How the system starts is in [boot](../concepts/boot.md).

## Parameters

The module has no parameters. It is configured with defines, passed as `DEFINES="KEY=VAL ..."` to `make`; see [knobs](../references/knobs.md).

| Define      | Default | Effect on this module                                                        |
| ----------- | ------- | ---------------------------------------------------------------------------- |
| `DMA`       | `0`     | `1` builds the DMA subsystem and gives the crossbar a third master           |
| `MEM_MODEL` | `0`     | `1` puts the memory latency model between the CPU subsystem and the crossbar |

The other defines (`XLEN`, `DUAL_ISSUE`, `FPU`, `CVXIF`, `RVFI_ENABLE`, `MEM_MODE`) act inside the blocks.

## Interface

| Signal          | Dir | Width | Description                                                                     |
| --------------- | --- | ----- | ------------------------------------------------------------------------------- |
| `clk_i`         | in  | 1     | Clock                                                                           |
| `rst_ni`        | in  | 1     | Asynchronous reset, active low                                                  |
| `boot_select_i` | in  | 1     | Boot ROM entry: `0` jumps to the program in the RAM, `1` waits for the debugger |
| `rtc_i`         | in  | 1     | Real-time clock: the time counter of the CLINT advances on its rising edges     |
| `jtag_tck_i`    | in  | 1     | JTAG clock                                                                      |
| `jtag_tms_i`    | in  | 1     | JTAG mode select                                                                |
| `jtag_trst_ni`  | in  | 1     | JTAG reset, active low                                                          |
| `jtag_tdi_i`    | in  | 1     | JTAG data in                                                                    |
| `jtag_tdo_o`    | out | 1     | JTAG data out                                                                   |
| `uart_rx_i`     | in  | 1     | UART receive                                                                    |
| `uart_tx_o`     | out | 1     | UART transmit                                                                   |

## Instantiation

```systemverilog
top_mini_mcu dut (
    .clk_i        (clk_i),
    .rst_ni       (rst_ni),
    .boot_select_i(BOOT_SELECT),
    .rtc_i        (rtc_i),
    .jtag_tck_i   (jtag_tck_i),
    .jtag_tms_i   (jtag_tms_i),
    .jtag_trst_ni (rst_ni),
    .jtag_tdi_i   (jtag_tdi_i),
    .jtag_tdo_o   (jtag_tdo_o),
    .uart_rx_i    (1'b1),
    .uart_tx_o    (uart_tx)
);
```

## Internal logic

The module is structural: it instantiates the blocks and wires them. What it adds of its own is listed here.

### Bus connections

Every bus between two blocks is one request struct and one response struct of [top_mini_mcu_bus_pkg](../modules/top_mini_mcu_bus_pkg.md). The crossbar has these ports:

| Master | Port index     | Slave              | Port index         |
| ------ | -------------- | ------------------ | ------------------ |
| CPU    | `MASTER_CPU`   | Debug memory       | `SLAVE_DEBUG`      |
| Debug  | `MASTER_DEBUG` | Boot ROM           | `SLAVE_BOOT_ROM`   |
| DMA    | `MASTER_DMA`   | Peripherals (APB)  | `SLAVE_APB`        |
|        |                | RAM bank 0, bank 1 | `SLAVE_RAM`, `+ 1` |

The bus of the CPU subsystem goes to the crossbar directly, or through the memory latency model when it is in the design:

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
end else begin : gen_no_mem_model
    assign mst_req[MASTER_CPU] = cpu_req;
    assign cpu_resp            = mst_resp[MASTER_CPU];
end
```

The registers of the DMA are on the APB bus of the peripheral subsystem, which sends a fourth APB port out to the DMA subsystem. Without the DMA that port is answered with an error and the interrupt of the DMA is tied to 0.

### Boot address

`boot_select_i` chooses the address the core starts from, one of the two entries of the boot ROM:

```systemverilog
assign boot_addr = boot_select_i ? BOOT_ADDR_DEBUG[CVA6Cfg.VLEN-1:0]
                                 : BOOT_ADDR_RAM[CVA6Cfg.VLEN-1:0];
```

### Reset

The debug module can ask for a reset of the system (`ndmreset`). A reset synchronizer, `rstgen`, makes the system reset from the external reset and that request. Everything is reset by it except the debug subsystem, which takes the external reset only, so a debugger keeps its connection while it resets the rest.

### Interrupts

| Wire        | From         | To the core as              |
| ----------- | ------------ | --------------------------- |
| `irq[1:0]`  | PLIC         | External interrupt          |
| `ipi`       | CLINT        | Software interrupt          |
| `time_irq`  | CLINT        | Timer interrupt             |
| `debug_req` | Debug module | Request to enter debug mode |

`debug_req` is the only debug wire into the core; the rest of debugging goes over the bus, see [debug](../concepts/debug.md).

### Memory map check

The core has its own copy of the memory regions in its configuration (which addresses are cached, executable, or must not be read speculatively). The module compares that copy with [top_mini_mcu_pkg](../modules/top_mini_mcu_pkg.md) at elaboration and stops the build when they differ:

```systemverilog
if (!MEMORY_MAP_OK) begin : gen_bad_memory_map
    $fatal(1, "The memory regions of top_esa_core_pkg do not match top_mini_mcu_pkg");
end
```

## Verification

Verified with [tb_top_mini_mcu](../testbenches/tb_top_mini_mcu.md), which runs a program on the system. The programs and scripts are described in [verification](../concepts/verification.md).

Source: [top_mini_mcu.sv](../../rtl/top_mini_mcu.sv) — Diagram: [top_mini_mcu](../../doc/diagrams/top_mini_mcu.excalidraw)
