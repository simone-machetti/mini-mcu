# Verification

What is run to check the system, and with which script.

## Overview

| What             | Checks                                                        | Run with                                 |
| ---------------- | ------------------------------------------------------------- | ---------------------------------------- |
| Lint             | The RTL builds with no warnings                               | Every `make sim`                         |
| ISA tests        | Every instruction of the core, against the Spike reference    | `scripts/isa_tests.sh`                   |
| Peripheral tests | CLINT, PLIC, UART and their interrupts                        | `make sim` with `SW_DIR=tests/<program>` |
| DMA test         | The DMA, its queue and its interrupt                          | `make sim` with `DEFINES="DMA=1"`        |
| Debug sessions   | Halt, load, breakpoints, step and resume with OpenOCD and GDB | `scripts/debug_test.sh`                  |

All of them run a program on [tb_top_mini_mcu](../testbenches/tb_top_mini_mcu.md); the verdict is the exit code of the program.

## ISA tests

The official RISC-V ISA tests are vendored unmodified under `sw/vendor/riscv_tests/`. A small environment of ours maps their macros onto our startup code, so a test is an ordinary program. `scripts/isa_tests.sh` runs every test that applies on the eight configurations of the core:

```bash
bash projects/mini-mcu/scripts/isa_tests.sh              # every configuration
bash projects/mini-mcu/scripts/isa_tests.sh rv32_single  # one or more of them
COMPARE=1 bash projects/mini-mcu/scripts/isa_tests.sh    # also compare each trace with Spike
```

| Group                          | Covers                                          | Runs on                            |
| ------------------------------ | ----------------------------------------------- | ---------------------------------- |
| `ui`                           | Base integer instructions                       | every configuration                |
| `um`                           | Multiply and divide                             | every configuration                |
| `ua`                           | Atomics                                         | every configuration                |
| `uc`                           | Compressed instructions                         | every configuration                |
| `uzba`, `uzbb`, `uzbc`, `uzbs` | Bit manipulation                                | every configuration                |
| `mi`                           | Machine mode: CSRs, traps, illegal instructions | every configuration                |
| `uf`                           | Single-precision floating point                 | configurations with the FPU        |
| `ud`                           | Double-precision floating point                 | 64-bit configurations with the FPU |

With `COMPARE=1` a test whose [trace](trace.md) differs from Spike counts as failed. Four tests are run but not compared, because the core and Spike legitimately behave differently in them: `ua/lrsc`, `mi/ma_addr`, `mi/ma_fetch` and `mi/mcsr`. Three tests are not vendored, because they need what the core does not have: `ui/ma_data`, `mi/breakpoint` and `mi/pmpaddr`; the supervisor-mode tests are left out for the same reason.

`DEFINES="KEY=VAL ..."` in front of the command adds defines to every build, for example `DEFINES="DMA=1 MEM_MODEL=1 MEM_MODE=1"`.

## Programs of ours

| Program             | Checks                                                                                                       |
| ------------------- | ------------------------------------------------------------------------------------------------------------ |
| `tests/hello_world` | `printf` over the UART and a clean exit                                                                      |
| `tests/clint`       | The timer interrupt, taken once and at its time, at most 40 ticks late, and the software interrupt           |
| `tests/plic`        | An external interrupt through the PLIC: enable, claim, complete                                              |
| `tests/uart`        | The UART in loopback, by polling and by interrupt                                                            |
| `tests/dma`         | With `DMA=1`: copies of several lengths and alignments, two queued copies, a copy completed by the interrupt |

Built without the DMA, `tests/dma` must end in a bus-error trap: its registers are not there.

## Debug sessions

`scripts/debug_test.sh` starts the simulation, OpenOCD and GDB together on hello world, with a fixed list of GDB commands, and checks every step:

```bash
bash projects/mini-mcu/scripts/debug_test.sh             # both sessions, 32 bits
bash projects/mini-mcu/scripts/debug_test.sh 64          # both sessions, 64 bits
bash projects/mini-mcu/scripts/debug_test.sh 32 preload  # one session
```

| Session   | What it does                                                                                                              |
| --------- | ------------------------------------------------------------------------------------------------------------------------- |
| `preload` | The program is in the RAM: stop at `main`, run to the end                                                                 |
| `load`    | The RAM is empty: load over JTAG, compare the RAM with the program, stop at `main`, step, stop at `_exit`, run to the end |

## Optional blocks

Every check above runs on the system as it is built, so an optional block is covered by building with it: `DEFINES="DMA=1"`, `DEFINES="MEM_MODEL=1 MEM_MODE=<mode>"`, or both.

## Lint

The simulator is Verilator, and every build runs its lint with all warnings on. The project keeps the count at zero. Vendored code is not linted for style: `rtl/vendor/vendor.vlt` waives it. One waiver of ours, in `rtl/top_mini_mcu.vlt`, covers a combinational loop that is not one: each AXI4 bus is a struct, and the simulator takes the independent paths through its fields for a single loop.

## Synthesis

Only the core is synthesized, but the flow reads every file under `rtl/`, so a synthesis run also checks that every source parses in the synthesis front end.
