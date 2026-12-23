<div align="center">

# Optical Link Budget

**Interactive Fiber-Optic Attenuation Modeling, Link Power Budget Analysis & Design Workstation**

[![Live Demo](https://img.shields.io/badge/Live_Demo-optical.kareemmas3ud.me-0F766E?style=for-the-badge)](https://optical.kareemmas3ud.me/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Physics_Engine-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Frontend](https://img.shields.io/badge/HTML5_%2F_CSS3_%2F_JS-Native_SVG-0F172A?style=for-the-badge)](docs/index.html)
[![Validation](https://img.shields.io/badge/Agrawal_5e-27%2F27_PASS_(0.00%25_err)-15803D?style=for-the-badge)](validate_agrawal.py)

<br>

![Optical Link Budget 16:9 Showcase](docs/assets/optical-link-budget-showcase-16x9.png)

</div>

---

## Overview

**Optical Link Budget** is an optical fiber communication link-budget calculator, attenuation analyzer, and reach/amplification solver developed for **26ECE31H — Fiber Optic Communications (Option 2)** at The British University in Egypt (BUE).

It pairs a pure **Python 3 / NumPy physics engine** (`physics_engine.py`) and zero-dependency standard-library HTTP server (`app.py`) with an offline-capable HTML5/SVG engineering workstation (`web/`), alongside a client-side JavaScript mirror (`docs/engine_browser.js`) deployed live at **[optical.kareemmas3ud.me](https://optical.kareemmas3ud.me/)** with verified `0.00e+00` numerical parity against Python.

---

## Key Features

- **Multi-Mechanism Silica Attenuation Model (800–1700 nm):** Decomposes total attenuation $\alpha_{\text{total}}(\lambda)$ into Rayleigh scattering ($C_R / \lambda^4$), intrinsic UV electronic and IR multiphoton absorption tails, extrinsic $\text{OH}^-$ water-vapor resonance peaks (1385, 1240, 950 nm), waveguide imperfection floor, and macrobending/microbending losses. Includes presets for **SMF-28 (ITU-T G.652.B)**, **Dry SMF (ITU-T G.652.D)**, **GRIN MMF (50/125 µm)**, and direct $\alpha_f$ cable override.
- **End-to-End Link Power Budget & Hardware Limits:** Evaluates channel loss $C_L$, received optical power $P_{\text{rx}}$ (dBm & mW/µW), gross/net margins ($M_{\text{gross}}, M_{\text{net}}$), and **PASS / FAIL** status across connectors, fixed or cable-reel splices, passive $1:N$ optical splitters ($10\log_{10}N + L_{\text{excess}}$), periodic in-line EDFAs with optional output saturation clamping ($P_{\text{sat,out}}$), and receiver overload checking.
- **Spatial Power-Level Tracing $P(z)$:** Plots continuous Beer–Lambert fiber decay, discrete vertical drops at TX/RX connectors, splices, and splitters, and vertical gain jumps at each amplifier against the receiver sensitivity ($\bar{P}_{\text{rec}}$) and design threshold ($\bar{P}_{\text{rec}} + M_s$) bands.
- **Design Mode Solvers & FAIL Quick-Fix:** Solves directly for **Maximum Reach ($L_{\max}$)** (including discrete reel-splice stepping and saturation bisection) or **Minimum Required Amplifiers ($N_{\text{amp}}$)** with uniform span lengths and coordinates. When a link fails in Analysis Mode, contextual one-click **Apply Max Reach** and **Auto-Add Amplifiers** actions appear inside the alert banner.
- **Live Textbook Validation (Agrawal 5th Ed.):** Built-in 27-check verification suite (`validate_agrawal.py` and the live **Verify Agrawal 5e** modal) reproducing *Fiber-Optic Communication Systems* (5th ed., 2021) — Table 5.1, Problem 5.4, Eq. (2.5.4), and Section 7.1.2 — at **0.0000% relative error**.
- **Built-in Reference Presets & Exports:** Ships with 6 realistic presets (Agrawal Table 5.1 Laser+PIN / LED+PIN / LED+APD, Metro 1310 nm 40 km, Long-Haul 1550 nm 400 km with 3 EDFAs, and FTTH GPON 1:32) plus **CSV**, **JSON**, standalone **SVG**, **2× HiDPI PNG**, and print-ready **PDF** export.

---

## Screenshots

### 1. Dashboard Overview & Spatial Power-Level Diagram $P(z)$
Default **Long-Haul 1550 nm Amplified Link (400 km, 3 EDFAs)** showing real-time PASS telemetry ($P_{\text{rx}} = -22.38\text{ dBm}$, $M_{\text{net}} = +1.62\text{ dB}$, $L_{\max} = 407.93\text{ km}$) and the sawtooth amplification profile.

![Dashboard Overview — 400 km 1550 nm Amplified Link](docs/screenshots/dashboard-overview.png)

### 2. Link Power Budget & Loss Breakdown (FTTH GPON 1:32)
**FTTH GPON Access Link (1550 nm, 15 km, 1:32 Splitter)** highlighting the 15.85 dB (52.8%) passive splitter loss, connector/splice shares, excess margin, and normalized silica attenuation mechanisms.

![Link Budget Loss Breakdown — FTTH GPON 1:32](docs/screenshots/link-budget-breakdown.png)

### 3. Multi-Wavelength Net Link Margin vs. Distance
**Metro 1310 nm SMF-28 Link (40 km)** comparing net link margin $M_{\text{net}}(L)$ across **850 nm**, **1310 nm**, and **1550 nm** against the 0 dB Pass/Fail boundary with annotated $L_{\max}$ crossings.

![Multi-Wavelength Link Margin vs. Length](docs/screenshots/power-margin-charts.png)

### 4. Silica Fiber Attenuation Spectrum $\alpha(\lambda)$ (800–1700 nm)
Semi-log spectral decomposition illustrating Rayleigh $\lambda^{-4}$ scaling, UV and IR intrinsic absorption tails, the 1385 nm $\text{OH}^-$ water peak, and the 1550 nm global attenuation minimum (`0.2044 dB/km`).

![Silica Fiber Attenuation Spectrum 800-1700 nm](docs/screenshots/attenuation-spectrum.png)

### 5. Design Mode Solver (Required Amplifiers & Span Spacing)
Design Mode solving the minimum number of uniformly spaced in-line EDFAs (`N_amp = 4`, 5 spans of `100.00 km`) to close a `500 km` 1550 nm link with verified net margin (`+1.18 dB`) and one-click **Apply to link**.

![Design Mode Required Amplifiers Solver](docs/screenshots/design-mode-solver.png)

### 6. Live Agrawal 5th Ed. Automated Validation Suite
Interactive **Verify Agrawal 5e** modal confirming **27 / 27 passing benchmarks** (`0.0000%` relative error) with one-click loading for worked textbook examples.

![Agrawal 5th Edition Automated Validation Modal](docs/screenshots/agrawal-validation.png)

---

## Calculation Flow & Architecture

```mermaid
flowchart LR
    A["Link Inputs & Presets<br/>λ, Fiber Model, P_tx, P_rec, M_s<br/>L, Connectors, Splices, 1:N Splitter, EDFAs"] --> B["Silica Attenuation α(λ)<br/>Rayleigh + UV/IR + OH⁻<br/>+ Waveguide + Macro/Microbend"]
    A --> C["Discrete Passive Losses<br/>Connectors + Fixed/Reel Splices<br/>+ 1:N Splitter (10·log₁₀N + L_ex)"]
    B --> D["Spatial Tracer P(z)<br/>Beer–Lambert Decay &<br/>EDFA Saturation Clamp (P_sat,out)"]
    C --> D
    D --> E["Power Budget & Verdict<br/>C_L, P_rx, M_gross, M_net<br/>PASS / FAIL + Overload Check"]
    E --> F["Design Mode Solvers<br/>Max Reach L_max (Bisection)<br/>Required Amplifiers N_amp"]
    E --> G["Interactive SVG Views & Export<br/>P(z), Loss Breakdown, M_net(L), α(λ)<br/>CSV / JSON / SVG / PNG"]
    F --> G
```

---

## Getting Started (Local Setup)

### Prerequisites
- **Python 3.10+** (tested on Python 3.13)
- **NumPy** (required for `physics_engine.py`, `validate_agrawal.py`, and `app.py`)
- **Matplotlib** *(optional — only needed to regenerate 300 DPI report figures)*

### Install & Run

```bash
# 1. Clone the repository
git clone https://github.com/KareemMas3ud/optical-link-budget.git
cd optical-link-budget

# 2. Install Python dependencies
python -m pip install numpy
# Optional (for 300 DPI Matplotlib figures):
python -m pip install matplotlib

# 3. Launch the local interactive web workstation (auto-opens browser)
python app.py
```

On Windows, you can also double-click **`Run_Optical_Link_Tool.bat`** for a one-click launch (or use `py app.py`).

### Useful CLI Commands

```bash
python app.py --port 8080 --no-browser   # Headless / custom port launch
python validate_agrawal.py               # Run all 27 Agrawal 5th Ed. benchmarks
python generate_report_figures.py        # Regenerate 300 DPI Matplotlib figures
```

Or open the zero-install live web version directly at **[https://optical.kareemmas3ud.me/](https://optical.kareemmas3ud.me/)**.

---

## Project Structure

```text
optical-link-budget/
├── app.py                              # Zero-dependency stdlib HTTP API & static file server
├── physics_engine.py                   # Pure Python + NumPy optical physics & Design Mode solvers
├── validate_agrawal.py                 # 27-check automated Agrawal 5th Ed. verification suite
├── generate_report_figures.py          # 300 DPI Matplotlib figure generator
├── Run_Optical_Link_Tool.bat           # One-click Windows launcher
├── Group9_Option2_Report.pdf           # 8-page technical engineering report
├── README.md                           # Repository overview & documentation
├── README.txt                          # Plain-text quick-start guide
├── web/                                # Offline HTML5/CSS3/JS optical workstation
│   ├── index.html                      # Instrument layout, control rail, telemetry strip & modals
│   ├── styles.css                      # Drafting-bench UI styling + 390px mobile responsiveness
│   ├── app.js                          # Reactive state, REST client, native SVG charts & exports
│   └── bue-logo.png                    # University crest for dark header bezel
├── docs/                               # GitHub Pages live deployment & visual showcase assets
│   ├── CNAME                           # Custom domain (optical.kareemmas3ud.me)
│   ├── engine_browser.js               # Pure-JS port of physics_engine.py & validate_agrawal.py
│   ├── index.html / styles.css / app.js
│   ├── assets/
│   │   └── optical-link-budget-showcase-16x9.png
│   └── screenshots/
│       ├── dashboard-overview.png
│       ├── link-budget-breakdown.png
│       ├── power-margin-charts.png
│       ├── attenuation-spectrum.png
│       ├── design-mode-solver.png
│       └── agrawal-validation.png
└── report_figures/                     # 300 DPI publication PNGs used in the technical report
```

---

## Team & Supervision

- **Prepared By (Group 9):**
  - **Kareem Mohammed Abdullah (`238253`)** — Electrical & Communication Engineering (BUE / LSBU) · [kareemmas3ud@ieee.org](mailto:kareemmas3ud@ieee.org) · [LinkedIn](https://linkedin.com/in/kareemmasoud)
  - **Rawan Essam (`235067`)** — Electrical & Communication Engineering (BUE / LSBU)
- **Supervised By:** **Prof. Tamer Mekkawy** & **Eng. Salma Samy** — Faculty of Engineering, The British University in Egypt (BUE)
