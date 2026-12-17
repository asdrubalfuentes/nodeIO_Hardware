<div align="center">

# nodeIO_Hardware

**Industrial remote I/O carrier board for the Heltec WiFi LoRa 32 V3: complete, fabrication-ready electronic design (schematic, PCB, BOM, Gerbers, 3D).**

![EasyEDA](https://img.shields.io/badge/EasyEDA-Pro-1D6FDC) ![PCB](https://img.shields.io/badge/PCB-2%20layers%20%C2%B7%2090%C3%9756%20mm-2E7D32) ![I/O](https://img.shields.io/badge/I%2FO-4--20%20mA%20%C2%B7%20DI%20%C2%B7%20relays-455A64) ![RS-485](https://img.shields.io/badge/RS--485-MAX485-607D8B)

[🇪🇸 Español](README.md) · 🇬🇧 **English**

</div>

<p align="center"><img src="3D_PCB1_2026-08-30.png" alt="nodeIO PCB 3D render" width="640"></p>

## ✨ Highlights

- **4 opto-isolated digital inputs**, **4 × 4-20 mA inputs**, **4 relay outputs**, **RS-485** and an isolated 24 V → 5 V supply.
- **Complete fabrication package:** Gerbers + Excellon, BOM with LCSC part numbers, Pick & Place for SMT and a 3D STEP model.
- **Engineering manual** with block-by-block description, calculations, a bring-up procedure and **22 prioritised improvements** for revisions B and C.
- **Honest design review:** known limitations documented together with their impact and fix.

## 🧩 Part of a complete system

This repository is one piece of **AYSAFI's well telemetry and control platform**: LoRa remote I/O, a Modbus gateway, a Siemens LOGO! 9 PLC, touch HMIs and a cloud bridge. Each piece lives in its own repo and all of them honour a single register contract.

```
 Campo / Field                      Planta / Plant                         Nube / Cloud
 ┌─────────────┐   LoRa 915 MHz   ┌───────────────┐  Modbus TCP  ┌──────────────┐
 │ nodeIO  ×8  │ ───────────────► │ nodeIO_master │ ◄──────────► │ LOGO! 9 PLC  │
 │ 4-20 mA, DI │                  │   (gateway)   │              │ / PLC-SIM    │
 │ relés/relays│                  └──────┬────────┘              └──────────────┘
 └─────────────┘                         │ Modbus TCP ──► miHMI / miHMI7
                                         └ MQTT/TLS  ──► broker ──► SCADA / apps
```

| Repo | Role |
|---|---|
| [nodeIO_Hardware](https://github.com/asdrubalfuentes/nodeIO_Hardware) | Remote node carrier board (PCB) **← this repo** |
| [nodeIO](https://github.com/asdrubalfuentes/nodeIO) | LoRa remote node firmware · 4 AI · 4 DI · 4 relays |
| [nodeIO_master](https://github.com/asdrubalfuentes/nodeIO_master) | LoRa ⇄ Modbus TCP/RTU gateway + MQTT bridge |
| [orchetra](https://github.com/asdrubalfuentes/orchetra) | Register contract, PLC logic and system documentation |
| [miHMI](https://github.com/asdrubalfuentes/miHMI) | 2.8" touch HMI (ESP32 CYD, LVGL) |
| [miHMI7](https://github.com/asdrubalfuentes/miHMI7) | 7" touch HMI (ESP32-S3, LVGL) |
| [modbusWEB](https://github.com/asdrubalfuentes/modbusWEB) | Modbus web tool + PLC simulator |

---

## 📘 Technical documentation

Carrier board for **industrial remote I/O** for the
**Heltec WiFi LoRa 32 V3** module (**ESP32‑S3FN8** SoC + **Semtech SX1262** radio).
This repository contains the **electronic design** (schematic, PCB, BOM and
fabrication outputs) of the `NODE-IO-2405` product.

| | |
|---|---|
| **Hardware version** | V1.0 |
| **Schematic** | `SCH_Schematic1_2026-09-09.pdf` (created 2026‑08‑29, updated 2026‑09‑08) |
| **PCB / Gerbers** | `PCB1_2026-08-30` · 89.845 × 55.795 mm · 2 layers |
| **EDA** | EasyEDA Pro / LCEDA Pro (project `Remote_nodeIO_Hardware.eprj`) |
| **Firmware** | [`nodeIO`](https://github.com/asdrubalfuentes/nodeIO) (node) · [`nodeIO_master`](https://github.com/asdrubalfuentes/nodeIO_master) (LoRa↔Modbus gateway) |
| **Electronics manual** | [`MANUAL_ELECTRONICO_nodeIO.en.md`](MANUAL_ELECTRONICO_nodeIO.en.md) — block-by-block description, calculations, bring‑up and **22 prioritised improvements** |

---

## 1. What the board does

A node governed over **LoRa 915 MHz** radio that serves a master and exposes:

- **4 digital inputs**, opto‑isolated (dry contact / 24 V field).
- **4 analog inputs**, **4–20 mA** loop (opto‑isolated).
- **4 relay outputs** (3.3 V logic level to an **external** relay module).
- **1 RS‑485 port** (MAX485, half‑duplex) — used by `nodeIO_master` for Modbus RTU.
- **Isolated supply** 24 V → 5 V (RECOM RI3‑2405S) + alternative 5 V input.
- Local HMI: the module's OLED, 2 user push buttons, PRG push button, LED.

Configuration (LoRa address, channel, relays) is done through the firmware's **WiFi captive
portal**; no hardware changes are needed.

---

## 2. Repository structure

| File / folder | Content | Edit with |
|---|---|---|
| `Remote_nodeIO_Hardware.eprj` | **EasyEDA Pro project** (SQLite database: schematic + PCB + libraries). Source of truth. | EasyEDA Pro / LCEDA Pro — **do not edit by hand or git‑merge** |
| `Remote_nodeIO_Hardware_backup/` | `.zip` snapshots of the project (`v11`…`v93`), exported by the EDA itself | — (history) |
| `SCH_Schematic1_2026-09-09.pdf` | Exported schematic (readable revision) | regenerate when the schematic changes |
| `PCB_PCB1_2026-08-30.pdf` | Exported PCB (layers, drills, dimensions) | regenerate after re‑routing |
| `Gerber_PCB1_2026-08-30_NODEIO_AYSAFI.zip` | **Gerbers + Excellon** for fabrication | regenerate after re‑routing |
| `BOM_Board1_Schematic1_2026-09-08.xlsx` | **BOM** from the schematic (master list) | regenerate when components change |
| `BOM_Board1_PCB1_2026-08-30.xlsx` | BOM from the PCB (must match the schematic one) | regenerate |
| `PickAndPlace_PCB1_2026-08-30.xlsx` | Centroids for **SMT assembly** | regenerate when components move |
| `3D_PCB1_2026-08-30.step` / `*.png` | 3D model and renders for mechanical review / enclosure fit | regenerate |
| `Info_PCB_PCB1_2026-08-30.txt` | PCB summary (size, layers, nets, vias, track length) | regenerate |
| `heltecLora.png` | Footprint / reference of the Heltec module | — |
| `MANUAL_ELECTRONICO_nodeIO.md` | Engineering manual + improvement sheet (Spanish; English: `MANUAL_ELECTRONICO_nodeIO.en.md`) | keep alongside the design |
| `README.md` | This document (Spanish; English: `README.en.md`) | — |

> **About `.eprj`:** it is a binary file (SQLite). Git cannot merge it. Always work
> from a single copy, and before a big change export a snapshot to
> `Remote_nodeIO_Hardware_backup/` (the EDA's *File → Backup* menu).

---

## 3. Design tool

- **EasyEDA Pro** (desktop) or **LCEDA Pro**. Open `File → Open project →
  Remote_nodeIO_Hardware.eprj`.
- Component libraries: the standard LCSC/JLCPCB ones (`Manufacturer Part` and
  `LCSC` are in the BOM). The Heltec module is represented as a **2×18‑pin socket**
  (`H1`, `H2`); it is not soldered directly.

---

## 4. Current specifications (V1.0)

| Parameter | Value | Notes |
|---|---|---|
| PCB dimensions | 89.845 × 55.795 mm | 4 mounting holes |
| Layers | 2 (copper) | 30 vias · 1,458 mm of track |
| Components | 38 (32 top / 6 bottom) | 11 distinct footprints |
| Main supply | **24 V DC ±10 %** (terminal U5) → RI3‑2405S → 5 V | ⚠️ the silkscreen says “12–32 V”; the RI3‑2405S only accepts **21.6–26.4 V** and is **not regulated** — see improvement §9.1 in the manual |
| Alternative supply | 5 V DC (terminal U35) | not isolated; no ORing with the DC‑DC output |
| Galvanic isolation | ~3 kVDC (only through U31) | field ↔ electronics |
| Digital inputs | 4 × LTV‑247 opto, 2K2 series R | active low after the opto; `GPIO38–41` |
| Analog inputs | 4 × 4–20 mA, LTV‑247 opto, 165 Ω *burden* | 20 mA → 3.30 V (exact full scale); `GPIO2–5`, ADC1 |
| Relay outputs | 4 × 3.3 V logic level to a JST‑XH 6P connector (U7) | **no on‑board driver**; `GPIO33/34/45/46` (45/46 are *strapping* pins) |
| RS‑485 | MAX485ED, fixed 120 Ω termination (R16) | data on `GPIO43/44` = **UART0 shared with the CP2102 USB** |
| Radio | SX1262 on the module · 915 MHz / BW125 / SF9 / CR4/5 / sync 0x34 / 14 dBm | default parameters (the portal overwrites them) |
| Field connectors | DB125 2.54 mm pluggable terminals | relays on JST‑XH 2.54 (to be reviewed, §9.13) |
| Test points | 13 (`TP1`…`TP17`) | |

The **complete pin map** and the **calculations** are in
[`MANUAL_ELECTRONICO_nodeIO.en.md`](MANUAL_ELECTRONICO_nodeIO.en.md) §7 and §3–§6.

---

## 5. Regenerating the fabrication outputs

After **any** change to the schematic or the PCB, regenerate the **whole** output set
from EasyEDA Pro and rename it with the date (`YYYY-MM-DD`):

| Output | EasyEDA Pro menu | Target file |
|---|---|---|
| Schematic PDF | Schematic → `File → Export → PDF` | `SCH_Schematic1_<date>.pdf` |
| PCB PDF | PCB → `File → Export → PDF` | `PCB_PCB1_<date>.pdf` |
| Gerbers + drills | PCB → `Fabrication → Gerber output` | `Gerber_PCB1_<date>_NODEIO_AYSAFI.zip` |
| Pick & Place | PCB → `Fabrication → Component placement` | `PickAndPlace_PCB1_<date>.xlsx` |
| BOM (schematic) | Schematic → `Fabrication → BOM` | `BOM_Board1_Schematic1_<date>.xlsx` |
| BOM (PCB) | PCB → `Fabrication → BOM` | `BOM_Board1_PCB1_<date>.xlsx` |
| 3D model | PCB → `View → 3D → Export STEP` | `3D_PCB1_<date>.step` + PNG |
| PCB info | PCB → `View → PCB information` | `Info_PCB_PCB1_<date>.txt` |

Check that the **schematic BOM and the PCB BOM match** (same quantities and references).

---

## 6. Fabrication and assembly

- **PCB:** 2 layers, standard JLCPCB finish and thickness. `Info_PCB` lists size, vias and
  track length.
- **SMT:** 32 components on the top side, 6 on the bottom. Use `PickAndPlace_*.xlsx` +
  `BOM_*_PCB1_*.xlsx`. Parts with an `LCSC` reference in the BOM.
- **THT / manual:** DB125 terminals, JST‑XH connector (U7), module sockets (`H1`/`H2`),
  push buttons, DC‑DC `U31`.
- **Heltec module:** **inserted into the socket** after assembly; it does not go through the oven.
- **Antenna:** connect the 915 MHz antenna **before** powering up (protects the SX1262's
  PA). Keep it away from the DC‑DC and from the enclosure's metal.

---

## 7. Relationship with the firmware

| Repo | Role | Shares with the hardware |
|---|---|---|
| [`nodeIO`](https://github.com/asdrubalfuentes/nodeIO) | LoRa node/responder. Captive portal, `RD/WR/WP/PING` protocol. | `src/io.{h,cpp}` = this board's pin map |
| [`nodeIO_master`](https://github.com/asdrubalfuentes/nodeIO_master) | **LoRa ↔ Modbus** gateway (TCP :502 / RTU RS‑485). | the same `src/io.{h,cpp}`, **byte for byte** |
| [`orchetra/REGISTER_MAP.md`](https://github.com/asdrubalfuentes/orchetra/blob/main/REGISTER_MAP.en.md) | Contract of the Modbus map (MAP A) published by the master | — |

**Hardware ↔ firmware contract:** any pin re‑map in this design **must** be
reflected in `nodeIO/src/io.h` **and** `nodeIO_master/src/io.h` (kept identical by
hand). Today there are inconsistencies documented in the manual (§6 and §9.4): the
schematic's RS‑485 pins do not match what the master's README describes.

---

## 8. Current status and known limitations

V1.0 is **functional for bench / pilot use**. Limitations worth knowing before
deploying in a plant (detail and fix in the manual, §9):

| # | Limitation | Impact |
|---|---|---|
| 9.1 | Input range mislabelled; RI3‑2405S only 21.6–26.4 V and not regulated | Does not start outside 24 V ±10 %; poor 5 V with WiFi peaks |
| 9.2 | Relays 3 and 4 on `GPIO45/46` (*strapping*) | An external relay board can prevent boot/flashing |
| 9.3 | No relay driver or *pull‑down* | Floating outputs during reset → possible “chattering” |
| 9.4 | RS‑485 on UART0 (shared with the CP2102 USB) | Console and bus interfere with each other |
| 9.5 | RS‑485 without idle *bias*; fixed termination | Unreliable multi‑drop bus |
| 9.6 | Analog “isolation” with a phototransistor opto (LTV‑247) | Non‑linear, non‑repeatable 4–20 mA measurement |
| 9.10 | No fuse, reverse‑polarity protection or TVS at the input | Vulnerable in an industrial 24 V environment |

---

## 9. Hardware roadmap

The manual's **22 improvements** grouped into releases. Each item refers to its section
in [`MANUAL_ELECTRONICO_nodeIO.en.md`](MANUAL_ELECTRONICO_nodeIO.en.md).

### Rev B — boot and field blockers
- **§9.1** Isolated DC‑DC with **wide 9–36 V input, regulated** (≥ 5 W).
- **§9.2** Relay outputs off the *strapping* pins → `TPIC6B595` / `74HC595` shift register.
- **§9.3** **On‑board** relay driver (ULN2803A / NMOS + flyback diode + LED) and 100 k *pull‑down*.
- **§9.4** RS‑485 to **GPIO6 / 7 / 26**; debug console on a dedicated UART0 or USB‑CDC.
- **§9.5** RS‑485: 680 Ω *bias*, termination **by jumper**, TVS on A/B.
- **§9.10** Input: PTC/fuse + reverse‑polarity protection (P‑FET) + `SMBJ33A` TVS + DC‑DC caps.
- **§9.18** Fix the `U4`/`U6` silkscreen and mark AI polarity.

### Rev C — accuracy and robustness
- **§9.6** **Linear** analog isolation (`ISO224`/`AMC1200`) or an **isolated I²C ADC** (`ADS1115` + `ISO1540`).
- **§9.7** 150 Ω *burden* + **NAMUR NE43** detection (loop break / over‑range) in firmware.
- **§9.8** External 16‑bit ADC (`ADS1115`) → frees `GPIO2–5`.
- **§9.9** **Constant‑current** DI front end (IEC 61131‑2 Type 1/2/3) + reverse‑polarity protection + RC.
- **§9.11** ORing of the two supply inputs (`LM66100` ideal diode).
- **§9.12** **4‑layer** PCB with a continuous ground plane; antenna keep‑out.
- **§9.13** Field‑grade relay terminals + *creepage/clearance* (or declare SELV).
- **§9.14** TVS on every field terminal + chassis ground terminal.

### Backlog
- **§9.15** More test points + bicolour status LED.
- **§9.16** Input EMC filter (common‑mode choke + X/Y) for CE/FCC marking.
- **§9.17** 5 V rail with margin (5–6 W DC‑DC, more *bulk*).
- **§9.19** Relay inversion *flag* in the configuration (firmware).
- **§9.20** Pin down the module part number (ESP32‑S3 **without PSRAM**) to avoid clashing with `GPIO33–37`.
- **§9.21** Reassign `SW2` away from `GPIO48` (the module's built‑in LED).
- **§9.22** Document that no battery should be connected to the module's charger.

See also the **pin re‑map proposal for revision B** in the manual, §9.24.

---

## 10. Design maintenance workflow

When modifying the hardware:

1. **Edit** the schematic/PCB in EasyEDA Pro on `Remote_nodeIO_Hardware.eprj`.
2. **Backup**: export a `.zip` snapshot to `Remote_nodeIO_Hardware_backup/`.
3. **Regenerate** all outputs (section 5) with the new date; delete the obsolete ones.
4. **Update** [`MANUAL_ELECTRONICO_nodeIO.md`](MANUAL_ELECTRONICO_nodeIO.md): pin
   map, calculations, summary BOM, bring‑up and the status of the improvements.
5. **Sync** if any pin changed: `nodeIO/src/io.h` **and** `nodeIO_master/src/io.h`.
6. **Bump the hardware version** (V1.0 → V1.1 / V2.0) in the schematic, in this README and
   in the manual. Add a *changelog* entry.
7. **Commit** with an `hw:` or `docs:` message describing the change and its reason.
8. For a new PCB revision, tag it: `git tag hw-v1.1 && git push --tags`.

---

## 11. Changelog

| Date | Milestone |
|---|---|
| 2026‑09‑09 | Electronics manual + sheet of 22 improvements (`MANUAL_ELECTRONICO_nodeIO.md`); this README |
| 2026‑09‑08 | Schematic updated; `Schematic1` BOM regenerated |
| 2026‑08‑30 | PCB1 routed; Gerbers, Pick&Place, 3D and PCB BOM |
| 2026‑08‑29 | First complete schematic; snapshots `v11`…`v76` |

---

## 12. Licence and contact

Design owned by **Aysafi — Ingeniería y Tecnología**. Internal use / under agreement.
Contact: <asdrubal@aysafi.com>.

---

## 👤 Author

**Asdrúbal José Fuentes** — founder of **[AYSAFI · Engineering & Technology](https://aysafi.com)**, Coquimbo, Chile.

End-to-end engineering: electronic design, embedded firmware, industrial communications (Modbus, LoRa, MQTT) and web software for automation, telemetry and IoT. Technology built outside the big capital cities, with a focus on efficient and sustainable solutions.

📧 [asdrubal@aysafi.com](mailto:asdrubal@aysafi.com) · 🌐 [aysafi.com](https://aysafi.com) · 🗂️ [More projects](https://github.com/asdrubalfuentes)

> Need something similar for your plant, building or project? Get in touch.

<p align="center"><a href="https://aysafi.com"><img src="https://raw.githubusercontent.com/asdrubalfuentes/miHMI/main/assets/logos/src/LOGO%20AYSAFI%20-%20Horizontal.svg" alt="AYSAFI · Ingeniería y Tecnología" width="220"></a></p>
