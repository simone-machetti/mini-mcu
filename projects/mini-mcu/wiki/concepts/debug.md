# Debug

How a debugger controls the core, although only one wire goes from the debug module into it.

## The idea

The debugger has no direct path to the registers of the core. The debug module raises one signal, `debug_req`, and the core enters debug mode. From there the core itself runs small pieces of code that live in the memory of the debug module, reached over the normal bus at address 0. Those pieces move registers and memory in and out on behalf of the debugger. This is the execution-based scheme of the RISC-V External Debug Specification, version 0.13, as the `riscv-dbg` module of the PULP platform implements it.

## The chain

```
GDB → OpenOCD → JTAG pins → dmi_jtag → dm_top → debug_req → core
                                             ↔ debug memory at 0x0 ↔ core
```

| Link                | What crosses it                                                                                                    |
| ------------------- | ------------------------------------------------------------------------------------------------------------------ |
| GDB → OpenOCD       | The GDB remote protocol, on TCP port 3333                                                                          |
| OpenOCD → JTAG pins | Pin changes; in simulation over TCP port 9824, to the bridge of the [testbench](../testbenches/tb_top_mini_mcu.md) |
| `dmi_jtag`          | Turns JTAG into reads and writes of the registers of the debug module                                              |
| `dm_top`            | The debug module: registers for the debugger, a memory for the core, a bus master                                  |

The hardware is in [debug_subsystem](../modules/debug_subsystem.md).

## The debug memory

What the core sees at address 0:

| Offset  | Name           | Use                                                                               |
| ------- | -------------- | --------------------------------------------------------------------------------- |
| `0x100` | Halted         | The core writes here when it has halted                                           |
| `0x104` | Going          | The core writes here when it starts a command                                     |
| `0x108` | Resuming       | The core writes here when it resumes                                              |
| `0x10C` | Exception      | The core writes here when a command caused an exception                           |
| `0x300` | Where to       | A jump made by the module: to the command, the program buffer, or the resume code |
| `0x338` | Command        | The instructions of the current command, made by the module                       |
| `0x360` | Program buffer | Eight instructions written by the debugger                                        |
| `0x380` | Data           | Arguments and results of a command                                                |
| `0x400` | Flags          | "Go" and "resume", which the halted core polls                                    |
| `0x800` | Debug ROM      | Fixed code: halt entry at `0x800`, resume at `0x804`, exception at `0x808`        |

## What happens

**Halt.** The debugger asks for a halt; the module raises `debug_req`. At the next instruction the core saves its program counter in `dpc`, jumps to `0x800` and tells the module it has halted. Then it loops, polling the flags. A core asleep in `wfi` wakes up for this.

**Read or write a register.** The debugger writes a command. The module makes the few instructions that do it, for example a store of the register into the data area, and sets "go". The core runs them and comes back to the loop. The debugger then reads the data area. Writing the program counter means writing `dpc`.

**Run other code.** For what a command does not cover, the debugger writes up to eight instructions into the program buffer and has the core run them.

**Read or write memory.** Two ways exist:

| Way               | Who does the access                            | Used here                                                                 |
| ----------------- | ---------------------------------------------- | ------------------------------------------------------------------------- |
| Through the core  | The halted core, with its own loads and stores | Yes: it sees memory as the program does, caches included                  |
| System bus access | The debug module, as a bus master              | No: the module offers 64-bit accesses only, and OpenOCD wants 32-bit ones |

**Resume.** The debugger asks to resume; the core runs `dret` and continues from `dpc`. For a single step the debugger sets a bit in `dcsr` first: the core runs one instruction and halts again.

**Reset.** The debugger can reset the system without losing its connection: the debug subsystem is not reset by the reset it requests.

## Limits

- **Breakpoints are software ones.** The core has no trigger module, so there are no hardware breakpoints or watchpoints. GDB replaces an instruction with `ebreak`, which works because the program is in RAM.

## A session in simulation

```bash
# 1. the simulation: the program is in the RAM, the core waits in the boot ROM, no cycle limit
make sim PROJECT=mini-mcu TOP_LEVEL=top_mini_mcu OUT_DIR=sim_debug SW_DIR=tests/hello_world \
    PARAMS="BOOT_SELECT=1 MAX_CYCLES=0" SIM_ARGS="+JTAG_PORT=9824"

# 2. OpenOCD
openocd -f projects/mini-mcu/scripts/openocd.cfg

# 3. GDB
riscv-none-elf-gdb projects/mini-mcu/sim/sim_debug/sw/hello_world.elf
(gdb) set remotetimeout 600
(gdb) target extended-remote :3333
(gdb) break main
(gdb) set $pc = _start
(gdb) continue
```

To load the program over JTAG instead, start the simulation with `PRELOAD=0` and give `load` in place of `set $pc = _start`. `detach` leaves the core halted: give `monitor resume` before quitting GDB to let the program run on. The boot flow with a debugger is in [boot](boot.md). `scripts/debug_test.sh` runs such sessions and checks every step; see [verification](verification.md).
