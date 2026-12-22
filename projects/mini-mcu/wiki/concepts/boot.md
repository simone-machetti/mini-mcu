# Boot

How the system goes from reset to the `main` of a program, with and without a debugger.

## Boot select

The pin `boot_select_i` of [top_mini_mcu](../architectures/top_mini_mcu.md) sets the address of the first instruction after reset, one of the two entries of the boot ROM:

| `boot_select_i` | Address       | The boot ROM                           |
| --------------- | ------------- | -------------------------------------- |
| `0`             | `0x0001_0000` | Jumps to the program in the RAM        |
| `1`             | `0x0001_0040` | Waits for the debugger in a `wfi` loop |

In simulation the pin is the parameter `BOOT_SELECT` of the [testbench](../testbenches/tb_top_mini_mcu.md).

## The boot ROM code

```asm
_start:  li   t0, RAM_BASE      # entry "boot from the RAM"
         jr   t0
         .org BOOT_ADDR_DEBUG - BOOT_ADDR_RAM
1:       wfi                    # entry "wait for the debugger"
         j    1b
```

It is built with every program, with its own linker script, and loaded into the [boot ROM](../modules/boot_rom.md) by the testbench.

## Normal boot

With `boot_select_i = 0` the program must already be in the RAM. In simulation the testbench writes it there before the reset ends; the system has no flash.

1. The reset ends. The core fetches from `0x0001_0000`, in the boot ROM.
2. The ROM jumps to `0x8000_0000`, the start of the RAM.
3. The startup code of the program runs: global pointer, stack pointer, trap address, clearing of `.bss`, FPU if present, UART.
4. `main` runs; `printf` goes to the UART.
5. `main` returns. `exit` writes its value to `tohost`, and the testbench ends the simulation.

The startup code is described in [software](software.md).

## Debug boot

With `boot_select_i = 1`:

1. The reset ends. The core runs the `wfi` loop at `0x0001_0040` and sleeps.
2. A debugger connects through JTAG and halts the core. The debug request wakes the core and puts it in debug mode.
3. The debugger uses the program that is already in the RAM, or loads one.
4. The debugger sets the program counter to `_start`, places its breakpoints and resumes.
5. The program runs as in a normal boot, under the control of the debugger.

In simulation there are two variants, chosen with the parameter `PRELOAD` of the testbench:

| `PRELOAD` | The RAM at the start | The debugger                       |
| --------- | -------------------- | ---------------------------------- |
| `1`       | Holds the program    | Only starts it: `set $pc = _start` |
| `0`       | Empty                | Loads it over JTAG: `load`         |

How the debugger reaches the core is described in [debug](debug.md).
