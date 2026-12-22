# Vendored Components

Every component that is not ours is vendored: copied into the repository with a manifest that records where it comes from and at which commit. The hardware is under `rtl/vendor/`, the software under `sw/vendor/`, one folder and one manifest per repository. `make vendor PROJECT=mini-mcu` fetches them again with `scripts/vendor.py`.

The wiki describes these components at their top level only, in the page of the block that uses them.

## Hardware

| Folder               | Repository                         | Release or commit | What is used                                                       | Used in                                                                                                  |
| -------------------- | ---------------------------------- | ----------------- | ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| `cva6`               | `simone-machetti/cva6`             | `db09249`         | `top_esa_core`, the pipeline, and its packages                     | [cpu_subsystem](../modules/cpu_subsystem.md)                                                             |
| `cva6_cache`         | `openhwgroup/cva6`                 | `90790e9`         | `cva6_hpdcache_subsystem`, the cache subsystem, and `axi_adapter`  | [cpu_subsystem](../modules/cpu_subsystem.md), [debug_subsystem](../modules/debug_subsystem.md)           |
| `hpdcache`           | `openhwgroup/cv-hpdcache`          | `40d2897`         | The caches behind the cache subsystem                              | [cpu_subsystem](../modules/cpu_subsystem.md)                                                             |
| `cva6_rvfi`          | `openhwgroup/cva6`                 | `90790e9`         | `cva6_rvfi`, which turns the probes of the core into trace records | [tb_top_mini_mcu](../testbenches/tb_top_mini_mcu.md)                                                     |
| `cvfpu`              | `openhwgroup/cvfpu`                | `3eb6afe`         | The FPU of the core, with `FPU=1`                                  | the core                                                                                                 |
| `axi`                | `pulp-platform/axi`                | 0.31.0            | `axi_xbar`, the package, the interface and the type macros         | [bus_subsystem](../modules/bus_subsystem.md)                                                             |
| `axi_0_39`           | `pulp-platform/axi`                | 0.39.1            | `axi_to_mem`, `axi_rw_split`, `axi_rw_join`                        | [memory_subsystem](../modules/memory_subsystem.md), [dma_subsystem](../modules/dma_subsystem.md)         |
| `axi_riscv_atomics`  | `pulp-platform/axi_riscv_atomics`  | 0.5.0             | `axi_riscv_atomics_wrap`, the atomics adapter                      | [memory_subsystem](../modules/memory_subsystem.md)                                                       |
| `axi_mem_if`         | `pulp-platform/axi_mem_if`         | `b494701`         | `axi2mem`, the AXI-to-memory bridge                                | [memory_subsystem](../modules/memory_subsystem.md), [debug_subsystem](../modules/debug_subsystem.md)     |
| `axi2apb`            | `pulp-platform/axi2apb`            | `53e7b9f`         | `axi2apb_64_32`, the AXI-to-APB bridge                             | [peripheral_subsystem](../modules/peripheral_subsystem.md)                                               |
| `axi_slice`          | `pulp-platform/axi_slice`          | `aae8ca4`         | Buffers of the AXI-to-APB bridge                                   | [peripheral_subsystem](../modules/peripheral_subsystem.md)                                               |
| `apb`                | `pulp-platform/apb`                | `77ddf07`         | The APB package and type macros                                    | the bus types                                                                                            |
| `apb_node`           | `pulp-platform/apb_node`           | `157e5f0`         | `apb_node`, the APB splitter                                       | [peripheral_subsystem](../modules/peripheral_subsystem.md)                                               |
| `clint`              | `pulp-platform/clint`              | `fc7a1ae`         | `clint`                                                            | [peripheral_subsystem](../modules/peripheral_subsystem.md)                                               |
| `rv_plic`            | `pulp-platform/rv_plic`            | `5b5c5a4`         | `plic_top`                                                         | [peripheral_subsystem](../modules/peripheral_subsystem.md)                                               |
| `apb_uart`           | `pulp-platform/apb_uart`           | `6c7dde3`         | `apb_uart`                                                         | [peripheral_subsystem](../modules/peripheral_subsystem.md)                                               |
| `register_interface` | `pulp-platform/register_interface` | `73de8e5`         | `apb_to_reg`, the register bus and its primitives                  | [peripheral_subsystem](../modules/peripheral_subsystem.md), [dma_subsystem](../modules/dma_subsystem.md) |
| `riscv_dbg`          | `pulp-platform/riscv-dbg`          | `e19d69e`         | `dm_top`, `dmi_jtag`                                               | [debug_subsystem](../modules/debug_subsystem.md)                                                         |
| `idma`               | `pulp-platform/iDMA`               | 0.6.5             | `idma_reg64_1d`, `idma_backend_rw_axi`                             | [dma_subsystem](../modules/dma_subsystem.md)                                                             |
| `common_cells`       | `pulp-platform/common_cells`       | 1.23.0            | FIFOs, arbiters, registers and other small cells                   | most of the blocks above                                                                                 |
| `common_cells_1_33`  | `pulp-platform/common_cells`       | 1.33.0            | Three cells the older release does not have                        | [dma_subsystem](../modules/dma_subsystem.md), [memory_subsystem](../modules/memory_subsystem.md)         |
| `tech_cells_generic` | `pulp-platform/tech_cells_generic` | `7968dd6`         | `tc_sram`, the behavioural RAM, and clock cells                    | [memory_subsystem](../modules/memory_subsystem.md)                                                       |
| `obi`                | `pulp-platform/obi`                | `c2141a6`         | A package the configuration of the core imports                    | the core                                                                                                 |

Two libraries appear twice. A few files the project needs exist only in a newer release than the one the core was developed with; they are vendored into a second folder, so the release the core uses does not move.

## Software

| Folder           | Repository                       | Commit    | What is used                                               |
| ---------------- | -------------------------------- | --------- | ---------------------------------------------------------- |
| `riscv_tests`    | `riscv-software-src/riscv-tests` | `fbf2e99` | The RISC-V ISA tests                                       |
| `riscv_test_env` | `riscv/riscv-test-env`           | `6de71ed` | The environments of the tests, plus ours, added by a patch |

## Patches

A component is vendored unmodified unless a patch is listed here. Patches are kept next to the manifests, in `rtl/vendor/patches/` and `sw/vendor/patches/`, and are applied again at every vendoring.

| Component            | Patch                         | What it changes                                                                |
| -------------------- | ----------------------------- | ------------------------------------------------------------------------------ |
| `cva6_cache`         | `0001-fetch-yields-to-flush`  | The instruction-cache adapter drops a fetch while a flush is forwarded         |
| `cva6_rvfi`          | `0001-riscv-pkg-rename`       | Follows the name of a package in our core repository                           |
| `hpdcache`           | `0001-bufferable-attribute`   | Adds a `bufferable` signal to the memory requests of the cache                 |
| `register_interface` | `0001-newline-at-end-of-file` | Adds a missing final newline to a header, which the lint reports               |
| `riscv_test_env`     | `0001-mini-mcu-environment`   | Adds `mini_mcu/riscv_test.h`, which maps the test macros onto our startup code |

## Lint

`rtl/vendor/vendor.vlt` switches the lint off for everything under `rtl/vendor/`: vendored code is used as it is.
