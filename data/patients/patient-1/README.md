# Patient 1 — data

Dataset for Patient 1, the patient the *High Flow, Low Extraction* site is about. Index of all patients: `../../README.md`. Shared column definitions: `../../data_dictionary.md`.

Raw, reusable data behind the simulation grid, for anyone who wants to
check, refit, or build on it. Single patient (n=1), Long COVID, invasive
cardiopulmonary exercise test (iCPET) with right-heart catheterisation,
performed unmedicated. Test performed in 2026; exact date, exact age,
anthropometrics, and clock times are withheld (see *Withheld* below).

## Files

| File | What it is |
|---|---|
| `icpet_staged.csv` | Stage-by-stage iCPET table: work rate, VO2, cardiac output, heart rate, stroke volume, SvO2, blood pressure, filling pressures (RAP, PA, PCWP), pulmonary vascular measures, arterial blood gases, and derived extraction ratio per stage |
| `icpet_blood_gas_series.csv` | Per-sample arterial/mixed-venous gas series during exercise: sample index (relative, clock times removed), SvO2, derived extraction — the series that reproduces the 0.44–0.50 submaximal plateau and 0.55 peak |
| `icpet_summary.csv` | Headline rest/peak values with units, % predicted, and notes |
| `lactate_series.csv` | Lactate at baseline, peri-peak, and ~60 min post-exercise |
| `pft_summary.csv` | Pulmonary function tests, including DLCO 102.3% predicted |
| `../../data_dictionary.md` | Every column, unit, and caveat defined (shared across patients) |

## Headline values

Peak VO2 3,150 mL/min (114% predicted) · peak cardiac output 29.38 L/min
(150% predicted) · peak extraction 0.55 (healthy ~0.85) · supine resting
extraction 0.16–0.18 · peak RAP 5 / PCWP 4 mmHg (upright) vs supine rest
9 / 15 · DLCO 102.3% predicted · no right-to-left shunt on exercise
bubble study.

## Read this before using it

- **n=1.** This is one patient's test, not a cohort. It can generate and
  test hypotheses; it cannot establish how common this phenotype is.
- **Single-stage Fick values are noisy.** The staged table is transcribed
  as reported, including non-monotonic swings (e.g. the 120 W cardiac
  output / stroke volume spike). Trends and peak values are reliable;
  individual mid-test stages are not precise.
- **Two rests exist.** The staged table's `rest` row is upright,
  in the exercise lab. The supine catheterisation rest (RAP 9, PCWP 15,
  extraction 0.16–0.18) is in `icpet_summary.csv`. The gap between them
  is the posture/preload signal, not an error.
- **Derived column.** `extraction_ratio_derived` = Ca−vO2 / CaO2,
  calculated from the reported contents. It reproduces the reported
  plateau (0.44–0.50) and peak (0.55).
- **Haemoglobin.** 16.4 g/dL (pre-test lab) is the value used for
  content calculations; the blood-gas analyser read 14.4–15.4 g/dL
  during exercise. Noted in `icpet_summary.csv`.

## Withheld (not in this folder)

Exact test date (month/year only in prose), exact age (adult, 20s),
height/weight/BMI, hospital and clinician names, imaging reports, and
clock times of samples. A phenotype this rare cannot be fully
anonymised; the patient has chosen to share the physiology anyway.
NIRS (muscle oxygen) and small-fibre biopsy results will be added as
separate files when they exist — they are not in this release.

## Licence

Data: CC0 1.0 — use it for anything, no permission needed.
Attribution is appreciated but not required: *More Flow, Less Oxygen —
high-flow, low-extraction Long COVID dataset (n=1 iCPET).*

This dataset is shared for research and education. It is not medical
advice, and it does not describe what any other patient's results mean.
