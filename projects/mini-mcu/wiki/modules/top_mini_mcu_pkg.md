# System Package

`top_mini_mcu_pkg` holds the memory map and the constants of the system. It is the only place the hardware and the software take them from.

## Purpose

Every address, size, port index and interrupt number of the system is a constant of this package. The crossbar and the APB splitter build their address rules from it, and the C code gets the same values through a generated header, so the two cannot drift apart.

## Parameters

The package reads three defines; see [knobs](../references/knobs.md).

| Define      | Default | Constant       | Meaning                                                          |
| ----------- | ------- | -------------- | ---------------------------------------------------------------- |
| `DMA`       | `0`     | `DMA_EN`       | `1` puts the DMA in the design                                   |
| `MEM_MODEL` | `0`     | `MEM_MODEL_EN` | `1` puts the memory latency model in the design                  |
| `MEM_MODE`  | `0`     | `MEM_MODE`     | Mode of the memory model: `0` flat, `1` cache, `2` warm, `3` spm |

## Contents

### Memory map

A base address and a size in bytes per region: `DEBUG`, `BOOT_ROM`, `CLINT`, `PLIC`, `UART`, `DMA`, `RAM`. The values are in the [memory map](../concepts/memory_map.md) page.

| Constant          | Value          | Meaning                                           |
| ----------------- | -------------- | ------------------------------------------------- |
| `RAM_NUM_BANKS`   | 2              | Banks of the RAM                                  |
| `RAM_BANK_SIZE`   | `RAM_SIZE / 2` | Bytes of a bank: 8 MiB                            |
| `BOOT_ADDR_RAM`   | `0x0001_0000`  | Entry of the boot ROM that jumps to the RAM       |
| `BOOT_ADDR_DEBUG` | `0x0001_0040`  | Entry of the boot ROM that waits for the debugger |

### Crossbar ports

| Constant                                     | Value                | Meaning                                           |
| -------------------------------------------- | -------------------- | ------------------------------------------------- |
| `NUM_MASTERS`                                | 2, or 3 with the DMA | Masters of the crossbar                           |
| `MASTER_CPU`, `MASTER_DEBUG`, `MASTER_DMA`   | 0, 1, 2              | Master port indexes                               |
| `NUM_SLAVES`                                 | 5                    | Slaves of the crossbar                            |
| `SLAVE_DEBUG`, `SLAVE_BOOT_ROM`, `SLAVE_APB` | 0, 1, 2              | Slave port indexes                                |
| `SLAVE_RAM`                                  | 3                    | Slave port of the first RAM bank; the second is 4 |

### Interrupts and identification

| Constant           | Value         | Meaning                                     |
| ------------------ | ------------- | ------------------------------------------- |
| `PLIC_NUM_SOURCES` | 30            | Interrupt sources of the PLIC               |
| `PLIC_NUM_TARGETS` | 2             | Targets of the PLIC; only the first is used |
| `PLIC_MAX_PRIO`    | 7             | Highest priority                            |
| `UART_IRQ`         | 1             | Source number of the UART                   |
| `DMA_IRQ`          | 2             | Source number of the DMA                    |
| `JTAG_IDCODE`      | `0x0000_0001` | Identification code of the JTAG port        |

### Memory model

`mem_mode_e` names the four modes, and a group of constants gives the sizes and latencies of L2, L3 and the DRAM; they are listed in [mem_latency_model](mem_latency_model.md).

## The generated C header

`scripts/pkg2h.py` turns the constants into `sw/system/top_mini_mcu_pkg.h`, one `#define` each. `make sw-pkg` runs it, and so does every software build. The header is committed: do not edit it by hand, and commit it when the package changes. Constants that depend on a define, such as `NUM_MASTERS`, are left out of the header.

## Agreement with the core

The core has its own copy of the memory regions in its configuration. [top_mini_mcu](../architectures/top_mini_mcu.md) compares the two at elaboration and stops the build when they differ.

Source: [top_mini_mcu_pkg.sv](../../rtl/top_mini_mcu_pkg.sv) — Header: [top_mini_mcu_pkg.h](../../sw/system/top_mini_mcu_pkg.h)
