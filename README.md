# Consumer GNSS Spoofing Detection Benchmark

<p align="center">
  <img src="https://img.shields.io/badge/Devices-6%20Models-brightgreen" alt="Devices">
  <img src="https://img.shields.io/badge/Scenarios-Static%20%7C%20Dynamic-blue" alt="Scenarios">
  <img src="https://img.shields.io/badge/Bands-L1%20%7C%20L5%20%7C%20Dual--Freq-orange" alt="Bands">
  <img src="https://img.shields.io/badge/License-CC--BY--4.0-lightgrey" alt="License">
</p>

## What's Inside

A comprehensive collection of raw GNSS measurements captured from **real-world meaconing spoofing attacks** targeting consumer smartphones and wearables. This benchmark enables reproducible evaluation of spoofing detection algorithms under realistic conditions.

**Key Features:**
- 📡 Multi-constellation coverage (GPS, Galileo, BeiDou, GLONASS, QZSS)
- 📱 Six heterogeneous consumer devices with diverse chipsets
- 🚶 Both stationary and mobile receiver scenarios
- 🎯 Precise attack timing annotations for supervised learning

---

## Quick Start

### Get the Data

Full dataset (~115 MB compressed) available in [**Releases**](../../releases/latest).

```bash
# Clone repository
git clone https://github.com/[username]/gnss-spoofing-benchmark.git

# Download data archive from Releases tab
# Extract to project root
unzip GNSS_Spoofing_Benchmark_v1.0.zip
```

---

## Device Fleet

| Category | Device | Chipset | Dual-Freq |
|----------|--------|---------|-----------|
| Smartphone | Google Pixel 6 | Broadcom BCM4776 | ✅ L1+L5 |
| Smartphone | Huawei Mate 40 | HiSilicon Kirin 9000 | ✅ L1+L5 |
| Smartphone | Xiaomi Mi 8 | Broadcom BCM4775 | ✅ L1+L5 |
| Smartphone | Redmi K60 Ultra | MediaTek Dimensity 9200+ | ✅ L1+L5 |
| Wearable | Pixel Watch (Gen 1) | Broadcom BCM4776 | ❌ L1 only |
| Wearable | Pixel Watch 2 | Qualcomm SW5100 | ❌ L1 only |

---

## Experimental Scenarios

### Attack Configurations

| Code | Description | Spoofed Bands |
|------|-------------|---------------|
| `st_L1` | Stationary receiver, L1-only attack | L1 |
| `st_L5` | Stationary receiver, L5-only attack | L5 |
| `st_L15` | Stationary receiver, dual-band attack | L1 + L5 |
| `dy_L1` | Mobile receiver, L1-only attack | L1 |
| `dy_L5` | Mobile receiver, L5-only attack | L5 |
| `dy_L15` | Mobile receiver, dual-band attack | L1 + L5 |
| `normal` | Baseline recordings (no attack) | — |

### Attack Timeline (Ground Truth)

Spoofing injection periods with GPS Time of Week (TOW) references:

| Session | Attack Mode | TOW Start | TOW End | Approx. Duration |
|---------|-------------|-----------|---------|------------------|
| st_L15 | L1+L5 | 258028 | 258653 | 10 min |
| st_L1 | L1 | 262228 | 262860 | 10 min |
| st_L5 (Phase A) | L5 | 265395 | 265490 | 1.5 min |
| st_L5 (Phase B) | L5 | 266310 | 267054 | 12 min |

> 📅 **Reference Epoch:** 2025-07-30 (GPS Week 2324)

---

## Repository Layout

```
gnss-spoofing-benchmark/
│
├── static/                    # Stationary experiments
│   ├── L1_attack/
│   │   └── session_YYYYMMDD_HHMM/
│   │       ├── pixel6/
│   │       ├── mate40/
│   │       ├── mi8/
│   │       ├── k60ultra/
│   │       ├── pixelwatch1/
│   │       └── pixelwatch2/
│   ├── L5_attack/
│   └── L1L5_attack/
│
├── dynamic/                   # Mobile experiments
│   ├── L1_attack/
│   ├── L5_attack/
│   └── L1L5_attack/
│
├── baseline/                  # Clean recordings
│
└── metadata/
    ├── device_specs.json
    └── attack_timeline.csv
```

---

## File Format

Each recording follows the standard **Android GnssLogger** output format with optimized content:

```
# Header: device metadata
# Version: ... Platform: ... Manufacturer: ... Model: ...

# Column definitions
# Raw,utcTimeMillis,TimeNanos,LeapSecond,TimeUncertaintyNanos,...

# Measurement records
Raw,1753840212998,934580149375,18,0.0,-1437874496418804609,...
Raw,1753840213001,934580152375,18,0.0,-1437874496418801609,...
```

**Preserved Fields:**
- Carrier-to-Noise Density (C/N₀)
- Pseudorange and Carrier Phase
- Doppler Shift
- Satellite Vehicle ID & Constellation
- Receiver Clock Biases

---

## Usage Notes

### For Machine Learning Applications

1. **Labeling:** Use `attack_timeline.csv` to generate binary labels (0=authentic, 1=spoofed) based on GPS TOW
2. **Windowing:** Recommended window size of 5 epochs with stride of 1 for temporal models
3. **Splitting:** Suggest leave-one-device-out cross-validation to evaluate generalization

### Data Preprocessing

```python
# Example: Load and parse a log file
import pandas as pd

def parse_gnss_log(filepath):
    with open(filepath, 'r') as f:
        lines = [l for l in f if l.startswith('Raw,')]
    # Parse CSV-like format
    # ...
```

---

## Citation

📢 **Citation information coming soon!**

This dataset accompanies a research paper currently under peer review. Please check back for the official BibTeX citation once published.

In the meantime, if you use this dataset, please reference this repository:
```
[Dataset] Consumer GNSS Spoofing Detection Benchmark. 
Available at: https://github.com/S7AM1NA/real-world-consumer-smart-devices-GNSS-spoofing-dataset
```

---

## License

This dataset is released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

You are free to:
- **Share** — copy and redistribute the material
- **Adapt** — remix and build upon the material

Under the condition that you give appropriate credit.

---

## Contact

For questions or issues regarding this dataset:
- 📧 Open a GitHub Issue

---

<p align="center">
  <i>Enabling reproducible research in GNSS security</i>
</p>
