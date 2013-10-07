We need a manual! There are so many different ways of analyzing these scans that I'm going round in circles!

### NUMBER OF B0S



***

### REGISTRATIONS

All the registrations are in the REG folder which is at the same level as the DTI and MPRAGE folders.

**B0 to MPRAGE**

Every B0 can be registered to the highres image using either a 12 parameter affine registration, or BBR.

Therefore the REG folder should contain 6 folders called B0_"eddy_b0_number" (eg: B0_00 or B0_14 etc) and inside each of these will be the forward and backward .mat files.

Example directory: *B0_00*
* dti_ec_00_TO_high_res_fast_seg.nii.gz
* dti_ec_00_TO_high_res_fast_wmedge.nii.gz
* dti_ec_00_TO_high_res.mat
* dti_ec_00_TO_high_res.nii.gz
* dti_ec_00_TO_high_res_init.mat
* high_res_TO_dti_ec_00.mat

The important ones here are