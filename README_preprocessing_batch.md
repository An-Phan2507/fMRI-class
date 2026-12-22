# fMRI mini-project – preprocessing (SPM batch)

Replication project of Hindy, Coleman & Selvam (2026), *Journal of Cognitive Neuroscience*, 38(8), 1541–1553. https://doi.org/10.1162/JOCN.a.2592

**Data:** OpenNeuro ds007626 v1.0.1 (CC0), https://doi.org/10.18112/openneuro.ds007626.v1.0.1
The brain images are not included here (too large); please download them from OpenNeuro.

## Files

| File | Description |
|---|---|
| `preprocessing_sub01_job.m` | SPM batch (7 modules) built in the SPM Batch Editor for sub-01 |
| `preprocessing_sub01.m` | launcher script created by SPM (`nrun = 1`) |
| `spm_2026Dec22_001.pdf` | quality control: realignment (head motion, 5 runs) |
| `spm_2026Dec22_002.pdf` | quality control: coregistration T2 → T1 |
| `spm_2026Dec22_003.pdf` | quality control: coregistration T1 → mean BOLD |

## Pipeline (one batch, steps linked with SPM dependencies)

1. **Slice timing**: 5 sessions × 280 volumes
2. **Realign: Estimate & Reslice**: all images + mean image
3. **Coregister: Estimate**: T2 → T1 (other: ASHS labels)
4. **Coregister: Estimate**: T1 → mean BOLD (other: T2 + ASHS labels)
5. **Coregister: Reslice**: ASHS labels → BOLD space (nearest neighbour)
6. **Smooth**: 3 mm FWHM
7. **Image Calculator**: CA1 mask = `(i1==1) | (i1==101)`

## Settings that differ from the standard pipeline

| Setting | Value | Why |
|---|---|---|
| Slice order | slice times in ms from `task-drm_bold.json` | multiband ×3: three slices are acquired at the same time, so slice times (not an order) are needed |
| TA | 0 | ignored by SPM when slice times are given |
| Reference slice | 800 ms | middle of the TR (1.6 s) |
| Coregistration | T2 → T1 → mean BOLD (two steps) | the T2 is a thin high-resolution slab; the T1 is used as a bridge (paper: T1 "for registration", T2 "for segmentation") |
| Reslice interpolation | nearest neighbour | the ASHS labels are category numbers and must not be blended |
| Smoothing | 3 mm FWHM | small hippocampal subfields; same as the original study |
| Normalisation | not done | subfield analyses in each participant's native space, as in the original study |
| CA1 mask | `(i1==1) \| (i1==101)` | ASHS Princeton Young Adult 3T atlas: 1 = left CA1, 101 = right CA1 |

## How to run (sub-01)

**Note:** the file paths in the batch point to `D:\mini prj\sub-01_test\`. This folder is a **copy** of the raw sub-01 data (`sub-01\` from the OpenNeuro dataset), made for testing so that the original data stay untouched. SPM writes all outputs (`a…`, `ra…`, `sra…`, `mean…`, `rp_…`, the CA1 mask) into this copy.

1. Unzip the sub-01 BOLD runs, T1w, T2w and ASHS labels (`.nii.gz` → `.nii`).
2. Update the file paths in `preprocessing_sub01_job.m` to your own folders.
3. In MATLAB: `spm fmri` → Batch → File › Load Batch → `preprocessing_sub01_job.m` → ▶
   (or run `preprocessing_sub01.m`).

## Verification

The outputs of this batch for sub-01 (motion parameters, smoothed data, CA1 mask of 312 voxels) are identical to those of the scripted pipeline used for the poster.

## Acknowledgment

I built this batch myself in the SPM Batch Editor. Because this study needed many settings that were not covered in class (for example multiband slice timing, two-step coregistration with the T2 and T1, nearest-neighbour reslicing of the ASHS labels, and the CA1 mask), I used Claude (Anthropic), an AI assistant, for support. It explained which settings to enter and why, and helped me check the saved batch for errors.

## Reference

Hindy, N. C., Coleman, R., & Selvam, S. R. M. (2026). Hippocampal reactivation trades episodic detail for semantic gist in human memory. *Journal of Cognitive Neuroscience, 38*(8), 1541–1553. https://doi.org/10.1162/JOCN.a.2592
