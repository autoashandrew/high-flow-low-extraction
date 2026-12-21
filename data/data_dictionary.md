# Data dictionary

## icpet_staged.csv — one row per exercise stage

Protocol: upright cycle ergometer, 20 W/min ramp to 185 W, invasive CPET
with pulmonary artery catheter. `rest` = upright rest in the exercise lab
(not the supine cath rest — see README).

| Column | Unit | Meaning |
|---|---|---|
| stage | — | rest, freewheel (unloaded pedalling), 1min–9min, peak, recovery |
| work_rate_w | W | External work rate |
| vo2_ml_min | mL/min | Oxygen uptake |
| cardiac_output_l_min | L/min | Cardiac output (Fick) |
| heart_rate_bpm | bpm | Heart rate |
| stroke_volume_ml | mL | Stroke volume (derived; noisy at single stages) |
| svo2_pct | % | Mixed venous oxygen saturation |
| bp_systolic_mmhg / bp_diastolic_mmhg | mmHg | Systemic arterial pressure |
| rap_mmhg | mmHg | Right atrial pressure |
| pa_systolic_mmhg / pa_diastolic_mmhg / mean_pa_mmhg | mmHg | Pulmonary artery pressures |
| pcwp_mmhg | mmHg | Pulmonary capillary wedge pressure |
| pvr_wood_units | WU | Pulmonary vascular resistance |
| tpg_mmhg | mmHg | Transpulmonary gradient (mean PA − PCWP) |
| pa_compliance_ml_mmhg | mL/mmHg | Pulmonary artery compliance |
| cao2_ml_dl / cvo2_ml_dl / cav_o2_ml_dl | mL/dL | Arterial, mixed-venous, and arterio-venous oxygen content difference |
| pao2_mmhg / paco2_mmhg | mmHg | Arterial oxygen / carbon dioxide partial pressures |
| arterial_ph | — | Arterial pH |
| extraction_ratio_derived | ratio | Ca−vO2 / CaO2, derived from the content columns |

## icpet_blood_gas_series.csv

| Column | Meaning |
|---|---|
| sample_index | Sequential sample number (1 = first exercise sample, 9 = peak, 10 = early recovery). Clock times removed. |
| phase | exercise / peak / recovery |
| svo2_pct | Mixed venous oxygen saturation, % |
| extraction_ratio_derived | Extraction calculated from that sample's paired arterial/venous gases |

## icpet_summary.csv / pft_summary.csv / lactate_series.csv

Long-format: `measure, value, unit, pct_predicted, condition/note`.
`pct_predicted` is blank where no predicted value applies. Conditions
distinguish supine cath rest from upright exercise values where it matters.
