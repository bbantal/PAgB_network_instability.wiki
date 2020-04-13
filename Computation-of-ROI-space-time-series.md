`fMRIprep` performed all standard preprocessing steps and provided inputs for downstream preprocessing. A custom python script `compute_time_series.py` was used for additional preprocessing steps and spatial downsampling into ROI space.

This script uses methods from `nilearn` python library (version 6.2.0). Preprocessed BOLD voxel space times-series were taken as input and the first 20 slices were removed. Next, voxel space time-series were parcelled into ROI space using the "Willard" functional ROI atlas (http://findlab.stanford.edu/functional_ROIs.html). Next, the following signal processing procedures were performed on the time-series (in order): detrending, temporal filtering (low_pass=0.1Hz, high_pass=0.01Hz), confound removal, standardizing. Confound regression was done orthogonally to temporal filters.

The output was an array of 720x498 (one array per run), where the first dimension was time and the second was space. Outputs were saved in .csv format.

Confound regressors (such as global signal) that are regressed out can be easily selected by commenting out lines among lines 78-92 in `compute_time_series.py`. **_Mujica-Parodi**_ et al involved all regressors shown in the code. **_Weistuch et al_** involved regressing out global signal from white matter, global signal from csf, and 6 motion regressors.

[[Back to Home|Home]]