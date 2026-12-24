# Glass Production Intelligence: furnace digital twin and decision support

An interactive, engineering-grade digital twin of a container-glass furnace, distributor, three forehearths and forming lines A, B and C, with production, energy, quality, emissions and human-supervised decision support. It runs entirely in the web browser. No server, no login, no install.

It extends the earlier forehearth model (https://tayyab000111.github.io/Furnace/) with a full melter, composition-based viscosity, prediction models, a flow-simulation case, data import, scenarios, approvals and an assistant.

## What is in this zip

Everything is in **one flat folder (32 files, no sub-folders)**, so GitHub's web upload takes it in one go.

| File | What it is |
|---|---|
| `index.html` | The page. Without the other files next to it, the page stays blank. |
| `*.js`, `*.css`, `*.wasm` | The app code and the in-browser model runtime. |
| `*.onnx`, `model_cards.json`, `fluegel_validation.json` | The prediction models and their test results. |
| `logo.png` | The Belle Craft Glass logo. |
| `synthetic_plant_year.csv`, `cfd_result.json` | Demonstration data and the flow-simulation result. |
| `.nojekyll` | Hidden, empty file; tells GitHub to serve the files as they are. |
| `source-code.zip` | Source code, Python plant model, training scripts, flow-simulation case and documentation (one file; GitHub does not need to unpack it). |
| `README.md` | This file. |

## What is new in version 6 (24 Dec 2026)

- **Setpoints**: every SP field takes any value inside the equipment limits (typed, arrows or − / +); values outside are refused with the allowed range and the reason. PV follows SP.
- **Full screen** for the 3D furnace simulation (Esc or "Exit full screen" returns); the duplicate 3D view in B · Temperature was removed.
- **Alerts** in B and J: "Fix this alert" previews the smallest safe change and its effects, and applies it only after you confirm; "Suggestions / recommendations" shows the options with effects, affected modules and trade-offs. Nothing changes the plant without confirmation.
- **Change highlighting**: values that depend on a change light up in light orange; round timer button next to the assistant (default 3 s, + / −, middle press switches it off).
- **Factory and outdoor temperature** next to the clock: factory ambient (model input) and outdoor weather (live by town name, or entered by hand), each with its source and time.
- **Viscosity is now temperature- and composition-dependent everywhere in the flow**: composition → VFT → viscosity at every point of the melt. The earlier flow simulation used a constant 32 Pa·s; the Flow simulation tab compares VFT viscosity, one effective viscosity and 32 Pa·s, shows the **viscosity distribution map**, and exports every field (JSON, CSV).
- **OpenFOAM reference runs** re-done with the VFT viscosity law; `postprocess.py` exports every field with units, residuals and convergence. The VFT run did not settle; the app says so and does not use its numbers (see `docs/OPENFOAM.md`).
- **Assistant** answers free questions from live data, with typos and either language: value, why, what affects it, how to raise or lower it (computed by running the model), recommendations.
- **Charts**: axis titles with units on every chart; tooltips stay while hovering. Rolling numbers, drag-to-reorder top tiles, animated confirmations.
- **Python version of the plant model** delivered separately (`Glass-Production-Intelligence-Python-model.zip`) and also inside `source-code.zip` (`python/`).

## What is new in version 5 (23 Dec 2026)

- Assistant button and welcome message use the animated Belle Craft logo; contact details in the welcome.
- Browser tab icon is the Belle Craft logo; name and company at the bottom of the page.
- The language-model connection is no longer part of the app. It is an optional add-on file, `language-model.js`, delivered separately: put it next to `index.html` to bring the option back, delete it to remove it.

## What is new in version 4 (22 Dec 2026)

- **B · Temperature rebuilt natively**: the original furnace model is no longer embedded or linked. Its 3D view, control screen, zone sections, forming-line cards, viscosity tool, graphs and constants are now part of the app and run on the same simulation as every other tab.
- **Control screen** with the three melter crowns and all 13 throat, distributor and forehearth A/B/C zones: setpoint (SP) and actual (PV) shown separately, − / + buttons, glass out, burner output, fan and cooling air. Changes show at once in the 3D model, graphs, viscosity and gob weight.
- **Zone temperatures in 3D**: live SP / PV / glass tags on every zone; channel glass coloured on its own 1150–1320 °C scale.
- **3D navigation**: zoom towards the cursor, double-click any part to fly to it, new Throat, Distributor, Forehearths and Spout A/B/C views; labels fade out close up, so the spouts can be inspected in detail.
- **AI models** tab rewritten for management presentation.
- **User guide** (Word, editable) delivered separately: `Glass-Production-Intelligence-User-Guide.docx`.

## What is new in version 3 (22 Dec 2026)

- **Belle Craft Glass** logo and name at the top left; **EN / 中文 / EN + 中文** language switch, **Save** and **Reset** at the top right.
- **Time controls** for every simulation at once: Pause 暂停, Real time, 1 min/s, 10 min/s, 1 h/s (also drive the original model).
- **Furnace rebuilt from the engineering drawing**: melting tank 6.0 × 3.5 m, end-port regenerative firing with two ports, twin regenerators with the drawn checker layers, decks at +3.900 and +10.000 m, foundation 25 × 10 m. Dimensions not on the drawing are listed in `ASSUMPTIONS_AND_LIMITS.md` (inside the source zip) and marked A in the app.
- **B · Temperature** now contains the **original live furnace model** (throat → distributor → forehearths), linked both ways with the twin (replaced in version 4 by the native model), plus the glass-path transport model with real delays, throat geometry inputs, a tracer, burner-plane sections and the combustion-space plan view.
- **K · Batch, redox & bubbles**: batch blanket, reactions and gas release, redox and sulfate fining, bubble tracking, flue-gas composition.
- **C · Gas**: the energy intensity map is now live and 3D (rotate, or switch to a flat map). No cloud-sharing links anywhere.

## Publish it on GitHub Pages (no programming needed)

The page is blank if any file is missing, because `index.html` loads the others. Upload **all** files.

1. Unzip this file. Open the folder `Glass-Production-Intelligence`. You see about 32 files and no sub-folders.
2. Open your repository, e.g. https://github.com/tayyab000111/Furnace. If it has files from earlier attempts, delete them first: easiest is **Settings → General → Danger Zone → Delete this repository**, then create it again with the same name, **Public**.
3. In the repository click **Add file → Upload files**. In the folder, press **Ctrl + A** (select all) and drag all files onto the GitHub page. Wait until all files are listed (the `.wasm` file is 15 MB and takes a moment). Click **Commit changes**.
4. The hidden `.nojekyll` file may not be selected by Ctrl + A on Windows. That is fine: the page works without it. To add it anyway: **Add file → Create new file**, name `.nojekyll`, leave empty, **Commit**.
5. **Settings → Pages**: Source **Deploy from a branch**, branch **main**, folder **/ (root)**, **Save**.
6. Wait 1–3 minutes (the **Actions** tab shows a green tick when done), then open https://tayyab000111.github.io/Furnace/ and press **Ctrl + F5**.

Check: at the top right of the page it should say **Prediction models ready** after a few seconds.

## First use

Open the page and wait a few seconds until the top right says **Prediction models ready**. Then:

- **3D view**: drag to rotate, scroll to zoom, click any part to change it. View buttons: Furnace, Section, Regenerators, Whole plant, Forming end, Top.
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
| Flow simulation | App flow model with viscosity from the VFT curve at every point; matches an exact solution within 2 %. **Not validated against plant measurements.** OpenFOAM reference: constant-viscosity run settled, VFT run did not settle (not used). |
| Live sensor connection | REST and WebSocket readers implemented; **not connected to any plant**. |
| Model tests | `npm test` in `app/` of the source: 37 of 37 checks pass. Python model reproduces the app's base case. |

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
