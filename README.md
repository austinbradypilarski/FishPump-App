# Fish Pump

**Version 1.1.0.** The compiled Raspberry Pi application by Austin Brady Pilarski.

Fish Pump turns your Raspberry Pi, a small relay board and a 12V pump into a Wi-Fi switch for draining an aquarium. Open **http://fishpump.local** (or **http://192.168.1.254**) on your phone, tap **Start**, and the tank drains into the bathtub. The pump turns itself off when the time you picked is up.

**Author:** Austin Brady Pilarski

This repository distributes the compiled application only. The source code is proprietary and is not published here.

## Download

Download **FishPump-linux-arm64.zip** from the [latest release](https://github.com/austinbradypilarski/FishPump-App/releases/latest).

It contains the compiled **fishpump** program for 64-bit Raspberry Pi OS (Bookworm or newer) on a Raspberry Pi 3, 4, 5 or Zero 2 W. Python does not need to be installed.

## Step 1, every time: remove all fish first

**Remove all fish and aquatic livestock from the tank first.** Move them into a separate container of tank water with a loose cover, before placing the pump in the tank or starting a drain, so no fish can be pulled into or stuck in the pump intake.

## Install on your Raspberry Pi

1. Copy **FishPump-linux-arm64.zip** to your Pi and unzip it.
2. Make the program runnable and put it in place:

       chmod +x fishpump
       sudo mkdir -p /opt/fishpump
       sudo cp fishpump /opt/fishpump/fishpump

3. Start it once to try it (mock mode uses a pretend relay, so it is safe on any computer):

       /opt/fishpump/fishpump --mock --port 8080

   Then open http://localhost:8080.

4. To run it on the real relay at every boot, create a service with:

       sudo nano /etc/systemd/system/fishpump.service

   and paste this:

       [Unit]
       Description=Fish Pump web switch
       Wants=network-online.target
       After=network-online.target

       [Service]
       ExecStart=/opt/fishpump/fishpump --config /etc/fishpump.conf
       Restart=always
       RestartSec=3
       StateDirectory=fishpump
       WorkingDirectory=/var/lib/fishpump
       AmbientCapabilities=CAP_NET_BIND_SERVICE CAP_NET_ADMIN CAP_NET_RAW

       [Install]
       WantedBy=multi-user.target

   Then run:

       sudo systemctl daemon-reload
       sudo systemctl enable --now fishpump

5. On your phone, open **http://fishpump.local** or the Pi's IP address.

The relay wires to GPIO 17 (physical pin 11) by default. Keep mains power and the 12V adapter away from water, and supervise every run.

## Safety and disclaimer

**Step 1, every time: remove all fish and aquatic livestock from the tank first.** Move them into a separate container of tank water with a loose cover before placing the pump in the tank or starting a drain, so no fish can ever be pulled into or stuck in the pump intake.

**Use at your own risk.** Fish Pump is a DIY project provided "as is", without warranty of any kind, express or implied. Austin Brady Pilarski is not responsible or liable for any harm, injury, or loss to fish, pets, aquatic life, aquariums, electronics, water damage, or property arising from building or using it. You are responsible for safe wiring, keeping electricity away from water, supervising every run, and the well-being of your fish and other animals.

There is no login. Anyone on the same Wi-Fi can start or stop the pump. Do not port-forward it to the internet.

## License

Copyright (c) 2026 Austin Brady Pilarski. All rights reserved.

Fish Pump is proprietary software by Austin Brady Pilarski. You may download and use the compiled application for personal use. You may not redistribute, sell, modify, reverse engineer, or decompile it without written permission from Austin Brady Pilarski.
