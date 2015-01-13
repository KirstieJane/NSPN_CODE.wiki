First step - run `trac-all`

Check to see if the three steps have completed:
            trac_step1_file=SUB_DATA/${sub}/SURFER/MRI${occ}/dmri/dtifit_FA.nii.gz
            trac_step2_file=SUB_DATA/${sub}/SURFER/MRI${occ}/dmri.bedpostX/dyads2.nii.gz
            trac_step3_file=SUB_DATA/${sub}/SURFER/MRI${occ}/dlabel/mni/rh.slft_PP_avg33_mni_bbr_cpts_5.nii.gz

Second step - run `freesurfer_probtrackx.sh`

Check to see if this has completed:
            n_outputs=(`ls -d SUB_DATA/${sub}/SURFER/MRI${occ}/probtrackx/Seg*/matrix_seeds_to_all_targets | wc -w`)
            n_outputs == 308

Third step - run `probtrackx_create_connectivity_matrix.py`

