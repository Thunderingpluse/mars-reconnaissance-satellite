# Mars Reconnaissance Satellite Program — Systems Engineering Design

A complete spacecraft systems engineering design and interactive 7-stage HTML5 mission simulator for a **Mars Reconnaissance Satellite**, developed for **AO3008 – Spacecraft Systems Engineering** (M.E. Aerospace Technology, Department of Aerospace Engineering, Madras Institute of Technology Campus, Anna University, Chennai).

> **Interactive Mission Simulator (Live Demo):**  
> [Launch the 7-Stage Mars Mission Simulator](https://thunderingpluse.github.io/mars-reconnaissance-satellite/) *(powered by GitHub Pages — or open `mars_mission_sim/mars_mission_sim.html` locally in any browser)*

---

## 1. Mission Overview & Top-Level Specifications

The satellite is designed for **Mars orbital reconnaissance**—delivering high-resolution optical imagery and surface/atmospheric spectrometry from a low sun-synchronous polar mapping orbit.

| Parameter | Specification |
| :--- | :--- |
| **Mission Objective** | Mars orbital reconnaissance (high-resolution optical imaging & spectrometry) |
| **Target Orbit** | Sun-synchronous polar mapping orbit, `300–400 km` altitude (`~93°` inclination) |
| **Mission Duration** | `≥ 2 Earth years` (`~1.06 Mars years`, 1 Mars year ≈ 687 Earth days) |
| **Payload** | High-resolution optical camera (`GSD ≤ 5 m`) + surface composition spectrometer (`SNR ≥ 40 dB`) |
| **Wet Mass Constraint** | `< 1500 kg` (mid-class launch vehicle fairing, `~3–4 m` diameter) |
| **Power Budget** | `500–800 W` average (rigid CFRP solar array + Li-ion battery backup; Mars solar flux `~590 W/m²`) |
| **Propulsion System** | Bipropellant MMH/NTO (`Isp ≥ 300 s`, `Δv ≤ 1200 m/s`, `≥ 10%` propellant margin) |
| **Communications & Storage** | X-band high-gain downlink `≥ 2 Mbps` (`≥ 3 dB` margin), `≥ 16 Gb` onboard storage buffer |
| **Attitude Control (ADCS)** | 3-axis stabilized (`≤ 0.05°` pointing accuracy, `≤ 0.01°` knowledge, `≤ 0.5°/s` slew rate) |

---

## 2. Derived Subsystem Requirements (18 Requirements)

Eighteen derived requirements were established across six core subsystems, with six key requirements traced through **Baseline → Sizing & Interfaces → Trade-Off → Risk → Verification & Validation (V&V)**.

| Subsystem | ID | Requirement | Verification |
| :--- | :--- | :--- | :--- |
| **Thermal** | `TH-01` | Maintain payload electronics between `–20 °C` and `+50 °C` | Analysis |
| | `TH-02` | Keep propellant lines above `5 °C` during eclipse | Analysis |
| | `TH-03` | Radiator rejects `≥ 120 W` peak heat load | Analysis / Test |
| **Propulsion** | `PR-01` | Mars Orbit Insertion (MOI) into `300–400 km` orbit within `Δv ≤ 1200 m/s` | Analysis |
| | `PR-02` | Bipropellant chemical propulsion with `Isp ≥ 300 s` | Test |
| | `PR-03` | Propellant margin `≥ 10%` beyond nominal `Δv` (reserves disposal `Δv`) | Analysis |
| **Structure** | `ST-01` | Withstand `10 Grms` random launch vibration | Test |
| | `ST-02` | Structural mass `≤ 20%` of wet mass | Analysis |
| | `ST-03` | Deployed solar array fundamental frequency `≥ 15 Hz` | Analysis / Test |
| **Payload** | `PL-01` | Ground Sample Distance (GSD) `≤ 5 m` at nadir | Analysis |
| | `PL-02` | Peak data output `≤ 50 Mbps` (C&DH interface limit) | Analysis |
| | `PL-03` | Signal-to-noise ratio `≥ 40 dB` | Analysis / Test |
| **ADCS** | `AD-01` | 3-axis pointing accuracy `≤ 0.05°` | Analysis |
| | `AD-02` | Pointing knowledge `≤ 0.01°` (star tracker + IMU) | Test |
| | `AD-03` | Slew rate `≤ 0.5°/s` (reaction-wheel torque limit) | Analysis |
| **Communications** | `CM-01` | X-band downlink `≥ 2 Mbps` during Earth-visibility windows | Test |
| | `CM-02` | Link margin `≥ 3 dB` at worst-case Earth–Mars range | Analysis |
| | `CM-03` | Onboard storage `≥ 16 Gb` between downlink passes | Analysis / Test |

---

## 3. Key Sizing, Trade-Offs & Budgets

### A. Propulsion Sizing (Tsiolkovsky Rocket Equation)
Using a bipropellant MMH/NTO system ($I_{sp} = 300\text{ s}$, $g_0 = 9.81\text{ m/s}^2$) selected over monopropellant hydrazine ($I_{sp} \approx 220\text{ s}$):

$$\frac{m_0}{m_f} = \exp\left(\frac{\Delta v}{I_{sp} \, g_0}\right), \qquad m_p = m_0 \left[1 - \exp\left(-\frac{\Delta v}{I_{sp} \, g_0}\right)\right]$$

For an initial wet mass $m_0 = 1500\text{ kg}$ and a nominal MOI burn $\Delta v = 1080\text{ m/s}$ (within the $1200\text{ m/s}$ budget, with aerobraking trimming the capture apoapsis and $\sim 120\text{ m/s}$ held in reserve under `PR-03` for end-of-life disposal raise to $\sim 600\text{ km}$):

$$m_p \approx 461\text{ kg}$$

### B. Data & Downlink Budget
A key systems finding is that **X-band downlink capacity—not onboard storage—is the primary data bottleneck**:

| Metric | Value | Basis |
| :--- | :--- | :--- |
| Time to fill `16 Gb` buffer | `≈ 5.3 min` | `50 Mbps` peak payload output (`PL-02`) |
| Time to drain full buffer | `≈ 2.2 hr` | `2 Mbps` X-band downlink (`CM-01`) |
| Daily downlink capacity | `≈ 57.6 Gb/day` | `~8 hr/day` Earth contact window |
| Peak-rate imaging per day | `≈ 19 min/day` | `57.6 Gb ÷ 50 Mbps` |
| One-way Earth–Mars signal delay | `≈ 3–22 min` | Closest approach to solar conjunction (requires autonomous safe mode) |

### C. Consolidated Subsystem Baselines
* **Thermal (`TH-01`):** Passive radiator sized for `~590 W/m²` Mars solar flux + redundant thermostatic trim heaters + custom `≥ 10`-layer MLI blanket.
* **Structure (`ST-03`):** Rigid CFRP solar array panels (`~18 Hz` first mode, `3 Hz` margin over `15 Hz` floor) with single-axis spring-latch hinges.
* **Payload (`PL-01`):** Optical focal length sized with margin across the `300–400 km` mapping altitude band.
* **ADCS (`AD-01`):** Star tracker + IMU + 3-axis reaction wheel array.
* **Comms (`CM-01`):** X-band high-gain antenna + deep-space transponder (DSN-class support).
* **Disposal (COSPAR Cat III):** End-of-life Hohmann orbit raise from `~350 km` to `~600 km` (`Δv ≈ 110 m/s`), propellant/pressurant venting, battery depassivation, and permanent RF shutdown (`≥ 99%` impact avoidance over 20 years, `≥ 95%` over 50 years).

---

## 4. Interactive 7-Stage Mars Mission Simulator

The repository includes a standalone, zero-dependency HTML5 Canvas simulator ([mars_mission_sim/mars_mission_sim.html](mars_mission_sim/mars_mission_sim.html)) that animates the full mission lifecycle with live telemetry panels:

1. **Stage 1 — Mission Overview:** Launch pad readiness and top-level requirements summary.
2. **Stage 2 — Launch & Earth Link:** Ascent to `300 km` parking orbit (`~9 min`, `7.73 km/s`), Max-Q, fairing separation, and S-band telemetry link (`2 kbps` up / `64 kbps` down).
3. **Stage 3 — Orbit Transition (TMI):** Earth parking orbit (`90.5 min`) → Trans-Mars Injection burn (`Δv = 3.59 km/s`, `C3 ≈ 8.7 km²/s²`, `v∞ ≈ 2.94 km/s`).
4. **Stage 4 — Cruise to Mars:** `210`-day heliocentric transfer (`1.00 → 1.52 AU`, solar flux `1361 → 586 W/m²`, `TCM-1` to `TCM-3`, light-time delay).
5. **Stage 5 — Orbit Correction & Mars Insertion:** MOI burn (`Δv = 1080 m/s`, `~461 kg` propellant) into elliptical capture (`350 × 16,500 km`) and aerobraking trim to `350 km` circular mapping orbit (`3.38 km/s`, `~116 min` period).
6. **Stage 6 — Data Collection:** Live imaging/spectrometry cycle, `16 Gb` onboard buffer fill/drain gauge, Earth visibility windows, and `2 Mbps` X-band downlink.
7. **Stage 7 — Disposal & End of Life:** Orbit raise to `~600 km` (`Δv ≈ 110 m/s`), propellant venting, battery depassivation, RF shutdown, and planetary protection verification.

### Simulator Controls
* **Advance / Back:** `Space` / `→` / `PageDown` (or `›`) · `←` / `PageUp` (or `‹`)
* **Jump to Start / End:** `Home` / `End` · Click any top progress bar segment
* **Viewport:** `Scroll` to zoom · `Click & drag` to pan · `F` fullscreen · `H` hide data boxes · `R` restart
* **Data Boxes:** Drag to reposition · Drag bottom-right corner to resize · Double-click to reset

---

## 5. Repository Structure

```text
mars-reconnaissance-satellite/
├── README.md                              # Project documentation & engineering overview
├── index.html                             # GitHub Pages entry point (redirects to simulator)
├── mars_mission_sim/
│   ├── mars_mission_sim.html              # Interactive 7-stage HTML5 Mars Mission Simulator
│   └── README.txt                         # Quick simulator usage guide
└── docs/
    ├── Team_B_Mars_Report.docx            # Full 8-chapter Systems Engineering Project Report
    ├── Team_B_Mars_Presentation.pptx      # 25-slide Systems Engineering Design Presentation
    └── Mars_Mission_MCQs.docx             # Concept review MCQs & answer key
```

---

## 6. Author & Academic Context

* **Author:** Shreyansh Seshadri M (`Roll No: 2025612039`)
* **Course:** AO3008 – Spacecraft Systems Engineering (Team B Design Project)
* **Program:** M.E. Aerospace Technology, Department of Aerospace Engineering, Madras Institute of Technology (MIT) Campus, Anna University, Chennai
