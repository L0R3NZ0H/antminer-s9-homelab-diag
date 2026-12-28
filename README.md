# Antminer S9 Hardware Diagnostics Lab: Firmware Recovery, Hashboard Isolation, and PSU Root-Cause Analysis

**Status:** Phase 1 Complete (Concluded at Power Supply 12 V Rail Failure Diagnosis)

## Project Overview
I acquired a used Bitmain Antminer S9 to build a practical, hands-on ASIC troubleshooting and fleet monitoring lab from scratch. My goal was to bypass outdated stock firmware with Braiins OS+, safely underclock the miner for a residential 120 V circuit, isolate the unit on a segmented subnet for security, verify live telemetry through BTC Tools, and document every diagnostic step just like a production data center ticket.

---

## 1. Network Isolation and Initial Boot Failure
Before energizing the miner, I connected its Ethernet interface to a dedicated travel router running an isolated `192.168.10.0/24` subnet, keeping all lab traffic segmented away from my primary home Wi-Fi network. I assigned the miner a static IP address (`192.168.10.176`) so I would have a predictable endpoint for web management, log pulls, and network scans.

During the first boot on stock firmware, the miner reported a `Chain [J6] has 0 ASIC` fault, while the 18-pin data ribbon cables on `J6` and `J8` repeatedly threw communication errors. Because the control board was running legacy factory firmware, I chose to bypass the internal NAND flash and boot Braiins OS+ directly from an 8 GB microSD card.

### Bypassing Boot Lock via the JP4 Jumper
Initially, the control board ignored the 8 GB microSD card and failed to boot. After referencing the `AntMiner_ControlBoard_XC7Z010_V1.3` board layout, I disconnected AC power, removed the front chassis faceplate, unplugged all `J` ribbon and power connectors from the control board, and slid the board out to inspect for physical damage and locate the boot jumper pins.

The PCB showed no scorched traces, bulging capacitors, or heat damage. To force microSD boot mode, I shifted the **JP4 jumper cap** over by one pin position, reinstalled the control board, and successfully booted into Braiins OS+.

![Antminer Control Board JP4 Pin Header](images/control_board_jp4.png)
*Control board (`XC7Z010_V1.3`) showing the JP4 boot configuration header (top left) adjusted to enable microSD boot.*

---

## 2. Baseline Power Capping and Subnet Discovery
Once Braiins OS+ came online, I logged into the web console using the default `root` credentials and went straight to **Configuration -> Performance** to set a strict **350 W** power limit. Capping power early kept thermal output and current draw low while I traced the hashboard faults.

Next, I opened **BTC Tools v1.3.4** on my workstation, updated the scanner IP range to match my travel router subnet (`192.168.10.0-255`), and ran a sweep. BTC Tools immediately identified the miner at `192.168.10.176`, confirming clean Layer 2 and Layer 3 connectivity across the isolated network.

---

## 3. Log-Level Diagnostics and Hashboard Isolation
Even with Braiins OS+ loaded, the miner spun its fans up to full speed for roughly five seconds before going quiet, displaying `0 H/s` and `0 W` on the dashboard. Inspecting the live `BOSMINER` log revealed the exact enumeration loop:

```text
INFO bosminer_am1_s9::hashchain: Starting chip enumeration
INFO bosminer_am1_s9::power: Disabling voltage
ERROR bosminer_am1_s9: Chain 6 start failed: Enumeration: no chips detected on the current chain
INFO bosminer_am1_s9: Retrying chain 6 start...
