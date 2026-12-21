# Glass Production Intelligence: furnace digital twin and decision support

An interactive, engineering-grade digital twin of a container-glass furnace, distributor, three forehearths and forming lines A, B and C, with production, energy, quality, emissions and human-supervised decision support. It runs entirely in the web browser. No server, no login, no install.

It extends the earlier forehearth model (https://tayyab000111.github.io/Furnace/) with a full melter, composition-based viscosity, prediction models, a flow-simulation case, data import, scenarios, approvals and an assistant.

## What is in this zip

Everything is in **one flat folder (31 files, no sub-folders)**, so GitHub's web upload takes it in one go.

| File | What it is |
|---|---|
| `index.html` | The page. Without the other files next to it, the page stays blank. |
| `*.js`, `*.css`, `*.wasm` | The app code and the in-browser model runtime. |
| `*.onnx`, `model_cards.json`, `fluegel_validation.json` | The prediction models and their test results. |
| `synthetic_plant_year.csv`, `cfd_result.json` | Demonstration data and the flow-simulation result. |
| `.nojekyll` | Hidden, empty file; tells GitHub to serve the files as they are. |
| `source-code.zip` | Source code, training scripts, flow-simulation case and documentation (one file; GitHub does not need to unpack it). |
| `README.md` | This file. |

## Publish it on GitHub Pages (no programming needed)

The page is blank if any file is missing, because `index.html` loads the others. Upload **all** files.

1. Unzip this file. Open the folder `Glass-Production-Intelligence`. You see about 30 files and no sub-folders.
2. Open your repository, e.g. https://github.com/tayyab000111/Furnace. If it has files from earlier attempts, delete them first: easiest is **Settings → General → Danger Zone → Delete this repository**, then create it again with the same name, **Public**.
3. In the repository click **Add file → Upload files**. In the folder, press **Ctrl + A** (select all) and drag all files onto the GitHub page. Wait until all files are listed (the `.wasm` file is 15 MB and takes a moment). Click **Commit changes**.
4. The hidden `.nojekyll` file may not be selected by Ctrl + A on Windows. That is fine: the page works without it. To add it anyway: **Add file → Create new file**, name `.nojekyll`, leave empty, **Commit**.
5. **Settings → Pages**: Source **Deploy from a branch**, branch **main**, folder **/ (root)**, **Save**.
6. Wait 1–3 minutes (the **Actions** tab shows a green tick when done), then open https://tayyab000111.github.io/Furnace/ and press **Ctrl + F5**.

Check: at the top right of the page it should say **Prediction models ready** after a few seconds.

## First use

Open the page and wait a few seconds until the top right says **Prediction models ready**. Then:

- **3D view**: drag to rotate, scroll to zoom, click any part to change it. View buttons: Furnace, Whole plant, Forming end, Top.
- **Process inputs** (left): every change propagates to the 3D model, all indicators and every chart.
- **Top bar**: Pause/Run, simulation speed, **Settle** (jump 24 h ahead), **Reset** (back to the 25 Nov 2026 HMI base case), **Save** (stamped JPEG/PDF + all inputs, kept 2 years in the browser).
- **Tabs**: A Production · B Temperature · C Gas · D Environment · E Thermal · F Composition · G Delays · H Quality · I Emissions · J Decisions · AI models · Flow simulation · Data · Scenarios & history · Guide.
- **Assistant** (bottom right, "Ask"): explains every function with live values, reviews the plant, runs what-ifs, finds setpoints for a target viscosity, reads files; its conversation can be saved.

## Honest status

| Part | Status |
|---|---|
| Viscosity from composition (Fluegel 2007) | Implemented and **checked against the paper**: melting points of all 7 standard glasses within 0.4 °C of the paper's model values. |
| Melter, forehearth, energy, production, quality models | Implemented, running live. Forehearth calibrated to the 25 Nov 2026 HMI. **Glass, gob and defect values are estimates** until calibrated with plant measurements. |
| Prediction models (melter surrogate, gas, quality, anomaly) | Trained, exported, **running in the browser**. Melter surrogate trained on 880 runs of the physics model. Gas/quality/anomaly models trained on a **synthetic** year: they prove the method, not plant accuracy. |
| Flow simulation (CFD) | 2D case **prepared and executed** (about 24 h simulated). **Not mesh-checked, not validated**; constant viscosity overstates flow speed. |
| Live sensor connection | REST and WebSocket readers implemented; **not connected to any plant**. |
| Model tests | `npm test` in `app/` of the source: 23 of 23 checks pass. |

Read `docs/ASSUMPTIONS_AND_LIMITS.md` inside `source-code.zip` before using numbers for decisions.

## Change the app (for a developer)

```
unzip source-code.zip && cd app
npm install
npm run dev      # local preview at http://localhost:5173
npm test         # model checks
npm run build    # writes the website to ../site (upload all its files to the repository)
```

Retrain the prediction models on plant data: see `docs/MODELS.md` in `source-code.zip`.

Tayyab Sohail · Belle Craft Glass · R&D
