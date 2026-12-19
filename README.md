# Facial Measurement Norms & Face Shape Statistics (JSON and CSV)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Hugging Face Dataset](https://img.shields.io/badge/Hugging%20Face-thefacereport%2Ffacial--measurement--norms-FFD21E?logo=huggingface&logoColor=000)](https://huggingface.co/datasets/thefacereport/facial-measurement-norms)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25418224.svg)](https://doi.org/10.5281/zenodo.25418224)
[![The Face Report MCP connector](https://glama.ai/mcp/connectors/com.thefacereport/face-shape-hairstyle-finder/badges/score.svg)](https://glama.ai/mcp/connectors/com.thefacereport/face-shape-hairstyle-finder)

Aggregate facial measurement percentiles, face shape distributions, symmetry score bands, and MediaPipe 478-landmark geometric definitions from [The Face Report](https://thefacereport.com).

- **12 facial measurement norms (p05–p95 + mean)** across **36,895** pose-corrected analyses (closed UTC day `2026-12-03`, Engine v4)
- **6-class face shape distributions & symmetry score bands** across **2,048,842** classified analyses (`2026-08-01` to `2026-10-31`, 92 closed UTC days, plus 1-day repeat-scan sensitivity check)
- **Harmony & symmetry score study** across **43,183** scored analyses (closed UTC day `2026-11-15`)
- **Reproducible MediaPipe 478-landmark definitions & 6-shape classifier profiles** (`@mediapipe/tasks-vision` `0.10.32`)

All data is aggregate and anonymous — no photos, no facial landmark coordinates of individuals, no names, and no demographic attributes are included or stored. Licensed under **CC BY 4.0**.

Mirrors and primary documentation:
- **Hugging Face Dataset:** [thefacereport/facial-measurement-norms](https://huggingface.co/datasets/thefacereport/facial-measurement-norms) (7 tabular configs in Dataset Viewer)
- **Official MCP Registry:** `io.github.TaroSchenker/facial-measurement-norms` ([`server.json`](server.json)) · **Glama Connector (Rated A):** [com.thefacereport/face-shape-hairstyle-finder](https://glama.ai/mcp/connectors/com.thefacereport/face-shape-hairstyle-finder)
- [Facial Measurement Norms](https://thefacereport.com/guides/facial-measurement-norms)
- [Face Shape Statistics (2,048,842 analyses)](https://thefacereport.com/guides/face-shape-statistics)
- [Face Analysis Study (43,183 analyses)](https://thefacereport.com/guides/face-analysis-study)
- [How Face Shape Detection Works (code & method)](https://thefacereport.com/guides/how-face-shape-detection-works)

---

## Remote MCP Server (Streamable HTTP)

The Face Report exposes a public, read-only Model Context Protocol (MCP) server (Streamable HTTP over `POST`, no API key, no sign-in, no photo upload), declared in [`server.json`](server.json):

- **Endpoint:** `https://thefacereport.com/api/mcp`
- **Documentation:** https://thefacereport.com/plugin
- **Glama listing & Inspector:** [Glama connector](https://glama.ai/mcp/connectors/com.thefacereport/face-shape-hairstyle-finder) (browse tool schemas, check quality score, or test online with [Glama MCP Inspector](https://glama.ai/mcp/inspector))
- **Tools (3, read-only):**
  1. `find_face_shape` — classify face shape (oval, round, square, heart, oblong, diamond) from four multiple-choice observations using the same classifier rules packaged here.
  2. `styles_for_face_shape` — return recommended haircuts, glasses frames, and beard styles for a given face shape.
  3. `face_shape_statistics` — return the 2,048,842-analysis face shape distribution and symmetry bands.

```json
{
  "mcpServers": {
    "the-face-report": {
      "url": "https://thefacereport.com/api/mcp"
    }
  }
}
```

---

## Files

| File | Format | What it is | Sample / Scope |
| --- | --- | --- | --- |
| `data/facial-measurement-norms.json` / `.csv` | JSON, CSV | Percentiles (`p05`–`p95`), means, calculator reference bands, formulas, and MediaPipe landmark indices for 12 facial measurements | `n = 36,895` analyses (`2026-12-03`, Engine v4) |
| `data/face-shape-distributions.json` / `.csv` | JSON, CSV | 6-shape counts, shares, monthly breakdown (Aug–Oct 2026), and 1-day repeat-scan check (`2026-11-11`, JSON) | `n = 2,048,842` analyses (`2026-08-01` to `2026-10-31`) |
| `data/symmetry-score-bands.json` / `.csv` | JSON, CSV | 0–100 facial symmetry score distribution across 7 score bands | `n = 2,015,960` analyses (`2026-08-01` to `2026-10-31`) |
| `data/face-analysis-study.json` | JSON | Harmony & symmetry summary stats (`mean`, `median`, `sd`, `p10`/`p90`/`p99`/`p999`), harmony bands, and mean harmony by shape | `n = 43,183` analyses (`2026-11-15`) |
| `data/face-analysis-study-shapes.csv` | CSV | Face shape counts, shares, and mean harmony scores from the 15 Nov 2026 study | `n = 43,183` analyses (`2026-11-15`) |
| `data/face-analysis-study-harmony-bands.csv` | CSV | Share of analyses across 5 harmony score bands (`Below 50` to `80 and above`) | `n = 43,183` analyses (`2026-11-15`) |
| `data/landmark-definitions.json` / `.csv` | JSON, CSV | Exact MediaPipe Face Landmarker (`0.10.32`, 478-point mesh) indices, anatomical descriptions, and 12 bilateral symmetry pairs | 38 active landmarks, 12 symmetry pairs |
| `data/shape-classifier-profiles.json` / `.csv` | JSON, CSV | Centroid profiles, tolerances, weights (`5/17`, `4/17`, `5/17`, `3/17`), and borderline margin (`0.25`) for live Engine v4 and historical Aug–Oct 2026 engine | 6 shapes × 2 engine versions |

Full field definitions, units, and source provenance are in [DATA_DICTIONARY.md](DATA_DICTIONARY.md).

Always-current upstream CSVs for the 92-day face shape and symmetry tables are also hosted directly on `thefacereport.com`:
- `https://thefacereport.com/data/face-shape-statistics-2026-08-01-to-2026-10-31-v1.csv`
- `https://thefacereport.com/data/symmetry-score-bands-2026-08-01-to-2026-10-31-v1.csv`

---

## Snapshot Highlights (Verified Figures)

### 1. Twelve Facial Measurement Norms (`n = 36,895`, `2026-12-03` UTC, Engine v4)

| Measurement | Unit | p05 | p10 | p25 | Median (p50) | p75 | p90 | p95 | Mean | Calculator band |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Canthal tilt | `°` | -1.0° | -0.2° | +1.3° | **+2.8°** | +4.3° | +5.7° | +6.5° | +2.78° | +0.5° to +5.5° |
| Eye spacing | ratio | 1.09 | 1.12 | 1.18 | **1.25** | 1.32 | 1.40 | 1.45 | 1.25 | 1.14 to 1.36 |
| Face width-to-height (fWHR) | ratio | 1.80 | 1.86 | 1.95 | **2.06** | 2.17 | 2.30 | 2.39 | 2.07 | 1.90 to 2.20 |
| Face length-to-width | ratio | 1.11 | 1.14 | 1.18 | **1.22** | 1.27 | 1.31 | 1.34 | 1.23 | — |
| Pupil distance / face width | ratio | 0.43 | 0.45 | 0.46 | **0.48** | 0.50 | 0.51 | 0.52 | 0.48 | 0.45 to 0.51 |
| Midface length | ratio | 0.39 | 0.40 | 0.41 | **0.43** | 0.45 | 0.46 | 0.47 | 0.43 | 0.40 to 0.46 |
| Lower face length | ratio | 0.37 | 0.38 | 0.39 | **0.41** | 0.42 | 0.44 | 0.45 | 0.41 | 0.38 to 0.43 |
| Jaw-to-cheekbone width | ratio | 0.75 | 0.76 | 0.77 | **0.79** | 0.81 | 0.83 | 0.84 | 0.79 | 0.76 to 0.82 |
| Mouth width / face width | ratio | 0.32 | 0.33 | 0.35 | **0.37** | 0.40 | 0.43 | 0.45 | 0.38 | 0.34 to 0.41 |
| Nose / mouth width | ratio | 0.72 | 0.75 | 0.80 | **0.84** | 0.88 | 0.92 | 0.94 | 0.84 | 0.76 to 0.90 |
| Nose length / face height | ratio | 0.19 | 0.19 | 0.20 | **0.21** | 0.21 | 0.22 | 0.23 | 0.21 | 0.19 to 0.23 |
| Lip fullness | ratio | 0.27 | 0.29 | 0.34 | **0.39** | 0.44 | 0.50 | 0.53 | 0.40 | 0.30 to 0.48 |

*Note on calculator bands:* The reference bands are empirical calculator calibration ranges, not clinical norms or universal aesthetic ideals. `fwhr` uses an upper-eyelid-midpoint-to-upper-lip vertical anchor rather than a brow-to-upper-lip anchor, so compare it only with this definition.

### 2. Face Shape Distribution (`n = 2,048,842`, `2026-08-01` to `2026-10-31`)

| Face shape | Analyses | Share of analyses | August 2026 | September 2026 | October 2026 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Oval | 1,003,805 | 49.0% | 233,629 | 351,258 | 418,918 |
| Oblong | 296,546 | 14.5% | 70,060 | 102,285 | 124,201 |
| Square | 291,996 | 14.3% | 70,787 | 106,004 | 115,205 |
| Round | 203,369 | 9.9% | 49,573 | 71,790 | 82,006 |
| Heart | 142,197 | 6.9% | 34,207 | 48,794 | 59,196 |
| Diamond | 110,929 | 5.4% | 27,039 | 39,920 | 43,970 |
| **Total** | **2,048,842** | **100.0%** | **485,295** | **720,051** | **843,496** |

In the same 92-day window, **9.8%** of analyses with stored symmetry counts (`198,207` of `2,015,960`) scored 90 or above on the 0–100 symmetry scale, and **0.4%** (`8,874`) scored 95 or above (median band `75 to 79`).

---

## Methodology & Scope Limitations

1. **Landmark extraction (browser-side):** Front-facing photos are processed locally in the browser using Google's MediaPipe Face Landmarker (`@mediapipe/tasks-vision` `0.10.32`), producing 478 3D landmarks plus a 4×4 facial transformation matrix (`outputFacialTransformationMatrixes`). Photos are not stored for free tools, and free analysis results are deleted after 2 UTC days.
2. **3D pose correction (Engine v4):** For the `2026-12-03` facial measurement norms (`2026-12-04-frontal-mirror-burst-v4`), 11 ratios are computed on the frontalized mesh (inverse-rotated around the mesh centroid using the transpose of the 3×3 rotation matrix) to remove head-turn and chin-down pitch bias. `facial-index` (face length-to-width) is computed on the live visible mesh.
3. **Closed-window snapshots and engine versions:** Because scoring engines are periodically recalibrated, every table records its exact UTC date window and `engine_version`. Do not mix values across engine versions (`2026-07-22-symmetry-v3-face-shape-v2`, `2026-11-13-thirds-medians-ratio-bands-v2`, and `2026-12-04-frontal-mirror-burst-v4`).
4. **Unit of observation:** Counts are **of analyses, not of unique people or any general population**. Users are self-selected visitors to free online tools, and repeat scans by the same browser session are included. A 1-day row-by-row sensitivity check (`2026-11-11`, `27,865` counted analyses across `9,189` first-per-session scans) showed no shape share shifted by more than ~1 percentage point when restricting to each session's first scan.
5. **No demographics and no clinical claims:** No sex, age, or ancestry data is collected or stored for free analyses, so distributions are pooled. Measurements come from consumer phone/webcam photos at unknown camera distances (not caliper anthropometry).
6. **Percentiles instead of ceilings:** Maximum values recorded in any snapshot (`max` in `face-analysis-study.json`) are single-day observations, never theoretical or all-time ceilings. Use percentiles (`p05`–`p95`, `p90`, `p99`, `p999`) for durable reference comparisons.

---

## Quickstart

### Hugging Face Datasets

```python
from datasets import load_dataset

norms = load_dataset("thefacereport/facial-measurement-norms", split="train")
shapes = load_dataset("thefacereport/facial-measurement-norms", "face_shape_distributions", split="train")
```

### Python

```python
import csv
import json
from pathlib import Path

# Load the 12 facial measurement norms (JSON)
norms = json.loads(Path("data/facial-measurement-norms.json").read_text(encoding="utf-8"))
by_id = {m["id"]: m for m in norms["measurements"]}

tilt = by_id["canthal-tilt"]
print(f"Canthal tilt median: +{tilt['percentiles']['p50']}° (IQR: {tilt['percentiles']['p25']}° to {tilt['percentiles']['p75']}°)")

# Load the 2,048,842-analysis face shape table (CSV)
with open("data/face-shape-distributions.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        print(f"{row['face_shape']:8s} {int(row['analyses']):>10,d} ({row['share_percent']}%)")
```

### JavaScript / Node.js

```js
import { readFileSync } from "node:fs";

const norms = JSON.parse(readFileSync("data/facial-measurement-norms.json", "utf8"));
const profiles = JSON.parse(readFileSync("data/shape-classifier-profiles.json", "utf8"));

for (const m of norms.measurements) {
  console.log(`${m.id.padEnd(15)} p50=${m.percentiles.p50} (p10=${m.percentiles.p10}, p90=${m.percentiles.p90})`);
}

const v4Profiles = profiles.profiles.filter((p) => p.status === "live");
console.log("Loaded live Engine v4 shape profiles:", v4Profiles.map((p) => p.shape));
```

---

## Companion Open Research

- **[Find Your Type Statistics (2026)](https://thefacereport.com/guides/find-your-type-statistics)** — 4,502,629 taps across 48,356 runs and 1,084,545 grids on 9,986 AI-generated adult faces (`2026-11-10` to `2026-11-16`), with downloadable CSVs for traits, countries (17 countries with ≥500 runs), and summary metrics.

---

## Citation

If you use these tables or landmark definitions in research, journalism, benchmarks, or software, please cite:

```bibtex
@dataset{thefacereport_2026_facial_measurement_norms,
  author       = {{The Face Report}},
  title        = {{Facial Measurement Norms and Face Shape Statistics (MediaPipe 478 Landmarks)}},
  year         = 2026,
  publisher    = {Known by One, LLC},
  version      = {1.0.0},
  doi          = {10.5281/zenodo.25418224},
  url          = {https://thefacereport.com/guides/facial-measurement-norms},
  note         = {Aggregate percentiles (n = 36,895, 3 Dec 2026) and face shape / symmetry distributions (n = 2,048,842, Aug-Oct 2026). CC BY 4.0.}
}
```

Plain-text attribution:
> Facial measurement norms and face shape statistics by [The Face Report](https://thefacereport.com/guides/facial-measurement-norms) (CC BY 4.0).

---

## License

Data files (`data/*.json`, `data/*.csv`) and documentation in this repository are Copyright 2026 Known by One, LLC, publisher of [The Face Report](https://thefacereport.com), and are licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. See [LICENSE](LICENSE).
