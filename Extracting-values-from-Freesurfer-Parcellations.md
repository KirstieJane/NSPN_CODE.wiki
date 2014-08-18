There are a few pieces of code that allow me to extract values from the MPM and DTI scans using various freesurfer parcellation schemes.


The schemes I am currently implementing are:
* aseg
* wmparc
* lobes+aseg
* 500.aparc_cortical_expanded_consecutive_WMoverlap.nii.gz
* 500.aparc_cortical_consecutive.nii.gz

The useful bits of code are

* `freesurfer_extract_rois.sh`

