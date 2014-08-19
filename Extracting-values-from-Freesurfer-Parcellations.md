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
* `freesurfer_extract_dti_rois.sh`    <--- useful if not running the code within NSPN
* `freesurfer_combine_rois_stats.sh`
* `create_data_dict.sh`

There's a helpful color lookup table saved in the same folder as these bits of code that needs to be there (totally fine if you download the whole repo, problematic if you're downloading bits of code separately)

* `LobesStrictLUT.txt`

The first piece of code is `freesurfer_lobes.sh` which combines the parcellation labels into lobes and transforms the surface labeling into a volume. White matter underneath these lobes is then defined (up to 5mm from the cortex) and various volume and mean (R1) statistics are calculated.

The main body of code is `freesurfer_extract_rois.sh` which first transforms the DTI (FA, MD, L1, L23, MO, sse) and MPM (R1, R2s, MT, PDw) files into freesurfer space, registering using bbregister on the B0 file for the DTI files and transforming in the same way that the original R1 file was transformed by recon-all for the MPM files. Note that it actually first multiplies the MD, L1, L23 and R2s files by 1000 before transforming them because freesurfer doesn't calculate past a few decimal places. `freesurfer_extract_rois.sh` then uses the freesurfer command `mri_segstats` to extract values for each region defined in a color look up table (**NOT CREATED YET FOR 500 PARCELLATION SCHEME**) for each of the schemes listed above.

Finally `freesurfer_combine_rois_stats.sh` loops through all stats files it can find in the data_dir (*note - this command requires a NSPN directory set up - it could be updated in the future*) and uses the freesurfer command `asegstats2table` to combine all participants into one csv file. It also adds a useful header.


