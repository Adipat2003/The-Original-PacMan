# FPGA Pac-Man project

This repository contains source files from a Pac-Man project developed for an AMD Spartan-7 FPGA with a MicroBlaze-based system, using SystemVerilog and C.

The `new/` directory contains game and graphics modules, including ghost movement, map data, scoring, and sprite ROMs. The `src/` directory contains USB host and platform C code. Its original notes are in `src/README`.

## Build status

This checkout is incomplete and cannot currently reproduce a working FPGA build. It does not contain the Vivado project, board constraints, top-level integration, or the MicroBlaze hardware platform. `new/right_closed_rom.sv` is empty, and `new/rgb_selector.sv` refers to additional sprite modules that are not present. The `.v` and `.sv` versions of `ghost_pink` also define the same module and cannot both be included unchanged.

Restoring the original Vivado and Vitis projects and missing source files is necessary before the design can be built or tested on hardware. The files here have not been verified as a complete standalone design.
