# STM32F103 (Blue Pill) — 3 Buttons → 3 LEDs
Minimal, **installer-style** guide to build and run the project with **Keil µVision5** and **Proteus 8**.

---

## 1) Prerequisites
- **Keil µVision5** (Arm Compiler 6 recommended)
- **Proteus 8 Professional** (with the *BLUEPILL* component/library)
- **CMSIS/Device** headers for STM32F1 (added by Keil when you pick the device)

Optional but useful:
- Windows 10/11
- Basic Git / GitHub experience (for sharing your files)

---

## 2) Hardware Wiring (Essential)
**Inputs (Active-Low)** — Internal pull-ups are enabled in firmware:
- `PA0` → SPST switch → `GND`
- `PA1` → SPST switch → `GND`
- `PA2` → SPST switch → `GND`

**Outputs (Active-High)** — Each LED needs a series resistor:
- `PB0` → 100–220Ω → Blue LED → `GND`
- `PB1` → 100–220Ω → Green LED → `GND`
- `PB10` → 100–220Ω → Red LED → `GND`

> **Note:** `PB10` belongs to the upper half of Port B, so configure it via **CRH** (not CRL).

Power:
- Tie all `VDD/3V3/VBAT` pins to **3V3**
- Tie all `VSS/GND` pins to **GND**

---

## 3) Build (Keil µVision5 → HEX)
1. **Create New uVision Project** → select device: `STM32F103C8` (or `C6` is fine).
2. In RTE selection, enable:
   - `CMSIS → CORE`
   - `Device → Startup`
3. Open **Project → Options for Target → Output** and check **Create HEX File**.
4. Put your code in `main.c` (register-level GPIO init; debounce with a small delay).
5. **Build** the project — a HEX file is generated at `.\Objects\<project>.hex`.

---

## 4) Run (Proteus 8)
1. Place the **BLUEPILL** component on the schematic.
2. Double-click it → set **Program File** to the Keil HEX you just built.
3. Keep the default internal clock (e.g., 16 MHz) — no clock tuning needed.
4. Wire the switches/LEDs as in the *Hardware Wiring* section.
5. Click **Run** and test the switches.

---

## 5) Expected Behavior
- Pressing **PA0** lights **Blue (PB0)**.
- Pressing **PA1** lights **Green (PB1)**.
- Pressing **PA2** lights **Red (PB10)**.
- Only **one LED** is ON at a time; releasing all buttons turns LEDs OFF.
- A tiny software delay is used to debounce the inputs.

---

## 6) Minimal Code Outline (concept)
```c
// Enable clocks for GPIOA/GPIOB/AFIO
// Configure PB0, PB1 (CRL) and PB10 (CRH) as push-pull outputs (2 MHz)
// Configure PA0..PA2 as inputs with pull-up (CNF=10), enable ODR pulls
// Main loop: read buttons (active-low + short delay for debounce) and drive one LED at a time
```

---

## 7) Suggested Repository Layout
```
.
├─ Keil/           # Keil project files + main.c
├─ Proteus/        # .pdsprj simulation
├─ README.md       # this file
└─ LICENSE
```

## 8) License
MIT
