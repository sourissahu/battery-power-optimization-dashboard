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

## Use-case evaluation method

For each module, energy use was measured over 1 hour at each initial level (brightness or volume). The module was then moved to its optimized state, and the saving was computed:

```
E_saving = E_initial - E_final
```

| Module | Initial levels varied | Optimized state | SoC trigger |
|--------|----------------------|-----------------|-------------|
| Display | Initial brightness | Display OFF | per guideline |
| Sound | Initial volume | Volume set to 30% | SoC < 20% |
| Bluetooth | Initial level | Optimized state per guideline | per guideline |
| Media | Initial volume | Playback paused | SoC < 10% |

The measured energy-saving plots are in the thesis presentation.
