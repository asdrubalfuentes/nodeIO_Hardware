# Electronics manual — LoRa IO Node (Aysafi)

> 🇪🇸 Spanish original: [MANUAL_ELECTRONICO_nodeIO.md](MANUAL_ELECTRONICO_nodeIO.md)

**Product:** `Remote_nodeIO_Hardware` — carrier board for the **Heltec WiFi LoRa 32 V3** module
**Board reference (silkscreen):** `NODE-IO-2405 · 4DI · 4AI · 4RO`
**Hardware version:** V1.0 (schematic `Schematic1`, 2026‑09‑08 · Gerbers PCB1, 2026‑08‑30)
**Repository:** <https://github.com/asdrubalfuentes/nodeIO_Hardware>
**Associated firmware:** `nodeIO` (node/responder) and `nodeIO_master` (LoRa↔Modbus gateway)
**Author:** Eng. Asdrúbal Fuentes — Aysafi · **Date:** 2026‑09‑09

> Electronic engineering document: block-by-block functional description, pin
> map, design values, test points and **hardware improvement proposals**
> (section 9). It complements `nodeIO/user manual.md` (usage) and `nodeIO/PROTOCOL.md` (LoRa link).

---

## 1. Overview

The IO Node is an **industrial remote I/O** module governed over LoRa radio. A
**Heltec WiFi LoRa 32 V3** (SoC **ESP32‑S3FN8** + **Semtech SX1262** transceiver,
built-in 128×64 OLED) is mounted on a custom carrier board. The carrier adds:

| Block | Quantity | Function |
|---|---|---|
| Isolated digital inputs (DI) | 4 | Dry contact / 24 V field → optocoupler → GPIO |
| Analog loop inputs (AI) | 4 | 4–20 mA → optocoupler → burden resistor → ADC |
| Relay outputs (RO) | 4 | 3.3 V logic level to a connector (**external** relay driver) |
| RS‑485 port | 1 | Half-duplex, MAX485, 120 Ω termination |
| Isolated supply | 1 | DC‑DC 24 V → 5 V (RECOM RI3‑2405S) + alternative 5 V input |
| Local HMI | — | Module OLED, 2 user push buttons, PRG push button, LED |

**Physical data** (`Info_PCB_PCB1_2026-08-30.txt`): 89.845 × 55.795 mm · 2 copper layers ·
38 components · 30 through vias · 1,458 mm of track · 4 mounting holes.

### 1.1 Block diagram

```mermaid
flowchart LR
  subgraph FIELD[Field]
    DIF[DI 1..4\ncontact / 24 V]
    AIF[AI 1..4\n4-20 mA]
    BUS[RS-485 A/B]
    RLY[External\nrelay board]
    PWR24[24 V DC]
  end

  PWR24 --> U31[RI3-2405S\n24V -> 5V isolated]
  U31 --> V5[5 V rail]
  P5[Alt. 5 V input] --> V5
  V5 --> HELTEC[Heltec WiFi LoRa 32 V3\nESP32-S3 + SX1262]
  HELTEC --> V33[Internal 3V3 LDO]

  DIF --> U3[LTV-247\nopto x4] --> GPIO_DI[GPIO38-41]
  AIF --> U32[LTV-247\nopto x4] --> RB[R burden 165 ohm] --> GPIO_AI[GPIO2-5 / ADC1]
  GPIO_RO[GPIO33/34/45/46] --> U7[Connector U7] --> RLY
  HELTEC <--> U33[MAX485] <--> BUS

  GPIO_DI --> HELTEC
  GPIO_AI --> HELTEC
  HELTEC --> GPIO_RO
  HELTEC -. LoRa 915 MHz .-> ANT((Antenna))
```

---

## 2. Power supply

### 2.1 Topology

Two **mutually exclusive** input paths, both converging on the **5 V** rail that feeds the
Heltec module's `5V` pin (from there its internal **ME6211** LDO generates the **3.3 V**):

| Ref. | Connector | Input | Notes |
|---|---|---|---|
| **U5** | `DB125‑2.54‑2P` | **12–32 V DC (silkscreen)** | Goes to DC‑DC U31. *See warning 9.1.* |
| **U35** | `DB125‑2.54‑2P` | **5 V DC** | Direct injection into the 5 V rail, no conversion. |
| **U31** | `RI3‑2405S` (RECOM) | 24 V → 5 V | **Isolated ~3 kVDC** DC‑DC, **unregulated**, 5 V / **600 mA** / 3 W. |
| **C1** | 220 µF | 5 V reservoir | SMD aluminium. |
| **C2** | 220 µF | 3.3 V reservoir | SMD aluminium. |

Galvanic isolation between field 0 V (`GND` of U5) and electronics 0 V is provided
**only by U31**. The 5 V input (U35) **is not isolated**.

### 2.2 5 V rail power budget (estimated)

| Load | Typical | Peak |
|---|---:|---:|
| Heltec V3 (ESP32‑S3 + LDO + SX1262 RX) | 90 mA | — |
| Heltec V3 with WiFi associated + SX1262 transmitting at 14–22 dBm | — | 350–450 mA |
| 128×64 OLED | 10–15 mA | 20 mA |
| MAX485 transmitting into 60 Ω (2×120 Ω) | 5 mA | 55–60 mA |
| AI phototransistors (3.3 V side) | ≤ 20 mA | — |
| **Total** | ~130 mA | **~500 mA** |

The margin against the RI3‑2405S's 600 mA is **thin**; moreover, the output is **unregulated**
(it drops with load and rises at no load). See improvements 9.1 and 9.17.

### 2.3 Ground references

The schematic separates **`AGND`** (analog return of the AI block / U32) from digital **`GND`**,
joined at one point. Good practice; reinforce it in the PCB redesign (9.12).

---

## 3. Digital inputs (DI 1–4)

### 3.1 Signal chain

```
Terminal U4 (DB125 8P) ──► series R (R1..R4 = 2K2, 1206) ──► U3 LED (LTV-247, opto ×4)
        │                                                        │
     24 V / 5 V common                             phototransistor ──► DI_1..DI_4 = GPIO38..41
```

- **U3 = LTV‑247**: **quad** optocoupler with phototransistor output, SOP‑16.
- Firmware: `pinMode(DI, INPUT_PULLUP)` + a shared falling-edge ISR (`io.cpp`).
  With the opto saturated the pin goes low → "input active".
- **Opto LED calculation** (Vf ≈ 1.2 V, R = 2.2 kΩ):

  | Field V | I_LED | Comment |
  |---:|---:|---|
  | 12 V | ~4.9 mA | marginal (low CTR, near the LTV‑247's threshold) |
  | 24 V | ~10.4 mA | correct |
  | 32 V | ~14.0 mA | **R dissipates ≈ 0.43 W in a 0.25 W 1206 → overload** |

- **No** reverse-polarity protection diode (opto LED Vr ≈ 5–6 V), **no** RC
  debounce, **no** TVS. See improvement 9.9.

### 3.2 Silkscreen note

Terminal **U4** carries the text `DRAN MODE 4-20mA ACTIVE`, which **is wrong**: it is the
**digital input** block. To be corrected (9.18).

---

## 4. Analog inputs (AI 1–4, 4–20 mA)

### 4.1 Signal chain

```
Terminal U6 (DB125 8P, +/- pairs) ──► U32 LED (LTV-247) ──► phototransistor ──► burden R ──► ADC
   4-20 mA loop                                              (R9/R13/R14/R15 = 165 ohm)   GPIO2..5 (ADC1)
```

- **U32 = LTV‑247** (second quad opto), used to "isolate" the current loop.
- **Burden resistors**: **165 Ω 1206**.
  `V_ADC = I_loop × 165 Ω` → **20 mA → 3.30 V = exact ADC full scale**.
  At 4 mA → 0.66 V. **No over-range margin** (20 mA cannot be told apart from a 24 mA fault).
- ESP32‑S3 ADC on **ADC1** (GPIO2–5): works with WiFi active (ADC2 is not used).
- Raw 0–4095 reading delivered over LoRa (`ST,<a1..a4>`); scaling to
  engineering units is done by the master / SCADA.

### 4.2 Accuracy limitation

The LTV‑247 is a **phototransistor optocoupler, which is non-linear**: its CTR (current
transfer ratio) varies with LED current, temperature and
ageing. The 4–20 mA → V_ADC transfer is therefore **neither linear nor repeatable**.
Suitable only for coarse indication. See improvement 9.6 (true linear isolation or an isolated
ADC) and 9.7 (burden and NAMUR detection).

### 4.3 Silkscreen

Terminal **U6**: `ENTRADAS ANALÓGICAS ACTIVAS - DRAIN`. Mark the `+ / –` polarity per channel and
the 24 V loop terminal for 2-wire sensors (9.18).

---

## 5. Relay outputs (RO 1–4)

| Signal | ESP32‑S3 pin | Remark |
|---|---|---|
| `RELAY_O1` | GPIO33 | free |
| `RELAY_O2` | GPIO34 | free |
| `RELAY_O3` | **GPIO45** | **strapping pin** — selects the `VDD_SPI` voltage (3.3 V / 1.8 V flash) |
| `RELAY_O4` | **GPIO46** | **strapping pin** — boot mode / ROM messages |

- **Connector U7** = `ZX‑XH2.54‑6PZZ` (JST‑XH, 6 ways): 4 relay signals + supply/common.
- There is **no driver** on the board: transistors, flyback diodes and relays **are not in the BOM**.
  The outputs are a **direct 3.3 V logic level** from the ESP32‑S3 → an **external relay
  board** is expected (normally opto-isolated and **active low**).
- The firmware (`io.cpp`) treats them as **active high**, with an enable mask
  (`relayEnable`) and a safe level (`relaySafe`) **in software**.
- **Boot risk:** during `reset` the GPIOs are high-impedance. If the external
  board imposes a level on **GPIO45/46**, the ESP32‑S3 may boot with the wrong flash
  voltage or in download mode → **it does not boot / cannot be flashed**. See improvements 9.2 and 9.3.

---

## 6. RS‑485 communication

| Element | Value |
|---|---|
| Transceiver | **U33 = MAX485ED** (SOIC‑8), half-duplex |
| Termination | **R16 = 120 Ω** (fixed, always populated) |
| Bus terminal | **U34** = `DB125‑2.54‑2P` (A / B) |
| `RO` (receive) | net `CP2102_RX` → **GPIO44 (U0RXD)** |
| `DI` (transmit) | net `CP2102_TX` → **GPIO43 (U0TXD)** |
| `DE`+`RE` | net `RS_485_CTRL` (one direction-control GPIO) |

**Design conflict:** the MAX485's data lines are wired to
**GPIO43/44 = UART0**, which on the Heltec module are **also** connected to the
**CP2102 (USB‑serial)**. Consequences:

1. The bootloader's boot messages and the debug console go **out onto the RS‑485 bus**.
2. The USB serial monitor and RS‑485 cannot be used at the same time.
3. With USB connected, the CP2102 **contends** with the MAX485's driver on those lines.

In addition, the `nodeIO_master` README documents Modbus RTU on **"UART1 GPIO2/3 + DE GPIO4"**,
which are the **ADC pins** on this hardware → **schematic ↔ firmware inconsistency**.
See improvement 9.4 (move to GPIO6/7/26) and 9.5 (idle bias + switchable termination + TVS).

---

## 7. HMI, control and complete pin map

### 7.1 Heltec V3 module peripherals (internal, for reference)

| Function | GPIO |
|---|---|
| SX1262 `NSS / SCK / MOSI / MISO` | 8 / 9 / 10 / 11 |
| SX1262 `RST / BUSY / DIO1` | 12 / 13 / 14 |
| OLED I²C `SDA / SCL / RST` | 17 / 18 / 21 |
| `Vext` (enables external rail / OLED, active **low**) | 36 |
| `VBAT_Read` / `ADC_Ctrl` | 1 / 37 |
| Native USB `D‑ / D+` | 19 / 20 |
| UART0 `TXD / RXD` (CP2102) | 43 / 44 |

### 7.2 Carrier board signals

| Carrier signal | ESP32‑S3 pin | Direction | Notes |
|---|---|---|---|
| `ADC_CH1..CH4` (AI1–AI4) | GPIO2, 3, 4, 5 | analog input | ADC1; **GPIO3 is a weak strapping pin** (JTAG sel) |
| `DI_1..DI_4` | GPIO38, 39, 40, 41 | input | `INPUT_PULLUP`, active low after the opto |
| `RELAY_O1..O4` | GPIO33, 34, **45**, **46** | output | 45/46 strapping (see §5) |
| `RS_485_CTRL` (DE/RE) | 1 control GPIO | output | MAX485 direction |
| `CP2102_TX / RX` (485 data) | GPIO43 / 44 | — | **shared with USB‑serial** (§6) |
| `BUTTON_SW_F1` (SW1) | GPIO47 | input | long press → captive portal |
| `BUTTON_SW_F2` (SW2) | GPIO48 | input | **GPIO48 is also the module's built-in LED** (9.21) |
| `BUTTON_SW_BUILTIN` (PRG) | GPIO0 | input | boot strapping pin; toggles relay 1 locally |
| `LED_WHITE` | GPIO35 | output | carrier LED |
| `VE_CTRL` | GPIO36 | output | `Vext`; the firmware drives it low in `ioInit()` |
| `RESET_SW` | `EN` / `CHIP_PU` | input | reset |
| `OLED_RST`, `GPIO_26`, `GPIO_6`, `GPIO_7`, `GPIO_20`, `GPIO_19` | 21, 26, 6, 7, 20, 19 | — | **free on the header** (candidates for RS‑485 and an external ADC) |

### 7.3 Test points

`TP1–TP17` (13 populated): access to bring-up signals. Extend with TPs for 5 V, 3.3 V,
`AGND`, each AI burden node and RS‑485 A/B/DE (9.15).

### 7.4 Default radio parameters

`915.0 MHz · BW 125 kHz · SF 9 · CR 4/5 · sync word 0x34 · TX 14 dBm · preamble 8`
(identical on node and master so that `DISC` discovery works).

---

## 8. Summary BOM (`BOM_Board1_Schematic1_2026-09-08`)

| Ref. | Qty | Value / Part | Package | Function |
|---|---:|---|---|---|
| U31 | 1 | RECOM **RI3‑2405S** | SIP | Isolated DC‑DC 24→5 V, 3 W |
| U33 | 1 | **MAX485ED(ES)** | SOIC‑8 | RS‑485 transceiver |
| U3, U32 | 2 | **LTV‑247** | SOP‑16 | Quad optocoupler (DI / AI) |
| C1, C2 | 2 | 220 µF | SMD Ø6.3 | 5 V / 3.3 V reservoir |
| R1–R4 | 4 | 2.2 kΩ | 1206 | DI opto LED series resistor |
| R9, R13–R15 | 4 | 165 Ω | 1206 | 4–20 mA burden |
| R16 | 1 | 120 Ω | 1206 | RS‑485 termination |
| U4, U6 | 2 | DB125‑2.54‑**8P** | THT | DI / AI terminals |
| U5, U34, U35 | 3 | DB125‑2.54‑**2P** | THT | 24 V / RS‑485 / 5 V terminals |
| U7 | 1 | ZX‑XH2.54‑**6P** | THT | Connector to external relays |
| SW1, SW2 | 2 | K2‑1157SP | SMD | User push buttons |
| H1, H2 | 2 | 18P P2.54 female header | THT | Heltec module socket |
| TP1–TP17 | 13 | 0.5 mm test point | — | Test points |

> Not present: fuse/PTC, reverse-polarity protection, TVS, relay driver, flyback diodes,
> RS‑485 bias, input EMC filter. All of these are detailed as improvements in section 9.

---

## 9. Hardware improvement proposals

Priority: **🔴 Critical** (safety / boot / "does not work") · **🟠 High** (accuracy /
field robustness) · **🟡 Medium** (EMC / mechanical) · **🔵 Low** (documentation / FW‑HW contract).

### 🔴 9.1 — Mis-specified DC input range and unregulated supply
- **Problem.** The silkscreen says `12~32V DC`, but the **RI3‑2405S only accepts 21.6–26.4 V**
  (24 V ±10 %) and its output **is not regulated** (it varies with load/input). At 12 V it does not
  start; at 32 V it is stressed; the ESP32‑S3's 5 V rail (with WiFi peaks) ends up poor.
- **Action.**
  - **A (recommended):** replace it with an **isolated, wide-input 9–36 V, regulated** DC‑DC,
    ≥ 5 W: *Mornsun URB2405YMD‑6WR3*, *Traco TMR 3‑2411 / TMR 6‑2411*, *RECOM RKZ‑2405S*.
  - **B:** keep the RI3‑2405S, **label it "24 V DC ±10 %"** and add a buck pre-regulator
    (36→24 V) upstream if margin is needed.
  - In both cases, keep a downstream LDO/buck only if the Heltec module is not enough.

### 🔴 9.2 — Relays on strapping pins (GPIO45 / GPIO46)
- **Problem.** `RELAY_O3=GPIO45` (`VDD_SPI`) and `RELAY_O4=GPIO46` (boot). A pull-up on the
  external relay board on those lines changes the flash voltage to 1.8 V or forces download
  mode → **the node neither boots nor flashes**.
- **Action (choose one):**
  - A **shift register** `TPIC6B595` (power output, *open-drain* 150 mA/ch,
    internal clamp diodes) or `74HC595` + `ULN2803A`, driven over SPI/3 GPIOs.
    It frees the strapping pins and **guarantees "everything off" at power-up**.
  - Or reassign `RO3/RO4` to free non-strapping GPIOs (e.g. GPIO47/GPIO48 after moving the
    buttons) + a `74LVC2G07` (open-collector) buffer with a pull to the safe state.

### 🔴 9.3 — No relay driver or hardware safe state
- **Problem.** Outputs at a 3.3 V logic level (they cannot drive a relay) and **floating during reset**
  → possible "chattering" of the external relays at boot.
- **Action.** An **on-board** `ULN2803A` or logic-level NMOS (e.g. `2N7002` / `AO3400`) with a
  flyback diode (`1N4148`/`SS14`), an **indicator LED** per channel and a **100 kΩ pull-down** on
  each line. Define the safe level in **hardware**, without depending on `relaySafe`.

### 🔴 9.4 — Unify the RS‑485 pins (there are 3 versions today)
- **Problem.** Schematic: UART0 GPIO43/44 (shared with the CP2102 USB). Master README:
  "UART1 GPIO2/3 + DE GPIO4" (= ADC pins). Mutually incompatible.
- **Action.** Move the MAX485 to **GPIO6 (TX), GPIO7 (RX), GPIO26 (DE/RE)** —free on the
  Heltec V3 header— and leave **UART0 for the USB console**. Align `io.h`,
  `modbus_gw.*` and the schematic. (GPIO6/7 also have ADC1, useful as a reserve.)

### 🔴 9.5 — RS‑485: idle bias and switchable termination
- **Problem.** There is only a fixed 120 Ω termination; **no fail-safe bias**. An idle bus
  floats → bad frames / false receiver starts. An intermediate node on
  a multi-drop bus **must not terminate**.
- **Action.** **Bias** resistors **680 Ω to 3V3 on A** and **680 Ω to GND on B** (populate
  only on 1–2 nodes of the bus), **120 Ω termination by jumper**, and a **TVS** (`SM712` or
  `SMAJ6.5CA`) on A/B to ground. For long runs between panels, **isolate** the port:
  `ADM2582E` / `ISO3082` + a dedicated isolated DC‑DC.

### 🟠 9.6 — Analog front end: true linear isolation
- **Problem.** The LTV‑247 (phototransistor) used as a 4–20 mA isolator **is not linear**
  (CTR varies with current, temperature and age) → non-repeatable measurement.
- **Action (depending on isolation needs):**
  - **With isolation:** a linear isolation amplifier `ISO224` / `AMC1200` / `IL300`,
    or an isolated loop receiver `RCV420`, or an **isolated I²C ADC** (`ADS1115` + `ISO1540`/`ISO7741`
    + isolated DC‑DC).
  - **Without isolation:** a precision path: **150 Ω 0.1 % 0.5 W** burden, RC filter
    (1 kΩ + 100 nF), Schottky clamp to 3V3, per channel.

### 🟠 9.7 — 4–20 mA burden and loop fault detection
- **Problem.** 165 Ω → 3.30 V right at 20 mA: **no margin** to read over-range or a break.
- **Action.** Lower it to **150 Ω** (3.00 V @ 20 mA; allows reading ~22 mA). In firmware,
  **NAMUR NE43**-style thresholds: `< 3.6 mA` = broken wire, `> 21 mA` = sensor fault.
  Bring out a **24 V loop terminal** for 2-wire sensors.

### 🟠 9.8 — ESP32‑S3 ADC accuracy
- **Problem.** The internal ADC is non-linear, noisy and drifts with temperature.
- **Action.** Oversampling + a **per-channel calibration curve** (minimum), or an **external
  16-bit ADC** (`ADS1115`, I²C) that also **frees GPIO2–5** for other functions.

### 🟠 9.9 — Digital input front end
- **Problem.** The 2K2 1206 series R: at 32 V it dissipates ~0.43 W (1206 = 0.25 W); at 12 V the LED
  current is marginal. No reverse-polarity protection, no debounce, no TVS.
- **Action.** A **constant-current** front end (current regulator diode `NSI45020` /
  `1N5305`, ~2 mA) compliant with **IEC 61131‑2 Type 1/2/3**, with a **series or antiparallel diode**
  (protects the opto LED), **RC** (10 kΩ + 100 nF) and a **TVS** to the field common. Low-cost
  alternative: split the drop across 2 series 1206 resistors or use 1× 2 W.

### 🟠 9.10 — Supply input protection
- **Problem.** No fuse/PTC, no reverse-polarity protection, no overvoltage TVS,
  no input capacitor dedicated to the DC‑DC.
- **Action.** **0.5–1 A PTC** (or fuse), high-side **P‑FET** for reverse polarity (or a series
  Schottky), **`SMBJ33A` TVS** (or `SMBJ40A` if 32 V is really to be accepted), **10 µF/50 V X7R +
  100 nF** next to the DC‑DC pins + **47–100 µF** electrolytic. **Power-good LED**
  on 5 V and 3.3 V.

### 🟠 9.11 — ORing of the two supply inputs
- **Problem.** If the 24 V and the 5 V inputs are connected at the same time, the DC‑DC output fights
  against the external 5 V.
- **Action.** ORing with an **ideal diode** (`LM66100`, or a MOSFET) or Schottky, **or** an
  **explicit "5 V or 24 V" jumper** with a warning on the silkscreen.

### 🟡 9.12 — Stack-up and layout
- 2 layers with a switcher + RF module + analog is fragile in terms of EMC and noise.
- **Action.** **4 layers** (Signal / GND / PWR / Signal), a continuous ground plane under the SX1262
  and the DC‑DC, a compact switcher loop, an `AGND` guard with a single-point join at
  the ADC, and **respect the module's antenna keep-out** (the 3D render shows components
  right up against that edge).

### 🟡 9.13 — Relay output connector and safety
- JST‑XH 2.54 6P is weak for field wiring and **has no creepage distances** if it switches mains.
- **Action.** **3.5 / 5.08 mm** pluggable terminals; if **mains** is within scope,
  mount the relays **on board** with isolation slots and properly sized
  *creepage/clearance*, **or** declare the product **SELV (≤ 60 VDC / 30 VAC)** and label it.

### 🟡 9.14 — Field ESD / overvoltage protection
- **Action.** Series R + **TVS** on every field terminal (DI, AI, RS‑485) and a **chassis
  earth terminal** with a *Y-cap* / *spark gap* to GND for the surge return. Optional
  **conformal coating** for humid/saline environments.

### 🟡 9.15 — Diagnostics and bring-up
- Keep the 13 TPs; add TPs for **5 V, 3.3 V, AGND**, each AI burden node and RS‑485
  **A/B/DE**. A firmware-driven **bicolour status LED** (the GPIO35 LED already exists).

### 🟡 9.16 — Input EMC filter
- For **CE/FCC** marking: a **common-mode choke** + X/Y capacitors at the input. The
  SX1262 + WiFi + switcher combination needs a conducted-emissions plan.

### 🟡 9.17 — 5 V rail margin
- 600 mA with an unregulated output is tight (§2.2).
- **Action.** A **regulated 5–6 W** DC‑DC, more bulk on 5 V (**470 µF + 100 nF**), and
  enable a task **watchdog** + RTC in firmware to tolerate dips caused by WiFi peaks.

### 🔵 9.18 — Silkscreen
- `U4` is labelled `DRAN MODE 4-20mA ACTIVE` although it is the **DI** block; `U6` says
  `... DRAIN`. Fix the texts, mark the AI **`+/–` polarity** and the **24 V common**.

### 🔵 9.19 — Firmware ↔ hardware relay contract
- `io.h` assumes **active-high** relays; commercial relay boards are usually **active
  low**. Add an **inversion flag** in the configuration (or a jumper) and a hardware safe level.

### 🔵 9.20 — Risk from a module variant with PSRAM
- If a batch fits an ESP32‑S3 with **octal PSRAM**, **GPIO33–37** are taken by the PSRAM
  (used today for `RELAY_O1/O2`, `LED`, `Vext`, `ADC_Ctrl`). The Heltec V3 uses the
  **ESP32‑S3FN8 (no PSRAM)** → correct today; **document it** and pin down the part number.

### 🔵 9.21 — GPIO48 with a double role
- `BUTTON_SW_F2 = GPIO48` is also the module's **built-in LED** → possible flicker /
  current draw / unstable reading. Reassign `SW2` to another free GPIO (GPIO6/7/26/19/20).

### 🔵 9.22 — Module battery / charger
- The Heltec V3 carries a LiPo charger; this carrier injects 5 V into the module's `5V` pin.
  **Document** that **no battery should be connected** (or validate the `VBAT`/USB path so as not to
  back-feed the USB port).

### 9.23 — Summary table

| # | Improvement | Priority | Effort | Effect |
|---|---|:--:|:--:|---|
| 9.1 | Wide-input, regulated DC‑DC | 🔴 | Medium | Works at 12–36 V; stable 5 V |
| 9.2 | Relays off the strapping pins (595/TPIC6B595) | 🔴 | Medium | Reliable boot/flashing |
| 9.3 | On-board relay driver + pull-down + LED | 🔴 | Medium | Drives relays; no chattering |
| 9.4 | RS‑485 to GPIO6/7/26; console on UART0 | 🔴 | Low | Removes contention with USB |
| 9.5 | RS‑485 bias + jumper termination + TVS | 🔴 | Low | Reliable multi-drop bus |
| 9.6 | Linear analog isolation / isolated ADC | 🟠 | High | Accurate 4–20 mA measurement |
| 9.7 | 150 Ω burden + NAMUR NE43 | 🟠 | Low | Detects breaks/over-range |
| 9.8 | External ADS1115 | 🟠 | Medium | +Accuracy; frees GPIO2–5 |
| 9.9 | Constant-current DI front end + protection | 🟠 | Medium | IEC 61131‑2; no thermal overload |
| 9.10 | Fuse + reverse protection + TVS + DC‑DC caps | 🟠 | Low | Survives the 24 V environment |
| 9.11 | ORing of the supply inputs | 🟠 | Low | No 5 V/24 V conflict |
| 9.12 | 4-layer PCB + ground plane | 🟡 | High | EMC and analog noise |
| 9.13 | Suitable relay terminals + creepage / SELV | 🟡 | Medium | Electrical safety |
| 9.14 | Field TVS + chassis earth | 🟡 | Low | Surge/ESD immunity |
| 9.15 | More test points + status LED | 🟡 | Low | Maintainability |
| 9.16 | Input EMC filter | 🟡 | Medium | Path to CE/FCC |
| 9.17 | 5 V rail with margin | 🟡 | Low | Stability with WiFi |
| 9.18 | Fix the silkscreen | 🔵 | Low | Fewer wiring mistakes |
| 9.19 | Relay inversion flag | 🔵 | Low | Compatibility with external boards |
| 9.20 | Pin down the module part (no PSRAM) | 🔵 | Low | Avoids future GPIO clashes |
| 9.21 | Reassign SW2 away from GPIO48 | 🔵 | Low | Stable button reading |
| 9.22 | Battery/charger note | 🔵 | Low | Avoids back-feeding USB |

### 9.24 — Pin re-map proposal (revision B)

| Function | Current | Proposed rev. B | Reason |
|---|---|---|---|
| RS‑485 TX / RX / DE | GPIO43 / 44 / (485_CTRL) | **GPIO6 / 7 / 26** | Off the CP2102's UART0 |
| Debug console | shared with 485 | dedicated **UART0 GPIO43/44** or **native USB‑CDC (GPIO19/20)** | Debugging without polluting the bus |
| AI1–AI4 | GPIO2 / 3 / 4 / 5 (ADC1) | **ADS1115 over I²C** (GPIO17/18) | Accuracy; frees 4 GPIOs and avoids the GPIO3 strapping pin |
| RO1–RO4 | GPIO33 / 34 / 45 / 46 | **`TPIC6B595`**: `SER`, `SRCLK`, `RCLK` on 3 free GPIOs | Off the strapping pins; state 0 at power-up |
| Freed GPIOs | — | GPIO2, 3, 4, 5, 45, 46 available as reserve | Expansion / future I/O |

---

## 10. Bring-up verification

| Step | Measurement | Expected value |
|---|---|---|
| 1 | Without the module. Apply 24 V to U5. Current draw | < 30 mA |
| 2 | U31 output (5 V TP) | 5.0 V ±10 % (unregulated: check under load) |
| 3 | Isolation U5‑GND ↔ electronics GND | > 10 MΩ (gentle megohmmeter) |
| 4 | Fit the module. 3.3 V rail | 3.30 V ±3 % |
| 5 | Inject 4 mA / 12 mA / 20 mA into AI1 | V_burden ≈ 0.66 / 1.98 / 3.30 V (see non-linearity, 9.6) |
| 6 | 24 V on DI1 (contact closed) | GPIO38 low; the ISR flags an event |
| 7 | `WR,1,-,-,-` command over LoRa | `RELAY_O1` (GPIO33) goes high; LED on the external board |
| 8 | Idle RS‑485 bus A‑B | See 9.5: no bias, undefined voltage (**defect to be fixed**) |
| 9 | USB console 115200 | Boot log `Remote IO Node, by Aysafi Vx` |
| 10 | OLED | Aysafi splash → status screen / `SIN ADOPTAR` (not adopted) |

---

## 11. References

- `nodeIO/README.md`, `nodeIO/PROTOCOL.md`, `nodeIO/user manual.md` — node firmware.
- `nodeIO_master/README.md`, `nodeIO_master/user manual.md` — LoRa↔Modbus gateway.
- `nodeIO/src/io.h`, `io.cpp` — pin map and I/O control (shared with the master byte for byte).
- `SCH_Schematic1_2026-09-09.pdf`, `PCB_PCB1_2026-08-30.pdf`, `Gerber_PCB1_2026-08-30_NODEIO_AYSAFI.zip`.
- `BOM_Board1_Schematic1_2026-09-08.xlsx`, `PickAndPlace_PCB1_2026-08-30.xlsx`.
- RECOM **RI3** series datasheet — <https://recom-power.com/pdf/Econoline/RI3.pdf>
  (Uin 21.6–26.4 V; **unregulated** converter).
- Heltec **WiFi LoRa 32 V3** — GPIO guide: <https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v3/Pin-diagram-guidance>
- IEC 61131‑2 (PLC digital inputs), NAMUR **NE43** (4–20 mA signal with fault detection).

---
*Aysafi · Ingeniería y Tecnología — working document, revision 1.0 (2026‑09‑09).*
