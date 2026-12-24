# Light box

A sound-reactive 8×32 LED sign running [WLED](https://kno.wled.ge/). This repo is everything you need to fix it, re-flash it, or change it.

![Front of the finished sign](media/front.jpg)

<img src="media/demo.gif" alt="The sign running a name, patterns and a clock" width="480">

## Buttons

<img src="media/switches.gif" alt="Clicking the two switches" width="480">

[Watch with sound](media/switches.mp4) to hear the clicks.

| Button | Click | Hold | Double click |
| --- | --- | --- | --- |
| Left | On / off | Brightness down | Previous palette |
| Right | Next preset | Brightness up | Next palette |

**Keep the dummy button 0.** The real buttons are WLED buttons 1 and 2. Button 0 sits on GPIO21, which has nothing connected, because a long hold on button 0 can factory-reset WLED.

## What's inside

| Part | Details |
| --- | --- |
| Controller | ESP32 D1 mini |
| LEDs | WS2812B matrix, 8×32 (256 pixels), with mid-matrix power injection |
| Microphone | INMP441 (I2S) |
| Level shifter | 74AHCT125, turns the ESP32's 3.3 V data signal into 5 V |
| Protection | 3 A inline fuse, 330 Ω data resistor, 1000 µF capacitor |
| Power | 5 V 5 A supply, 5.5×2.5 mm plug |

| Signal | GPIO |
| --- | --- |
| LED data | 16 |
| Mic SCK / WS / SD | 14 / 15 / 17 |
| SW1 / SW2 | 18 / 19 |
| Dummy button 0 (nothing connected) | 21 |

## Inside the box

| Top view | Microphone (for sound reactivity) |
| --- | --- |
| ![Control box from above](media/box-top.jpg) | ![Close-up of the microphone that drives the sound-reactive effects](media/box-closeup.jpg) |

| Inline fuse holder | 5-pin matrix connector |
| --- | --- |
| <img src="media/fuse-holder.jpg" alt="Inline fuse holder pulled out of the box" width="360"> | <img src="media/matrix-connector.jpg" alt="5-pin connector to the matrix" width="360"> |

| Switches | Power jack |
| --- | --- |
| ![The two switches on the side of the box](media/switches.jpg) | ![Panel-mount power jack](media/power-jack.jpg) |

## Schematic

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="hardware/schematic/digital-rgb-dark.svg">
  <img alt="Controller schematic" src="hardware/schematic/digital-rgb.svg">
</picture>

## Wiring

![Wiring diagram](hardware/wiring/wiring.png)

The diagram is generated from `hardware/wiring/wiring.yml` with [WireViz](https://github.com/wireviz/WireViz).

## Before you open the box

- **Unplug the power supply before plugging in USB.** The supply connects straight to the board's USB 5 V pin, so never have both connected.
- Check polarity before reconnecting anything. Swapping 5 V and GND can destroy the pixels.
- Keep the current limit at about 2500 mA (Config → LED Preferences).
- If the sign is completely dead, check the fuse. Replace it only with another 3 A fuse.

## Re-flash and restore

**This means opening the project box:** the USB port is inside it.

You need a USB **data** cable, Chrome or Edge on a computer, and your backup files (`cfg.json`, `presets.json` and any GIFs).

1. Unplug the sign's power supply, open the project box, then connect USB. The port is visible through the clear box, but you can't reach it with the lid on.
2. Go to [install.wled.me](https://install.wled.me/) and install the **Plain** build (it includes sound reactivity).
3. Join the `WLED-AP` Wi-Fi network (password `wled1234`) and open `http://4.3.2.1`.
4. Upload your GIFs at `http://4.3.2.1/edit`.
5. In Config → Security & Updates, restore the presets, then the configuration.
6. Restarting may change the Wi-Fi name to the one in your backup. Passwords aren't in the backup, so set your AP password and home Wi-Fi again (2.4 GHz only).
7. Unplug USB and reconnect the power supply.

No personal backup? Start from the two files in `configuration/template/`. Replace every `[name]`, `[Name]` and `[NAME]` first, then add your Wi-Fi (and location, if you want it) after restoring.

There's a printable card in `docs/quick-start.html`.

## Make it yours

- [What's new in WLED 16](https://learn.adafruit.com/wled-16-what-is-new?view=all): GIFs and pixel art on matrices
- [PixelForge](https://kno.wled.ge/features/pixelforge/): make images and scrolling text in your browser
- [Effects](https://kno.wled.ge/features/effects/) and [presets](https://kno.wled.ge/features/presets/)
- [Matrix and sound-reactive setup](https://jasonwinfield.nz/wled-matrix-displays-and-sound-reactive-effects-setup-in-a-few-minutes/)
- [Colors, effects and presets video](https://www.youtube.com/watch?v=6eCE2BpLaUQ) (older, so the screens look different)
- [JSON API](https://kno.wled.ge/interfaces/json-api/): control the sign from a script. Try it from Python:

```python
import json, urllib.request

SIGN = "http://4.3.2.1"  # or the sign's IP address on your Wi-Fi

body = json.dumps({"on": True, "bri": 80, "seg": [{"fx": 2}]}).encode()  # fx 2 = Breathe
request = urllib.request.Request(f"{SIGN}/json/state", body, {"Content-Type": "application/json"})
urllib.request.urlopen(request)
```

The hardware can also run your own code with FastLED or MicroPython. Back up first.
