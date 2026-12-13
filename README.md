# Adaptive Telemetry Processing RTL Prototype (TCC)

A modular Verilog prototype exploring adaptive precision, delta encoding, and packetized industrial telemetry. MATLAB generates synthetic pressure, flow, and vibration signals, drives Icarus Verilog simulations, and inspects the resulting traces and packets.

**Current status: RTL simulation prototype.** T
## What is implemented

The active datapath in [`rtl/tcc_top.v`](rtl/tcc_top.v) connects six processing stages:

| Stage | Source | Implemented behavior |
| --- | --- | --- |
| 1. Edge analytics | [`edge_analytics.v`](rtl/edge_analytics.v) | Sliding-window statistics and threshold-controlled precision selection, with a configuration override. |
| 2. Quantisation | [`quantiser.v`](rtl/quantiser.v) | Signed arithmetic right shifting, including a zero-shift bypass. |
| 3. Delta encoding | [`dptc_encoder.v`](rtl/dptc_encoder.v) | Previous-sample delta generation, width selection, and an initial absolute-sample indicator. |
| 4. Byte packing | [`bit_packer.v`](rtl/bit_packer.v) | Variable-width accumulation, byte output, and chunk-boundary tracking. |
| 5. Packet framing | [`ccsds_framer.v`](rtl/ccsds_framer.v) | Prototype framing with APID and sequence fields, timestamp and mode metadata, payload buffering, and CRC-16 generation. |
| 6. Output buffering | [`fifo_sync.v`](rtl/fifo_sync.v) | Synchronous FIFO storage with occupancy, watermark, and overflow signals. The top-level instance stores each output byte together with its packet-end flag. |

The top-level module exposes a 16-bit input and an 8-bit output using `s_axis_*` and `m_axis_*` signal names, plus threshold configuration and status ports. These are stream-style interfaces; full AXI-Stream behavior under stalls has not been established. There is no implemented AXI-Lite register interface or embedded processor in this top-level design.

The intended application is to explore how precision selection, encoding, and buffering interact in a telemetry datapath. The current demonstration uses generated sensor data, not a connection to an operating SCADA installation or physical sensors.

### Experimental encryption module

[`rtl/ascon128a_core.v`](rtl/ascon128a_core.v) and [`tb/tb_ascon128a.v`](tb/tb_ascon128a.v) contain a standalone experimental Ascon-128a implementation and example stimulus. The integrated top-level passes packet bytes directly to the FIFO without encryption. The standalone bench prints ciphertext and tag values but does not automatically compare them with known-answer vectors. Cryptographic correctness and integration are not established.

## Simulation workflow

The supplied MATLAB workflow can:

- Generate synthetic pressure, flow, and vibration scenarios, including injected disturbances.
- Run a selected stimulus stream through the Verilog simulation.
- Record cycle-level internal signals, packet bytes, packet boundaries, and FIFO status.
- Display the traces and inspect packet headers and CRC values.

The MATLAB packet parser does **not** decompress the payload or reconstruct the input samples. A CRC pass checks agreement with the parser's CRC calculation; it does not establish sample recovery or protocol compliance.

The demonstration also uses stimulus fault labels to force detail mode through `cfg_force_detail`. That exercises the override path. Tests of automatic mode selection must disable this override and evaluate decisions based on the samples alone.

### Requirements

- Icarus Verilog (`iverilog`) and its `vvp` runtime for RTL simulation.
- MATLAB for the supplied stimulus, packet-inspection, and dashboard scripts.
- GTKWave, optionally, for viewing VCD waveforms.
- A shell environment in which the simulation commands are available.

A physical FPGA board is not required for these simulations. On Windows, the dashboard's command wrapper assumes an Ubuntu WSL distribution. Adapt the wrapper in [`matlab/run_interactive_demo.m`](matlab/run_interactive_demo.m) if your environment differs.

### Run the committed stimulus without the dashboard

Run the following from the repository root. New results go into `build/`, leaving the committed demonstration artifacts intact.

```bash
mkdir -p build/sim build/demo

iverilog -g2012 -s tb_tcc_matlab_driven \
  -o build/sim/tcc_demo.vvp \
  rtl/*.v tb/tb_tcc_matlab_driven.v

vvp build/sim/tcc_demo.vvp \
  +STIM=demo/generated/oilrig_pressure.mem \
  +TRACE=build/demo/trace.csv \
  +PACKETS=build/demo/packets.csv \
  +SUMMARY=build/demo/summary.txt \
  +VCD=build/demo/wave.vcd
```

To inspect packets, start MATLAB with the repository as its current directory:

```matlab
addpath('matlab');
packets = decode_tcc_packets('build/demo/packets.csv', ...
    'OutFile', 'build/demo/packet_decode.txt');
```

To view the waveform:

```bash
gtkwave build/demo/wave.vcd
```

### Generate a new synthetic scenario

From MATLAB, with the repository as the current directory:

```matlab
addpath('matlab');
[stimulus, paths] = generate_oilrig_stimulus( ...
    'Channel', 'pressure', ...
    'SampleCount', 4096, ...
    'LeakSeverity', 1.4);
```

The generator writes into `demo/generated/` and may replace existing generated files. Pass the selected stimulus path to the testbench with `+STIM=...`.

### Launch the interactive dashboard

```matlab
addpath('matlab');
run_interactive_demo;
```

The controls generate scenarios, invoke RTL simulation, inspect packets, and open waveforms. Labels such as "Run FPGA Simulation" refer to RTL simulation, not execution on a board. The dashboard uses its own generated-output paths.

[`demo/README_demo.md`](demo/README_demo.md) contains a longer presentation walkthrough. Its descriptions of expected behavior are demonstration goals, not additional verification evidence; use the status and limitations below when interpreting them.

## Verification status and known limitations

Module-level and integration testbench sources are present in [`tb/`](tb/). The repository includes saved traces and logs from example simulation runs. Several benches rely on printed results rather than assertions or a nonzero failure exit, so a completed simulation is not, by itself, a comprehensive pass result.

| Area | Current status and next verification step |
| --- | --- |
| Encoded sample recovery | Per-delta widths and the absolute-sample indication are not serialized by the current packer. Define a recoverable format and implement a decoder before claiming verified lossless compression. Add exact round-trip checks and quantify reconstruction error for lossy operation. |
| Window statistics | The current MAD calculation combines an updated mean with previous-window contents. Align the window and statistic, then compare the RTL against an independent reference, including threshold boundaries. |
| Mode and chunk metadata | The framer receives live analytics mode/Q signals rather than metadata tracked with every encoded sample. Define and verify how mode changes are represented within or between chunks. |
| Automatic mode selection | The demo's fault-label override is separate from detection based on sample values. Test both behaviors independently. |
| Packet format | The current packet-length field excludes the two appended CRC bytes even though they precede the packet-end marker. Resolve that boundary/length definition and add independent expected-packet checks before claiming CCSDS conformance. |
| Buffering and stream handshakes | Stress overlapping chunks, buffer ownership, output stalls, full/empty transitions, and preservation of accepted data. Full AXI-Stream compliance and loss-free operation under arbitrary backpressure are not established. |
| Test automation | Add self-checking reference models, assertions, timeouts, and failure exits. Include reset, boundary, invalid-input, and randomized traffic cases with reproducible seeds. |
| Encryption | Correct and validate the standalone algorithm against the intended version's known-answer vectors before integrating it into the datapath. The current demonstration is unencrypted. |
| FPGA implementation | Synthesis, place and route, timing closure, and physical-board validation remain future work. No achieved device frequency, measured power, or device resource totals are claimed. |

The packer emits at most one byte per cycle, while an input code may contain up to 16 bits. Sustained throughput therefore depends on the data, buffering, and flow control; the project does not establish an unconditional one-sample-per-clock end-to-end rate.


## Development roadmap

1. Define the encoded format and implement a sample decoder with lossless round-trip and lossy-error checks.
2. Correct window-statistic and chunk-metadata alignment, then verify automatic selection independently of overrides.
3. Correct packet formatting and enforce buffer ownership and stream handshakes under backpressure.
4. Turn the directed benches into reproducible, self-checking regressions with explicit failure conditions.
5. Produce synthesis and implementation reports for a named FPGA part, with documented clock and interface constraints.
6. Validate the design on physical hardware when a board is available.
7. Evaluate integration of a separately verified encryption stage.

Possible later architecture extensions include AXI-Lite control, an ARM-host interface, or a small supervisor processor. These are proposals rather than implemented subsystems. The [`clip/tcc_clip.xml`](clip/tcc_clip.xml) descriptor is an integration starting point and must be reconciled with the current top-level ports; it is not evidence of a working LabVIEW/FPGA deployment.

## Repository guide

| Location | Contents |
| --- | --- |
| [`rtl/`](rtl/) | Verilog datapath, top-level integration, and experimental encryption module. |
| [`tb/`](tb/) | Directed module benches, integration benches, and MATLAB-driven stimulus harness. |
| [`matlab/`](matlab/) | Synthetic signal generation, dashboard, and packet-header/CRC inspection. |
| [`demo/`](demo/) | Demonstration instructions and saved simulation artifacts. |
| [`sim/`](sim/) | Saved simulator outputs, waveform files, and small inspection utilities. |
| [`clip/`](clip/) | Preliminary LabVIEW CLIP integration descriptor. |
| [`data_flow.md`](data_flow.md), [`technical_documentation.md`](technical_documentation.md) | Design notes containing additional detail and proposed behavior. Some descriptions exceed the current implementation; the scope and limitations in this README take precedence. |

