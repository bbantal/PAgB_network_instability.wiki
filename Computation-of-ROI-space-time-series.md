`fMRIprep` performed all standard preprocessing steps and provided inputs for downstream preprocessing. A custom python script `compute_time_series.py` was used for additional preprocessing steps and spatial downsampling into ROI space.

This script uses methods from `nilearn` python library (version 6.2.0). Preprocessed BOLD voxel-space times-series were taken as input and the first 20 slices were removed. Next, using `input_data.NiftiLabelsMasker` the following procedures were performed on the time-series (in order): detrending, temporal filtering (low_pass=0.1Hz, high_pass=0.01Hz), confound removal, standardization. Removal of confounds was done orthogonally to temporal filters.

Next, voxel-space time-series were parcelled into a ROI space using the "Willard" functional ROI atlas (http://findlab.stanford.edu/functional_ROIs.html). before calculating correlations in the next steps. The output was an array of 720x498 (one array per run), where the first dimension was time and the second was space. Outputs were saved in .csv format.

[[Back to Home|Home]]