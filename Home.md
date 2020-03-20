# Welcome to the PAgB_network_instability wiki!

This repository is associated with the following article:  
**_Mujica-Parodi, Lilianne R., et al. "Diet modulates brain network stability, a biomarker for brain aging, in young adults." Proceedings of the National Academy of Sciences (2020)._**  
link: https://www.pnas.org/content/early/2020/03/02/1913042117

This repository contains all scripts used for computing brain network instability. This code is specific to the bolus-study dataset (S3.0_Bolus_7T_FMRI_N30). Computation network instabilities from other datasets included in the paper above was performed analog to these methods shown here.

All datasets are located at Data Archive for the Brain Initiative (DABI; https://dabi.loni.usc.edu/explore/project/42) in the Protecting the Aging Brain (PAgB) Project 1926781 repository.

### Usage:
Clone this github repository to use as workspace  
Data must be preprocessed with fmriprep and outputs must be located in /data/fmriprep/   
Deploy the PTAB_network_instab_env.yml conda environment located in /code/  
Define all subjects in main.sh   
Run main.sh  
Outputs will be located in /data/

### For more details:  
[[Preprocessing using fmriprep|Preprocessing using fmriprep]]  
[[Computation of time-series|Computation of time-series]]  
[[Computation of brain network instabilities|Computation of brain network instabilities]]  
[[Statistical analysis|Statistical analysis]]  

_Contact: Botond Antal (botond_antal@stonybrook.edu)_