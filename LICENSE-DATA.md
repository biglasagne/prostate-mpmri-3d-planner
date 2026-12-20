# Data Licenses & Provenance Notice

1. **Multiparametric Prostate MRI & Baseline Annotations (`./cases/`)**: Derived from the **PI-CAI Public Training & Development Dataset** (Saha A, Bosma JS, Twilt JJ, et al. *Lancet Oncology* 2024;25(7):879–887, DOI `10.5281/zenodo.6624726`), licensed under **CC-BY-NC-4.0** (https://creativecommons.org/licenses/by-nc/4.0/). Non-commercial research and educational visualization only.
2. **Intraoperative da Vinci Reference Thumbnails (`./rarp_thumbs/`)**: Strictly **CC-BY 4.0** open-access figures/video frames cited per-image in `./rarp_thumbs/attribution.json` (`PMC6071518`, `PMC10776665`, `PMC10954873`, `PMC10958886`, `PMC10931727`, `PMC11628903`).
3. **Provenance Badges in Viewer**:
   - `GT` (`MRI-GT`): PI-CAI human-expert lesion delineation (verified EPI translation documented on Case 01).
   - `MRI` (`MRI-Seg`): Derived directly from MRI voxels (AI reference ensembles, TotalSegmentator `total_mr`, T2W/ADC intensity gating, manual slice-by-slice voxel edits).
   - `GUIDED` (`MRI-Guided`): Anatomically anchored sub-voxel curves/sheets/manual lofts strictly collision-checked against `label.bin`.
   - `Plan` (`Planning-Overlay`): Non-anatomic surgical planning guides (virtual Foley catheter/balloon, Hem-o-lok clip markers, Rocco/VUA suture arcs, NS plane ribbons, ePLND template zones).

This prototype is NOT a medical device and must NOT be used for clinical diagnosis or surgical decision-making.
