---
title: "Analog VTX Controller for Spektrum Radios"
description: "An ESP32-C3 box that translates the VTX settings from a Spektrum radio into SmartAudio or IRC Tramp commands, so you can change an analog video transmitter's band, channel, and power from the radio, with no flight controller."
pubDate: "2026-12-31"
heroImage: "./install-2.png"
badge: "Complete"
tags: ["hardware", "rc", "fpv", "embedded", "esp32"]
---

## Overview

Spektrum radios have a VTX menu. You can set the band, channel, power, and pit mode on the transmitter,
and the receiver sends those settings down the wire. Something on the other end must understand them.
On a quad that something is usually a Betaflight flight controller. On a fixed-wing, a foam trainer, or anything else
without a flight controller, nothing is listening.

Spektrum made a few analog video transmitters that understood these commands natively, such as the SPMVT1000.
They are all discontinued.

I built a translator. The **SpektrumVTXController** sits between a Spektrum receiver and an analog FPV video transmitter.
It reads the VTX settings the radio sends and translates them into **SmartAudio** or **IRC Tramp**, the two protocols
nearly every analog VTX understands. Change the channel on the radio, and the VTX follows.

The project is open source under GPL-3.0-or-later:
[github.com/chaoticbrain/SpektrumVTXController](https://github.com/chaoticbrain/SpektrumVTXController)

![Controller installed in a foam airplane, next to the VTX and camera](./install-2.png)

## Features

### Works with most Spektrum receivers
- **SRXL2 receivers:** full two-way link. The VTX settings go back to the radio as telemetry.
- **DSMX and DSM2 satellites:** listen only. The controller can be Y-tapped onto a satellite's data wire that already
  feeds a receiver or flight controller, the same way Spektrum's own SPMVT1000 VTX was wired.
- **Auto-detection:** the controller listens for half a second at power-up and determines which kind of receiver is on the wire.

### Works with most analog VTXs
- SmartAudio v1, v2, and v2.1
- IRC Tramp
- OpenVTX and HDZero (MSP) are planned.

After every change, the controller reads the VTX settings back and retries until they match.
It also re-reads the VTX about once a second, so a VTX that is plugged in or powered up later is picked up on its own.

The project includes ready-made profiles for the VTXs I tested: AKK Race Ranger, Eachine Nano V2, the older Emax EZ Pilot Pro
VTX, IRC Tramp Panda, Matek VTX-HV, and Pandarc Mini X.

### Onboard OLED
A 72×40-pixel OLED shows what the VTX *reports*, not what was asked for: band, channel, frequency, power,
whether the VTX is answering, pit mode, and the receiver link. After power-up, it shows where the VTX actually is.
It also shows whether a change took effect.

The screen turns itself off after a minute to save power and avoid burn-in. Any VTX change, from the radio or the web UI, turns it
back on for one minute.

![OLED status screen: Raceband 2, 5695 MHz, VTX OK, satellite linked, Wi-Fi off](./install-3.png)

### Wi-Fi web UI
The controller runs its own hotspot, and the web UI is at `http://srxl-vtx-ctrl.local`. From the web UI you can:
- Watch the VTX's reported settings live, and see whether it accepted the last change
- Edit the frequency table (5 bands × 8 channels)
- Map Spektrum's power levels (0–7) to the values your VTX expects
- Import a **Betaflight VTX table**, which fills in the frequency table and power map in one step
- Export the config as a backup, or to copy it to another controller
- Change the VTX from the web UI, without the radio

<div class="image-row">

![VTX tab of the web UI](./vtx-screen.png)
![Frequency table on the CONFIG tab](./config-frequencies.png)
![Power level mapping](./config-power-levels.png)

</div>

### Wi-Fi turns itself off in flight
Wi-Fi and the Spektrum receiver both use 2.4 GHz, and they sit centimeters apart. Once the receiver link has been up
for 3 seconds, the controller shuts Wi-Fi off completely. Holding the boot button for 2 seconds turns it back on.

### Flash it from your browser
No toolchain is needed. Plug the board into USB, open the
[browser installer](https://chaoticbrain.me/SpektrumVTXController/) in Chrome or Edge, and click **Install**.
Every firmware change merged into the project builds a new release automatically.

## Hardware

The controller is built on an off-the-shelf **ESP32-C3 "supermini" with a built-in 0.42" OLED**.
The board is sold on AliExpress, so no custom PCB is needed.

- Receiver: GPIO0 + GPIO1, bridged onto the single SRXL2/satellite wire
- VTX: GPIO20 + GPIO21, bridged onto the single SmartAudio/Tramp wire
- Power: **5 V only** (or a clean 3.3 V). Never battery voltage.

I moved the VTX pins to GPIO20/21 late in the project so both buses leave the board as neat pairs on the same
side of the header.

On the board, the pins of each pair are soldered together: GPIO0 to GPIO1 for the receiver, and TX to RX for the VTX.
The header pins are bent flat so the connectors sit low in the case.

<div class="image-row">

![ESP32-C3 supermini in the bottom of the case, with GPIO0/1 and TX/RX bridged](./board-in-case.png)
![Back of the board, with the header pins bent flat](./board-back.png)
![The closed case, with the OLED window and the flex button above it](./case-closed.png)

</div>

I designed a 3D-printed case for it in FreeCAD. It has openings for standard 2.54 mm Dupont (servo) connectors, so the receiver
and VTX leads plug straight in. Each opening is labeled **R** (receiver), **V** (VTX), **-** and **+**.

A flex button is printed into the lid, over the board's boot button. A short press cycles through the screens, and a
2-second hold turns Wi-Fi on or off. The reset button is not exposed outside the case.

![Satellite data wire spliced to the controller with a Dupont joint](./install-1.png)
![OLED Wi-Fi screen: Wi-Fi off, hold button 2 s](./install-4.png)

## Design Process

This project was mostly a lesson in how many ways a single-wire serial bus can go wrong.

### SRXL2: nobody spoke first

On an AR630+ receiver, the bus stayed completely silent. Comparing my code against Spektrum's reference library
turned up three problems at once:
- My CRC was seeded wrong and skipped the sync byte, so every frame failed the check. My unit test compared the function with
  itself, so it passed anyway.
- In SRXL2, only a device whose ID ends in 0 sends the first handshake. Both the receiver and my controller were waiting
  for the other one to talk.
- My TX pin was push-pull, so it held the shared wire high and fought the receiver's replies.

Once all three were fixed, the receiver linked on the first try.

Then I found that the ESP32's own `printf` and system logs were still going out on UART0, which is the receiver wire.
Wi-Fi error messages were landing in the SRXL2 stream. All logging now goes over USB only.

Later I moved the receiver link into its own FreeRTOS task. Waiting up to 200 ms for a VTX reply was long enough for
receiver bytes to overflow the buffer and for telemetry polls to go unanswered.

### SmartAudio: one stop bit

The first real VTX, an Emax from an EZ Pilot Pro, answered every request, but the bytes came back unreadable.
I simulated the UART bit timing against every possible setting and found exactly one match: the VTX was sending a valid
reply with **one stop bit**, while the SmartAudio spec says two. STM32 chips, and therefore Betaflight, only check the first
stop bit, so they never notice. The ESP32 checks both. The fix sends with two stop bits and switches the UART to one
stop bit to receive.

Even with clean bytes, my parser would still have rejected the reply. I had misread the length field, and my tests were
built on the same wrong assumption. They now use the example frames from the spec itself.

### Open-drain, or the VTX cannot talk

No IRC Tramp VTX ever answered my driver. The log showed my own echo every time, so the wiring was fine. The VTX could
not get its reply onto the wire.

The problem was the same as on the receiver side. With TX in push-pull, the ESP32 holds the shared wire hard high, and a
small VTX cannot pull it low against that. The Emax was strong enough to win the fight, so SmartAudio had appeared to work.
Switching the TX pin to open-drain made both Tramp VTXs answer on the first try.

The AKK Race Ranger needed one more step. It replied once the wire was released, but some bits came back corrupted.
The same bytes were corrupted the same way every time. I tested each pull resistor setting on the bench:

| ESP32 internal pull | Valid replies |
|---------------------|---------------|
| none                | 5 / 5         |
| pull-up             | 0 / 6         |
| pull-down           | 0 / 6         |

The fix was to turn both pulls off. The AKK also needs battery voltage. On 5 V, its regulator runs below its range and
the replies get far noisier. That was not a code problem, but it cost hours of debugging.

### R7 is not F8

Raceband channel 7 and Fatshark channel 8 are both 5880 MHz. Early on I only tracked frequency, so asking for R7 put the VTX on F8.
The RF output was the same, but the channel number was wrong. Since the frequency table can be edited, any two entries could collide.
The controller now carries the band and channel along with the frequency, all the way to the VTX.

### Testing without hardware

Most of the logic (the SRXL2 and satellite parsers, the SmartAudio and Tramp framing, the retry logic, the screen
and Wi-Fi rules) lives in small libraries that do not touch the hardware. More than 200 unit tests run on my laptop
with no board attached. A mock server serves the real web UI with a fake controller behind it.
I also used it to make the screenshots on this page.

## Lessons Learned

- **Single-wire buses need open-drain TX.** A push-pull pin idling high overpowers almost any device on the other end.
- **"Works in Betaflight" does not mean "follows the spec."** STM32 UARTs are forgiving in ways the ESP32 is not.
- **A test that checks a function against itself proves nothing.** Test against known values from the spec.
- **Measure instead of guessing.** The pull resistor table above came from the bench, not from what I thought the right
  answer was.
- **Power the VTX the way its maker says.** Some do not communicate reliably below their rated input voltage.

## Next Steps

- MSP output for OpenVTX and HDZero digital VTXs
- Testing with SRXL v1 receivers such as the SPM4649T
