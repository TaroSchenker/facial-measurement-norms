# Data Dictionary

Complete schema, units, definitions, engine versions, and source pages for every file in `data/`.

---

## 1. `facial-measurement-norms.json` and `facial-measurement-norms.csv`

- **Source page:** `https://thefacereport.com/guides/facial-measurement-norms`
- **Sample:** `n = 36,895` analyses with all 12 measurements present
- **Snapshot window:** `2026-12-03` (`2026-12-03T00:00:00Z` to `2026-12-04T00:00:00Z`, one closed UTC day)
- **Engine version:** `2026-12-04-frontal-mirror-burst-v4`
- **Row granularity:** 1 row per facial measurement (12 rows total)

| Field (CSV) | JSON Path | Type | Unit / Format | Description |
| --- | --- | --- | --- | --- |
| `id` | `measurements[].id` | string | slug | Stable identifier (`canthal-tilt`, `eye-spacing`, `fwhr`, `facial-index`, `ipd`, `midface`, `lower-third`, `mandible-width`, `mouth-width`, `nose-width`, `nose-face`, `lip-ratio`) |
| `label` | `measurements[].label` | string | text | Human-readable measurement name |
| `unit` | `measurements[].unit` | string | `degrees` or `ratio` | Measurement unit (`degrees` for `canthal-tilt`, dimensionless `ratio` for the other 11) |
| `mesh_space` | `measurements[].mesh_space` | string | `frontalized` or `live_visible_mesh` | Whether computed on the 3D pose-corrected frontalized mesh (11 ratios) or the live visible mesh (`facial-index`) |
| `n_analyses` | `snapshot.n_analyses` | integer | count | Total analyses in the closed snapshot (`36895`) |
| `date_utc` | `snapshot.date_utc` | string | ISO 8601 date | Closed UTC calendar day (`2026-12-03`) |
| `engine_version` | `snapshot.engine_version` | string | version tag | Scoring/geometry engine identifier (`2026-12-04-frontal-mirror-burst-v4`) |
| `p05` | `measurements[].percentiles.p05` | number | unit of row | 5th percentile |
| `p10` | `measurements[].percentiles.p10` | number | unit of row | 10th percentile |
| `p25` | `measurements[].percentiles.p25` | number | unit of row | 25th percentile (lower quartile) |
| `p50` | `measurements[].percentiles.p50` | number | unit of row | 50th percentile (median) |
| `p75` | `measurements[].percentiles.p75` | number | unit of row | 75th percentile (upper quartile) |
| `p90` | `measurements[].percentiles.p90` | number | unit of row | 90th percentile |
| `p95` | `measurements[].percentiles.p95` | number | unit of row | 95th percentile |
| `mean` | `measurements[].mean` | number | unit of row | Arithmetic mean across the 36,895 analyses |
| `calculator_band_min` | `measurements[].calculator_reference_band.min` | number or empty/`null` | unit of row | Lower edge of the free calculator's empirical reference band (empty/`null` for `facial-index`, which has no separate ratio band) |
| `calculator_band_max` | `measurements[].calculator_reference_band.max` | number or empty/`null` | unit of row | Upper edge of the free calculator's empirical reference band (empty/`null` for `facial-index`) |
| `mediapipe_landmarks` | `measurements[].mediapipe_landmarks` | string (`; `-separated) / int[] | MediaPipe indices | Exact 0–477 landmark indices used in the measurement formula |
| *(JSON only)* | `measurements[].formula` | string | expression | Explicit geometric formula over the MediaPipe landmark indices |
| `definition` | `measurements[].definition` | string | text | Plain-language geometric definition |
| `note` | `measurements[].note` | string | text | Distribution interpretation and measurement caveats |

---

## 2. `face-shape-distributions.json` and `face-shape-distributions.csv`

- **Source page:** `https://thefacereport.com/guides/face-shape-statistics`
- **Upstream CSV:** `https://thefacereport.com/data/face-shape-statistics-2026-08-01-to-2026-10-31-v1.csv`
- **Sample:** `2,048,842` analyses with a face shape (out of `2,050,324` saved analyses; `1,482` colour analyses had no shape)
- **Snapshot window:** `2026-08-01` to `2026-10-31` (92 closed UTC days), extracted `2026-11-12`
- **Engine version:** `2026-07-22-symmetry-v3-face-shape-v2`
- **Row granularity:** 1 row per detected face shape (6 rows, sorted most to least common)

| Field (CSV) | JSON Path | Type | Unit / Format | Description |
| --- | --- | --- | --- | --- |
| `period_start_utc` | `study.period_start_utc` | string | ISO 8601 date | First UTC day of window (`2026-08-01`) |
| `period_end_utc` | `study.period_end_utc` | string | ISO 8601 date | Last UTC day of window (`2026-10-31`) |
| `face_shape` | `distributions[].face_shape` | string | category | One of `Oval`, `Oblong`, `Square`, `Round`, `Heart`, `Diamond` |
| `analyses` | `distributions[].analyses` | integer | count | Total classified analyses for that shape across the 92-day window |
| `share_percent` | `distributions[].share_percent` | number | percent (1 decimal) | `analyses / denominator_analyses * 100`, rounded to 1 decimal place |
| `denominator_analyses` | `study.denominator_analyses_with_shape` | integer | count | Total analyses with a face shape (`2048842`); sums across all 6 rows |
| `analyses_august` | `distributions[].analyses_august` | integer | count | August 2026 count (month total `485,295`) |
| `analyses_september` | `distributions[].analyses_september` | integer | count | September 2026 count (month total `720,051`) |
| `analyses_october` | `distributions[].analyses_october` | integer | count | October 2026 count (month total `843,496`) |
| `engine_version` | `study.engine_version` | string | version tag | `2026-07-22-symmetry-v3-face-shape-v2` |
| `extracted_utc` | `study.extracted_utc` | string | ISO 8601 date | Extraction date (`2026-11-12`) |

**Additional JSON-only object (`repeat_scan_sensitivity_check`):** Row-by-row check from closed UTC day `2026-11-11` (`27,919` total analyses from `9,191` browser sessions; `27,865` counted analyses vs `9,189` first-per-session analyses), comparing all-analysis shape shares against first-per-session shares and symmetry tail shares (`>= 90`, `>= 95`, snapshot max `97`).

---

## 3. `symmetry-score-bands.json` and `symmetry-score-bands.csv`

- **Source page:** `https://thefacereport.com/guides/face-shape-statistics`
- **Upstream CSV:** `https://thefacereport.com/data/symmetry-score-bands-2026-08-01-to-2026-10-31-v1.csv`
- **Sample:** `2,015,960` analyses with stored daily symmetry histogram counts (daily 5-point cells with `< 10` analyses are suppressed at storage time)
- **Snapshot window:** `2026-08-01` to `2026-10-31` (92 closed UTC days), extracted `2026-11-12`
- **Engine version:** `2026-07-22-symmetry-v3-face-shape-v2`
- **Row granularity:** 1 row per symmetry score band (7 rows, ordered low to high)

| Field (CSV) | JSON Path | Type | Unit / Format | Description |
| --- | --- | --- | --- | --- |
| `period_start_utc` | `study.period_start_utc` | string | ISO 8601 date | `2026-08-01` |
| `period_end_utc` | `study.period_end_utc` | string | ISO 8601 date | `2026-10-31` |
| `symmetry_score_band` | `bands[].symmetry_score_band` | string | score range (0–100) | One of `Below 50`, `50 to 59`, `60 to 69`, `70 to 79`, `80 to 89`, `90 to 94`, `95 to 100` |
| `analyses` | `bands[].analyses` | integer | count | Count of analyses in that score band |
| `share_percent` | `bands[].share_percent` | number | percent (1 decimal) | Share of `base_analyses_with_stored_symmetry_count` |
| `base_analyses_with_stored_symmetry_count` | `study.base_analyses_with_stored_symmetry_count` | integer | count | Denominator (`2015960`) |
| `engine_version` | `study.engine_version` | string | version tag | `2026-07-22-symmetry-v3-face-shape-v2` |
| `extracted_utc` | `study.extracted_utc` | string | ISO 8601 date | `2026-11-12` |

---

## 4. `face-analysis-study.json`, `face-analysis-study-shapes.csv`, and `face-analysis-study-harmony-bands.csv`

- **Source page:** `https://thefacereport.com/guides/face-analysis-study`
- **Sample:** `43,183` scored analyses (excludes `102` scans from browsers still running the previous engine version and `71` colour analyses with no face score)
- **Snapshot window:** `2026-11-15` (`2026-11-15T00:00:00Z` to `2026-11-16T00:00:00Z`, one closed UTC day)
- **Engine version:** `2026-11-13-thirds-medians-ratio-bands-v2`

### `face-analysis-study-shapes.csv` (6 rows)

| Field | Type | Unit / Format | Description |
| --- | --- | --- | --- |
| `date_utc` | string | ISO 8601 date | `2026-11-15` |
| `engine_version` | string | version tag | `2026-11-13-thirds-medians-ratio-bands-v2` |
| `face_shape` | string | category | One of the 6 detected shapes |
| `analyses` | integer | count | Count of analyses classified as that shape (sums to `43183`) |
| `share_percent` | number | percent (1 decimal) | Share of the `43,183` scored analyses |
| `mean_harmony_score` | number | 0–100 score | Mean overall harmony score for analyses classified as that shape |
| `denominator_analyses` | integer | count | Total scored analyses in the snapshot (`43183`) |

### `face-analysis-study-harmony-bands.csv` (5 rows)

| Field | Type | Unit / Format | Description |
| --- | --- | --- | --- |
| `date_utc` | string | ISO 8601 date | `2026-11-15` |
| `engine_version` | string | version tag | `2026-11-13-thirds-medians-ratio-bands-v2` |
| `harmony_score_band` | string | score range (0–100) | `Below 50`, `50-59`, `60-69`, `70-79`, `80 and above` |
| `share_percent` | number | percent (1 decimal) | Share of the `43,183` scored analyses in that band (sums to `100.0`) |
| `n_analyses` | integer | count | Total scored analyses (`43183`) |

`face-analysis-study.json` additionally stores the headline harmony summary (`mean: 74.4`, `median: 77`, `sd: 11.2`, `p90: 85`, `p99: 89`, `p999: 92`, `observed_snapshot_max: 94`) and symmetry summary (`mean: 71.7`, `median: 77`, `sd: 18.9`, `p10: 45`, `p90: 90`, `observed_snapshot_max: 97`).

---

## 5. `landmark-definitions.json` and `landmark-definitions.csv`

- **Source page:** `https://thefacereport.com/guides/how-face-shape-detection-works`
- **Model:** Google MediaPipe Face Landmarker (`@mediapipe/tasks-vision` `0.10.32`, 478 3D landmarks including refined iris centres `468` and `473`)
- **Row granularity:** 1 row per active named landmark (38 landmarks); JSON also includes `symmetry_pairs` (12 bilateral pairs with feature weights summing to `1.0`), `harmony_component_weights` (`symmetry: 0.35`, `golden_ratio: 0.15`, `thirds: 0.25`, `fifths: 0.25`), and `visible_thirds_reference_v4` (`16/43/41`).

| Field (CSV) | JSON Path | Type | Description |
| --- | --- | --- | --- |
| `mediapipe_index` | `landmarks[].index` | integer (0–477) | Zero-based MediaPipe Face Landmarker vertex index |
| `group` | `landmarks[].group` | string | Anatomical group (`midline`, `left_eye`, `right_eye`, `left_eyebrow`, `right_eyebrow`, `nose`, `mouth`, `forehead`, `jaw`) |
| `name` | `landmarks[].name` | string | Engine symbol name (`foreheadTop`, `innerCorner`, `leftCheekbone`, etc.) |
| `anatomical_description` | `landmarks[].anatomical_description` | string | Human-readable landmark location (image-left / image-right orientation) |
| `used_in` | `landmarks[].used_in` | string (`; `-separated) / string[] | Measurement IDs and modules consuming this landmark |

---

## 6. `shape-classifier-profiles.json` and `shape-classifier-profiles.csv`

- **Source pages:** `https://thefacereport.com/guides/how-face-shape-detection-works` and `https://thefacereport.com/guides/face-shape-statistics`
- **Row granularity:** 1 row per `(engine_version, shape)` pair (12 rows: 6 shapes for live Engine v4 `2026-12-04-frontal-mirror-burst-v4` and 6 shapes for historical `2026-07-22-symmetry-v3-face-shape-v2`, which differs only by `+2°` on `jaw_angle_deg_ideal` prior to frontalization).

| Field (CSV) | Type | Unit / Format | Description |
| --- | --- | --- | --- |
| `engine_version` | string | version tag | Engine version to which these centroid parameters apply |
| `status` | string | `live` or `historical_aug_oct_2026_study` | Whether these profiles run in live Engine v4 or correspond to the Aug–Oct 2026 archive |
| `shape` | string | lowercase shape slug | `oval`, `round`, `square`, `heart`, `oblong`, `diamond` |
| `height_to_width_ideal` | number | ratio | Profile centroid for `distance(10, 152) / distance(234, 454)` |
| `forehead_to_face_ideal` | number | ratio | Profile centroid for `distance(54, 284) / distance(234, 454)` |
| `cheek_to_jaw_ideal` | number | ratio | Profile centroid for `distance(234, 454) / distance(172, 397)` |
| `jaw_angle_deg_ideal` | number | degrees | Profile centroid for mean jaw corner angle `(angleAt(172, 152, 234) + angleAt(397, 152, 454)) / 2` |
| `*_tolerance` | number | unit of ratio | Shared feature scale (`0.1`, `0.07`, `0.1`, `10`) |
| `*_weight` | string (CSV) / object (JSON) | fraction | Feature weights summing to `1` (`5/17`, `4/17`, `5/17`, `3/17`) |
| `borderline_margin` | number | standardized distance | Margin (`0.25`) below which the runner-up shape is flagged as borderline |
