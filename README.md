# Forecast ledger · Branch Points: Geopolitics in Scenarios

Public track record of every forecast published in Branch Points: Geopolitics in Scenarios, including the ones that turn out wrong.

**Website:** https://kingkizo1220.github.io/forecast-ledger  
**Newsletter:** https://branchpoints.substack.com

## Contents

- `index.html` – the website. The list of forecasts is the JSON block `<script id="data">` near the end of the file.
- `forecasts/` – one file per forecast (`pe-YYYY-NNN.md`) and its OpenTimestamps proof (`.ots`).
- `reports/` – the published reports as PDF.
- `fonts/` – typefaces used by the site (SIL Open Font License), served from this repository.

## How to verify a forecast

Download a forecast file and its `.ots` proof, then drop both on [opentimestamps.org](https://opentimestamps.org). The proof shows when the file's fingerprint was anchored in the Bitcoin blockchain; any later change to the file breaks it. Forecast files are never edited after timestamping; a revised estimate is a new entry that refers back to the old one.
