# Software

How a bare-metal program is built for the system, where it is placed in memory, and what runs before and around its `main`.

## Folders

| Folder                | Content                                                                                               |
| --------------------- | ----------------------------------------------------------------------------------------------------- |
| `sw/system/`          | Startup code, trap entry and handler tables, C library hooks, linker script, header of the memory map |
| `sw/drivers/`         | One driver per peripheral: `uart`, `clint`, `plic`, `dma`                                             |
| `sw/boot_rom/`        | The boot ROM code and its linker script                                                               |
| `sw/tests/<program>/` | One folder per program of ours: `hello_world`, `clint`, `plic`, `uart`, `dma`                         |
| `sw/vendor/`          | Vendored software: the RISC-V ISA tests and their environment                                         |

A program is plain C with a `main`: `printf` goes to the UART and the value `main` returns is the exit code of the run. To add one, put its sources in a new folder under `sw/tests/` and select it with `SW_DIR=tests/<program>`.

## Build

The flow compiles together the files of `sw/system`, the files of `sw/drivers` and the program, with `riscv-none-elf-gcc`:

| Option                                     | Why                                                                                 |
| ------------------------------------------ | ----------------------------------------------------------------------------------- |
| `-march`, `-mabi`                          | Must match the core: see the table below                                            |
| `-mcmodel=medany`                          | The program is at `0x8000_0000`; addresses are made relative to the program counter |
| `-nostartfiles`                            | Our startup code replaces the one of the C library                                  |
| `--specs=nano.specs`                       | The small C library, newlib-nano                                                    |
| `-ffunction-sections`, `-Wl,--gc-sections` | What a program does not use is dropped, so the drivers cost nothing when unused     |

| `XLEN` | `FPU` | `MARCH`                    | `MABI`   |
| ------ | ----- | -------------------------- | -------- |
| `32`   | `0`   | `rv32imac_zicsr` (default) | `ilp32`  |
| `32`   | `1`   | `rv32imafc_zicsr`          | `ilp32f` |
| `64`   | `0`   | `rv64imac_zicsr`           | `lp64`   |
| `64`   | `1`   | `rv64imafdc_zicsr`         | `lp64d`  |

The outputs are `<program>.elf`, which the testbench, GDB and Spike all read, and `<program>.dump`, its disassembly. The boot ROM is built with every program, as `boot_rom.elf`.

## Memory layout

The linker script, `sw/system/link.ld`, has two regions, one per RAM bank; see the [memory map](memory_map.md).

| Region | Bank | Sections                                                                 |
| ------ | ---- | ------------------------------------------------------------------------ |
| `code` | 0    | `.text`, with the startup code first so the program starts with `_start` |
| `data` | 1    | `.rodata`, `.data`, `.bss`, then the heap, which grows up                |

`tohost` is the last 16 bytes of the second bank, and the stack starts just below it and grows down. Each part of the program is loaded at its final address, so nothing is copied at startup.

The script is run through the C preprocessor first, so it takes `RAM_BASE` and `RAM_BANK_SIZE` from `top_mini_mcu_pkg.h`. That header is generated from [top_mini_mcu_pkg](../modules/top_mini_mcu_pkg.md).

## Startup

`_start`, in `sw/system/crt0.S`, does in order:

1. Sets the global pointer and the stack pointer.
2. Sets the trap address, `mtvec`, to `trap_entry`.
3. Clears `.bss`.
4. With an FPU, enables it and clears its status.
5. Initializes the UART.
6. Calls `main`, then `exit` with the value `main` returned.

## Traps and interrupts

The core has one trap address. `trap_entry` tells the two kinds of trap apart by the sign of `mcause`:

| Kind      | What `trap_entry` does                                                                                  |
| --------- | ------------------------------------------------------------------------------------------------------- |
| Interrupt | Saves the caller-saved registers on the stack, calls `irq_dispatch`, restores them, returns with `mret` |
| Exception | Calls `trap_handler`, which by default prints the cause and ends the program with exit code 1           |

The handlers are in two tables, both in software:

| Level                 | Call                                     | Selects by                              |
| --------------------- | ---------------------------------------- | --------------------------------------- |
| Interrupt of the core | `irq_register(cause, handler)`           | Cause: 3 software, 7 timer, 11 external |
| Source of the PLIC    | `plic_enable(source, priority, handler)` | Source: `UART_IRQ`, `DMA_IRQ`           |

`irq_enable` and `irq_disable` switch all interrupts on and off. A handler runs with interrupts off and must remove the reason of its interrupt in the peripheral before it returns. The floating-point registers are not saved, so a handler must not use them.

## C library hooks

`sw/system/syscalls.c` gives the C library what it needs:

| Hook     | Does                                                                              |
| -------- | --------------------------------------------------------------------------------- |
| `_write` | Sends every character to the UART                                                 |
| `_sbrk`  | Grows the heap, and refuses to pass the stack                                     |
| `_exit`  | Waits for the UART to empty, writes the exit code to `tohost`, and loops for ever |

## Drivers

| Driver  | Main calls                                                                          | Notes                                                                                        |
| ------- | ----------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `uart`  | `uart_init`, `uart_putc`, `uart_getc`, `uart_rx_ready`, `uart_irq`, `uart_loopback` | One bit every 32 clock cycles                                                                |
| `clint` | `clint_time`, `clint_timer_set`, `clint_software_set`                               | The timer is active after reset: set it before enabling its interrupt                        |
| `plic`  | `plic_init`, `plic_enable`, `plic_disable`, `plic_threshold`                        | `plic_enable` drops an interrupt the source raised and withdrew before                       |
| `dma`   | `dma_copy`, `dma_wait`, `dma_busy`, `dma_done`                                      | Executes a `fence` before and after a copy; see [dma_subsystem](../modules/dma_subsystem.md) |
