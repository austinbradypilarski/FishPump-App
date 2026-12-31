# Fish Pump

**Version 1.2.0.** The compiled Raspberry Pi application by Austin Brady Pilarski.

Fish Pump turns your Raspberry Pi, a small relay board and a 12V pump into a Wi-Fi switch for draining an aquarium. Open **http://fishpump.local** (or **http://192.168.1.254**) on your phone, tap **Start**, and the tank drains into the bathtub. The pump turns itself off when the time you picked is up.

**Author:** Austin Brady Pilarski

This repository distributes the compiled application only. The source code is proprietary and is not published here.

## Download

Download **FishPump-linux-arm64.zip** from the [latest release](https://github.com/austinbradypilarski/FishPump-App/releases/latest).

It contains the compiled **fishpump** program for 64-bit Raspberry Pi OS (Bookworm or newer) on a Raspberry Pi 3, 4, 5 or Zero 2 W, plus an installer and the wiring diagram.

## Step 1, every time: remove all fish first

**Remove all fish and aquatic livestock from the tank first.** Move them into a separate container of tank water with a loose cover, before placing the pump in the tank or starting a drain, so no fish can be pulled into or stuck in the pump intake.

## Wire the relay to the Pi

Do this with everything unplugged.

![Wiring diagram: Raspberry Pi pins 2, 6 and 11 to the relay, and the relay to the 12V adapter and pump](wiring.svg)

**Pi to relay board (three female-to-female jumper wires)**

| Raspberry Pi | Relay board | Wire color in the diagram |
|---|---|---|
| **Pin 2** (5V) | **VCC** (may say DC+) | red |
| **Pin 6** (GND) | **GND** (may say DC-) | black |
| **Pin 11** (GPIO17) | **IN** or **IN1** (may say S) | yellow |

**Relay board to pump (12V side)**

| From | To |
|---|---|
| 12V adapter **+** | relay **COM** |
| relay **NO** | pump **red** wire |
| 12V adapter **-** | pump **black** wire, straight through, not via the relay |

- **Finding pin 1:** it is on the inner row, at the end of the header farthest from the USB ports. The outer row, along the board edge, is 2, 4, 6. The inner row is 1, 3, 5. Double-check pin 2 before powering on, because 5V on the wrong pin can damage the Pi.
- **Use NO, never NC.** With the Pi off, the pump must be off. Leave NC empty.
- **Go by the labels** printed on your relay board. COM is usually the middle screw.
- **On a relay board with several relays,** use relay 1 (IN1).
- **Pump polarity matters.** Red is +. A brushless pump wired backwards won't run and can be damaged.
- **Put the pump under water** before running it. It can't move air, and running dry wears it out.

## Install or update on your Raspberry Pi

You need 64-bit Raspberry Pi OS (Bookworm or newer).

1. **Unplug the pump's 12V adapter.** Leave the Pi on.
2. On the Pi, download and unzip the latest release:

       wget https://github.com/austinbradypilarski/FishPump-App/releases/latest/download/FishPump-linux-arm64.zip
       python3 -m zipfile -e FishPump-linux-arm64.zip FishPump
       cd FishPump

3. Install it:

       sudo bash install.sh

   The first time, it runs a short relay test: watch the light next to IN1 and answer the question. When you update, your settings are kept and the test is skipped.
4. Plug in the 12V adapter. **The pump must stay off until you tap Start.** If it starts by itself, unplug the 12V. The pump wire is probably on NC instead of NO.
5. On your phone, open the address it printed.

To just try the page on the Pi with a pretend relay:

       chmod +x fishpump
       ./fishpump --mock --port 8080

To remove Fish Pump: `sudo bash install.sh --uninstall`

## Shutting down

Tap **Shut down** on the page, then confirm. The pump switches off first. Wait until the Pi's green light stops blinking, then unplug the 12V adapter and the Pi. To turn it on again, plug the Pi back in.

The first time, do this with the 12V adapter unplugged and check that the light next to IN1 stays off once the Pi is off. If it comes on, always unplug the 12V adapter before shutting down.

Shutting down stops the pump, not a siphon. If water is still flowing, lift the tub end of the tube above the tank.

## Updates

Once a day Fish Pump asks GitHub whether a newer release exists here, and the page tells you. It never downloads or installs anything by itself. To turn the daily check off, set `UPDATE_CHECK=no` in `/etc/fishpump.conf` and restart with `sudo systemctl restart fishpump`.

## Safety and disclaimer

**Step 1, every time: remove all fish and aquatic livestock from the tank first.** Move them into a separate container of tank water with a loose cover before placing the pump in the tank or starting a drain, so no fish can ever be pulled into or stuck in the pump intake.

**Use at your own risk.** Fish Pump is a DIY project provided "as is", without warranty of any kind, express or implied. Austin Brady Pilarski is not responsible or liable for any harm, injury, or loss to fish, pets, aquatic life, aquariums, electronics, water damage, or property arising from building or using it. You are responsible for safe wiring, keeping electricity away from water, supervising every run, and the well-being of your fish and other animals.

There is no login. Anyone on the same Wi-Fi can start or stop the pump, or shut down the Pi. Do not port-forward it to the internet.

## License

Copyright (c) 2026 Austin Brady Pilarski. All rights reserved.

Fish Pump is proprietary software by Austin Brady Pilarski. You may download and use the compiled application for personal use. You may not redistribute, sell, modify, reverse engineer, or decompile it without written permission from Austin Brady Pilarski.
