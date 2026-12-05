# gc — Geiger Counter, hardware V1.0.0

<p align="center">
  <img src="docs/img/gcv100.jpg" width="600" alt="Assembled gc V1.0.0 board with SBM-20 tube and 16340 cell">
</p>

Battery-powered Geiger counter with an SBM-20 tube, a single 16340 Li-ion cell,
USB-C charging and data, an STM32G431CBU3 MCU and a 3-digit 7-segment display.

Most of the signal processing is done by the MCU's analog peripherals and timers:
op-amps, comparators, DAC, VREFBUF and TIM1/2/3/4. Once they are configured, high-voltage
regulation, the switch current limit and pulse timestamping run without CPU
involvement.

| Sheet | File | Title | Content |
|---|---|---|---|
| 1 | `gc-V1.0.0/Pwr.SchDoc` | Power system | Battery clips, charger, 3.3 V buck-boost, MCU supply and reference |
| 2 | `gc-V1.0.0/Tube.SchDoc` | Tube Power and Sensing | HV generator, feedback divider, tube anode/cathode, pulse pickup, saturation sense |
| 3 | `gc-V1.0.0/MCU.SchDoc` | MCU, USB, Debug Connector | STM32G431, oscillator, USB-C, debug header, signal-chain notes |
| 4 | `gc-V1.0.0/Indication.SchDoc` | LED segment, single indicator, ambient sensor | LP5024, 7-segment digits, status LEDs, light sensor |

Production outputs (Gerbers, drill, BOM, pick-and-place, 3D STEP, schematic PDF) are in `PROD/`.

---

## 1. Power

```
USB-C VBUS ──► U1 BQ25622 ──► VSYS (3.0–4.4 V) ──► U2 TPS631000 ──► +3.3 V
                    │
                    └──► BAT ── F1 1 A ── 16340 cell (X1/X2)
```

| Block | Part | Working point |
|---|---|---|
| Charger / power path | U1 BQ25622 (I²C 0x6B, I²C2: PA8/PA9, INT → PC6) | ICHG 300 mA, VREG 3.9 V, IINDPM 600 mA, VINDPM 4.6 V, precharge 40 mA |
| Battery temperature | RT1 10k NTC (103AT) with R16 5.1k / R17 30.1k on TS | JEITA window |
| 3.3 V rail | U2 TPS631000 buck-boost, L3 1 µH | Vout = 0.5 V × (1 + 510k/91k) = **3.30 V**, MODE = GND (power save) |
| Power button | S1 on QON, also read on PB9 through R18 5.1k / C19 47 nF | No VBUS: long press enters ship mode (off); a press wakes the device |
| Charge status | LED1 on STAT | Lit while charging |

## 2. Clocks and references

| Item | Value |
|---|---|
| HSE | Y1 20 MHz oscillator into PF0 (bypass mode) |
| SYSCLK | 20 MHz / 5 × 24 / 2 = **48 MHz** |
| USB clock | PLLQ = 48 MHz |
| VREF+ (net `+VREF`) | **2.5 V** from the internal VREFBUF (C30 100 nF + C31 1 µF). No external source, so VREFBUF must be enabled |
| VREFINT | ≈ 1.212 V, internal comparator reference |
| VDDA | +3.3 V through FB1, C32/C33 |

---

## 3. High-voltage generator

### 3.1 Power stage

```
VSYS ─┬─ L1A (7.5 µH) ─┬─ Q1 SI2302 ── R9 20 mΩ ── GND
      │                │     ▲ gate: PA10 (TIM1_CH3), R8 47k pull-down
      └─ D2 SMF9.0A ── D6 (drain clamp ≈ VSYS + 11 V)

L1B (1:100 secondary) ── C1/C7/C2 + D3/D4/D5/D1 (2-stage multiplier) ── C5 47 nF ── HV ≈ 400 V
```

| Parameter | Value |
|---|---|
| Coupled inductor | L1 LPR6235-752SMRC, 7.5 µH primary, 1:100 turns ratio |
| Multiplier | 4× US1M (1 kV), C1/C2/C7 10 nF 1 kV, reservoir C5 47 nF 1 kV |
| Switching frequency | **53.3 kHz** (period 18.75 µs) |
| Maximum on-time | 1.875 µs (10 % duty) |
| Peak primary current | **≈ 0.47 A**, limited cycle by cycle (§3.2) |
| Actual on-time | ≈ 0.95 µs at VSYS = 3.7 V |
| Operating mode | DCM (secondary reset ≈ 1.8 µs, much shorter than the ~17.8 µs off-time) |
| Energy per cycle | ½ · 7.5 µH · 0.47² ≈ **0.83 µJ** (≤ 44 mW at full duty) |
| Drain voltage | ≈ 6 V in operation, clamped at ≈ 16 V under fault (Q1 rated 20 V) |
| HV setpoint | **400 V** (usable range up to ~530 V) |

### 3.2 Peak current limit: OPAMP3 → COMP4 → TIM1 OCREF_CLR

```
R9 20 mΩ (Kelvin via NT1)
  CS  (PB13) ──► OPAMP3  PGA ×32, gain network referenced to CSM (PB2)
  CSM (PB2)  ─┘    out PB1 ──(PB1–PB0 tied)──► COMP4 INP (PB0)
                                                INM = ¼ VREFINT = 0.303 V
                                                hysteresis 50 mV
                                                blanking: TIM1_OC5 (leading edge)
                                                  │
                                                  ▼
                                         TIM1 OCREF_CLR → ends the CH3 gate pulse
```

| Parameter | Value |
|---|---|
| Sense gain | 20 mΩ × 32 = 0.64 V/A |
| Trip point | 0.303 V / 0.64 V/A ≈ **0.47 A** |
| Tolerance | PGA offset (±3 mV × 32) gives roughly 0.3–0.6 A without op-amp trimming |
| Blanking | TIM1 OC5 masks the turn-on spike at the start of each cycle (~190 ns) |

### 3.3 Voltage regulation: OPAMP1 → COMP1 → TIM1 break

```
HV ── R2..R5 4×10M ──┬── R7 47k ── GND        (÷852)
                     │
                    VFB (PA3) 0.469 V @ 400 V
                     ▼
                  OPAMP1  PGA ×4
                     out PA2 ──(PA2–PA1 tied)──► COMP1 INP (PA1) 1.877 V @ 400 V
                                                 INM = DAC1_CH1 (setpoint)
                                                 hysteresis 10 mV
                                                   │
                                                   ▼
                                          TIM1 BREAK (BKCOMP1)
                                          PWM off while HV ≥ setpoint,
                                          automatic restart at next update
                     └──► ADC1_IN2 (PA1): HV readback
```

| Parameter | Value |
|---|---|
| Divider ratio | (40M + 47k) / 47k = **852** |
| Feedback gain HV → comparator | 4 / 852 = 4.69 mV/V |
| DAC setpoint | DAC = HV × 4 / 852; **1.877 V for 400 V** (DAC full scale 2.5 V ≈ 532 V) |
| Regulation ripple (hysteresis) | 10 mV / 4.69 mV/V ≈ **2.1 V** |
| HV step per pulse | ≈ 0.04 V (0.83 µJ into C5) |
| ADC readback | 12-bit, 2.5 V full scale, **≈ 0.13 V per LSB** |
| HV load | Divider ≈ 10 µA (4 mW) plus tube current |

Regulation is a burst (hysteretic) loop in hardware. The converter switches at
53.3 kHz until HV reaches the setpoint, and the break input then holds the gate low.
The output stage idles low (OSSI/OSSR), so Q1 is off during a break.

---

## 4. Tube interface and pulse detection

### 4.1 Tube connection

| Node | Circuit |
|---|---|
| Anode X3 (AGC) | HV through R1 **10 MΩ** (CHV1206) |
| Cathode X4 (CGC) | R6 10k ‖ C9 100 nF to GND → saturation sense (§5) |
| Pulse pickup | Anode → C4 + C6 (2 × 22 pF in series = 11 pF) → **CNT** → C8 390 pF to GND |
| CNT bias / protection | R22 47k to `+VREF` (2.5 V), D7 BAT54S clamp to GND/+3.3 V |

### 4.2 Pulse comparator: CNT → COMP2 → TIM2/TIM3/TIM4

```
CNT (PA7) 2.5 V idle ──► COMP2 INP
                         INM = VREFINT 1.21 V, hysteresis 50 mV
                           │ output low during a pulse
                           ▼
                         TIM2 TI1 (internal COMP2 route)
                           ├─ capture on falling edge (1 µs), reset counter → DMA ring buffer
                           └─ TRGO on capture ──► ITR1 ──► TIM3 one-shot (red LED flash)
                                                        └► TIM4 external clock (pulse counter)
```

| Parameter | Value |
|---|---|
| Coupling ratio anode → CNT | 11 pF / 401 pF ≈ 1/36 |
| Trigger level | CNT falls by 2.5 − 1.21 ≈ **1.29 V** |
| Required anode drop | ≈ **47 V** (typical SBM-20 pulse: 50–100 V) |
| CNT recovery | τ = 47k × 400 pF ≈ 19 µs |
| Time resolution | 1 µs |
| SBM-20 dead time | ≈ 190 µs; counting becomes non-linear above ~1000 cps |

---

## 5. Tube saturation sense (OLSNS): OPAMP2 → COMP3

At very high dose rates a Geiger tube paralyses: the count rate falls while the
tube keeps conducting. This channel measures the **average tube current** on the
cathode, so the overload can be recognised even when few pulses are counted.

```
Cathode current I = N·Q
  R6 10k ‖ C9 100 nF       (I→V, τ1 = 1.0 ms)
  R30 47k / C34 47 nF      (low-pass, τ2 = 2.2 ms)
     │
  OLSNS (PB14) ──► OPAMP2  PGA ×16
                     out PA6 ──(net OL-CMP)────► COMP3 INP (PA0)
                     │                           INM = ¾ VREFINT 0.909 V
                     │                           hysteresis 30 mV
                     │                             └─► interrupt: OVERLOAD
                     └──► ADC2_IN3 (PA6): tube current measurement
```

| Parameter | Value (Q = charge per pulse, estimated ≈ 1 nC) |
|---|---|
| Conversion | V_OLSNS = N · Q · 10k → **10 µV per cps** |
| Pulse step at C9 | Q / C9 ≈ 10 mV, smoothed by the two RC stages |
| Saturated tube current | ≈ (400 − ~300 V) / 10 MΩ ≈ **10 µA** → **≈ 100 mV** at OLSNS |
| OPAMP2 output | ×16 → ≈ 1.6 V at saturation (below the 2.5 V ADC full scale) |
| ADC resolution | ≈ 38 µV at OLSNS ≈ 4 cps per LSB |
| COMP3 trip | 0.909 V / 16 = **57 mV** at OLSNS ≈ 5.7 µA ≈ 5700 cps equivalent |

| Situation | Rate | OLSNS | OPAMP2 out |
|---|---|---|---|
| Background | 0.3–0.5 cps | ≈ 0 (offset reference point) | ≈ 0 |
| High | 1000 cps | 10 mV | 0.16 V |
| Near paralysis | 5000 cps | 50 mV | 0.8 V |
| COMP3 trip | — | 57 mV | 0.909 V |
| Saturated | count rate collapses | ≈ 100 mV | ≈ 1.6 V |

Overload is detected in two ways:

1. **Hardware:** COMP3 trips above 57 mV.
2. **Ratio:** measured OLSNS is more than 2–3 × N_counted · Q · R6. This needs Q,
   which is calibrated with a check source as Q = V_OLSNS / (R6 · N).

Q depends on the HV setpoint and is the main uncertainty (0.5–2 nC). The saturation
current depends only on HV and R1, so the 57 mV trip stays below saturation over that range.

---

## 6. Analog peripheral summary

| Chain | Op-amp | Gain | Comparator | INM reference | Hyst. | Output → block |
|---|---|---|---|---|---|---|
| HV regulation | OPAMP1 (PA3 → PA2) | ×4 | COMP1 (PA1) | DAC1_CH1 = 1.877 V | 10 mV | TIM1 break: stop PWM |
| Current limit | OPAMP3 (PB13/PB2 → PB1) | ×32 | COMP4 (PB0) | ¼ VREFINT = 0.303 V | 50 mV | TIM1 OCREF_CLR: end gate pulse |
| Pulse detect | none | — | COMP2 (PA7) | VREFINT = 1.21 V | 50 mV | TIM2 capture → TIM3, TIM4 |
| Saturation | OPAMP2 (PB14 → PA6) | ×16 | COMP3 (PA0) | ¾ VREFINT = 0.909 V | 30 mV | Interrupt: OVERLOAD |

| ADC channel | Pin | Signal | Scale |
|---|---|---|---|
| ADC1_IN2 | PA1 | HV (OPAMP1 out) | 0.13 V HV per LSB |
| ADC2_IN3 | PA6 | Tube current (OPAMP2 out) | ≈ 38 µV OLSNS per LSB |
| ADC2_IN10 | PF1 | Ambient light (LUM) | 0.61 mV per LSB |

| DAC | Use |
|---|---|
| DAC1_CH1 (internal) | HV setpoint for COMP1 |
| DAC3_CH1 (internal, optional) | Adjustable COMP3 threshold instead of ¾ VREFINT |

## 7. Timer summary

| Timer | Function | Configuration | Pin / link |
|---|---|---|---|
| TIM1 | HV converter gate drive | 53.3 kHz PWM on CH3, max duty 10 %; OC5 = leading-edge blanking for COMP4; OCREF_CLR from COMP4; break from COMP1 with automatic restart; idle state low | PA10 (CH3) |
| TIM2 | Pulse interval capture | 32-bit, 1 MHz; CH1 input = COMP2 output, falling edge; reset on capture; TRGO on capture; DMA from CCR1 into a ring buffer | internal |
| TIM3 | Pulse indication | One-shot, 10 ms cycle, started by TIM2 TRGO (ITR1) | PA4 (CH2), red LED |
| TIM4 | Pulse counter | External clock mode 1 from TIM2 TRGO (ITR1) | internal |
| TIM7 | Time base | 1 Hz update interrupt, gate for counts per second | internal |
| TIM17 | Green LED PWM | CH1 | PB5 |
| TIM8 | Yellow LED PWM | CH1 | PB6 |

---

## 8. User interface and I/O

| Function | Hardware | MCU |
|---|---|---|
| Display | U4 LP5024 (I²C 0x28, IREF R23 10k) driving DS1–DS3 DSM7UA30105 common-anode 7-segment digits, 24 outputs | I²C1: PB7 SDA / PA15 SCL, EN on PB4 |
| Status LEDs | LED2 yellow, LED3 green, LED4 red, 200 Ω each | PB6, PB5, PA4 |
| Ambient light | Q2 phototransistor, R27 4.7k load, C25 100 nF; powered only while nLUM_EN is low | LUM → PF1 (ADC2_IN10), nLUM_EN → PB3 (open drain) |
| USB | X6 USB-C, R28/R29 5.1k CC pull-downs (sink), U5 TPD2E2U06 ESD | PA11 / PA12 |
| Debug / UART | X5 BM06B-SURS-TF: 1 TVCC (3.3 V), 2 MCTX-DBG, 3 MCRX-DBG, 4 SWIO, 5 SWCLK, 6 GND | PC10/PC11, PA13/PA14 |
| Button | S1 | PB9 (5 V tolerant), also charger QON |
| Charger interrupt | U1 INT | PC6 |

---

## License

See [LICENSE](LICENSE).
