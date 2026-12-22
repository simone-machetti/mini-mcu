# Mini-MCU Wiki

Design documentation for the **mini-mcu** project. Each page summarizes and cross-references the project's own `rtl/`, `tb/`, `sw/` and `scripts/` sources and links back to them. Vendored components are described at their top level only, in the page of the block that uses them.

> Organized as: **architectures/** — the top-level assembly; **modules/** — the blocks it is made of; **testbenches/** — the testbench; **concepts/** — how the system works across blocks; **references/** — tables to look things up in.

## Architectures

* [Mini-MCU System](architectures/top_mini_mcu.md) — `top_mini_mcu`: five subsystems around an AXI4 crossbar, plus the optional DMA and memory model; boot select, system reset, interrupts, and the check of the memory map against the core.

## Modules

* [CPU Subsystem](modules/cpu_subsystem.md) — `cpu_subsystem`: the pipeline and its two 16 KiB L1 caches, on one AXI4 master port.
* [Core Pipeline](modules/top_esa_core.md) — `top_esa_core`: the CVA6 pipeline at its top level, the only synthesized block: configuration, defines and interface.
* [Bus Subsystem](modules/bus_subsystem.md) — `bus_subsystem`: the AXI4 crossbar, its address rules and its configuration.
* [Memory Subsystem](modules/memory_subsystem.md) — `memory_subsystem`: the boot ROM and two single-port RAM banks, each behind an atomics adapter, a read bridge, a write bridge and an arbiter.
* [Peripheral Subsystem](modules/peripheral_subsystem.md) — `peripheral_subsystem`: CLINT, PLIC and UART on a 32-bit APB bus behind one AXI4 port.
* [Debug Subsystem](modules/debug_subsystem.md) — `debug_subsystem`: the RISC-V debug module behind JTAG, with a slave port for the debug memory and a master port for the debugger.
* [DMA Subsystem](modules/dma_subsystem.md) — `dma_subsystem`: the optional DMA (iDMA), its registers, queue and interrupt; only with `DMA=1`.
* [Memory Latency Model](modules/mem_latency_model.md) — `mem_latency_model`: the optional latency model of L2, L3 and DRAM behind the L1 caches, in four modes; only with `MEM_MODEL=1`.
* [Boot ROM](modules/boot_rom.md) — `boot_rom`: a read-only array of 64-bit words with a one-cycle read.
* [System Package](modules/top_mini_mcu_pkg.md) — `top_mini_mcu_pkg`: the memory map, the port indexes, the interrupt numbers and the knobs of the optional blocks; source of the generated C header.
* [Bus Types Package](modules/top_mini_mcu_bus_pkg.md) — `top_mini_mcu_bus_pkg`: the AXI4 and APB structs that cross the subsystem boundaries.

## Testbenches

* [Mini-MCU Testbench](testbenches/tb_top_mini_mcu.md) — `tb_top_mini_mcu`: runs a program on the system: loads the memories from the ELF, receives the UART, ends on the exit code; the C++ top bridges JTAG to a debugger.

## Concepts

* [Memory Map](concepts/memory_map.md) — the regions, the two RAM banks, the fixed addresses, and how the core sees each region.
* [Boot](concepts/boot.md) — boot select, the boot ROM code, the normal boot and the boot under a debugger.
* [Software](concepts/software.md) — how a program is built and laid out in memory, the startup code, traps and interrupts, the C library hooks and the drivers.
* [Debug](concepts/debug.md) — how a debugger controls the core through one wire and the debug memory, and a session in simulation.
* [Instruction Trace](concepts/trace.md) — the trace of executed instructions and its comparison with Spike.
* [Verification](concepts/verification.md) — the ISA tests, the programs of ours, the debug sessions, lint, and what each build must satisfy.

## References

* [Knobs](references/knobs.md) — the defines, the testbench parameters, the software variables and the run arguments.
* [Vendored Components](references/vendor.md) — every vendored repository with its release, what is used of it, and the patches.
* [Project Scripts](references/scripts.md) — the scripts of the project and how to call them.
