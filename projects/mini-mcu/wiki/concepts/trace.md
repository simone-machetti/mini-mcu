# Instruction Trace

A record of every instruction the core executed, and its comparison with the RISC-V reference simulator.

## The trace

Built with `DEFINES="RVFI_ENABLE=1"`, a simulation writes `output/trace.log`: one line per instruction the core executed, in order, with what it changed.

```bash
make sim PROJECT=mini-mcu TOP_LEVEL=top_mini_mcu OUT_DIR=sim_hello SW_DIR=tests/hello_world DEFINES="RVFI_ENABLE=1"
```

```text
core   0: <mode> <address> (<instruction>) <register> <value> mem <address> <data>
```

| Field           | Meaning                                                                                           |
| --------------- | ------------------------------------------------------------------------------------------------- |
| Mode            | Privilege mode; `3` is machine mode                                                               |
| Address         | Address of the instruction                                                                        |
| Instruction     | The instruction word; 16 bits when compressed                                                     |
| Register, value | The register written and its new value; absent when none is written                               |
| `mem`           | The address of a memory access, followed by the data when it is a store; absent without an access |

Read it next to the disassembly of the program, `sw/<program>.dump`. An instruction that traps is not in the trace, except `ecall`.

## Where it comes from

The define makes the core drive its tracing interface, RVFI: a set of probes that describe every instruction as it commits. The [testbench](../testbenches/tb_top_mini_mcu.md) reads the probes through the hierarchy and writes the trace. Two things are corrected on the way, because the interface reports them differently from Spike: a load-reserved is shown as a read, and a store-conditional that fails shows no memory access. Leave the define off for synthesis.

## Comparison with Spike

The trace has the format of the commit log of [Spike](https://github.com/riscv-software-src/riscv-isa-sim), the RISC-V reference simulator. `scripts/trace_compare.py` runs Spike on the same program, saves its log as `output/spike.log`, and reports the first instruction where the two differ.

```bash
python3 projects/mini-mcu/scripts/trace_compare.py \
    projects/mini-mcu/sim/sim_hello/sw/hello_world.elf \
    projects/mini-mcu/sim/sim_hello/output/trace.log \
    rv32imac_zicsr_zba_zbb_zbc_zbs_zicntr_zihpm
```

The last argument is the instruction set of the core, as Spike spells it: the `MARCH` of the configuration, plus what the core always has and `MARCH` leaves out, bit manipulation (`_zba_zbb_zbc_zbs`) and the counters (`_zicntr_zihpm`). The comparison starts at the first instruction of the program and ends when it writes `tohost`.

## What the comparison cannot cover

Spike models the instruction set, not our system, so a comparison holds only as far as the program depends on nothing else:

| Topic                       | Why the two differ                                                                                                                                     |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Peripherals                 | Spike has its own, with no notion of our time. The comparison ends, without an error, at the first read of a peripheral that returns a different value |
| Interrupts                  | They arrive at different instructions                                                                                                                  |
| Identification and counters | `marchid`, `mvendorid` and `mimpid` belong to each implementation, and `mcycle` counts different things                                                |
| Open choices                | The core has `mtval` always at zero and `misa` read-only. Spike drops the reservation of a load-reserved every 5,000 instructions                      |

The ISA tests are compared one by one with `COMPARE=1`; see [verification](verification.md).
