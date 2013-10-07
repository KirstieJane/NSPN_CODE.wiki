We need a manual! There are so many different ways of analyzing these scans that I'm going round in circles!

### DIRECTORY STRUCTURE

* subid (06, 07, 08)  
    + location (CBSU, WBIC, UCL)
        - scan type (DTI_2A, DTI_2B, MPRAGE, REG)

Within the DTI directories:

* Files:
    - bvals
    - bvecs_orig
    - dti_dcm2nii.nii.gz
* Directories:
    + EDDY_CORRECT_SPLIT
        - Folders called B0_"eddy_vol_number" (eg: B0_00) that each contain:
            * Files:
                + bvecs_rot00
                + dti_ec_00_brain_mask.nii.gz
                + dti_ec_00_brain.nii.gz
                + dti_ec_00.ecclog
                + dti_ec_00.nii.gz
            * Folder:
                + SPLIT - contains 4D eddy corrected file as 3D volumes
    + SPLIT - contains original 4D file as 3D volumes
    + ORIGINAL - analyses done on all the data
    + EXCL_VOL31 - analyses done on the data that is the same across the sites

Within one of the analysis directories (ORIGINAL or EXCL_VOL31):

* Number of B0s included (eg: B0S_1, B0S_2 etc)
    * B0s order (all the possible orders for each set of eddy corrected data)
        * AVERAGED or SEPARATE
            * Files:
                * bvals
                * dti_ec_brain.nii.gz
                * bvecs
                * dti_ec.nii.gz
                * dti_ec_brain_mask.nii.gz
                * vols_list
                * vols_path_list
            * Folders:
                * FDT
                    * 08_FA.nii.gz
                    * 08_L1.nii.gz
                    * 08_L2.nii.gz
                    * 08_L23.nii.gz
                    * 08_L3.nii.gz
                    * 08_MD.nii.gz
                    * 08_MO.nii.gz
                    * 08_S0.nii.gz
                    * 08_V1.nii.gz
                    * 08_V2.nii.gz
                    * 08_V3.nii.gz
                * LOGS
                * MASK_MNI_TO_DTI
                    * Registration method (Eg: MNI_FNIRT_MPRAGE_BBR_B0)
                        * bodycc_FA.txt
                        * bodycc_MD.txt
                        * bodycc.nii.gz
                        * bodycc_vol.txt
                * TBSS
                    * origdata
                    * FA
                        * 08_FA_FA_mask.nii.gz
                        * 08_FA_FA_to_target_warp.msf
                        * 08_FA_FA.nii.gz
                        * 08_FA_FA_to_target_warp.nii.gz
                        * 08_FA_FA_to_target.log
                        * 08_FA_FA_to_target.mat
                        * reverse_fnirt_warp.nii.gz
                        * target.nii.gz

***

### REGISTRATIONS

All the registrations are in the REG folder which is at the same level as the DTI and MPRAGE folders.

**MPRAGE to MNI**

The MPRAGE can be registered to MNI152 space either linearly or non-linearly. Each REG folder should contain:

* highres_TO_MNI152.mat
* highres_TO_MNI152_nl.nii.gz
* MNI152_TO_highres.mat
* MNI152_TO_highres_nl.nii.gz

**MPRAGE to SURF**

The MPRAGE can also be registered to it's individual freesurfer space. Each REG folder should contain:

* highres_TO_freesurfer.mat
* freesurfer_TO_highres.mat

**B0 to MPRAGE**

Every B0 can be registered to the highres image using either a 12 parameter affine registration, or BBR.

Therefore the REG folder should contain 6 folders called B0_"eddy_b0_number" (eg: B0_00 or B0_14 etc) and inside each of these will be the forward and backward .mat files.

Example directory: B0_00
* dti_ec_00_TO_highres_fast_seg.nii.gz
* dti_ec_00_TO_highres_fast_wmedge.nii.gz
* dti_ec_00_TO_highres.mat
* dti_ec_00_TO_highres.nii.gz
* dti_ec_00_TO_highres_init.mat
* highres_TO_dti_ec_00.mat

The important ones here are dti_ec_00_TO_highres.mat

