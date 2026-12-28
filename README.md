# Antminer S9 Homelab Build: Firmware Recovery, Hardware Isolation, and Fleet Telemetry

**Status:** Active Lab Build (To Be Continued, Awaiting Replacement PSU)

## Project Goal
I bought a used Bitmain Antminer S9 to build a hands-on data center diagnostics lab from scratch. My objective is to flash Braiins OS+ so I can safely underclock the miner for a residential 120 V circuit, isolate it on a segmented subnet for security, monitor live fleet telemetry using BTC Tools and Foreman, and document real troubleshooting workflows from the ground up.

---

## 1. Network Segmentation and Initial Boot Failure
Before powering on the miner, I connected its Ethernet port to a dedicated travel router configured on an isolated `192.168.10.0/24` subnet, keeping lab traffic completely separated from my main home Wi-Fi network. I assigned the miner a static IP address (`192.168.10.176`) so I would have a consistent endpoint for web portal access and subnet scans.

On initial startup with the stock firmware, the miner threw a `Chain [J6] has 0 ASIC` error, and the 18-pin data ribbon cables on `J6` and `J8` repeatedly generated fault codes. Because the unit came with outdated factory firmware, I decided to bypass the internal NAND flash and boot Braiins OS+ directly from an 8 GB microSD card.

### Bypassing Boot Lock with the JP4 Jumper
At first, the control board refused to boot from the 8 GB microSD card. After inspecting the `AntMiner_ControlBoard_XC7Z010_V1.3` layout, I powered down the unit, pulled the front faceplate off the chassis, unplugged all `J` connectors from the control board, and slid it out to inspect for physical damage and check the boot configuration pins.

The board showed no burn marks or blown components. To enable microSD boot mode, I moved the **JP4 jumper cap** over by one pin position, reassembled the control board, and booted directly into Braiins OS+.

![Antminer Control Board JP4 Pin Header](images/control_board_jp4.png)
*Control board layout (`XC7Z010_V1.3`) showing the JP4 boot jumper pins (top left) adjusted to enable microSD boot.*

---

## 2. Baseline Braiins OS+ Configuration and Subnet Discovery
Once Braiins OS+ loaded, I logged into the web interface using the default `root` credentials and immediately navigated to **Configuration -> Performance** to cap the miner at **350 W**. Setting a strict power ceiling kept thermal output and amperage draw safe while I diagnosed the hashboards.

Next, I launched **BTC Tools v1.3.4** on my workstation, updated the scanner IP range to match my isolated travel router subnet (`192.168.10.0-255`), and ran a network scan. BTC Tools immediately discovered the miner at `192.168.10.176`, confirming clean Layer 2/Layer 3 reachability across the isolated VLAN/subnet.

![Initial Braiins OS+ 350 W Configuration](images/braiins_initial_350w.png)
*Initial Braiins OS+ dashboard showing the 350 W power limit configured prior to hashboard isolation.*

---

## 3. Hashboard Isolation and Log-Level Diagnostics
Even with Braiins OS+ running, the miner cycled its fans loudly for five seconds before going quiet, reporting `0 H/s` and `0 W`. Pulling the live `BOSMINER` system log revealed the exact failure loop:

```text
INFO bosminer_am1_s9::hashchain: Starting chip enumeration
INFO bosminer_am1_s9::power: Disabling voltage
ERROR bosminer_am1_s9: Chain 6 start failed: Enumeration: no chips detected on the current chain
INFO bosminer_am1_s9: Retrying chain 6 start...
