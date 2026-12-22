# Boot ROM

`boot_rom` is a read-only memory of 64-bit words with a one-cycle read. It holds the code the core runs after reset.

## Purpose

The core starts in the boot ROM. Its code is two short entries: one jumps to the program in the RAM, the other waits for the debugger; see [boot](../concepts/boot.md). The array is behavioural: a testbench writes the boot code into it, or it is read from a hex file.

## Parameters

| Parameter   | Default | Meaning                                                          |
| ----------- | ------- | ---------------------------------------------------------------- |
| `NUM_WORDS` | `512`   | Number of 64-bit words                                           |
| `INIT_FILE` | `""`    | Hex file with the contents, one word per line, or empty for none |

## Interface

| Signal    | Dir | Width               | Description                              |
| --------- | --- | ------------------- | ---------------------------------------- |
| `clk_i`   | in  | 1                   | Clock                                    |
| `req_i`   | in  | 1                   | Read request                             |
| `addr_i`  | in  | `$clog2(NUM_WORDS)` | Word address                             |
| `rdata_o` | out | 64                  | Word read, valid the cycle after `req_i` |

## Instantiation

```systemverilog
boot_rom #(
    .NUM_WORDS(ROM_NUM_WORDS)
) boot_rom_i (
    .clk_i  (clk_i),
    .req_i  (rom_req),
    .addr_i (rom_addr[$clog2(ROM_NUM_WORDS)+2:3]),
    .rdata_o(rom_rdata)
);
```

## Internal logic

An array and a registered read:

```systemverilog
always_ff @(posedge clk_i) begin
    if (req_i) begin
        rdata_o <= mem[addr_i];
    end
end
```

The one-cycle read is what the AXI-to-memory bridge in front of it expects. In [memory_subsystem](memory_subsystem.md) the ROM has 512 words, the 4 KiB of the `BOOT_ROM` region.

## Verification

Every run starts in the boot ROM. [tb_top_mini_mcu](../testbenches/tb_top_mini_mcu.md) loads it from `boot_rom.elf`.

Source: [boot_rom.sv](../../rtl/boot_rom.sv) — Code: [boot_rom.S](../../sw/boot_rom/boot_rom.S)
