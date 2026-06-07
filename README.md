# Ultra Wideband (UWB) Transmitter Design

> **Tools:** MATLAB / Simulink  
> **Duration:** 2022 – 2023  
> **Degree Context:** B.Tech. Electronics and Communication Engineering, JNTUH Hyderabad

---

## Overview

This project designs and simulates a **UWB (Ultra Wideband) transmitter** in MATLAB/Simulink, covering pulse generation, pulse shaping for spectral mask compliance, modulation, and link budget analysis for short-range high-precision applications.

UWB operates by transmitting extremely short pulses (sub-nanosecond) spread across a wide bandwidth (>500 MHz), enabling centimetre-level ranging with very low power spectral density — making it suitable for indoor positioning, radar, and secure short-range communications.

---

## Background

UWB technology (IEEE 802.15.4a/z) is increasingly used in precision ranging — from Apple AirTags and iPhone U1 chips to automotive keyless entry and industrial asset tracking. Its key advantages:

- **High ranging precision** (< 10 cm) via time-of-flight measurement
- **Low interference** with co-existing narrowband systems
- **Immunity to multipath** fading in dense indoor environments

---

## System Architecture

```
[Data Source] → [Pulse Generator] → [Pulse Shaper] → [Modulator] → [UWB Antenna Model]
                                          │
                              (Spectral mask filter)
                                          │
                              [Power Spectral Density check]
```

**Modulation:** Pulse Position Modulation (PPM) — data bits encoded in the time position of pulses.

---

## Design Details

### Pulse Generation
- Gaussian monocycle and Gaussian second derivative pulse shapes evaluated
- Pulse width: ~0.5 ns (>2 GHz bandwidth)
- Centre frequency: 6.5 GHz (FCC band: 3.1–10.6 GHz)

### Spectral Mask Compliance
- Implemented FCC Part 15 UWB emission mask in MATLAB
- Applied raised-cosine filtering to shape PSD within mask limits
- Verified using Welch's PSD estimate

### Link Budget

| Parameter | Value |
|---|---|
| Transmit power | −41.3 dBm/MHz (FCC limit) |
| Centre frequency | 6.5 GHz |
| Range (target) | 10 m |
| Path-loss model | Free-space + indoor multipath |
| Receiver sensitivity | −85 dBm |
| Link margin | ~12 dB |

---

## Key Results

- Gaussian second derivative pulse achieved better spectral mask compliance with ~3 dB higher in-band energy retention than monocycle.
- PPM achieved BER of 10⁻³ at Eb/N0 = 12 dB in AWGN channel.
- Under IEEE 802.15.4a CM1 multipath channel, BER increased to 10⁻³ at Eb/N0 = 18 dB — 6 dB penalty from ISI.
- Link budget confirmed 10 m range with 12 dB margin at FCC power limit.

---

## Tools & Environment

| Tool | Purpose |
|---|---|
| MATLAB R2022b | Pulse design, PSD analysis, link budget |
| Simulink | End-to-end transceiver simulation |
| Communications Toolbox | Channel models, BER analysis |
| Signal Processing Toolbox | Pulse shaping, filtering |

---

## Repository Structure

```
uwb-transmitter-design/
├── pulse_design/
│   ├── gaussian_pulse.m          # Gaussian monocycle & derivatives
│   ├── pulse_shaping.m           # Raised-cosine shaping filter
│   └── spectral_mask_check.m     # FCC mask compliance verification
├── link_budget/
│   └── link_budget.m             # Range and margin calculation
├── simulink/
│   └── uwb_transceiver.slx       # Full Simulink transceiver model
├── results/
│   ├── psd_plot.png              # PSD vs FCC mask
│   ├── ber_curves.png            # BER vs Eb/N0
│   └── pulse_waveforms.png       # Time-domain pulse shapes
└── README.md
```

---

## How to Run

1. Open MATLAB R2022b or later
2. Add all folders to path: `addpath(genpath('.'))`
3. Pulse design and spectral check: `run pulse_design/spectral_mask_check.m`
4. Link budget: `run link_budget/link_budget.m`
5. Full simulation: open `simulink/uwb_transceiver.slx` and click Run

---

## Author

**Neela Reddy Bollu**  
B.Tech. ECE · JNTUH Hyderabad · [LinkedIn](https://linkedin.com/in/neela-reddy-bollu-3b1a59261)
