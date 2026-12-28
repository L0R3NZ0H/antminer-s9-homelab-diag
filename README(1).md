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
```

BOSminer was attempting to initialize the chain, failing chip enumeration, cutting board voltage, and ramping the fans during each retry cycle. I powered the unit completely off at the wall and ran a systematic hardware isolation sequence:

| Test Step | Component Changed | Observation | Diagnostic Conclusion |
| :--- | :--- | :--- | :--- |
| **1. Cable Swap** | Swapped the 18-pin data ribbon on `J6` (keeping the original outer board connected) | Same `Enumeration: no chips detected` error and 5-second fan cycle | Ruled out a single bad data ribbon |
| **2. Port Swap** | Moved the same hashboard ribbon from `J6` to `J7` on the control board | Same `no chips detected` failure on `J7` | Pointed away from a single bad control board port |
| **3. Board Isolation** | Connected the **middle hashboard** to `J6` and checked board power LEDs | Middle board lit up and enumerated all **63 ASIC chips**; both outer boards had zero LED activity | Confirmed the control board, `J6` port, and ribbon were healthy, isolating the board fault to the two outer hashboards |

With the two non-responsive outer hashboards disconnected to eliminate unnecessary electrical load, the single healthy middle hashboard came online cleanly in Braiins OS+:

* **Active Chain:** Chain 6 (`63 / 63` BM1387 ASICs detected, `0` hardware errors)
* **Real Hashrate:** `1.104 TH/s` (`1.113 TH/s` nominal)
* **Board Power Draw:** `176 W` at `9.097 V` and `155 MHz` (`159.4 W/THs` efficiency)
* **Thermals and Cooling:** `45.25 °C` chip temp, `53.50 °C` board temp, fans running quietly at `1,260 / 1,200 RPM` (`1%`)
* **Pool Status:** Alive and submitting accepted shares (`stratum+tcp://stratum.braiins.com:3333`)

![Braiins OS+ Single Hashboard Hashing at 63 ASICs](images/braiins_working_chain6.png)
*Braiins OS+ dashboard confirming all 63 ASIC chips online on Chain 6, hashing at 1.104 TH/s while pulling 176 W.*

I verified the live telemetry inside **BTC Tools v1.3.4**, confirming the scanner picked up the active Braiins OS+ firmware (`2022-09-27`), worker credentials, fan speeds (`1260 / 1260 RPM`), chip temperature (`45-53 °C`), and live hashrate over the `192.168.10.176` static IP.

![BTC Tools Live Subnet Telemetry](images/btc_tools_live.png)
*BTC Tools v1.3.4 confirming live hashrate, temperature, fan RPM, and pool worker status on `192.168.10.176`.*

---

## 4. Finding the Minimum Stable Wattage Floor and Catching a Failing PSU
Once Chain 6 was stable, I tested lower power limits under **Configuration -> Performance** to see how far I could underclock a single S9 hashboard. Dropping the **Power Target** down to `100 W` caused the fans to gradually ramp up again. Because the global power target includes ~15–20 W of control board and fan overhead, a `100 W` cap starved the single hashboard below its ~`176 W` minimum voltage floor (`9.097 V`), causing chips to drop out and trigger fan-speed recovery cycles. Raising the **Power Target** to `200 W` with **Dynamic Performance Scaling (DPS)** disabled restored quiet, steady operation.

Shortly afterward, while preparing to onboard the miner into Foreman, the Antminer S9 suddenly shut off completely on its own while the power supply cooling fan kept spinning. After unplugging the unit to inspect the 6-pin PCIe leads and testing once more, the miner experienced a second identical hard shutdown while the PSU fan remained active.

### Root Cause Analysis
* **Failure Mode:** The power supply's standby circuit kept its internal cooling fan spinning, while the main **12 V DC output rail dropped out under load**, cutting power to both the control board and Chain 6.
* **Systemic Correlation:** This failing 12 V rail also explains why the two outer hashboards showed no LED activity during earlier testing and accounts for a faint burnt electronics smell noticed near the unit.
* **Action Taken:** Immediately disconnected the AC power cord and unclipped all 6-pin PCIe connectors from the control board and hashboard to protect the remaining healthy components from voltage spikes.

---

## 5. To Be Continued: Next Steps
1. **Replace the Power Supply:** Source and inspect a known-good Bitmain `APW3++` or `APW7` 120 V compatible PSU, verify clean 6-pin PCIe connectors, and bring Chain 6 back online at the `200 W` Braiins OS+ profile.
2. **Deploy Foreman Pickaxe:** Install the Foreman Pickaxe collector agent on a host inside the isolated `192.168.10.0/24` travel router subnet.
3. **Configure Automated Fleet Alerts:** Scan `192.168.10.176` into Foreman, verify centralized telemetry graphs, and configure automated trigger rules for high chip temperature (`> 75 °C`) and hashrate drops.
