<div align="center">

# Ramsey Spectroscopy of Muonium

**Coherent two-level (qubit) control, Ramsey interferometry, and open-quantum-system (Lindblad) simulation in QuTiP — the quantum-information toolkit, applied to a precision measurement of the muonium Lamb shift.**

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![QuTiP](https://img.shields.io/badge/simulation-QuTiP-6E44FF)](https://qutip.org/)
[![Jupyter](https://img.shields.io/badge/notebook-Jupyter-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

<img src="docs/figures/ramsey_spectroscopy.png" width="900" alt="Four-panel Ramsey spectroscopy: Ramsey fringes vs detuning for three delay times, population over time, a 2D map of population vs time and detuning, and final population vs detuning for several decay rates."/>

*Ramsey fringes of the excited-state population ρ₂₂ vs detuning: longer free-precession delays narrow the central fringe (sharper frequency resolution); the 2D map shows phase accumulated during free precession read out by the second π/2 pulse.*

</div>

---

## Why this exists

**Muonium** (M = μ⁺e⁻) is a hydrogen-like atom in which the proton is replaced by a positive muon. Because it is purely leptonic, it is a clean testbed for QED and for physics beyond the Standard Model — and the muon's anomalous magnetic moment already hints that muons may not be "just heavy electrons."

One place such physics could appear is the **Lamb shift**, the small QED splitting between the 2S₁ᐟ₂ and 2P₁ᐟ₂ levels. The best measurement of the muonium Lamb shift reaches ~2.4 MHz ([Ohayon *et al.*, PRL **128**, 011802 (2022)](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.128.011802)), and its precision is limited by the **natural linewidth**: the 2P₁ᐟ₂ → 1S₁ᐟ₂ spontaneous-emission rate γ₁₀ ≈ 100 MHz.

**Ramsey's method of separated oscillatory fields** is a way past that limit. Instead of one long drive (Rabi), the atom sees two short π/2 pulses with a period of *free precession* between them. The interrogation linewidth is set by the free-precession time, not by how long you can drive — so decay and power broadening hurt you less. This repository simulates that scheme end-to-end and asks: **how much can Ramsey spectroscopy sharpen the muonium Lamb-shift measurement?**

## The quantum-information toolkit behind it

The application is atomic physics, but the machinery is exactly what's used to characterise **qubits**:

- **A two-level system *is* a qubit.** The driven two-level system, Rabi oscillations and π/2 pulses are single-qubit rotations.
- **Ramsey interferometry is qubit metrology.** The π/2 → free-precession → π/2 sequence is the same experiment used to measure a qubit's dephasing time (T₂\*) and detuning — here it sharpens a spectroscopic line below the natural linewidth.
- **The Bloch sphere** is the qubit-state picture, used here to track the sequence stage by stage.
- **The Lindblad master equation** (`qutip.mesolve` with collapse operators) is the standard open-quantum-system model for decoherence — spontaneous emission in this problem, T₁/T₂ in a qubit.

So beneath the muonium application, this is a self-contained exercise in **coherent control and open-system simulation** — the same stack used to characterise superconducting qubits.

## What the notebook does

Building up in the same order as the write-up, all in [`ramsey_muonium.ipynb`](ramsey_muonium.ipynb):

1. **Driven two-level system** — optical Bloch equations under the rotating-wave approximation; Rabi oscillations, power broadening, and the Lorentzian lineshape.
2. **Spontaneous emission** — the Lindblad master equation (`qutip.mesolve` with collapse operators √γ σ₋); how the decay rate reshapes the steady state and the natural linewidth.
3. **Single-field ("Rabi") spectroscopy** — transition probability vs detuning as a function of flight time, and how γ limits the achievable sharpness.
4. **Ramsey sequence** — π/2 → free precession → π/2, read out as the excited-state population ρ₂₂; fringe narrowing with delay time, and loss of fringe visibility with decay.
5. **Three-level extension** — the 2S₁ᐟ₂ / 2P₁ᐟ₂ / 1S₁ᐟ₂ system with the γ₁₀ loss channel, the configuration relevant to the real Lamb-shift measurement.

## A few results

| | |
|---|---|
| <img src="docs/figures/bloch_sphere.png" width="420"/> | **Bloch-sphere picture of the Ramsey sequence.** The state starts at the pole, the first π/2 pulse tips it into the equator, it precesses freely at the detuning δ, and the second π/2 pulse maps the accumulated phase onto a measurable population. |
| <img src="docs/figures/natural_linewidth.png" width="420"/> | **Natural-linewidth broadening.** Excited-state population vs detuning for a finite decay rate γ = Ω₀ (blue) versus γ → 0 (red): decay lowers and broadens the line, setting a floor on single-field resolution. |
| <img src="docs/figures/single_field_spectroscopy.png" width="420"/> | **Single-field spectroscopy.** Longer flight times sharpen the central peak (smaller FWHM) but the signal amplitude falls — the trade-off Ramsey spectroscopy is designed to beat. |

The full set of figures — Rabi with and without dephasing, the decay-rate sweep, the 2D population maps and every Ramsey panel — is rendered inline in the notebook.

## Run it

```bash
git clone https://github.com/doukhanov/muonium-ramsey-spectroscopy.git
cd muonium-ramsey-spectroscopy
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab ramsey_muonium.ipynb
```

The notebook is self-contained — QuTiP does the time evolution, and every figure regenerates from the cells.

## The write-up

The full derivation — two-level Hamiltonian, dipole coupling and the RWA, the density-matrix formulation, the Lindblad decay term, the Ramsey sequence and the Lamb-shift energy scales — is in [`docs/muonium_ramsey_report.pdf`](docs/muonium_ramsey_report.pdf).

## Reference

B. Ohayon, G. Janka, I. Cortinovis, *et al.*, *Precision measurement of the Lamb shift in muonium*, **Phys. Rev. Lett. 128, 011802 (2022)**. [doi:10.1103/PhysRevLett.128.011802](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.128.011802)

## Acknowledgements

Semester project (2024), guided by **Prof. Ben Ohayon**, Technion.

## License

MIT — see [LICENSE](LICENSE).
