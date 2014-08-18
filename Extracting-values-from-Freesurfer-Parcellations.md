There are a few pieces of code that allow me to extract values from the MPM and DTI scans using various freesurfer parcellation schemes.


The schemes I am currently implementing are:
* aseg
* wmparc
* lobesStrict
* 500.aparc_cortical_expanded_consecutive_WMoverlap.nii.gz
* 500.aparc_cortical_consecutive.nii.gz

The useful bits of code are

* `freesurfer_lobes.sh`
* `freesurfer_extract_rois.sh`
* `freesurfer_extract_dti_rois.sh`    <--- useful if you aren't running the code within NSPN
* `freesurfer_extract_mpm_rois.sh`    <--- not really useful anymore I think...

There's a helpful color lookup table saved in the same folder as these bits of code that needs to be there (totally fine if you download the whole repo, problematic if you're downloading bits of code separately)

* `LobesStrictLUT.txt`
