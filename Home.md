# Welcome to the Protecting the Aging Brain (PAgB) - Network Instability wiki!

### Overview
This repository belongs to the following articles:  
**_Mujica-Parodi, Lilianne R., et al. "Diet modulates brain network stability, a biomarker for brain aging, in young adults." Proceedings of the National Academy of Sciences (2020)._**  
link: https://www.pnas.org/content/early/2020/03/02/1913042117
  
**_Weistuch et al. "Younger, but not older, brains are poised at a critical point of functional activity."_** 

This repository contains all scripts used for computing the brain network instability biomarker. Its content is specific to the bolus-study dataset (S3.0_Bolus_7T_FMRI_N30). Computation of network instabilities from other datasets included in the paper was performed analog to these methods shown here.

All datasets are located at Data Archive for the Brain Initiative (DABI; https://dabi.loni.usc.edu/explore/project/42) in the Protecting the Aging Brain (PAgB) Project 1926781 repository.

### System requirements:
All steps included in this repository can be executed on an average system  
RAM minimum requirement: 8GB  
Execution time: ~10 minutes per subject on an average system  
Required software:  
-python 3.8  
-conda (python package manager)  
-bash  

Certain python packages are required for execution. These dependencies can be easily set up by deploying the `pagb_network_instab_environment.yml` conda environment located in `/code/`. Visit the [[official site|https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html]] for instructions on how to install a conda environment. Main python libraries used:  
-numpy  
-pandas  
-scipy  
-matplotlib  
-seaborn  
-nilearn  
-pingouin  

### Usage:
This pipeline takes preprocessed data as input. Data must be preprocessed with fmriprep, and preprocessing outputs must be located in `/data/fmriprep/`. By implementing slight modifications in `compute_time_series.py`, this pipeline can be made compatible with other preprocessing tools, as long as bold images and confound regressors are provided properly. Given that preprocessed data are provided, the pipeline can be executed by simply running the included bash script. Outputs will be located in `/data/`. Exact steps are the following:
1. Clone this github repository
2. Have the preprocessed (by fmriprep) data in `/data/fmriprep/`
3. Activate the PAgB conda environment 
4. Define all subjects in `main.sh `  
5. Run `main.sh ` 

### For more details:  
[[Preprocessing using fmriprep|Preprocessing using fmriprep]]  
[[Computation of ROI space time-series|Computation of ROI space time-series]]  
[[Computation of brain network instabilities|Computation of brain network instabilities]]  
[[Statistical analysis|Statistical analysis]]  

_Contact: Botond Antal (botond_antal@stonybrook.edu)_