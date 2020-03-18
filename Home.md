# Welcome to the PTAB_network_instability wiki!

This repository is associated with the following article:  
**_Mujica-Parodi, Lilianne R., et al. "Diet modulates brain network stability, a biomarker for brain aging, in young adults." Proceedings of the National Academy of Sciences (2020)._**  
link: https://www.pnas.org/content/early/2020/03/02/1913042117

In this repository, you can find scripts used for computing the brain network instability biomarker. This repository is specific to the bolus-study dataset (S3.0_Bolus_7T_FMRI_N30). Computing network instabilities from other datasets included in our paper were performed analog to this.

### Usage:  
Deploy the PTAB_network_instab_env.yml conda environment located in /code/  
Preprocessed datasets must be located in /data/fmriprep/  
Define all subjects in main.sh   
Run main.sh  
Outputs will be located in /data/

### For more details:  
[[Preprocessing using fmriprep|Preprocessing using fmriprep]]  
[[Computation of time-series|Computation of time-series]]  
[[Computation of brain network instabilities|Computation of brain network instabilities]]  
[[Statistical analysis|Statistical analysis]]  

_Contact: Botond Antal (botond_antal@stonybrook.edu)_