### Introduction

There are a few pieces of code that allow me to extract values from the MPM and DTI scans using various freesurfer parcellation and segmentation schemes.

The segmentation schemes I am currently implementing are:
* aseg
* wmparc
* lobesStrict
* 500.aparc_cortical_expanded_consecutive_WMoverlap.nii.gz
* 500.aparc_cortical_consecutive.nii.gz

The parcellation schemes I am currently implementing are:
* aparc
* 500.aparc
* lobesStrict

The useful bits of code are

* `freesurfer_lobes.sh`
* `freesurfer_extract_rois.sh`
* `freesurfer_extract_dti_rois.sh`    <--- useful if not running the code within NSPN
* `freesurfer_combine_rois_stats.sh`
* `create_data_dict.sh`

There are two helpful color lookup tables saved in the same folder as these bits of code that needs to be there (totally fine if you download the whole repo, problematic if you're downloading bits of code separately)

* `LobesStrictLUT.txt`
* `parc500LUT.txt`

### Combine parcellation labels into lobes

The first piece of code is `freesurfer_lobes.sh` which combines the parcellation labels into lobes and transforms the surface labeling into a volume. White matter underneath these lobes is then defined (up to 5mm from the cortex) and various volume and mean (R1) statistics are calculated.

### Extract values for each subject

The main body of code is `freesurfer_extract_rois.sh` which completes the following steps:

1. Transforms the DTI (FA, MD, L1, L23, MO, sse) and MPM (R1, R2s, MT, A) files into freesurfer space  
    * `bbregister` on the B0 file for the DTI files then `mri_vol2vol` for the calculated DTI files
    * `mri_vol2vol` with `reg-header` option for the MPM files.  
    This option transforms the other MPM measures in the same way that the original R1 file was transformed by recon-all.  

    Note that it actually first multiplies the MD, L1, L23 and R2s files by 1000 before transforming them because freesurfer doesn't calculate past a few decimal places.

2. Extract values for each region defined in a color look up table for each of the schemes listed above using the freesurfer command `mri_segstats`.

3. Extract measures of thickness, area, volume, curvature and folding from the cortical surface using the freesurfer command `mris_anatomical_stats`.

### Combine values across subjects

`freesurfer_combine_rois_stats.sh` loops through all stats files it can find in the data_dir (*note - this command requires a NSPN directory set up - it could be updated in the future*) and uses the freesurfer command `asegstats2table` to combine all participants into one csv file. It also adds a useful header.

### Merge with behavioral file

`freesurfer_rois_behavmerge.py` combines all the files it can find that were created by `freesurfer_combine_rois_stats.sh` with a behavioural file. It matches them together on nspn_id and occ (timepoint) and saves the file with the same name but appended `_behavmerge.csv`.

### Uploading to REDCap

When you want to upload the data to redcap you want to first run `create_data_dict.sh`. This creates a data dictionary file (duuuuur) called `data_dict.csv` and a whole bunch of `data_upload_xxx.csv` files. Open your RedCap project and follow these three steps:

1. **_Design your data collection instruments_**  
    This means uploading your data dictionary 
    You can find this option under the Project Setup tab

2. **_Designate instruments for your events_**  
    This is weirdly annoying because you just have to click all the checkboxes for each time point and I can't find a "select all" option. But just zen out and get click happy!  
    You can find this option under the Project Setup tab

3. **_Import data_**  
    You have to import all the data files separately because they're really big. Again, it's a bit annoying but just relax and listen to some good music as you click through!  
    Note: each record is saved in a separate COLUMN  
    You can find this option under the Data Import Tool tab