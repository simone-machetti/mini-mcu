# Memory Map

The addresses of the system. They are constants of [top_mini_mcu_pkg](../modules/top_mini_mcu_pkg.md), the only place the hardware and the software take them from.

## Regions

| Region     | Base          | Size    | Content                                           | Reached through                                            |
| ---------- | ------------- | ------- | ------------------------------------------------- | ---------------------------------------------------------- |
| `DEBUG`    | `0x0000_0000` | 4 KiB   | Debug memory of the debug module                  | [debug_subsystem](../modules/debug_subsystem.md)           |
| `BOOT_ROM` | `0x0001_0000` | 4 KiB   | Boot ROM, where the core starts after reset       | [memory_subsystem](../modules/memory_subsystem.md)         |
| `CLINT`    | `0x0200_0000` | 768 KiB | Timer and software interrupt                      | [peripheral_subsystem](../modules/peripheral_subsystem.md) |
| `PLIC`     | `0x0C00_0000` | 64 MiB  | External interrupt controller                     | [peripheral_subsystem](../modules/peripheral_subsystem.md) |
| `UART`     | `0x1000_0000` | 4 KiB   | Serial port                                       | [peripheral_subsystem](../modules/peripheral_subsystem.md) |
| `DMA`      | `0x1000_1000` | 4 KiB   | Registers of the DMA; a bus error without the DMA | [dma_subsystem](../modules/dma_subsystem.md)               |
| `RAM`      | `0x8000_0000` | 16 MiB  | Program and data, in two banks                    | [memory_subsystem](../modules/memory_subsystem.md)         |

An access to an address outside these regions is answered with a bus error by the crossbar.

## The RAM banks

| Bank | Base          | Size  | Holds                                                   |
| ---- | ------------- | ----- | ------------------------------------------------------- |
| 0    | `0x8000_0000` | 8 MiB | The code of a program                                   |
| 1    | `0x8080_0000` | 8 MiB | Constants, data, heap and, from the top down, the stack |

The split is a choice of the linker script, not of the hardware: both banks are plain RAM, and the core can execute from either and read data from either. The last 16 bytes of the RAM, at `0x80FF_FFF0`, are `tohost`, the word a program writes to end a simulation.

## Fixed addresses

| Address       | What                                                |
| ------------- | --------------------------------------------------- |
| `0x0001_0000` | Boot ROM entry that jumps to the program in the RAM |
| `0x0001_0040` | Boot ROM entry that waits for the debugger          |
| `0x0000_0800` | Where the core goes when it enters debug mode       |
| `0x0000_0808` | Where the core goes on an exception in debug mode   |
| `0x8000_0000` | `_start`, the first instruction of a program        |

## How the core sees the regions

The configuration of the core has its own copy of the map, with a property per region:

| Property                 | Regions                        |
| ------------------------ | ------------------------------ |
| Cached                   | `RAM`                          |
| Executable               | `DEBUG`, `BOOT_ROM`, `RAM`     |
| Never read speculatively | `CLINT`, `PLIC`, `UART`, `DMA` |

The peripherals are in the last group because a read of some of their registers has a side effect. [top_mini_mcu](../architectures/top_mini_mcu.md) checks at elaboration that the copy of the core matches the package.

## In software

The C code and the linker script take the same constants from `sw/system/top_mini_mcu_pkg.h`, generated from the package; see [software](software.md).
