# Mini-MCU Testbench

## Purpose

`tb_top_mini_mcu` is the testbench of [top_mini_mcu](../architectures/top_mini_mcu.md). It does not drive stimuli of its own: it runs a bare-metal program built by the flow on the system and takes the verdict from the program. It has two parts:

| Part                    | File                     | Role                                                                           |
| ----------------------- | ------------------------ | ------------------------------------------------------------------------------ |
| SystemVerilog testbench | `tb/tb_top_mini_mcu.sv`  | Instantiates the system, loads the memories, receives the UART, ends the run   |
| C++ top                 | `tb/tb_top_mini_mcu.cpp` | Main loop of the simulator and the bridge between the JTAG port and a debugger |

## Parameters

Parameters of the testbench, passed as `PARAMS="KEY=VAL ..."` when the simulator is built:

| Parameter     | Default   | Description                                                                     |
| ------------- | --------- | ------------------------------------------------------------------------------- |
| `MAX_CYCLES`  | `1000000` | Clock cycles after which the run is stopped as failed; `0` for no limit         |
| `BOOT_SELECT` | `0`       | Boot ROM entry: `0` jumps to the program in the RAM, `1` waits for the debugger |
| `PRELOAD`     | `1`       | `1` writes the program into the RAM before the run, `0` leaves the RAM empty    |

Arguments of a run. The flow sets the first two from `SW_DIR`; the third goes in `SIM_ARGS`:

| Plusarg         | Description                                                                          |
| --------------- | ------------------------------------------------------------------------------------ |
| `+SW_BUILD_DIR` | Folder of the built programs                                                         |
| `+SW`           | Name of the program                                                                  |
| `+JTAG_PORT`    | TCP port where the JTAG bridge listens for OpenOCD; without it the JTAG port is idle |

Defines that change what the testbench does:

| Define        | Effect                                                          |
| ------------- | --------------------------------------------------------------- |
| `VCD`         | Dumps `activity.vcd`, limited to the pipeline                   |
| `RVFI_ENABLE` | Writes `trace.log`, one line per executed instruction           |
| `MEM_MODEL`   | Prints the statistics of the memory model at the end of the run |

## Run

```bash
make sim PROJECT=mini-mcu TOP_LEVEL=top_mini_mcu OUT_DIR=sim_hello SW_DIR=tests/hello_world
```

To try several programs on the same hardware, build the simulator once and run each program on it:

```bash
make sim-build PROJECT=mini-mcu TOP_LEVEL=top_mini_mcu OUT_DIR=sim_sw
make sim-run   PROJECT=mini-mcu OUT_DIR=sim_sw SW_DIR=tests/hello_world
```

## What it checks

| Property       | Check                                                                             |
| -------------- | --------------------------------------------------------------------------------- |
| Program result | The exit code the program writes when it ends: 0 passes, any other value is fatal |
| Program ends   | The run is fatal when the program has not ended after `MAX_CYCLES` clock cycles   |
| Memory model   | The model stops the run on two reads, or two writes, with the same ID under way   |

Everything else is checked by the program itself, or by a script on the files the run leaves; see [verification](../concepts/verification.md).

## How it checks

### Loading the memories

While the reset is active, the testbench reads `boot_rom.elf` and, unless `PRELOAD` is 0, the ELF of the program. For each loadable segment it writes the bytes into the memory the address falls in: the boot ROM, the first RAM bank or the second.

```systemverilog
load_elf("boot_rom");
if (PRELOAD) begin
    load_elf(sw);
end
```

Both 32-bit and 64-bit ELF files are read. The code of a program lands in the first bank and its data in the second, as the linker script places them; nothing has to be copied at startup.

### UART receiver

The testbench watches the transmit pin and prints every character the program sends, at 32 clock cycles per bit, the rate the UART driver sets. This is how `printf` reaches the terminal and `output/run.log`.

### End of the run

A program ends by writing `tohost`, the last 16 bytes of the RAM: bit 0 is set and the bits above are the exit code. The testbench watches the memory port of the last RAM bank for that write:

```systemverilog
assign tohost_valid = dut.memory_subsystem_i.ram_req[TOHOST_BANK] &&
                      dut.memory_subsystem_i.ram_we[TOHOST_BANK] &&
                      (dut.memory_subsystem_i.ram_addr[TOHOST_BANK] == TOHOST_ADDR);
assign exit_code    = dut.memory_subsystem_i.ram_wdata[TOHOST_BANK][31:1];
```

Exit code 0 prints `top_mini_mcu: program <name> PASSED in <n> cycles!`. Any other code, or no end within `MAX_CYCLES`, is a fatal error.

### Clocks

The clock period is `CLK_PERIOD_NS` (10 ns by default). The real-time clock of the CLINT ticks every 16 clock cycles.

### JTAG bridge

The JTAG port of the system is the port of the testbench, driven by the C++ top. With `+JTAG_PORT=<port>` the bridge listens on that TCP port for OpenOCD and its `remote_bitbang` adapter, which sends one character per action: `0` to `7` set the clock, mode and data pins, `R` asks for the data output, `Q` closes the connection. With `BOOT_SELECT=1` the core waits in the boot ROM for the debugger, which starts the preloaded program or, with an empty RAM, loads it first. See [debug](../concepts/debug.md).

### Instruction trace

Compiled with `RVFI_ENABLE`, the testbench writes `trace.log` in the format of the commit log of Spike. See [trace](../concepts/trace.md).

### Memory model statistics

With the memory model in the design, a run that passes first prints the mode of the model and how many accesses each level answered. The table is described in [mem_latency_model](../modules/mem_latency_model.md).

Source: [tb_top_mini_mcu.sv](../../tb/tb_top_mini_mcu.sv), [tb_top_mini_mcu.cpp](../../tb/tb_top_mini_mcu.cpp) — DUT: [top_mini_mcu](../architectures/top_mini_mcu.md)
