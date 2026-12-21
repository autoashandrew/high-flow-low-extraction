# Data — More Flow, Less Oxygen

Reusable data behind the site, organised by patient so more datasets can
be added over time without changing the structure.

## Patients

| Folder | Who | Grade | Contents |
|---|---|---|---|
| `patients/patient-1/` | The patient this site is about (single case, Long COVID, iCPET 2026) | A — full staged iCPET | Staged iCPET table, per-sample blood-gas series, headline summary, lactate series, pulmonary function |

Future patients will be added as `patients/patient-2/`, `patient-3/`, …
only with their consent, in the same formats, after the same privacy
sweep (no names, exact dates, exact ages, anthropometrics, institutions,
or clinician names). Grades: **A** = full staged iCPET, **B** = iCPET
peak summary only, **C** = non-invasive CPET screen.

## Shared files

- `data_dictionary.md` — every column and unit, shared across patients.

## Licence

Data: CC0 1.0 — use it for anything, no permission needed. Attribution
appreciated but not required.

Shared for research and education. Not medical advice, and one patient's
numbers do not describe what another patient's results mean.
