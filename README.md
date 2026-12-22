# Smart Dual-Source Automatic Transfer Switch (ATS) with Priority Load Shedding

Single-phase **230 V RMS, 50 Hz** Automatic Transfer Switch (ATS) model built in **MATLAB/Simulink R2025b** using **Specialized Power Systems (SPS)**. It injects a grid blackout window, monitors grid health via RMS voltage limits, performs break-before-make transfer to a backup source, and sheds/restores non-critical loads with coordination delays[cite: 10, 11].

## Architecture & Scope Results

| Schematic | 4-Channel Scope Output |
| :---: | :---: |
| ![Simulink ATS Circuit Diagram](docs/circuit-diagram.png) | ![ATS Scope Waveforms](docs/scope-waveforms.png) |

## System Overview
* **Fault Injection & Main Grid:** Two `Step` blocks (`0.2 s` blackout, `0.6 s` recovery) combine via `Add` and multiply (`Product`) a `50 Hz` (`230 V RMS`, ~`325.27 V` peak) `Sine Wave` driving the `S` input of the Main Grid source[cite: 10].
* **Sensing & Fault Detection:** `Voltage Measurement` → `RMS (50 Hz Fundamental)` compared against `200 V` (lower) and `250 V` (upper) limits through an `AND` gate to produce `Grid_Status` (`1` = healthy, `0` = fault)[cite: 10].
* **Transfer Switch (Break-Before-Make):** `Grid Contactor` and `Backup Contactor` coordinate Main Grid and Backup Generator (`230 V RMS, 50 Hz`) feeds into the Common AC Bus with delay/gating blocks[cite: 10].
* **Priority Load Shedding:** Critical loads remain on the bus, while non-critical loads route through `Load Shedding Contactor` with a coordination delay (`0.02 s` in the current schematic)[cite: 10].
* **Monitoring:** Four-channel `Scope` logs `Grid_Status`, `Bus Voltage`, `Backup Current`, and `Non-Critical Current` over a `1.0 s` run[cite: 10, 11].

## Observed Timing & Engineering Notes
* **Grid fault window:** `Grid_Status` drops to `0` at `0.2 s` and recovers after `0.6 s`[cite: 10, 11].
* **Switching & coordination lag:** Because of RMS sensing/averaging and transfer/load-shedding delays, backup current picks up shortly after `0.2 s` and non-critical load restoration settles slightly past `0.6 s` (around `0.63–0.65 s` in the captured run)[cite: 10, 11].
* **Model cleanup note:** The current canvas still contains leftover Foundation Simscape blocks (`Solver Configuration` and `Electrical Reference`) in the bottom-left corner—removing them before final sign-off avoids mixed-domain warnings in pure SPS workflows[cite: 10].

## How to Run
1. Open MATLAB R2025b and load `sim/ats_priority_load_shedding.slx`.
2. Confirm `powergui` is set to **Continuous** (or your chosen discrete step) and stop time is `1.0 s`[cite: 10, 11].
3. Press `Ctrl+D` to update the diagram, then click **Run** and open **Scope** to inspect all four traces[cite: 10, 11].

## Repository Contents
* `sim/ats_priority_load_shedding.slx` — Simulink R2025b model
* `docs/circuit-diagram.png` — Block diagram snapshot[cite: 10]
* `docs/scope-waveforms.png` — Simulation waveform capture[cite: 11]
