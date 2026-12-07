# mini_soc: a small Verilog SoC

A minimal system-on-chip in Verilog. It shows how separate IP blocks (a counter, an ALU and a multiplexer) are written as modules and connected in a top-level design. It is simulated with Verilator and viewed in GTKWave.

## Block diagram

```mermaid
flowchart LR
    CLK([clk]) --> CNT
    RST([rst]) --> CNT
    CNT["<b>counter</b><br/>4-bit up-counter"]
    CNT -- "count[3:2] → a" --> ALU
    CNT -- "count[1:0] → b" --> ALU
    CNT -- "count[3:2] → in0" --> MUX
    ALUSEL([alu_sel]) --> ALU
    ALU["<b>alu</b><br/>2-bit<br/>0: a + b<br/>1: a − b"]
    ALU -- "alu_out → in1" --> MUX
    MUXSEL([mux_sel]) --> MUX
    MUX["<b>mux2x1</b><br/>2-bit<br/>0: in0<br/>1: in1"]
    MUX --> OUT([soc_out 1:0])
    subgraph SOC [mini_soc]
        CNT
        ALU
        MUX
    end
```

## Modules

| File | Module | What it does |
|---|---|---|
| `counter.v` | `counter` | 4-bit synchronous up-counter, synchronous active-high reset |
| `alu.v` | `alu` | 2-bit combinational ALU: `sel = 0` add, `sel = 1` subtract (result wraps modulo 4) |
| `mux2x1.v` | `mux2x1` | 2-bit 2:1 multiplexer |
| `mini_soc.v` | `mini_soc` | Top level: counter feeds the ALU, ALU and counter feed the mux |
| `mini_soc_tb.v` | `mini_soc_tb` | Directed-stimulus testbench, writes `dump.vcd` |
| `run.sh` | | Build, run and open the waveform in one command |

## Top-level ports (`mini_soc`)

| Port | Dir | Width | Description |
|---|---|---|---|
| `clk` | in | 1 | Clock |
| `rst` | in | 1 | Synchronous reset, active high |
| `alu_sel` | in | 1 | ALU operation: 0 = add, 1 = subtract |
| `mux_sel` | in | 1 | Output select: 0 = counter upper bits, 1 = ALU result |
| `soc_out` | out | 2 | SoC output |

## How the data flows

- The counter's upper two bits `count[3:2]` are ALU input `a`, and its lower two bits `count[1:0]` are input `b`.
- `soc_out` shows either `count[3:2]` (`mux_sel = 0`) or `a ± b` (`mux_sel = 1`).

## Testbench stimulus

Clock period 10 time units (`always #5 clk = ~clk`; no `` `timescale `` is set, so Verilator uses its 1 ps default).

| Time | Event |
|---|---|
| 0 | `rst = 1`, `alu_sel = 0`, `mux_sel = 0` |
| 10 | Reset released, counter starts |
| 30 | `alu_sel = 1` (subtract) |
| 60 | `mux_sel = 1` (output = ALU result) |
| 100 | `alu_sel = 0` (add) |
| 120 | `mux_sel = 0` (output = counter upper bits) |
| 170 | `$finish` |

This walks the output through all four combinations of `alu_sel` and `mux_sel`. The results are checked by reading the waveform in GTKWave. The testbench does not compare outputs automatically.

## Run it

Needs Verilator 5.x (for `--timing`) and GTKWave.

```bash
chmod +x run.sh
./run.sh
```

`run.sh` builds with `verilator --binary --timing --trace -Wall -Wno-fatal` (lint warnings are shown but do not stop the build), runs the simulation (which writes `dump.vcd`) and opens GTKWave.

## Waveform

![mini_soc simulation waveform](waveform.png)

Plotted from `dump.vcd` produced by the Verilator 5.020 run. `count` increments on every rising clock edge after reset. With `mux_sel = 1`, `soc_out` follows `alu_out`: for example, at `count = 3` (a = 0, b = 3) with `alu_sel = 1`, the result is 0 − 3 = 1 (mod 4).
