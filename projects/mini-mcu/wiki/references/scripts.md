# Project Scripts

The scripts of the project, in `projects/mini-mcu/scripts/`. The scripts of the flow itself (`make sim`, `make syn` and the others) are documented in the wiki of the flow, under `scripts/wiki/`.

| Script                 | What it does                                                                                  | Described in                                       |
| ---------------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| `isa_tests.sh`         | Runs the RISC-V ISA tests on the configurations of the core and prints a table of the results | [verification](../concepts/verification.md)        |
| `trace_compare.py`     | Runs Spike on a program and compares its log with the trace of a simulation                   | [trace](../concepts/trace.md)                      |
| `debug_test.sh`        | Runs fixed debug sessions with OpenOCD and GDB against the simulation and checks every step   | [verification](../concepts/verification.md)        |
| `openocd.cfg`          | Configuration of OpenOCD for the simulated JTAG port                                          | [debug](../concepts/debug.md)                      |
| `pkg2h.py`             | Generates the C header of the memory map from the package                                     | [top_mini_mcu_pkg](../modules/top_mini_mcu_pkg.md) |
| `vendor.py`            | Fetches the vendored components from their manifests and applies the patches                  | [vendored components](vendor.md)                   |
| `sdc_top_esa_core.tcl` | Timing constraints for the synthesis of the core                                              | the flow                                           |

## isa_tests.sh

```bash
bash projects/mini-mcu/scripts/isa_tests.sh [configuration ...]
```

| Input                   | Meaning                                                                                                                                           |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Arguments               | Configurations to run: `rv32_single`, `rv32_single_fpu`, `rv32_dual`, `rv32_dual_fpu`, and the same four with `rv64`; all eight without arguments |
| `COMPARE=1`             | Builds with the trace and compares every test with Spike                                                                                          |
| `DEFINES="KEY=VAL ..."` | Adds defines to every build                                                                                                                       |

A configuration writes to `sim/isa_<configuration>/`: one log per test in `output/isa/` and the list of results in `output/isa.log`. The exit code is 1 when a test failed.

## trace_compare.py

```bash
python3 projects/mini-mcu/scripts/trace_compare.py <program.elf> <trace.log> <isa>
```

`<isa>` is the instruction set of the core as Spike spells it, for example `rv32imac_zicsr_zba_zbb_zbc_zbs_zicntr_zihpm`. The log of Spike is saved as `spike.log` next to the trace. The exit code is 0 when the traces match, 1 at the first difference.

## debug_test.sh

```bash
bash projects/mini-mcu/scripts/debug_test.sh [32|64] [preload] [load]
```

The first argument is the width of the core; the others name the sessions, both without them. The logs of a session are in `sim/debug_rv<width>_<session>/output/`: `run.log`, `openocd.log` and `gdb.log`. The exit code is 1 when a check failed.

## openocd.cfg

| Setting   | Value                                                       |
| --------- | ----------------------------------------------------------- |
| Adapter   | `remote_bitbang`, on TCP port 9824 of the local host        |
| JTAG TAP  | Instruction register of 5 bits, identification `0x00000001` |
| Target    | `riscv`                                                     |
| Work area | 64 KiB at `0x80F0_0000`, in the second RAM bank             |
| GDB port  | 3333                                                        |
