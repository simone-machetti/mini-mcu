# Knobs

Everything that can be set from the command line of `make` for this project. The knobs of the flow itself (corner, clock period, output folder and the others) are in the wiki of the flow, `scripts/wiki/references/knobs.md`.

## Defines

Passed as `DEFINES="KEY=VAL ..."`. They are fixed when the simulator, or the netlist, is built.

| Define        | Default | Meaning                                                                   | Read in                                            |
| ------------- | ------- | ------------------------------------------------------------------------- | -------------------------------------------------- |
| `XLEN`        | `32`    | Width of the core: `32` or `64`                                           | the core                                           |
| `DUAL_ISSUE`  | `0`     | `1` issues up to two instructions per cycle                               | the core                                           |
| `FPU`         | `0`     | `1` adds the FPU: F at 32 bits, F and D at 64 bits                        | the core                                           |
| `CVXIF`       | `0`     | `1` enables the coprocessor interface                                     | the core                                           |
| `RVFI_ENABLE` | unset   | `1` writes the [instruction trace](../concepts/trace.md); simulation only | the core, the testbench                            |
| `DMA`         | `0`     | `1` adds the [DMA](../modules/dma_subsystem.md)                           | [top_mini_mcu_pkg](../modules/top_mini_mcu_pkg.md) |
| `MEM_MODEL`   | `0`     | `1` adds the [memory model](../modules/mem_latency_model.md)              | [top_mini_mcu_pkg](../modules/top_mini_mcu_pkg.md) |
| `MEM_MODE`    | `0`     | Mode of the memory model: `0` flat, `1` cache, `2` warm, `3` spm          | [top_mini_mcu_pkg](../modules/top_mini_mcu_pkg.md) |
| `VCD`         | unset   | Dumps `activity.vcd`, limited to the pipeline                             | the testbench                                      |

## Testbench parameters

Passed as `PARAMS="KEY=VAL ..."`. They are fixed when the simulator is built.

| Parameter     | Default   | Meaning                                                                         |
| ------------- | --------- | ------------------------------------------------------------------------------- |
| `MAX_CYCLES`  | `1000000` | Clock cycles after which the run is stopped as failed; `0` for no limit         |
| `BOOT_SELECT` | `0`       | Boot ROM entry: `0` jumps to the program in the RAM, `1` waits for the debugger |
| `PRELOAD`     | `1`       | `1` writes the program into the RAM before the run, `0` leaves the RAM empty    |

## Software

Passed to `make sim`, `make sim-run` and `make sw`. They can change between two runs of the same simulator.

| Variable      | Default                  | Meaning                                                                  |
| ------------- | ------------------------ | ------------------------------------------------------------------------ |
| `SW_DIR`      | none                     | Folder of the program, under `sw/`: for example `tests/hello_world`      |
| `SW`          | every file               | Files of the folder to build, when it holds several programs             |
| `SW_INCLUDES` | none                     | Other folders on the include path                                        |
| `SW_CFLAGS`   | `-O2 -g -mcmodel=medany` | Options for the compiler                                                 |
| `MARCH`       | `rv32imac_zicsr`         | Instruction set the program is compiled for; must match `XLEN` and `FPU` |
| `MABI`        | `ilp32`                  | Calling convention; must match `MARCH`                                   |

## Run arguments

Passed as `SIM_ARGS="+KEY=VAL ..."` to a run.

| Argument     | Meaning                                                                             |
| ------------ | ----------------------------------------------------------------------------------- |
| `+JTAG_PORT` | TCP port where the simulation listens for OpenOCD; without it the JTAG port is idle |

## What must agree

| These                                 | Must agree because                                                          |
| ------------------------------------- | --------------------------------------------------------------------------- |
| `XLEN`, `FPU` and `MARCH`, `MABI`     | The program must use the instruction set the core has                       |
| `DMA` and the program                 | A program that uses the DMA on a system without it ends in a bus-error trap |
| `DEFINES` of synthesis and simulation | A netlist is simulated inside the system it was synthesized for             |
