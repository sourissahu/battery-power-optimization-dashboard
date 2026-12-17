# Battery Power Optimization Dashboard

Battery health monitoring and power optimization for EV dashboards (BMS, SoC/SoH estimation), in collaboration with ARCI Hyderabad.

## What this project is

An electric vehicle has a limited amount of battery energy. This project tackles that in two connected parts:

1. **Know the battery state accurately (BMS).** A Battery Management System measures a cell's voltage and current and estimates its State-of-Charge (SoC), State-of-Health (SoH), State-of-Power (SoP) and State-of-Function (SoF) in real time. It runs on an FPGA board (ZedBoard Zynq-7000).
2. **Use less energy when the battery is low (IVI power optimization).** The car's infotainment system (display, sound, Bluetooth, media) is a load on the battery. Rules switch off or limit its features as SoC drops, which saves energy and adds driving range.

The SoC from part 1 is what triggers the rules in part 2.

Work done under Prof. Amit Acharyya, Dept. of Electrical Engineering, IIT Hyderabad. It is based on an M.Tech thesis, *FPGA based Design and Implementation of Battery Management System* (June 2023).

**Scope.** The BMS part monitors a single cell. The IVI energy measurements were made on a separate hardware setup: an IVI head unit, a speaker dummy box and a programmable power supply. Source code is not yet in this repository.

| | Part 1: BMS | Part 2: IVI power optimization |
|---|---|---|
| Goal | Accurate real-time battery state estimation | Save energy at low SoC |
| Method | Dual Square-Root Unscented Kalman Filter (Dual SRUKF) | Per-module rules triggered by SoC band |
| Platform | INA219 sensor, Arduino Uno, ZedBoard | IVI head unit, programmable power supply |
| Result | MATLAB, C and FPGA results match the true SoC | Up to about 31% energy saved per module at high starting levels |

## 1. FPGA-based BMS

### Objectives
- Battery monitoring with an accurate, real-time, model-based state estimation algorithm.
- Validation of the algorithm on a ZedBoard Zynq-7000 ARM/FPGA SoC.
- Synchronization between all units of the BMS for reliability.

### Algorithm
State-of-Charge (SoC) is estimated with a **Dual Square-Root Unscented Kalman Filter (Dual SRUKF)** on an electrical equivalent circuit model of the cell (Dutt, Chodisetti and Acharyya, ISCAS 2020). Model-based estimation was chosen over Coulomb counting, OCV and impedance methods, and over neural-network/fuzzy approaches. It is accurate and has a lower computational cost than data-driven techniques.

### System architecture

![System architecture](docs/images/system-architecture.jpeg)

| Stage | Component | Role |
|-------|-----------|------|
| Sensing | INA219 current/voltage monitor | Measures cell voltage and current (0-26 V, calibration registers, I2C) |
| Acquisition | Arduino Uno | Reads the INA219 over I2C and formats a 16-byte data string |
| Link | UART, 115200 baud | Arduino to ZedBoard via PMOD JA, using the AXI UART Lite IP |
| Estimation | ZedBoard Zynq-7000 | Dual SRUKF with hardware/software co-design. Only `QRD12D` and the 6D triangularization run in the FPGA fabric (PL). The rest runs on the ARM processing system (PS) |

**Data string format.** 16 bytes, carrying voltage and current, e.g. `V3.4044 0.46IF`. This means 3.4044 V and 0.46 A. The ZedBoard sends `1` to request a sample, the Arduino replies with the string, and the ZedBoard parses it into voltage and current.

![UART data flow](docs/images/uart-data-flow.png)

The Xilinx SDK terminal shows the ZedBoard receiving a sample and computing SoC, SoH, SoP and SoF.

### Results

**Validation.** SoC from the MATLAB model, the C implementation and the FPGA implementation were compared against the true SoC over about 12,900 samples. The curves overlap closely.

![SoC comparison](docs/images/soc-comparison.png)

The battery voltage profile used for validation:

![Voltage profile](docs/images/battery-voltage-profile.jpeg)

**Software profiling (Xilinx SDK).** `rot_12D` dominates the runtime at about 74%, followed by `vec_12D` at about 14%. These are the main targets for hardware acceleration and parallelisation.

**FPGA resource utilization (Zynq-7000):**

| Resource | Used | Available | Utilization |
|----------|-----:|----------:|------------:|
| LUT | 20,451 | 53,200 | 38.44% |
| LUTRAM | 100 | 17,400 | 0.57% |
| FF | 15,553 | 106,400 | 14.62% |
| DSP | 8 | 220 | 3.64% |
| IO | 2 | 200 | 1.00% |
| BUFG | 1 | 32 | 3.13% |

**On-chip power:** 1.594 W dynamic (92%) and 0.146 W static (8%). The processing system (PS7) accounts for 94% of the dynamic power.

![Power consumption](docs/images/power-consumption.png)

### Hardware used
Battery cell with a motor load, INA219 sensor, Arduino Uno, and a ZedBoard (dual Cortex-A9 PS, 85k logic cells, 512 MB DDR3). Tools: Xilinx Vivado and SDK, Arduino IDE and MATLAB.

## 2. IVI power optimization

The In-Vehicle Infotainment (IVI) system is the car's head unit: touchscreen, audio, radio, Bluetooth and media. Its power draw reduces EV range, so the thesis defines rules that restrict it as SoC falls. The driver is prompted first with a power-saver popup and can decline. Full details are in [docs/ivi-power-optimization.md](docs/ivi-power-optimization.md).

| Module | What the rules do |
|--------|-------------------|
| Display | Turn off after inactivity: 10 min at 20-50% SoC, 5 min at 10-20% (plus auto-illumination and blue-light filter), 30 s below 10% |
| Sound | Fix volume at an optimum level (30%), disable noise cancellation and premium sound |
| Bluetooth | Stop BT audio, move active calls to the phone, block new pairing |
| Media | 10-20% SoC: disable progress animation and menus. Below 10%: pause and disable media |

**Measured energy saving** (energy before vs after the rule, from different starting levels):

| Module | Starting level | Energy saved |
|--------|---------------:|-------------:|
| Display off | 100% brightness | 26.1% |
| Display off | 20% brightness | 7.4% |
| Sound to 30% | 70% volume | 31.1% |
| Sound to 30% | 40% volume | 0.5% |
| Bluetooth audio stopped | 60% volume | 25.3% |
| Bluetooth audio stopped | 10% volume | 1.8% |
| Media paused | 70% volume | 23.4% |
| Media paused | 30% volume | 0.1% |

The higher the starting brightness or volume, the more a rule saves.

## Conclusion and future scope
- The Dual SRUKF SoC estimator was demonstrated on the ZedBoard, with synchronization between the BMS units.
- IVI power optimization guidelines and use cases were derived for Display, Sound, Bluetooth and Media.
- Future work: apply the estimation to battery packs, add charge balancing and protection circuits, cloud connectivity, and reduce hardware complexity and timing by exploiting parallelism and redundancy. The longer-term aim is a complete BMS chip for EVs.

## Repository layout
```
README.md
docs/
  ivi-power-optimization.md   IVI guidelines and use-case method
  images/                     figures from the thesis
```
Source code (Arduino, Vivado/SDK and MATLAB) is not yet in this repository.

## References
1. R. Dutt, M. Chodisetti, A. Acharyya, "Real-time and accurate state-of-charge estimation methodology using dual square root unscented Kalman filter," IEEE ISCAS, 2020.
2. H. Aung et al., "Battery Management System With State-of-Charge and Opportunistic State-of-Health for a Miniaturized Satellite," IEEE Trans. Aerospace and Electronic Systems, vol. 56, no. 4, 2020.
3. Texas Instruments, INA219 Zero-Drift, Bidirectional Current/Power Monitor With I2C Interface (datasheet).
4. Avnet/Digilent, Zynq Evaluation and Development (ZedBoard) Hardware User's Guide.
5. United Nations, Sustainable Development Goals.

## Acknowledgements
Prof. Amit Acharyya (supervisor), the AESICD lab members at IIT Hyderabad, and ARCI Hyderabad.
