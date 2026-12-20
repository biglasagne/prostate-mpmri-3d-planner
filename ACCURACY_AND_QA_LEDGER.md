# Master Accuracy & QA Ledger — `prostate-mpmri-3d-planner`

**Compiled by**: `qa-critic` (independent read-only auditor)
**Date**: 2026-12-19
**Release**: **V5.8** (GitHub Pages commit `d66c332`)
**Live Public URL**: `https://biglasagne.github.io/prostate-mpmri-3d-planner/`
**Dataset & Disclaimer**: Anonymized public **PI-CAI** mpMRI (`CC-BY-NC-4.0`, Saha et al., *Lancet Oncology* 2024;25(7):879-887, `doi:10.5281/zenodo.6624726`) + strictly **`CC-BY 4.0`** open-access intraoperative surgical photographs. **Research & educational visualization prototype — NOT for clinical diagnosis or surgical execution.**

---

## 1. End-to-End QA Gate Summary

| Gate | Report | Scope | Final Verdict |
| :--- | :--- | :--- | :---: |
| **Gate 1** | [`gate1_hero_seg_audit.md`](file:///home/lorenz/.gemini/antigravity/scratch/prostate-mpmri-3d/qa/gate1_hero_seg_audit.md) | Case 01 (`11465`) voxel segmentation, EPI shift, zone boundaries, Denonvilliers' plane (Rev 3) | **PASS — LOCKED** |
| **Gate 1b** | [`gate1b_secondary_seg_audit.md`](file:///home/lorenz/.gemini/antigravity/scratch/prostate-mpmri-3d/qa/gate1b_secondary_seg_audit.md) | Case 02 (`11194`) voxel segmentation, median lobe, `41/41` `ncc=1`, `bladder_wall` margin (Rev 2) | **PASS — LOCKED** |
| **Gate 2** | [`gate2_hero_3d_audit.md`](file:///home/lorenz/.gemini/antigravity/scratch/prostate-mpmri-3d/qa/gate2_hero_3d_audit.md) | Both cases' V1→V3 Cycles renders, anatomy intersections, PBR wet tissue, GLB fidelity | **PASS — LOCKED** (`0 BLOCKER, 0 MAJOR`) |
| **Gate 3** | [`gate3_viewer_audit.md`](file:///home/lorenz/.gemini/antigravity/scratch/prostate-mpmri-3d/qa/gate3_viewer_audit.md) | V3 desktop viewer, `14/14` `.bin.gz` integrity, initial live HTTPS smoke test | **PASS** |
| **Gate 4** | [`gate4_v4_detail_audit.md`](file:///home/lorenz/.gemini/antigravity/scratch/prostate-mpmri-3d/qa/gate4_v4_detail_audit.md) | V4 `91`-struct expansion, `manifest v1.1.0`, `bph_nodules`, `foley_balloon`, `metrics` sync | **PASS — LOCKED** |
| **Gate 5** | [`gate5_v4_cycles_audit.md`](file:///home/lorenz/.gemini/antigravity/scratch/prostate-mpmri-3d/qa/gate5_v4_cycles_audit.md) | V5 guide-collision audit (`B1–B4` cleared) & Cycles endoscopic plates (`91/91` nodes) | **PASS — LOCKED** (`0 BLOCKER, 0 MAJOR`) |
| **Gate 6** | [`gate6_v55_viewer_audit.md`](file:///home/lorenz/.gemini/antigravity/scratch/prostate-mpmri-3d/qa/gate6_v55_viewer_audit.md) | V5.5→V5.6 viewer sweep, occluded cameras (`M1`), parity (`M2`), toolbar (`M3`), probe pinpoint | **PASS — LOCKED** (`0 BLOCKER, 0 MAJOR`) |
| **Photo Audit** | [`workflow_photo_audit.md`](file:///home/lorenz/.gemini/antigravity/scratch/prostate-mpmri-3d/qa/workflow_photo_audit.md) | All 26 workflow steps: `CC-BY 4.0` photo mapping, console camera math, clinical facts | **RESOLVED in V5.7** (`#95`, `#98`) |
| **Gate 7** | [`gate7_live_https_final.md`](file:///home/lorenz/.gemini/antigravity/scratch/prostate-mpmri-3d/qa/gate7_live_https_final.md) | Live public HTTPS (`b12a555`) end-to-end desktop `1440×900`, mobile `390×844`, all 4 workflows | **PASS** (`0` console errors, `0` net fails) |
| **Gate 7b** | *This Ledger (§6)* | Live public HTTPS V5.7 (`f843daf`) verification (`P1–P5`, oblique Step 10, mobile `RARP`, poster `200`) + stress-test (`#102`) | **PASS** (`0` console errors, `0` net fails) |
| **Gate 7c** | *This Ledger (§7)* + [`live_5_deeplinks_sheet.png`](file:///home/lorenz/.gemini/antigravity/scratch/prostate-mpmri-3d/qa/live_5_deeplinks_sheet.png) | Live public HTTPS V5.8 (`d66c332`) **5-URL deep-link sweep**, `Link` share toast, Case 02 `metrics.json` `NVB-R 29.49 mm` sync | **PASS (`5/5`, `0` errors, `0` fails)** |

---

## 2. MRI Grids, Oblique Geometry & Co-Registration

Canonical world frame: **Y-up mm** (`+X = Patient Left`, `+Y = Superior`, `+Z = Anterior`). Blender Z-up export: `(x_B, y_B, z_B) = (x_w, -z_w, y_w)`, glTF `export_yup=True`.

| Parameter | Case 01 — `picai_11465_1001489` (Hero) | Case 02 — `picai_11194_1001217` |
| :--- | :--- | :--- |
| **Clinical Profile** | Age 65, PSA `6.4 ng/mL`, RP-confirmed **GS 3+4 (ISUP 2)** | Age 64, PSA `45.7 ng/mL`, MRBx **GS 4+5 (ISUP 5)** |
| **Index Lesion Site** | Right posterolateral PZ, midgland (`R_MID_PZpl`, `R_MID_PZa`, minor `R_MID_TZa`) | Anterior TZ/AFMS, midgland→upper-midgland, midline-left |
| **Canonical Resampled Grid** | `280 × 180 × 210` @ **`0.8 × 0.8 × 0.8 mm`** | `256 × 192 × 232` @ **`0.75 × 0.75 × 0.75 mm`** |
| **Native `t2w_ax` / `t2w_fused`** | `1024 × 1024 × 27` @ `0.342 × 0.342 × 3.0 mm` (oblique **`27.84°`**) | `512 × 512 × 25` (`fused`) / `640 × 640 × 25` (`ax`) @ `0.3 × 0.3 × 3.0 mm` (oblique **`14.9°`**) |
| **Native `t2w_sag`** | `560 × 560 × 31` @ `0.393 × 0.393 × 3.3 mm` (`90.0°`) | `320 × 320 × 19` @ `0.5625 × 0.5625 × 3.6 mm` (`0.0°`) |
| **Native `t2w_cor`** | `720 × 720 × 25` @ `0.306 × 0.306 × 3.0 mm` (`62.16°`) | `320 × 320 × 21` @ `0.6 × 0.6 × 3.0 mm` (`0.0°`) |
| **Native `adc` / `hbv`** | `256 × 256 × 27` @ `1.369 × 1.369 × 3.0 mm` (`27.84°`) | `84 × 128 × 25` @ `2.0 × 2.0 × 3.0 mm` (`14.9°`) |
| **EPI Shift Correction** | Oblique LPS **`[+3.5, -1.0, 0.0] mm`** (world `[+3.5, +0.47, +0.88] mm`; GradNCC `0.082 → 0.274`, verified NMI/Dice/SITK MI) | **0.0 mm in-plane** (expert mask authored directly on T2W axial grid); residual `adc/hbv` S-shift `[-0.01, -0.02, +1.32] mm` LPS |
| **Inter-Series Shifts (LPS mm)** | `sag→ax`: `[-0.99, +1.83, -1.45]`; `cor→ax`: `[-0.06, +1.61, -1.11]` | `t2w_sag`: `[+1.25, +0.99, -1.33]` |

---

## 3. Clinical Volumetry, Oncologic Margins & Anatomical Metrics

*All values pulled directly from `exports/<case>/metrics.json` and `exports/<case>/surgical_plan_deep.json`.*

| Metric | Case 01 (`picai_11465_1001489`) | Case 02 (`picai_11194_1001217`) |
| :--- | :--- | :--- |
| **True 3D Prostate Volume** | **`57.44 cc`** (PZ `21.21`, TZ `26.28`, CZ `1.90`, AFMS `5.69`, TZ/PZ `1.24`) | **`102.78 cc`** raw voxel / **`103.57 cc`** hole-filled capsule (PZ `21.41`, TZ `72.58`, CZ `1.26`, AFMS `3.38`, TZ/PZ `3.39`) |
| **Ellipsoid Estimate (`0.52×RL×AP×SI`)** | **`65.09 cc`** (**`+13.3%`**, `7.65 cc` error; bbox `58.3 × 41.6 × 51.6 mm` capsule / `57.6 × 40.8 × 51.2 mm` voxel) | **`120.31 cc`** (**`+17.1%`**, `17.53 cc` error; bbox `61.5 × 57.0 × 66.0 mm`) |
| **PSA Density (3D vs Ellipsoid)** | **`0.111`** vs **`0.098 ng/mL/cc`** *(crosses `0.10` threshold!)* | **`0.445`** (voxel) / **`0.44`** (capsule) vs **`0.38 ng/mL/cc`** |
| **Index Lesion Volume & Span** | **`1.102 cc`** (`1.92%` gland, `9.4%` R-PZ; `23.5 mm` max diam; **`13.6 mm` CC**) | **`3.05 cc`** (`30.1 mm` max diam; **`22.5 mm` CC**) |
| **PI-RADS v2.1 Clock / Contact** | Dominant **`9:00`** (`8:30–9:30` core / `7:30–9:00` outer arc); **`20.3 mm` / `170.6 mm²` (`40.7°` arc)** | Dominant **`12:14`** (`11:28–01:00`); **`32.2 mm`** transverse/AP span (**`303.8 mm²`, `58.5°` arc**) |
| **Capsule Margin (`index_lesion`)** | **`0.0 mm`** `[critical]` (34.3% outer bulge / 65.7% inside consensus WG) | **`0.0 mm`** `[critical]` (flattens/replaces anterior AFMS) |
| **Key Margin Clearances (mm)** | `NVB-R`: **`3.95`** `[caution]` (`3.59` midgland) · `NVB-L`: **`29.74`** `[safe]` · `Rectum`: **`13.76`** · `BN`: **`15.39`** · `MU`: **`20.49`** · `SV-R`: **`12.65`** · `SV-L`: **`31.66`** | `DVC`: **`1.68`** `[critical]` · `Bladder fold`: **`0.75`** `[critical]` · `BN`: **`11.15`** · `NVB-R`: **`29.49`** `[safe]` · `NVB-L`: **`31.18`** `[safe]` · `MU`: **`30.34`** · `Rectum`: **`44.86`** |
| **Tri-Level Nerve-Sparing Strategy** | **L: Intrafascial** (full) · **R: Interfascial (caution)** (midgland bulge) · **Anterior: Hood-sparing** | **L: Intrafascial** · **R: Intrafascial** · **Anterior/DVC: Wide en-bloc excision** |
| **Retzius-Sparing Candidate** | **Yes** | **No** (ISUP 5 anterior `0.0 mm` capsule / `1.68 mm` DVC + `17.6 mm` IPP) |
| **IPP & Median Lobe** | **`2.6 mm`** (Grade I minimal) | **`17.6 mm`** (**Grade III severe**; median lobe **`12.05 cc`**) |
| **Ureteric Orifice Clearances** | Clear (`BN`: `L 7.14 / R 6.97 mm`; `lesion`: `L 33.38 / R 24.63 mm`) | **`UO-L → median lobe`**: **`0.4 mm` voxel / `0.54 mm` mesh `[critical]`** · `UO-R`: **`5.9 mm` voxel / `5.79 mm` mesh `[safe]`** |
| **MUL & Pelvic Geometry** | `MUL`: **`14.7 mm`** `[favorable]` · `Apex→pubis`: **`20.0 mm`** · `Arch`: **`71.1°`** · `Retropubic`: **`10.1 mm`** · `Inter-tuberosity`: `75.4 mm` | `MUL`: **`12.6 mm`** `[intermediate]` · `Apex→pubis`: **`11.2 mm`** · `Arch`: **`88.0°`** · `Retropubic`: **`1.1 mm`** |
| **BPH Nodules (Real T2W)** | **`5`** nodules (**`1.99 cc` voxel / `1.924 cc` mesh**) | **`6`** nodules (**`5.78 cc` union / `5.81 cc` sum**, largest `1.67 cc / 16.4 mm`) |
| **Pelvic Lymph Nodes (FOV-honest)** | **`4`** benign-appearing sub-cm (`<8 mm`) obturator / ext-iliac nodes (`3 L, 1 R`; no lymphadenopathy) | **None enlarged** within `192 × 192 mm` FOV (no fabricated nodes) |

> **Reconciled Internal-JSON Precision Notes** (`#100`, `#101`, non-breaking):
> - Case 01 `README.md` line 47 wording `"0.044–0.046 mm"` denotes **GLB-to-PLY** fidelity; raw PLY-to-voxel-mask symmetric deviation in `metrics.json` is **`0.447 mm`** (`build_report.json` Blender-to-input: **`0.2584 mm`**). Hero `09_fix_v5_guides.py` audits **`20`** guides (`10` primary B1–B4 + `10` additional V4 guides), all `0` voxel collisions.
> - Case 02 `metrics.json` `nerve_sparing_plan.rationale` prints `"NVB-R 29.9 mm"` while exact `margin_distances` = **`29.49 mm`** (harmonized in `workflows.json` V5.7 `#95`). `UO-L/R` voxel-grid (`0.4 / 5.9 mm`) vs mesh (`0.54 / 5.79 mm`) are explicitly reconciled above.

---

## 4. 3D Geometry, Provenance, Guide Collisions & GLB Fidelity

| Metric | Case 01 (`picai_11465_1001489`) | Case 02 (`picai_11194_1001217`) |
| :--- | :---: | :---: |
| **Total Structures (`manifest v1.1.0`)** | **`91`** | **`91`** |
| **Provenance (`MRI-GT` / `MRI-Seg` / `MRI-Guided` / `Planning-Overlay`)** | **`1` / `33` / `47` / `10`** | **`1` / `18` / `61` / `11`** |
| **Voxel-Mask Meshes Watertight** | **`41 / 41`** | **`41 / 41`** |
| **Raw Mesh ↔ Voxel Mask Mean Dev (`metrics.json`)** | **`0.447 mm`** (max `4.08 mm`) | **`0.354 mm`** (max `4.442 mm`) |
| **Blender Build ↔ Export Mean Dev (`build_report.json`)** | **`0.2584 mm`** | **`0.121 mm`** |
| **V5 Guide Collisions (`B1–B4` cleared, Gate 5)** | **`0` voxel collisions** (`20` guides) | **`0` voxel collisions** (`22` guides) |
| **GLB Size / Nodes / Images / Materials** | **`20.06 MiB`** (`21,031,888 B`) / **`91`** / **`143`** / **`91`** | **`18.53 MiB`** (`19,433,540 B`) / **`91`** / **`143`** / **`91`** |
| **Bad Names / Missing UV / Missing Normals** | **`[]` / `[]` / `[]`** | **`[]` / `[]` / `[]`** |
| **6/6 Anatomical Sign Checks** | **6 / 6 PASS** (`+Z Ant`, `-Z Post`, `+Y Sup`, `-Y Inf`, `+X Left`, `SV-L.x > 0`) | **6 / 6 PASS** (`+Z Ant`, `-Z Post`, `+Y Sup`, `-Y Inf`, `+X Left`, `SV-L.x > 0`) |
| **Compressed `.bin.gz` Volumes (`7` per case)** | **`31.46 MiB`** (`32,983,374 B`, `enc: none` wire) | **`26.16 MiB`** (`27,431,282 B`, `enc: none` wire) |

---

## 5. Surgical Video / Photo Citations & Licensing (`100% CC-BY 4.0`)

`rarp_thumbs/attribution.json`: **`10` thumbnails, `395,470 B` total** — strictly **`CC-BY 4.0`** open-access peer-reviewed imagery (zero NC, zero NC-ND, zero paywalled frames).

| Key | File | Dimensions | Bytes | PMCID | DOI | License |
| :--- | :--- | :---: | :---: | :---: | :--- | :---: |
| `epf_arcus` | `epf_arcus.jpg` | `540×358` | `35,976` | `PMC6071518` | `10.1089/end.2017.0723` | `CC-BY 4.0` |
| `bladder_neck` | `bladder_neck.jpg` | `540×358` | `36,851` | `PMC6071518` | `10.1089/end.2017.0723` | `CC-BY 4.0` |
| `pedicles_nvb` | `pedicles_nvb.jpg` | `540×358` | `32,250` | `PMC6071518` | `10.1089/end.2017.0723` | `CC-BY 4.0` |
| `rocco_vua` | `rocco_vua.jpg` | `540×358` | `38,737` | `PMC6071518` | `10.1089/end.2017.0723` | `CC-BY 4.0` |
| `posterior_bn_retrotrigonal` | `posterior_bn_retrotrigonal.jpg` | `540×457` | `49,915` | `PMC10931727` | `10.3390/jcm13051258` | `CC-BY 4.0` |
| `median_lobe_bn` | `median_lobe_bn.jpg` | `540×449` | `47,069` | `PMC10931727` | `10.3390/jcm13051258` | `CC-BY 4.0` |
| `apical_dvc_mul` | `apical_dvc_mul.jpg` | `540×380` | `39,556` | `PMC10776665` | `10.1038/s41598-024-51598-3` | `CC-BY 4.0` |
| `retzius_sparing` | `retzius_sparing.jpg` | `480×375` | `39,165` | `PMC10954873` | `10.1007/s00345-024-04807-7` | `CC-BY 4.0` |
| `eplnd_antegrade` | `eplnd_antegrade.jpg` | `540×406` | `41,441` | `PMC10958886` | `10.1186/s12894-024-01448-1` | `CC-BY 4.0` |
| `firefly_icg` | `firefly_icg.jpg` | `480×364` | `34,510` | `PMC11628903` | `10.1111/bju.16508` | `CC-BY 4.0` |

Showcase poster: `deploy_ghpages/posters/davinci_vs_3d_comparison.jpg` (`409,155 B`, HTTP **`200`**, `image/jpeg`), featuring 1:1 Patient-Right ePLND mirror parity (`#97`).

---

## 6. Gate 7b — Live V5.7 Verification (`f843daf`) & SHA-256 Parity

### Live HTTPS Verification (`https://biglasagne.github.io/prostate-mpmri-3d-planner/`, cache disabled)
- **Cold load (`1440×900`)**: **`5866 ms`**, **`CONSOLE_ERRORS=0 []`**, **`NETWORK_FAILS=0 []`**.
- **Comparison Poster**: `posters/davinci_vs_3d_comparison.jpg` → HTTP **`200`**, `image/jpeg`, **`409,155 B`**.
- **`P1` (`c01_overview` & `c02_risk_overview`)**: **PASS** — `imgCount: 0`, `hasEpfArcus: false` (zero unrelated fallback photos).
- **`P2` / `P3` (Orientation vectors)**: **PASS** — verified exact in `deploy_ghpages/cases/workflows.json` (`pedicles_and_nvb` & `c01_left_intrafascial`: `Left Pelvic Sidewall / Levator` | `Prostate Medial`; `c01_right_caution_release`: `Prostate Medial` | `Right Pelvic Sidewall / Levator`; `c02_risk_overview`: `Anterior / Pubis` | `Posterior / Rectum`).
- **`P4` (`sv_vas_dissection`, `30°-UP`)**: **PASS** — `reference_photo_note` renders verbatim below caption (`g7b_02_p4_sv_vas_note.png`).
- **`P5` (`c01_eplnd_check` `White | ICG` pill)**: **PASS** — clicking `White` switches `firefly_icg.jpg` → **`eplnd_antegrade.jpg (540 px)`** (`g7b_01_eplnd_white_toggle.png`), clicking `ICG` switches back cleanly!
- **Oblique Step 10 + `#probe-card` spacing (`g7b_03_step10_oblique_probe.png`)**: **PASS** — oblique camera `[20.3, 79.5, 72.7] → [0, -22, -4]` shows cream Foley sweeping diagonally through teal `3-0 V-Loc` VUA ring; `#probe-card` header **`gap: 10px`**, **`gapAboveTriadPx: 20`**, `overlapsTriad: false`.
- **Mobile `390×844` `RARP` shortcut (`g7b_04_mobile_rarp_drawer_open.png`)**: **PASS** — `scrollW=390`, `#btn-mobile-rarp` visible in viewport (`x=10..55`), tapping immediately opens right drawer (`width=310`) directly to **`INTRAOPERATIVE RARP WORKFLOWS`**.
- **Deep interactive stress-test (`@viewer-dev` `#102`)**: **6/6 PASS** (all 6 modalities lazy-load, 5/5 Peel presets, tree search `91→2→5→0→91`, Cutaway `X/Y/Z` + `Flip`, real-mouse MPR→3D click sync, `Play/Pause` + `←/→` keys).

### SHA-256 Parity Matrix (`exports/` ↔ `viewer/dist/` ↔ `deploy_ghpages/`)

| Artifact | `exports/` (prefix16) | `viewer/dist/` (prefix16) | `deploy_ghpages/` (prefix16) | Parity |
| :--- | :---: | :---: | :---: | :---: |
| `11465/model.glb` (`21,031,888 B`) | `6cded5ea7a690849` | `6cded5ea7a690849` | `6cded5ea7a690849` | **3-WAY EXACT** |
| `11194/model.glb` (`19,433,540 B`) | `9532d93602bcdab9` | `9532d93602bcdab9` | `9532d93602bcdab9` | **3-WAY EXACT** |
| `11465/metrics.json` (`16,763 B`) | `479c2680cdba3f1f` | `479c2680cdba3f1f` | `479c2680cdba3f1f` | **3-WAY EXACT** |
| `11194/metrics.json` (`20,270 B`) | `e88bdb9b689754f3` | `e88bdb9b689754f3` | `e88bdb9b689754f3` | **3-WAY EXACT** *(V5.8 `NVB-R 29.49 mm`)* |
| `11465/surgical_plan_deep.json` (`17,335 B`) | `0b682ff64203df00` | `0b682ff64203df00` | `0b682ff64203df00` | **3-WAY EXACT** |
| `11194/surgical_plan_deep.json` (`22,914 B`) | `5ec3984ea2daab7d` | `5ec3984ea2daab7d` | `5ec3984ea2daab7d` | **3-WAY EXACT** |
| `11465/capsule_heatmap.json` (`194,890 B`) | `662c306daa5cd7a8` | `662c306daa5cd7a8` | `662c306daa5cd7a8` | **3-WAY EXACT** |
| `11194/capsule_heatmap.json` (`219,498 B`) | `2f58b193ee00b6ad` | `2f58b193ee00b6ad` | `2f58b193ee00b6ad` | **3-WAY EXACT** |
| `11465/manifest.json` (`199,511 B`) | *draft* `4885394b...` | `c19417967943a976` | `c19417967943a976` | **dist==gh** *(adds `.bin.gz`)* |
| `11194/manifest.json` (`199,509 B`) | *draft* `5b4805c5...` | `d69a6f1690fd822f` | `d69a6f1690fd822f` | **dist==gh** *(adds `.bin.gz`)* |
| `cases/workflows.json` (`105,823 B`) | `specs/` `66af1a8c74a94db7` | `66af1a8c74a94db7` | `66af1a8c74a94db7` | **3-WAY EXACT** |
| `cases/index.json` (`695 B`) | — | `97747425f9e616fb` | `97747425f9e616fb` | **dist==gh** |
| `rarp_thumbs/attribution.json` (`7,851 B`) | — | `6ba722b29c569f73` | `6ba722b29c569f73` | **dist==gh** |
| `volumes/*.bin.gz` (`14/14` files) | — | *all 14 matched* | *all 14 matched* | **dist==gh (14/14)** |
| `.nojekyll` (`0 B`) | — | `e3b0c44298fc1c14` | `e3b0c44298fc1c14` | **dist==gh** |
| `posters/davinci_vs_3d_comparison.jpg` (`409,155 B`) | — | *(gh-only README asset)* | `48e8962ebc9bb17e` | **HTTP 200 live** |

---

## 7. Gate 7c — V5.8 Live 5-URL Deep-Link Verification (`d66c332`)

**Contact Sheet**: [`qa/live_5_deeplinks_sheet.png`](file:///home/lorenz/.gemini/antigravity/scratch/prostate-mpmri-3d/qa/live_5_deeplinks_sheet.png) (`2960×1422`, visually inspected via `read_file`)
**Browser**: Headless Chrome (`1440×900`, `Network.setCacheDisabled: true`, SwiftShader WebGL) against `https://biglasagne.github.io/prostate-mpmri-3d-planner/`
**Summary**: **`5 / 5 PASS` · `CONSOLE_ERRORS = 0 []` · `NETWORK_FAILS = 0 []`**

| # | Direct Deep-Link Query | Cold Load | Loaded State Verified | Verdict |
| :-: | :--- | :---: | :--- | :---: |
| 1 | `?case=picai_11465_1001489&wf=case01_asymmetric_ns&step=3&layout=3d&scope=1&map=nvb_right` | `12.37 s` | `91` structs, `3/5 30°-DOWN · RIGHT GUTTER`, `scope=true`, `Map: NVB-R` (`dist_to_nvb_right_mm`) | **PASS** |
| 2 | `?case=picai_11465_1001489&wf=standard_anterior_rarp&step=10&layout=3d&scope=1` | `10.02 s` | `91` structs, `10/10 30°-DOWN · ANTERIOR`, oblique VUA/Rocco Foley, `scope=true`, `Map: Off` | **PASS** |
| 3 | `?case=picai_11465_1001489&wf=retzius_sparing_rarp&step=2&layout=3d&scope=1` | `13.47 s` | `91` structs, `2/6 30°-UP · POSTERIOR` (`12: Bladder / Retzius Space`), `scope=true` | **PASS** |
| 4 | `?case=picai_11465_1001489&wf=case01_asymmetric_ns&step=5&layout=3d&scope=1&icg=1` | `9.08 s` | `91` structs, `5/5 30°-DOWN · ePLND FOSSA`, `scope=true`, **`icg=true`** (Firefly green NIR) | **PASS** |
| 5 | `?case=picai_11194_1001217&wf=case02_median_lobe_anterior_tumor&step=2&layout=3d&scope=1&map=dvc` | `11.96 s` | `91` structs, `2/5 30°-DOWN · ANTERIOR`, `scope=true`, **`Map: DVC`** (`dist_to_dvc_mm`), **`#btn-share-link` → `"Link copied"` toast** (`toastHit=true`) | **PASS** |

- **V5.8 Data Sync**: Updated Case 02 `metrics.json` (`nerve_sparing_plan.rationale`: `"NVB-L 31.18 mm, NVB-R 29.49 mm"`) confirmed **3-way SHA-256 exact** (`e88bdb9b689754f3`) across `exports/` ↔ `viewer/dist/` ↔ `deploy_ghpages/`. Both `seg_summary.md` files updated to final V4/V5 `91`-struct parity (`#105`, `#106`).

---

**FINAL RELEASE CERTIFICATION**: **`PASS` — V5.8 (`d66c332`) is independently audited end-to-end across raw MRI voxel labeling, 3D geometry & Cycles realism, intraoperative video orientation & licensing, 5/5 shareable HTTPS deep-links, SHA-256 build parity, and live desktop/mobile execution.**
