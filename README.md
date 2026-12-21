# More Flow, Less Oxygen

Repo: `high-flow-low-extraction` (proposed rename, not yet applied on GitHub)
Site title: More Flow, Less Oxygen — a high-flow, low-extraction Long COVID phenotype, simulated.

Interactive static page: a Long COVID phenotype with preserved peak VO2,
supranormal cardiac output, and impaired systemic oxygen extraction (0.55 vs
~0.85 healthy), modelled across 10 simulation families.

This is a patient-led explainer. It is not medical advice, and nothing here
is a prescription.

## Publishing on GitHub Pages

1. Create a new **public** repository on GitHub (e.g. `the-extraction-gap`).
2. Push this folder to it (see below).
3. In the repo: Settings → Pages → Build and deployment → Source:
   "Deploy from a branch" → Branch: `main` / `(root)` → Save.
4. The site will be live at `https://<username>.github.io/the-extraction-gap/`
   within a few minutes.

```bash
git init
git add .
git commit -m "The Extraction Gap (Simv1) — initial GitHub Pages site"
git branch -M main
git remote add origin https://github.com/<username>/the-extraction-gap.git
git push -u origin main
```

The `.nojekyll` file in this folder tells GitHub Pages to serve the
page exactly as written, with no Jekyll processing.

## Files

- `index.html` — the complete site (single self-contained file, ~54 KB,
  exported from the current Dec 10, 2026 Simv1 build)
- `.nojekyll` — disables Jekyll processing on GitHub Pages

## Privacy check before posting publicly

- No name, surname, city, hospital, or clinician name appears in the page.
- It does say "patient" throughout, gives the full iCPET/model profile,
  mentions Mestinon once, and is dated "Snapshot 10 Dec 2026".
- A rare phenotype is identifiable in combination — publishing is
  effectively permanent, even if the repo is later deleted.
