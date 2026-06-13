# LS-DYNA Crash Analysis Toolkit (Repo Under Maintenance)

> Post-processing and analysis tools for LS-DYNA non-linear FEA crash simulations.
> Developed to complement LS-DYNA workflows and digital twin integration at **Pegatron Corporation**.

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python)](https://python.org)
[![ANSYS](https://img.shields.io/badge/Toolchain-LS--DYNA%20%7C%20ANSYS%20Mechanical-FFB500)](https://ansys.com)

---

## Overview

Large-scale deformation and crash analysis generates massive result datasets.
This toolkit provides Python-based post-processing to extract engineering-critical
metrics including energy balance verification, occupant safety criteria, and
structural reliability assessment — all essential for digital twin integration.

---

## Features

| Module | Capability |
|--------|-----------|
| `result_parser.py` | ASCII/CSV result loader, synthetic data generator |
| `stress_analysis.py` | Von Mises, principal stresses, safety factors, fatigue (Basquin) |
| `energy_analysis.py` | HG/IE ratio check, energy conservation, crash pulse metrics |
| `visualization.py` | F-D curves, energy history, stress distribution, summary dashboard |

---

## Engineering Background

### Energy Balance Criterion

LS-DYNA uses under-integrated elements (ELFORM=2) for speed, which introduces
**hourglass modes** — non-physical deformation modes with zero strain energy.
The model is considered valid if:

```
E_hourglass / E_internal < 5%  (throughout simulation)
```

### Head Injury Criterion (HIC)

Per FMVSS 208 regulation:

```
HIC₁₅ = max_{t₁,t₂} { (t₂-t₁) · [1/(t₂-t₁) · ∫_{t₁}^{t₂} a dt]^2.5 }

Limit: HIC₁₅ ≤ 700
```

### Specific Energy Absorption (SEA)

A key crashworthiness metric for lightweight structural components:

```
SEA = E_absorbed / mass  (J/kg)
```

---

## Installation

```bash
git clone https://github.com/anujntu1/ls-dyna-crash-analysis.git
cd ls-dyna-crash-analysis
pip install -r requirements.txt
```

---

## Quick Start

```python
from src.result_parser import SyntheticCrashResultGenerator
from src.energy_analysis import EnergyBalanceAnalyzer, CrashPulseAnalyzer

# Generate synthetic crash data (or load from LS-DYNA ASCII export)
gen = SyntheticCrashResultGenerator(v0_kmh=56.0, mass_kg=1500.0)
res = gen.generate()

# Energy balance check
check = EnergyBalanceAnalyzer.energy_quality_check(
    res.hourglass_energy, res.internal_energy
)
print(check)
# {'max_hg_ratio': 0.019, 'pass': True, 'recommendation': 'Model OK'}
```

---

## Run the Demo

```bash
python examples/crash_analysis_demo.py
```

Simulates a 56 km/h frontal impact and outputs:
- Stress analysis of 30 structural elements (safety factors, fatigue life)
- Energy balance verification (hourglass check)
- Occupant safety metrics (HIC₁₅, OLC, Δv)
- 4-panel summary dashboard

---

## Digital Twin Integration

LS-DYNA results can be fed into the
[digital-twin-pipeline](https://github.com/anujntu1/digital-twin-pipeline)
to build structural ROMs for real-time predictive monitoring:

1. Extract peak stress fields and energy histories from multiple LS-DYNA runs
2. Build POD-ROM using [rom-ansys-twin-builder](https://github.com/anujntu1/rom-ansys-twin-builder)
3. Deploy ROM in ANSYS Twin Builder for real-time structural health monitoring

---

## Author

**Anuj Chauhan, Ph.D.**  
Section Manager, Software R&D — Pegatron Corporation  
[LinkedIn](https://www.linkedin.com/in/anuj-chauhan-phd-5a8ba411a/) | anujntuchem@gmail.com
