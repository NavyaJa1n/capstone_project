# Seawater Intrusion with a Cutoff Wall

A web calculator for the analytical solution of Sun et al. (2026), *Advances in Water Resources* 212, 105301
(https://doi.org/10.1016/j.advwatres.2026.105301).

Given aquifer, wall and fluid properties, it identifies which of the paper's six scenarios (a-f) applies,
computes the freshwater-seawater interface toe with and without the wall, and draws the interface profile
for that scenario.

## Scope

- Confined aquifer only.
- Inland boundary: constant flux, or constant head converted to flux (Eq. C6, adapted to the confined case).
- Toe: Eqs. 8, 17-23. Profile: Eqs. 9-16 and 7.
- Pool and Carrera (2011) mixing correction, Eq. 43 (flux) or Eq. 44 (head). Set `αT = 0` to switch it off.
- Unconfined and "Other aquifer types" tabs are placeholders.
- Steady state, sharp interface, Dupuit-Forchheimer assumption. Results near the wall are approximate (paper, Sec. 2.2 and 3.1).

## Implementation progress

Counted by item (8 of 13 paper items done):

```text
[############--------] 62%
```

| # | Paper item | Reference | Status |
|---|---|---|---|
| 1 | Inputs and validation | Algorithm 1, Step 1 | ✅ Done |
| 2 | Density ratio and dimensionless variables (confined) | Eqs. 2, 8 | ✅ Done |
| 3 | Constant inland flux boundary | Eq. 4 | ✅ Done |
| 4 | Constant head converted to flux | Eq. C6 | ✅ Done (confined adaptation; the paper derives C6 for unconfined) |
| 5 | Scenario identification (a-f) | Eq. 23 | ✅ Done |
| 6 | Interface toe location | Eqs. 17-22 | ✅ Done |
| 7 | Interface elevation profile | Eqs. 9-16, 7 | ✅ Done |
| 8 | Mixing correction | Eqs. 43, 44 | ✅ Done |
| 9 | Hydraulic head distribution output and plot | Eqs. 9-16, Fig. 8 | ❌ Remaining |
| 10 | Unconfined aquifer (heads, toe, limits, head-to-flux) | Eqs. 24-38, App. B, C | ❌ Remaining |
| 11 | Simplified impermeable thin wall (cases A-C) | Eqs. 39-42 | ❌ Remaining |
| 12 | Critical wall opening heights | Sec. 3.2, Fig. 7 | ❌ Remaining |
| 13 | Validation against SEAWAT and lab data | Figs. 4, 6, D1 | ❌ Remaining (outside this app) |

Note: Algorithm 1 writes α = (ρs − ρf)/ρf. The app uses α = ρf/(ρs − ρf) from Eq. 2, which is the form the equations require.

## Requirements

- Python 3.9 or newer
- Git (only to clone the repository)
- Internet access in the browser (Plotly is loaded from the jsDelivr CDN)

## Run locally

### 1. Get the code

```bash
git clone https://github.com/<user>/<repo>.git
cd <repo>
```

### 2. Create and activate a virtual environment

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

If PowerShell blocks the activation script, run this once and activate again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

The prompt should now start with `(.venv)`.

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the app

```bash
python app.py
```

### 5. Open the app

Go to http://127.0.0.1:5000 in your browser. Press `Ctrl+C` in the terminal to stop the server, and run `deactivate` to leave the virtual environment.

### 6. Check that it works

With the default inputs in constant flux mode, the results should match the paper (Sec. 3.1):

| Inputs | Toe (m) |
|---|---|
| No wall | 191.7 |
| Lw = 0 | 106.0 |
| Lw = 38 | 144.0 |
| Lw = 77 | 181.0 |
| Lw = 115 | 188.3 |

Set `hw = 18` for the wall cases. In constant head mode with `hf = 36.5` and `L = 1000`, the inland flux should be about 0.336 m²/d. The paper has no confined head-mode example, so this value is a self-computed check.

### Troubleshooting

| Problem | Fix |
|---|---|
| `python` not found on Windows | Use `py -m venv .venv` |
| Port 5000 already in use | `PORT=5001 python app.py` (macOS/Linux) or `$env:PORT=5001; python app.py` (PowerShell) |
| Blank graph | Check your internet connection; Plotly loads from a CDN |
| Old page after an update | Hard refresh with `Ctrl+F5` |

## Using the app

1. Check or change the input values. Defaults reproduce the paper's large-scale confined case.
2. Choose **Constant flux** or **Constant head** under Inland boundary.
3. Press **Process output** (or press Enter in the last field).
4. Read the scenario, toe positions and percentage reduction in intrusion length.
5. Use the graph: hover points for values; press the **i** button beside the title for an explanation.
6. **Download snapshot** saves inputs and outputs as a text file. **Reset to defaults** restores the paper's values.

Invalid inputs are marked in red with the reason, for example wall opening height not smaller than aquifer thickness.

## Project layout

| File | Purpose |
|---|---|
| `app.py` | Flask server and API (`/api/config`, `/api/calculate`, `/api/snapshot`) |
| `calc.py` | Input validation, scenario test, toe and profile equations |
| `static/` | `index.html`, `style.css`, `app.js` (front end) |
| `Procfile`, `render.yaml` | Deployment settings |
| `requirements.txt` | Python dependencies |

## Environment variables

- `HOST` (default `127.0.0.1`) and `PORT` (default `5000`) for `python app.py`.
- `WEB_CONCURRENCY` sets the gunicorn worker count when using the Procfile.

## Citation

Sun, J., Shi, W., Wu, H., Yang, J., Lu, C. (2026). A novel analytical solution for quantifying seawater intrusion
in coastal aquifers embedded with a cutoff wall. *Advances in Water Resources*, 212, 105301.