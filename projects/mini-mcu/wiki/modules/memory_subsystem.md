# Memory Subsystem

`memory_subsystem` holds the boot ROM and the RAM. The RAM is two banks, and each bank is a single-port memory with its own port on the crossbar.

## Purpose

The boot ROM holds the code the core runs after reset. The RAM holds the program: the first bank its code, the second its data, heap and stack; see [software](../concepts/software.md). Every memory is a single-port array.

A bank serves a read burst and a write burst at the same time: the two share its port, one word each in turn.

## Parameters

None. The number and the size of the banks come from [top_mini_mcu_pkg](top_mini_mcu_pkg.md): `RAM_NUM_BANKS` (2) and `RAM_BANK_SIZE` (8 MiB).

## Interface

| Signal       | Dir | Width                   | Description                                  |
| ------------ | --- | ----------------------- | -------------------------------------------- |
| `clk_i`      | in  | 1                       | Clock                                        |
| `rst_ni`     | in  | 1                       | Asynchronous reset, active low               |
| `rom_req_i`  | in  | struct                  | AXI4 slave port of the boot ROM, request     |
| `rom_resp_o` | out | struct                  | AXI4 slave port of the boot ROM, response    |
| `ram_req_i`  | in  | `RAM_NUM_BANKS` structs | AXI4 slave ports of the RAM banks, requests  |
| `ram_resp_o` | out | `RAM_NUM_BANKS` structs | AXI4 slave ports of the RAM banks, responses |

## Instantiation

```systemverilog
memory_subsystem memory_subsystem_i (
    .clk_i     (clk_i),
    .rst_ni    (sys_rst_n),
    .rom_req_i (slv_req[SLAVE_BOOT_ROM]),
    .rom_resp_o(slv_resp[SLAVE_BOOT_ROM]),
    .ram_req_i (slv_req[SLAVE_RAM+:RAM_NUM_BANKS]),
    .ram_resp_o(slv_resp[SLAVE_RAM+:RAM_NUM_BANKS])
);
```

## Internal logic

### Boot ROM

```
crossbar → axi2mem → boot_rom
```

`axi2mem` is the AXI-to-memory bridge of CVA6: it serves one burst at a time and expects the memory to answer in the next cycle. [boot_rom](boot_rom.md) is a read-only array of 64-bit words.

### A RAM bank

```
crossbar → atomics adapter → splitter → read bridge  ┐
                                      → write bridge ┴→ arbiter → single-port RAM
```

| Block           | Module                     | Origin              | Role                                                                       |
| --------------- | -------------------------- | ------------------- | -------------------------------------------------------------------------- |
| Atomics adapter | `axi_riscv_atomics_wrap`   | PULP, release 0.5.0 | Turns atomic operations and exclusive accesses into plain reads and writes |
| Splitter        | `axi_rw_split`             | PULP axi 0.39.1     | One AXI4 port in; one read-only and one write-only port out                |
| Read bridge     | `axi_to_mem`               | PULP axi 0.39.1     | Walks a read burst, one word per memory request                            |
| Write bridge    | `axi_to_mem`               | PULP axi 0.39.1     | Walks a write burst, one word per memory request                           |
| Arbiter         | a few lines in this module | ours                | One request per cycle on the memory port                                   |
| RAM             | `tc_sram`, one port        | PULP tech cells     | Behavioural array of 64-bit words, starts at zero                          |

**Atomics adapter.** The data cache sends an atomic operation of the A extension as a write marked atomic, and a load-reserved or store-conditional as an access marked exclusive. The adapter does the work, so the memory behind it sees plain reads and writes only. It lets two reads and two writes through at a time.

**Two bridges.** Reads and writes each have their own bridge. A bridge asks the memory for one word at a time, so neither holds the memory for longer than a word.

**Arbiter.** When only one bridge asks, it gets the port. When both ask, they take turns, a word each, starting with the read:

```systemverilog
assign ram_wr_gnt = ram_wr_req & (~ram_rd_req | ram_wr_turn);
assign ram_rd_gnt = ram_rd_req & ~ram_wr_gnt;
assign ram_req    = ram_rd_gnt | ram_wr_gnt;
assign ram_we     = ram_wr_gnt;
```

`ram_wr_turn` is set when a read is granted and cleared when a write is granted. Each bridge is told one cycle later that its word has been served, which is when the RAM gives the data of a read.

### What the testbench uses

The memory arrays are behavioural. [tb_top_mini_mcu](../testbenches/tb_top_mini_mcu.md) writes the program into them before the reset ends, and watches the memory port of the last bank for the write that ends a program (`ram_req`, `ram_we`, `ram_addr`, `ram_wdata`).

### Sharing the port

A read burst and a write burst on the same bank share its port, so each moves at half the rate of the bus. A read on one bank and a write on the other each have their port to themselves.

## Verification

Every program uses both banks: code in the first, data and stack in the second. The atomics tests of the ISA suite exercise the adapter; the DMA test exercises a read burst and a write burst on the same bank. See [verification](../concepts/verification.md).

Source: [memory_subsystem.sv](../../rtl/memory_subsystem.sv)
