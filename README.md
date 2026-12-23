# RV16 Load/Store Unit

Verilog RTL for the memory stage of the RV16 course processor, with a simulation-only bus protocol checker and self-checking testbenches. This project was developed collaboratively for the Digital VLSI course, Task 14. The [upstream repository](https://github.com/ashmithakothakapu-prog/LoadStoreUnit-RV16processor) contains the original submission and commit history.

## Architecture and implementation

The combinational `lsu` converts a valid MEM-stage load or store into a request on a 16-bit, byte-addressed bus. It forwards the address and write control, returns load data to writeback, reports misalignment to trap control, and drives `mem_stall` while a request waits for `bus_ready`. The surrounding pipeline holds the EX/MEM inputs stable during a stall. A ready response in the request cycle completes the transfer without a stall.

| Access | Byte enable | Datapath behavior |
| --- | --- | --- |
| `LB`, `LBU` | `01` at even addresses, `10` at odd addresses | Select the corresponding byte from `bus_rdata` and sign-extend (`LB`) or zero-extend (`LBU`). |
| `SB` | `01` at even addresses, `10` at odd addresses | Replicate `store_data[7:0]` across both write-data lanes. The byte enable selects the lane to write. |
| `LH`, `SH` | `11` | Transfer the full 16-bit halfword. A valid halfword access at an odd address raises `misaligned` and suppresses the bus request and stall. |

The simulation-only `bus_checker` samples the bus on each rising clock edge. It checks request stability during wait states, `ready` and `err` behavior, byte-enable and address consistency, replicated byte write data, and a configurable wait limit (`MAX_WAIT`). It reports violations by rule and tracks back-to-back transfers. Tie `err` low on links without an error response.

## Verification

| Testbench | Checks in this repository |
| --- | --- |
| [`tb_lsu.v`](rtl/tb_lsu.v) | All 256 byte values in both lanes with signed and unsigned loads, aligned halfword loads, byte and halfword stores with readback, odd-address halfword rejection, stalls and stable bus outputs with 0, 1, and 5 wait cycles, and invalid or non-memory operations. |
| [`tb_bus_checker.v`](rtl/tb_bus_checker.v) | 10,000 seeded random transfers and five directed fault cases covering a changed address during a wait, `ready` without a request, invalid byte enables, `err` on a mapped address, and timeout. |

### Run the simulations

Install Icarus Verilog and make `iverilog` and `vvp` available on your `PATH`. From the repository root, run these commands in PowerShell.

```powershell
iverilog -g2005 -I rtl -s tb_lsu -o tb_lsu.vvp rtl/lsu.v rtl/tb_lsu.v
vvp tb_lsu.vvp

iverilog -g2005 -I rtl -s tb_bus_checker -o tb_bus_checker.vvp rtl/bus_checker.v rtl/tb_bus_checker.v
vvp tb_bus_checker.vvp
```

Check the final standalone `PASS` or `FAIL` line for each bench. The checker test deliberately prints `BUSCHK` diagnostics during fault injection. The simulations generate `tb_lsu.vcd` and `tb_bus_checker.vcd`, which you can open in a VCD viewer. [Archived waveforms and reports](docs/)

## Synthesis and physical implementation

Use [`rtl/lsu.v`](rtl/lsu.v) as the synthesis top and add `rtl/` to the include path for [`rv16_defs.vh`](rtl/rv16_defs.vh). Keep the protocol checker and testbenches in the simulation file set. For a generic Yosys synthesis and resource summary, run the following from the repository root.

```powershell
yosys -p "read_verilog -Irtl rtl/lsu.v; synth -top lsu; stat"
```

The repository includes FPGA timing and utilization screenshots from the original Vivado work. The archived OpenLane/SKY130 implementation includes a [GDS layout](OpenLane_GDS/lsu.gds), [layout image](docs/RV16_LSU_GDS_layout.jpg), [20 ns constraints](OpenLane_GDS/constraint.sdc), and [run metrics](OpenLane_GDS/lsu_metrics.json). The saved metrics report 314 standard cells, a 14,400 µm² die, and approximately +9.75 ns worst setup slack. The archived ASIC run used a clock wrapper. Reproducing that run requires the original wrapper and flow configuration.
