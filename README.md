# Battery Power Optimization Dashboard

Battery health monitoring and power optimization for EV dashboards (BMS, SoC/SoH estimation), in collaboration with ARCI Hyderabad.

This repository documents the work done under Prof. Amit Acharyya (Dept. of Electrical Engineering, IIT Hyderabad), including the M.Tech thesis of Aman Nigam (EE21MTECH11011), *FPGA based Design and Implementation of Battery Management System*.

The work has two parts:

1. **FPGA-based Battery Management System (BMS)**: real-time, model-based state estimation running on a ZedBoard Zynq-7000 ARM/FPGA SoC.
2. **Power optimization for the In-Vehicle Infotainment (IVI) system**: SoC-dependent guidelines and use cases for Display, Sound, Bluetooth and Media modules.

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
| Estimation | ZedBoard Zynq-7000 | Runs the Dual SRUKF on the ARM PS with hardware/software co-design on the PL |

**Data string format.** 16 bytes, carrying voltage and current, e.g. `V3.4044 0.46IF`. This means 3.4044 V and 0.46 A. The ZedBoard sends `1` to request a sample, the Arduino replies with the string, and the ZedBoard parses it into voltage and current.

![UART data flow](docs/images/uart-data-flow.png)

The Xilinx SDK terminal (left) shows the ZedBoard receiving a sample and computing SoC, SoH, SoP and SoF. The Arduino serial monitor (right) shows the transmitted strings.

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

In an EV, small power savings from non-drive loads can add extra range in battery-saving mode. This part defines power optimization scenarios for the IVI system at different battery SoC levels. See [docs/ivi-power-optimization.md](docs/ivi-power-optimization.md) for the full guidelines.

| Module | Example guidelines |
|--------|--------------------|
| Display | Turn the display off during audio/radio; auto-brightness at low SoC |
| Sound | Fix volume at an optimum level (30%); disable noise cancellation and premium sound; stop audio at very low SoC |
| Bluetooth | Stop BT audio; transfer active calls to the phone; block new pairing requests |
| Media | Pause media after 15 min of inactivity; disable the song list |

Energy savings were computed for each module over 1 hour of use, starting from different initial brightness or volume levels (`E_saving = E_initial - E_final`). Use cases are triggered at SoC thresholds such as below 20% for Sound and below 10% for Media.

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
