# fMRI Mini Project
## Preprocessing batch (testSub01_job.m) – settings that differ from the standard pipeline

| Setting | Value | Why |
|---|---|---|
| Slice order | slice times in ms from `task-drm_bold.json` | multiband ×3: three slices are acquired at the same time, so slice times (not an order) are needed |
| TA | 0 | ignored by SPM when slice times are given |
| Reference slice | 800 ms | middle of the TR (1.6 s) |
| Coregistration | T2 → T1 → mean BOLD (two steps) | the T2 is a thin high-resolution slab; the T1 is used as a bridge (paper: T1 "for registration", T2 "for segmentation") |
| Reslice interpolation | nearest neighbour | the ASHS labels are category numbers and must not be blended |
| Smoothing | 3 mm FWHM | small hippocampal subfields; same as the original study |
| Normalisation | not done | subfield analyses in each participant's native space, as in the original study |
| CA1 mask | (i1==1) \| (i1==101) | ASHS Princeton atlas: 1 = left CA1, 101 = right CA1 |

Source: Hindy, Coleman & Selvam (2026), J. Cogn. Neurosci., Methods.
