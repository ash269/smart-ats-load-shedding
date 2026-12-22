# Smart Automatic Transfer Switch (ATS) with Priority Load Shedding

This is a single-phase **230 V RMS, 50 Hz** Automatic Transfer Switch (ATS) model built in **MATLAB/Simulink R2025b** using **Specialized Power Systems (SPS) Library**. It injects a "grid blackout"/"fault", monitors grid health via RMS voltage limits, performs break-before-make transfer to a backup source, and sheds/restores non-critical loads with transportation delays.

## Model & Scope Results

| Schematic | 4-Channel Scope Output |
| :---: | :---: |
| ![Simulink ATS Circuit Diagram](imgs/simulink_model.png) | ![ATS Scope Waveforms](imgs/output-waveforms.png) |

## System Overview
* **Fault Injection & Main Grid:** Two `Step` blocks (`0.2 s` blackout, `0.6 s` recovery) combined via `Add` and multiply (`Product`) a `50 Hz` (`230 V RMS`, ~`325.27 V` peak) `Sine Wave` driving the `S` input of the Main Grid source.
* **Sensing & Fault Detection:** `Voltage Measurement` → `RMS (50 Hz Fundamental)` compared against `200 V` (lower) and `250 V` (upper) limits through an `AND` gate to generate `Grid_Status` (`1` = healthy, `0` = fault).
* **Transfer Switch (Break-Before-Make):** `Grid Contactor` and `Backup Contactor` coordinate Main Grid and Backup Generator (`230 V RMS, 50 Hz`) respectively and then feeds into the Common AC Bus with transport delay.
* **Priority Load Shedding:** Critical loads remain on the bus, while non-critical loads route through `Load Shedding Contactor` with a transportation delay (`0.02 s` in the current schematic).
* **Monitoring:** Four-channel `Scope` logs `Grid_Status`, `Bus Voltage`, `Backup Current`, and `Non-Critical Current` over a `1.0 s` run.

## Observed Timing & Engineering Notes
* **Grid fault window:** `Grid_Status` drops to `0` at `0.2 s` and recovers after `0.6 s`.
* **Switching & coordination lag:** Because of RMS sensing/averaging and transfer/load-shedding delays, backup current picks up shortly after `0.2 s` and non-critical load restoration settles slightly past `0.6 s` (around `0.63–0.65 s` in the captured run).

## How to Run
1. Open MATLAB R2025b and load `sim/Automatic_Transfer_Switch.slx`.
2. Confirm `powergui` is set to **Continuous** (or your chosen discrete step) and stop time is `1.0 s`.
3. Press `Ctrl+D` to update the diagram and to catch wiring, parameter, or sample-time errors without run, then click **Run** and open **Scope** to inspect all four traces.

## Repository Contents
* `sim/ats_priority_load_shedding.slx` — Simulink R2025b model
* `docs/circuit-diagram.png` — Block diagram snapshot[cite: 10]
* `docs/scope-waveforms.png` — Simulation waveform capture[cite: 11]
