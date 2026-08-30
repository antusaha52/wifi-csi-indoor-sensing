# WiFi CSI System for Real-Time Indoor Positioning and Activity Sensing

Real-time, device-free indoor positioning and activity sensing using WiFi Channel State Information (CSI) — built entirely from two commodity ESP32 microcontrollers at a total hardware cost under **$20**.

**Author:** Antu Saha
**Supervisor:** Dr. Sharif Md Sharafuddin, Professor, Department of Physics, Shahjalal University of Science and Technology (SUST)

---

## Overview

Every WiFi receiver compliant with 802.11n or later must compute Channel State Information (CSI) — the per-subcarrier complex channel response — internally, in order to demodulate OFDM signals. This project repurposes that already-computed measurement as a **device-free, infrastructure-light sensing modality**: no camera, no wearable, no GPS.

The system uses two ESP32 modules — one continuously injecting 802.11 packets, the other capturing CSI in promiscuous mode across 490 OFDM subcarriers on the 2.4 GHz band (Channel 11) — feeding a real-time Python signal-processing pipeline and a browser-based visualization dashboard.

## How it works

Two positioning features are derived from first-principles electromagnetic and OFDM theory:

- **Amplitude centroid** — the energy-weighted mean subcarrier index, used as a lateral-position proxy. As a person moves sideways relative to the TX–RX baseline, the centroid of the amplitude spectrum shifts measurably.
- **Phase-slope proxy** — since the ESP32 lacks hardware phase calibration (no correction for carrier/sampling frequency offset), raw CSI phase is unusable for direct ranging. Instead, this project computes a proxy from the *gradient of log-amplitude across subcarriers*, which tracks the same underlying path-length information while being robust to uncalibrated hardware.

These two features are combined geometrically: a phase-slope-proxy measurement constrains the person's position to an ellipse (TX and RX as foci — standard bistatic radar geometry), and the amplitude centroid supplies the complementary coordinate to resolve a 2D position estimate.

The project also formally derives and documents the **left-right and front-back ambiguities** inherent to single-link amplitude-based sensing, rather than treating them as an afterthought.

## System architecture

```
ESP32-TX (packet injection, 100 pkt/s)
        │  WiFi
        ▼
ESP32-RX (promiscuous-mode CSI capture, 490 subcarriers)
        │  USB Serial (CSV)
        ▼
Python pipeline (feature extraction + Savitzky–Golay smoothing)
        │  JSON
        ▼
HTML/JavaScript dashboard (Chart.js + Canvas ImageData)
```

**Dashboard panels:**
1. Position estimate (amplitude centroid vs. phase-slope proxy)
2. Thermal activity heatmap (time × subcarrier × amplitude)
3. Signal timeline (RSSI + mean amplitude)
4. Instantaneous amplitude spectrum

## Repository structure

```
/firmware   — ESP32-TX and ESP32-RX C firmware (packet injection, CSI capture callback)
/python     — csi_processor.py: serial parsing, feature extraction, smoothing, JSON export
/dashboard  — index.html, dashboard.js: real-time four-panel visualization
/report     — Full project report (PDF)
```

## Results

Over a 513-frame, 7.264 s captured session, the system tracked a person's lateral movement across the monitored area and detected a discrete approach-to-receiver event via a step change in RSSI, consistent with the underlying propagation model.

**Note on scope:** results are qualitative and proxy-based. No quantitative ground-truth position error (e.g. against a motion-capture or UWB reference) has been measured yet — this is identified as priority future work rather than claimed as an existing result.

## Limitations

- No quantitative positioning accuracy benchmark against ground truth
- Front-back ambiguity is characterized but not resolved (requires multi-node triangulation or an antenna array)
- Phase-slope proxy is an amplitude-based approximation, not calibrated phase — so range output should be read as a relative, qualitative indicator, not a metric distance

## Future work

- Multi-node triangulation to resolve position ambiguities
- Hardware/software phase calibration for true distance ranging
- Machine-learning-based activity classification (CNN/LSTM on the CSI time-subcarrier matrix)
- Multi-antenna (MIMO) sensing for 3D positioning
- Quantitative ground-truth evaluation

## Tech stack

`ESP-IDF (C)` · `Python (NumPy, SciPy)` · `JavaScript` · `Chart.js` · `HTML5 Canvas`

## License

MIT (or your preferred license — add a LICENSE file)
