# Peripheral Subsystem

`peripheral_subsystem` holds the three peripherals of the system, the CLINT, the PLIC and the UART, on one 32-bit APB bus behind a single AXI4 slave port.

## Purpose

The peripherals give the core its timer, its interrupts and its serial port. They sit on a simple APB bus; one bridge converts from AXI4. All the blocks are vendored from the PULP platform, unmodified.

| Block                  | Module          | Role                                                |
| ---------------------- | --------------- | --------------------------------------------------- |
| AXI-to-APB bridge      | `axi2apb_64_32` | Converts the 64-bit AXI4 port into a 32-bit APB bus |
| APB splitter           | `apb_node`      | Selects the peripheral by address                   |
| CLINT                  | `clint`         | Timer and software interrupts of the core           |
| PLIC                   | `plic_top`      | External interrupts, with priorities                |
| APB-to-register bridge | `apb_to_reg`    | Adapts APB to the register interface of the PLIC    |
| UART                   | `apb_uart`      | Serial port, 16550 register set                     |

## Parameters

None. The addresses, the number of interrupt sources and the source numbers come from [top_mini_mcu_pkg](top_mini_mcu_pkg.md).

## Interface

| Signal          | Dir | Width  | Description                                                  |
| --------------- | --- | ------ | ------------------------------------------------------------ |
| `clk_i`         | in  | 1      | Clock                                                        |
| `rst_ni`        | in  | 1      | Asynchronous reset, active low                               |
| `rtc_i`         | in  | 1      | Real-time clock of the CLINT                                 |
| `axi_req_i`     | in  | struct | AXI4 slave port, request (`axi_slv_req_t`)                   |
| `axi_resp_o`    | out | struct | AXI4 slave port, response (`axi_slv_resp_t`)                 |
| `uart_rx_i`     | in  | 1      | UART receive                                                 |
| `uart_tx_o`     | out | 1      | UART transmit                                                |
| `dma_apb_req_o` | out | struct | APB port to the registers of the DMA, request (`apb_req_t`)  |
| `dma_apb_rsp_i` | in  | struct | APB port to the registers of the DMA, response (`apb_rsp_t`) |
| `dma_irq_i`     | in  | 1      | Interrupt of the DMA                                         |
| `irq_o`         | out | 2      | External interrupt to the core, one bit per PLIC target      |
| `ipi_o`         | out | 1      | Software interrupt to the core                               |
| `time_irq_o`    | out | 1      | Timer interrupt to the core                                  |

## Instantiation

```systemverilog
peripheral_subsystem peripheral_subsystem_i (
    .clk_i        (clk_i),
    .rst_ni       (sys_rst_n),
    .rtc_i        (rtc_i),
    .axi_req_i    (slv_req[SLAVE_APB]),
    .axi_resp_o   (slv_resp[SLAVE_APB]),
    .uart_rx_i    (uart_rx_i),
    .uart_tx_o    (uart_tx_o),
    .dma_apb_req_o(dma_apb_req),
    .dma_apb_rsp_i(dma_apb_rsp),
    .dma_irq_i    (dma_irq),
    .irq_o        (irq),
    .ipi_o        (ipi),
    .time_irq_o   (time_irq)
);
```

## Internal logic

```
crossbar → axi2apb → apb_node → CLINT
                              → apb_to_reg → PLIC
                              → UART
                              → out, to the registers of the DMA
```

### APB ports

The splitter has four ports, selected with the regions of the [memory map](../concepts/memory_map.md):

| Port        | Region  | Goes to                                                    |
| ----------- | ------- | ---------------------------------------------------------- |
| `APB_CLINT` | `CLINT` | The CLINT                                                  |
| `APB_PLIC`  | `PLIC`  | The PLIC, through `apb_to_reg`                             |
| `APB_UART`  | `UART`  | The UART                                                   |
| `APB_DMA`   | `DMA`   | Out of the subsystem, to [dma_subsystem](dma_subsystem.md) |

### CLINT

A 64-bit time counter, `mtime`, that advances on the rising edges of `rtc_i`; a 64-bit compare value, `mtimecmp`; and a software-interrupt bit, `msip`. The timer interrupt is pending while `mtime >= mtimecmp`, the software interrupt while `msip` is 1. `mtimecmp` is 0 after reset, so the timer interrupt is pending at once: a program sets it before it enables the interrupt.

### PLIC

30 sources, 2 targets, priorities 0 to 7. Only target 0, the machine mode of the core, is used. The sources connected are:

| Source     | Number | Raised by                                         |
| ---------- | ------ | ------------------------------------------------- |
| `UART_IRQ` | 1      | The UART                                          |
| `DMA_IRQ`  | 2      | The DMA, when a copy completes; 0 without the DMA |

A source raises its line and the PLIC records it as pending. If the source is enabled and its priority is above the threshold, the core gets the external interrupt. The handler reads the claim register, which gives the source number and clears the pending bit, serves the device and writes the number back.

### UART

A 16550 register set with the registers 4 bytes apart. The modem inputs are tied off. The driver sets a divisor of 2, which gives one bit every 32 clock cycles.

## Verification

Three programs: `tests/clint` (timer and software interrupts), `tests/plic` (an external interrupt through the PLIC) and `tests/uart` (loopback, by polling and by interrupt). The drivers are described in [software](../concepts/software.md). See [verification](../concepts/verification.md).

Source: [peripheral_subsystem.sv](../../rtl/peripheral_subsystem.sv)
