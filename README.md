# Prostate-3D — Multiparametric MRI Radical Prostatectomy Surgical Planner

Interactive 3D anatomical surgical-planning viewer built from **two real, anonymized, multi-planar multiparametric prostate MRI (mpMRI)** cases from the open **PI-CAI** dataset.

**Live Viewer**: https://biglasagne.github.io/prostate-mpmri-3d-planner/

> **Disclaimer**: Research and educational visualization prototype only — **not cleared for clinical diagnosis, surgical navigation, or treatment decisions**.

## Cases Included

| Case | Pathology & Clinical Context | Gland Volume | Index Lesion | Key Surgical Dilemma |
|---|---|---|---|---|
| **Case 01 (`picai_11465_1001489`, Hero)** | Age 65, PSA 6.4 ng/mL, **RP-confirmed GS 3+4 (ISUP 2)** | `57.4 cc` (`PZ 21.2` / `TZ 26.3`) | `1.10 cc`, right posterolateral PZ (`0.0 mm` capsule contact, `4.0 mm` to right NVB) | Nerve-sparing vs positive margin on right posterolateral capsule (full wide pelvic FOV, bilateral SVs, `MUL 14.7 mm`, EPI shift verified & corrected) |
| **Case 02 (`picai_11194_1001217`)** | Age 64, PSA 45.7 ng/mL, **MRBx GS 4+5 (ISUP 5)** | `103.6 cc` (`PZ 21.4` / `TZ 72.6`, giant intravesical median lobe) | `3.05 cc`, anterior TZ/AFMS (`0.0 mm` capsule, `1.7 mm` to DVC, `0.8 mm` bladder wall fold) | Anterior apical/DVC margin & intravesical median lobe bladder-neck preservation (bilateral NVBs safe at `29.5–31.2 mm`, `MUL 12.6 mm`, `0.0 mm` native alignment) |

## Pipeline Highlights

- **Multi-planar axis-aligned LPS fusion**: Rectified oblique axial acquisition tilts (`27.84°` and `14.90°`), registered `T2W` axial/sagittal/coronal + `ADC` + `HBV` into canonical right-handed Y-up mm coordinates (`x = L - cL, y = S - cS, z = -(P - cP)`).
- **Hybrid segmentation + iterative manual voxel refinement**: Combined PI-CAI human-expert lesion GT, AI whole-gland/zonal consensus, TotalSegmentator `total_mr`, physics-gated thresholding, and multi-round declarative slice-by-slice manual voxel edits (`61` cataloged surgical structures per case).
- **Blender 5.2.3 LTS PBR surgical modeling**: Volume-preserving smoothing & centerline vessel refits (mean MRI-to-GLB solid organ deviation `< 0.15 mm`), braided multi-fascicle NVBs, 5-strand anastomosing DVC venous plexus, glistening coiled seminal vesicles, tapered pedicles, translucent fascia veils, and baked wet-tissue PBR textures (`16.77 MB` & `15.61 MB` GLBs).
- **Interactive Web Viewer (Vite + TypeScript + Three.js)**: Real-time 3D MRI slice planes, synchronized 2D tri-planar MPR with live mesh-to-plane intersection contours & mask overlay, W/L & modality switching (`T2-FUSED`, `T2-AX`, `T2-SAG`, `T2-COR`, `ADC`, `HBV`), live sagittal/coronal/axial clipping cutaway, 3D surgical margin vectors, smart collision-avoiding labels, anatomical provenance badges (`GT`, `MRI`, `GUIDED`), and 7 RARP camera presets.

## Data Source, License & Attribution

Imaging and baseline annotations originate from the **PI-CAI Public Training & Development Dataset**:

- **Citation**: Saha A, Bosma JS, Twilt JJ, et al. *Artificial intelligence and radiologists in prostate cancer detection on MRI (PI-CAI): an international, paired, non-inferiority, confirmatory study.* **Lancet Oncology**. 2024;25(7):879–887. `doi:10.1016/S1470-2045(24)00220-1`
- **Dataset DOI**: [10.5281/zenodo.6624726](https://doi.org/10.5281/zenodo.6624726) (via `MedOtter/PI-CAI` and `DIAGNijmegen/picai_labels`)
- **License**: **CC-BY-NC-4.0** — [Creative Commons Attribution-NonCommercial 4.0 International](https://creativecommons.org/licenses/by-nc/4.0/). See `LICENSE-DATA.md`.
- **Modifications**: Oblique-to-LPS resampling, EPI alignment (Case 01), multi-planar fusion, TotalSegmentator + manual voxel-level refinement, anatomically guided curve/sheet reconstruction (clearly tagged `GUIDED`), PBR 3D mesh generation, and `.bin.gz` compression for interactive web visualization.
