# Bus Types Package

`top_mini_mcu_bus_pkg` holds the bus types shared by the subsystems.

## Purpose

An AXI4 bus crosses a subsystem boundary as two structs, one for the request and one for the response, so a port list has two lines per bus. This package declares those structs once, with the widths of the core.

## Contents

### Widths

They come from the configuration of the core:

| Constant           | Value                | Meaning                                                                               |
| ------------------ | -------------------- | ------------------------------------------------------------------------------------- |
| `AXI_ADDR_WIDTH`   | 64                   | Address width                                                                         |
| `AXI_DATA_WIDTH`   | 64                   | Data width                                                                            |
| `AXI_USER_WIDTH`   | 32 or 64             | Width of the user field, equal to the width of the core                               |
| `AXI_ID_WIDTH_MST` | 5                    | ID width on the master side of the crossbar                                           |
| `AXI_ID_WIDTH_SLV` | 6, or 7 with the DMA | ID width on the slave side: the master side plus the bits that tell the masters apart |

The bus is 64 bits wide for address and data also with the 32-bit core.

### AXI4 types

Two sets, made with the type macros of the PULP `axi` library:

| Set       | Used on                         | Request, response                 |
| --------- | ------------------------------- | --------------------------------- |
| `axi_mst` | The master side of the crossbar | `axi_mst_req_t`, `axi_mst_resp_t` |
| `axi_slv` | The slave side of the crossbar  | `axi_slv_req_t`, `axi_slv_resp_t` |

Each set also has a type per channel, for example `axi_mst_r_chan_t`.

### APB types

`apb_req_t` and `apb_rsp_t`: the 32-bit APB bus of the peripherals, used for the port that goes from the peripheral subsystem to the DMA.

Source: [top_mini_mcu_bus_pkg.sv](../../rtl/top_mini_mcu_bus_pkg.sv)
