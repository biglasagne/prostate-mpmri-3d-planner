# Prostate-3D — Multiparametric MRI Radical Prostatectomy Surgical Planner

Interactive 3D anatomical surgical-planning viewer and intraoperative RARP workflow simulator built from **two real, anonymized, multi-planar multiparametric prostate MRI (mpMRI)** cases from the open **PI-CAI** dataset, calibrated directly against peer-reviewed **CC-BY 4.0 da Vinci intraoperative RARP videos and figures**.

**Live Public Surgical Planner**: https://biglasagne.github.io/prostate-mpmri-3d-planner/  
**Live Playable RARP Surgical Simulator**: https://biglasagne.github.io/prostate-mpmri-3d-planner/simulator.html

> **Disclaimer**: Research and educational visualization prototype only — **not cleared for clinical diagnosis, surgical navigation, or treatment decisions**.

## Playable 3D Robotic Surgery Simulator (`simulator.html`)

- **Interactive da Vinci Console Simulation**: Operate dual articulated EndoWrist instruments (`[2]` Fenestrated Bipolar Forceps, `[1]` Monopolar Curved Scissors, `[3]` Hem-o-lok Clip Applier, `[4]` Suction-Irrigator) on the real patient mpMRI prostate anatomy under calibrated `30°-down` / `0°` / `30°-up` xenon endoscopic lighting and `Firefly ICG` fluorescence.
- **Real-Time Soft-Tissue XPBD Physics & VFX**: Grasp, retract, and lock tissue with the 4th arm (`LMB`/`G`, `T` lock), stretch fascia to tension-induced tearing, incise planes with swept scissor cuts (`LMB`/`Space`), fire monopolar/bipolar cautery (`RMB`/`E`/`Q`) with plasma sparks, buoyant smoke plume, thermal shrinkage/eschar, active bleeding, and clip/cautery hemostasis.
- **Guided Rehearsal & Safety Telemetry**: Rehearse all 4 video-calibrated RARP workflows (`26` steps) or Free Practice Mode with live tumor Margin Alert (`< 2.0 mm`), NVB Preservation Score, and Estimated Blood Loss (EBL).


## Real da Vinci® RARP Endoscopy vs. Patient-Specific 3D MRI Reconstruction

![Real da Vinci RARP vs 3D MRI Reconstruction](posters/davinci_vs_3d_comparison.jpg)

### Case 02 Surgical Planning Quad — Massive BPH, Grade III Median Lobe & Anterior GS 4+5 Tumor

![Case 02 Surgical Planning Quad](posters/case02_surgical_quad.jpg)


### Direct Shareable Surgical Views
- [Case 01 — Right NS Interfascial Release (`NVB-R` Heatmap)](https://biglasagne.github.io/prostate-mpmri-3d-planner/?case=picai_11465_1001489&wf=case01_asymmetric_ns&step=3&layout=3d&scope=1&map=nvb_right)
- [Case 01 — Step 10 Post-Resection Rocco & Running VUA](https://biglasagne.github.io/prostate-mpmri-3d-planner/?case=picai_11465_1001489&wf=standard_anterior_rarp&step=10&layout=3d&scope=1)
- [Case 01 — Retzius-Sparing (`30°-up` AP-Flipped)](https://biglasagne.github.io/prostate-mpmri-3d-planner/?case=picai_11465_1001489&wf=retzius_sparing_rarp&step=2&layout=3d&scope=1)
- [Case 01 — `Firefly ICG` ePLND Corridor & Benign Nodes](https://biglasagne.github.io/prostate-mpmri-3d-planner/?case=picai_11465_1001489&wf=case01_asymmetric_ns&step=5&layout=3d&scope=1&icg=1)
- [Case 02 — Anterior GS 4+5 & En-Bloc DVC Excision (`DVC` Heatmap)](https://biglasagne.github.io/prostate-mpmri-3d-planner/?case=picai_11194_1001217&wf=case02_median_lobe_anterior_tumor&step=2&layout=3d&scope=1&map=dvc)

## High-Resolution Cycles Showcase (`1920×1080`)

| Case 01 — Right Posterolateral PZ (`RP GS 3+4`, `57.4 cc`) | Case 02 — Anterior TZ/AFMS & Large BPH (`GS 4+5`, `103.6 cc`) |
|---|---|
| ![Case 01 Split Anatomy](posters/case01_split_anatomy.jpg) | ![Case 02 Split Anatomy](posters/case02_split_anatomy.jpg) |
| ![Case 01 Midsagittal Cutaway](posters/case01_midsagittal.jpg) | ![Case 02 Midsagittal Cutaway](posters/case02_midsagittal.jpg) |

## Two Real Cases Included

| Metric | **Case 01 (`picai_11465_1001489`, Hero)** | **Case 02 (`picai_11194_1001217`)** |
|---|---|---|
| **Pathology / Clinical** | Age 65, PSA `6.4 ng/mL`, **RP-confirmed GS 3+4 (ISUP 2)** | Age 64, PSA `45.7 ng/mL`, **MRBx GS 4+5 (ISUP 5)** |
| **3D Volume vs Ellipsoid (`0.52×L×W×H`)** | **`57.44 cc`** vs `65.09 cc` (`+13.3%`) → **`PSAD 0.111`** vs `0.098` | **`102.78 cc` raw / `103.57 cc` capsule** vs `120.31 cc` (`+17.1%`) |
| **Index Lesion & PI-RADS v2.1 Sectors** | **`1.10 cc`**, right midgland PZpl/PZa (`9:00`, `20.3 mm / 171 mm²` contact, `13.6 mm` CC) | **`3.05 cc`**, anterior midgland TZ/AFMS (`12:14`, `32.2 mm` transverse/AP contact, `304 mm²`, `22.5 mm` CC) |
| **BPH Architecture & IPP** | **`5`** traced TZ nodules (`1.99 cc` voxel / `1.92 cc` mesh), **`IPP 2.6 mm` (Grade I)** | **`6`** traced TZ nodules (`5.78 cc`), **`12.05 cc` median lobe**, **`IPP 17.6 mm` (Grade III)** |
| **Critical Margins** | Capsule `0.0 mm`, **Right NVB `3.95 mm`** (midgland `3.59 mm`), Left NVB `29.7 mm`, Rectum `13.8 mm` | Capsule `0.0 mm`, **DVC `1.68 mm`**, **Anterior bladder fold `0.75 mm`**, **`UO-L → median lobe 0.54 mm`** |
| **Continence & Pelvimetry** | **`MUL 14.7 mm` (favorable)**, subpubic arch `71.1°` | **`MUL 12.6 mm` (intermediate)**, subpubic arch `88.0°`, retropubic `1.1 mm` |
| **Nerve-Sparing & Approach** | **L: Intrafascial · R: Interfascial (partial) · Anterior: Hood-sparing** · *Retzius-sparing candidate* | **L/R: Intrafascial · Anterior/DVC: Wide en-bloc excision** · *Retzius-sparing contraindicated anteriorly* |
| **Lymph Nodes / FOV** | **4 benign sub-cm (`<8 mm`) ext. iliac / obturator nodes** (`3 L / 1 R`); no lymphadenopathy | No enlarged pelvic lymphadenopathy within `192×192 mm` FOV |

## V5.8 Intraoperative & Surgical-Planning Features

- **4 Video-Calibrated RARP Workflows (`26` Steps)** calibrated directly against CC-BY 4.0 da Vinci console video/photos (`PMC6071518`, `PMC10954873`, `PMC10958886`, `PMC10931727`, `PMC11628903`, `PMC10776665`):
  1. `Standard Anterior Transperitoneal RARP` (10 steps, incl. post-resection Step 10 Rocco + Van Velthoven VUA!)
  2. `Retzius-Sparing (Posterior / Bocciardi) RARP` (6 steps, exact AP-flipped `30°-up` orientation + anterior contraindication warning on Case 02!)
  3. `Case 01 — Asymmetric Nerve-Sparing Strategy` (5 steps)
  4. `Case 02 — Large Median Lobe & Anterior GS 4+5` (5 steps)
- **`Scope` Robotic Console Mode**: Camera-mounted warm headlight, dark-corner endoscopic vignette, `30°-DOWN / 30°-UP` lens pill, `TREND 28°` pitch badge, and exact `12/6/9/3 o'clock` console orientation compass.
- **`Firefly ICG` Fluorescence Mode**: Neon-green `#38E05C` perfusion/vascular/ureteral highlight over desaturated dark monochrome background.
- **Side-by-Side Real da Vinci Reference Cards**: 10 tightly cropped (`White | ICG` dual toggle on Firefly ePLND steps!), strictly **CC-BY 4.0** intraoperative photographs matched to each workflow step with clickable lightbox and full DOI attribution.
- **Live Capsule Margin Heatmap**: Nearest-vertex distance coloring onto `prostatic_capsule` (`Tumor`, `NVB-L`, `NVB-R`, `DVC` channels; `0–1` red / `1–3` orange / `3–5` yellow / `5–12+` teal mm).
- **Live Surgical Margin Probe**: `1.16 mm` glowing pinpoint reticle reporting instant mm distance to Tumor, NVB-L/R, DVC, Rectum, Bladder Neck, and UO-L/R.
- **Fellowship Deep Plan & Sparkline**: Tri-Level Incremental NS Plan (`Base / Midgland / Apex`), True 3D vs Ellipsoid Volumetry, PI-RADS v2.1 Sector Clock-Face SVG, and clickable **Apex→Base Safety Profile** sparkline (scrubs 2D/3D MRI directly to `Y`!).
- **91 Named Anatomical & Planning Structures per Case**: Baked `1024px` branching-capillary wet-tissue PBR GLBs (`20.06 MB` & `18.53 MB`, GLB-to-raw-mesh solid-organ deviation `0.044–0.046 mm`, raw-mesh-to-MRI-voxel mean `0.354–0.447 mm`, **0 voxel collisions** across all `20` Hero / `22` Case 02 audited guides/nerves/ureters/arcs, cream-latex Foley + SDF-inscribed balloon, purple bossed Hem-o-lok clips, teal `3-0 V-Loc` Rocco & VUA sutures!).
- **Synchronized Tri-Planar MPR (`T2-FUSED`, `T2-AX`, `T2-SAG`, `T2-COR`, `ADC`, `HBV`)**: `.bin.gz` streaming compression, `W/L`, `2× Zoom`, mask overlay + exact 3D mesh-to-plane intersection contours, Shareable **URL Deep-Links** (`Link` button: `?case=&wf=&step=&layout=&scope=&icg=&map=`), PNG Snapshot & Printable HTML Case Summary export, responsive mobile `390×844` layout.

## Verification & QA Ledger

Full numerical verification across Gates `1, 1b, 2, 3, 4, 5, 6, 7, 7b` (coordinate sign checks, surface deviations, zero-collision guide assertions, 3D-vs-ellipsoid volumetry, and SHA-256 parity): see [`ACCURACY_AND_QA_LEDGER.md`](ACCURACY_AND_QA_LEDGER.md).

## Data Sources, Licenses & Attribution

- **mpMRI Imaging & Baseline Annotations — PI-CAI Public Dataset (`CC-BY-NC-4.0`)**: Saha A, Bosma JS, Twilt JJ, et al. *Lancet Oncology* 2024;25(7):879–887 (`doi:10.1016/S1470-2045(24)00220-1`, DOI [`10.5281/zenodo.6624726`](https://doi.org/10.5281/zenodo.6624726)).
- **Intraoperative Reference Thumbnails (`rarp_thumbs/`, strictly `CC-BY 4.0`)**: `PMC6071518` (Ahlering et al., *J Endourol.* 2018), `PMC10776665` (*Sci Rep.* 2024), `PMC10954873` (*World J Urol.* 2024), `PMC10958886` (*BMC Urol.* 2024), `PMC10931727` (*J Clin Med.* 2024), `PMC11628903` (*BJUI* 2024). See `rarp_thumbs/attribution.json` and `LICENSE-DATA.md`.
