# IVI Power Optimization Guidelines

The In-Vehicle Infotainment (IVI) system combines information and entertainment. It includes an integrated head unit, touch display, audio, connectivity modules and a digital instrument cluster. The goal is to derive standard specifications that reduce IVI power draw as battery SoC falls, so that the saved energy extends driving range.

## Guidelines per module

### Display
- Switch the display off while playing radio/audio. It also turns off after a period of inactivity and stays blank unless activated or navigation is running.
- Auto-adjust brightness (auto illumination) when SoC is below a set level.

### Sound
- Stop audio if SoC is very low.
- Fix the volume at an optimum level (30%) so the user can still hear it.
- Switch off noise cancellation.
- Make the premium sound option unavailable.

### Bluetooth
- Stop Bluetooth audio playback.
- Transfer active calls to the phone, avoiding use of the car speakers and microphone.
- Disable the contacts and call-history download button to save CPU and LCD usage.
- Block pairing requests from phones.

### Media
- Turn off the backlight if the LCD is unused for some minutes. The user touches the screen or presses the ON/OFF key to wake it.
- Pause the current media source after 15 minutes without touch or manual song change.
- Disable the song list button to avoid LCD usage.

## SoC-based rules

Rules apply once SoC falls below a threshold, after the user is prompted and agrees.

**Display**

| SoC level | 20-50% | 10-20% | < 10% |
|---|---|---|---|
| Rule | Display off after 10 min of inactivity | Auto-illumination, blue-light filter, display off after 5 min of inactivity | Display off after 30 s of inactivity |

**Sound**: volume fixed at the optimum level (30%) with a power-saver popup. The use case applies below 20% SoC.

**Bluetooth**: stop BT audio with a power-saver popup.

**Media**

| SoC level | 10-20% | < 10% |
|---|---|---|
| Rule | Disable song-progress animation, menu options and premium sound settings | Pause and disable media |

## Evaluation method

For each module, energy was measured over 1 hour at each starting level (brightness or volume). The module was then put into its optimized state, and the saving was computed as `E_saving = (E_initial - E_final) / E_initial`. Tests used an IVI head unit, a speaker dummy box and a programmable power supply.

## Measured energy results

**Display** (display turned off)

| Initial brightness (%) | E_initial (Wh) | E_final (Wh) | Saving (%) |
|---:|---:|---:|---:|
| 100 | 18.830 | 13.917 | 26.088 |
| 80 | 17.772 | 13.741 | 22.684 |
| 60 | 16.590 | 13.544 | 18.359 |
| 40 | 15.535 | 13.368 | 13.947 |
| 20 | 14.202 | 13.146 | 7.439 |

**Sound** (volume set to 30%)

| Initial volume (%) | E_initial (Wh) | E_final (Wh) | Saving (%) |
|---:|---:|---:|---:|
| 70 | 22.252 | 15.330 | 31.107 |
| 60 | 17.885 | 15.330 | 14.286 |
| 50 | 15.553 | 15.330 | 1.433 |
| 40 | 15.406 | 15.330 | 0.493 |

**Bluetooth** (audio stopped)

| Initial volume (%) | E_initial (Wh) | E_final (Wh) | Saving (%) |
|---:|---:|---:|---:|
| 60 | 20.300 | 15.169 | 25.275 |
| 50 | 17.941 | 15.169 | 15.450 |
| 40 | 16.562 | 15.169 | 8.410 |
| 30 | 15.764 | 15.169 | 3.774 |
| 20 | 15.512 | 15.169 | 2.211 |
| 10 | 15.442 | 15.169 | 1.767 |

**Media** (playback paused)

| Initial volume (%) | E_initial (Wh) | E_final (Wh) | Saving (%) |
|---:|---:|---:|---:|
| 70 | 80.110 | 61.380 | 23.379 |
| 60 | 64.386 | 57.449 | 10.772 |
| 50 | 55.994 | 55.351 | 1.147 |
| 40 | 55.465 | 55.219 | 0.442 |
| 30 | 55.188 | 55.150 | 0.068 |
| 20 | 55.238 | 55.162 | 0.136 |
