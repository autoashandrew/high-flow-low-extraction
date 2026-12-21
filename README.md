# High Flow, Low Extraction

**A high-flow, low-extraction Long COVID phenotype, simulated.**

🌐 **Live site:** https://autoashandrew.github.io/high-flow-low-extraction/

One patient's invasive exercise test (iCPET), modelled ten different
ways. The heart and lungs are strong — peak VO₂ is 114% of predicted and
cardiac output 150% of predicted — but the tissues extract only about
half the oxygen they should (extraction 0.55 vs ~0.85 healthy), because
blood flow through the capillaries is severely uneven. The heart
compensates by pumping far more blood than normal.

This is a patient-led explainer and an open dataset. It is **not medical
advice**, and nothing here is a prescription or a treatment
recommendation. It is a single case (n=1) — a case study, not a study.

## What's here

| Path | What it is |
|---|---|
| `index.html` | The website itself — the story, the numbers, and all 10 simulation families, readable top to bottom |
| `data/` | The raw data, organised by patient — start with `data/README.md` |
| `data/patients/patient-1/` | Patient 1's dataset: staged iCPET, blood-gas series, summary, lactate, pulmonary function (CC0) |
| `data/data_dictionary.md` | Every data column and unit, defined |

Simulations reference folder: planned — each simulation family will get
a folder with its full write-up and code, linked from the site.

## The headline numbers

- Peak VO₂ **3,150 mL/min — 114% predicted** (preserved, not reduced)
- Peak cardiac output **29.38 L/min — 150% predicted**
- Peak oxygen extraction **0.55** (healthy ~0.85); resting extraction
  supine **0.16–0.18** (normal ~0.25–0.30)
- Flow unevenness (capillary transit-time dispersion, σ/MTT)
  **≈1.07–1.10** vs healthy 0.18–0.43
- Filling pressures *fall* on standing/exercise: RAP 9 → 5, PCWP 15 → 4
- DLCO **102.3% predicted** — the lungs' diffusing surface is normal
- No right-to-left shunt on exercise bubble study

## Using the data

Data is **CC0** — use it for anything, no permission needed. If you
refit, reuse, or find an error, an issue on this repo is welcome.
Patient data is shared without names, exact dates, exact ages,
anthropometrics, institutions, or clinician names; see
`data/patients/patient-1/README.md` for what is included, what is
withheld, and the caveats (including why single-stage values are noisy).

## Licence

- Data: CC0 1.0
- Site text and code in this repo: free to reuse with attribution
  (CC BY 4.0) unless a file says otherwise
