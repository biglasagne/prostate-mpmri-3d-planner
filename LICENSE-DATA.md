# Data License & Provenance Notice

The underlying anonymized multiparametric prostate MRI volumes and baseline human-expert lesion delineations / AI reference masks in `./cases/` are derived from the **PI-CAI Public Training & Development Dataset**:

- DOI: https://doi.org/10.5281/zenodo.6624726
- Citation: Saha A, Bosma JS, Twilt JJ, et al. *Lancet Oncology* 2024;25(7):879-887 (`doi:10.1016/S1470-2045(24)00220-1`).
- License: **CC-BY-NC-4.0** (https://creativecommons.org/licenses/by-nc/4.0/) — Non-commercial attribution license.

Provenance labels shown in the viewer:
- **GT (`MRI-GT`)**: PI-CAI human-expert lesion delineation (with verified EPI translation documented in Case 01).
- **MRI (`MRI-Seg`)**: Derived directly from MRI voxels (AI reference ensembles, TotalSegmentator `total_mr`, T2W/ADC intensity gating, and manual voxel-level slice refinement).
- **GUIDED (`MRI-Guided`)**: Sub-voxel / anatomically anchored surgical structures (e.g., neurovascular bundles, vascular pedicles, fascia sheets, ligaments, prostatic urethra/verumontanum/ejaculatory ducts, manual lofts) guided by verified MRI landmarks.

This prototype is strictly for **non-commercial research and educational visualization** and must NOT be used for clinical decision-making.
