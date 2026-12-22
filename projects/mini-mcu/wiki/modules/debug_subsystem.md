# Debug Subsystem

`debug_subsystem` holds the RISC-V debug module and its JTAG front end, so a debugger can halt the core, inspect it and load a program.

## Purpose

The debug module is the `riscv-dbg` of the PULP platform, vendored unmodified. It follows the RISC-V External Debug Specification, version 0.13, with the execution-based scheme: the halted core itself runs small pieces of code that the module provides. How a debug session works is described in [debug](../concepts/debug.md); this page covers the hardware.

| Block          | Module        | Origin         | Role                                                              |
| -------------- | ------------- | -------------- | ----------------------------------------------------------------- |
| JTAG front end | `dmi_jtag`    | PULP riscv-dbg | JTAG TAP: turns the JTAG pins into requests for the debug module  |
| Debug module   | `dm_top`      | PULP riscv-dbg | Registers for the debugger, debug memory for the core, bus master |
| Slave bridge   | `axi2mem`     | CVA6           | AXI4 to the memory port of the debug memory                       |
| Master bridge  | `axi_adapter` | CVA6           | The memory port of the debug module to AXI4                       |

## Parameters

None. The JTAG identification code is `JTAG_IDCODE` of [top_mini_mcu_pkg](top_mini_mcu_pkg.md).

## Interface

| Signal         | Dir | Width  | Description                                        |
| -------------- | --- | ------ | -------------------------------------------------- |
| `clk_i`        | in  | 1      | Clock                                              |
| `rst_ni`       | in  | 1      | Asynchronous reset, active low: the external reset |
| `jtag_tck_i`   | in  | 1      | JTAG clock                                         |
| `jtag_tms_i`   | in  | 1      | JTAG mode select                                   |
| `jtag_trst_ni` | in  | 1      | JTAG reset, active low                             |
| `jtag_tdi_i`   | in  | 1      | JTAG data in                                       |
| `jtag_tdo_o`   | out | 1      | JTAG data out                                      |
| `debug_req_o`  | out | 1      | Request to the core to enter debug mode            |
| `ndmreset_o`   | out | 1      | Request to reset the system, except this subsystem |
| `mst_req_o`    | out | struct | AXI4 master port, request (`axi_mst_req_t`)        |
| `mst_resp_i`   | in  | struct | AXI4 master port, response (`axi_mst_resp_t`)      |
| `slv_req_i`    | in  | struct | AXI4 slave port, request (`axi_slv_req_t`)         |
| `slv_resp_o`   | out | struct | AXI4 slave port, response (`axi_slv_resp_t`)       |

## Instantiation

```systemverilog
debug_subsystem debug_subsystem_i (
    .clk_i       (clk_i),
    .rst_ni      (rst_ni),
    .jtag_tck_i  (jtag_tck_i),
    .jtag_tms_i  (jtag_tms_i),
    .jtag_trst_ni(jtag_trst_ni),
    .jtag_tdi_i  (jtag_tdi_i),
    .jtag_tdo_o  (jtag_tdo_o),
    .debug_req_o (debug_req),
    .ndmreset_o  (ndmreset),
    .mst_req_o   (mst_req[MASTER_DEBUG]),
    .mst_resp_i  (mst_resp[MASTER_DEBUG]),
    .slv_req_i   (slv_req[SLAVE_DEBUG]),
    .slv_resp_o  (slv_resp[SLAVE_DEBUG])
);
```

## Internal logic

```
JTAG pins → dmi_jtag → dm_top → debug_req, ndmreset
crossbar  → axi2mem  → dm_top (debug memory)
dm_top    → axi_adapter → crossbar (system bus access)
```

### The two bus ports

| Port   | Who uses it  | For what                                                              |
| ------ | ------------ | --------------------------------------------------------------------- |
| Slave  | The core     | The debug memory at address 0: the code the core runs while halted    |
| Master | The debugger | Reads and writes of the system memory that do not go through the core |

The master port issues single 64-bit accesses. OpenOCD prefers 32-bit accesses on this path, so in practice it reads and writes memory through the core instead; see [debug](../concepts/debug.md).

### The two outputs to the system

- **`debug_req_o`** is the only debug wire into the core. It makes the core enter debug mode at the next instruction.
- **`ndmreset_o`** asks for a reset of the system. [top_mini_mcu](../architectures/top_mini_mcu.md) combines it with the external reset for every other block. This subsystem is reset by the external reset only, so the debugger keeps its connection.

### Configuration of the debug module

One hart, a bus width equal to the AXI data width, and the hart information of CVA6 (two scratch registers, 12-bit data address). The module is built with its default setting for a debug memory that is not at address 0: its code then finds its own base address, so it works unchanged at address 0.

## Verification

`scripts/debug_test.sh` runs OpenOCD and GDB against the simulation: halt, load a program over JTAG, breakpoints, single step, resume. See [verification](../concepts/verification.md).

Source: [debug_subsystem.sv](../../rtl/debug_subsystem.sv)
