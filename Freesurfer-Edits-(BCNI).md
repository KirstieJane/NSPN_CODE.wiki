While Freesurfer surface reconstructions are generally very good, they often experience errors along the inferior aspects of the temporal and orbitofrontal cortices.

There are two main steps to fixing these errors:
* Fixing the brain mask
* Fixing the white matter surface

These instructions are for if you're using the BCNI for your edits. However, if possible you should consider using the HPC because everything runs much more smoothly there! The instructions can be found [here](https://github.com/KirstieJane/NSPN_CODE/wiki/Freesurfer-Edits-(HPC)).

### Setting up the terminal

Start by setting a few useful variables so your work goes more smoothly

    # Save the nspnID as sub
    sub=12345

    # Print the nspnID to screen
    echo SUB: ${sub}

    # Set the SUBJECTS_DIR variable
    SUBJECTS_DIR=/work/imagingG/NSPN/workspaces/kw401/UCHANGE/COMPLETE_DEV_FREESURFER/SUB_DATA/${sub}/SURFER/


### Open up the data in Freeview

* Open up the T1.mgz, brainmask.mgz and wm.mgz volumes, and overlay the left and right pial and white matter surfaces in freeview:

        freeview -v ${SUBJECTS_DIR}/MRI0/mri/T1.mgz \
                    ${SUBJECTS_DIR}/MRI0/mri/brainmask.mgz \
                    ${SUBJECTS_DIR}/MRI0/mri/wm.mgz:colormap=heat:opacity=0.4 \
                 -f ${SUBJECTS_DIR}/MRI0/surf/lh.white:edgecolor=yellow \
                    ${SUBJECTS_DIR}/MRI0/surf/lh.pial:edgecolor=red \
                    ${SUBJECTS_DIR}/MRI0/surf/rh.white:edgecolor=yellow \
                    ${SUBJECTS_DIR}/MRI0/surf/rh.pial:edgecolor=red \
                    ${SUBJECTS_DIR}/MRI0/surf/lh.inflated:visible=0 \
                    ${SUBJECTS_DIR}/MRI0/surf/rh.inflated:visible=0 


### Edit the brainmask, wm volume and add control points

The full instructions for fixing the brain mask can be found [here](http://freesurfer.net/fswiki/FsTutorial/SkullStripFix_freeview).

To manually edit the mask:

    * Click on the Recon Edit logo (or on the voxel edit logo and click the "recon editing" box) then increase the brush size to around 10
    * Make sure that **brainmask.mgz** is highlighted in the list on the left side of the screen
    * Use the mouse to fill in the parts of the brain mask that are not currently included
    * OR press shift when you click the mouse to remove part of the dura that has been included
    * Save the brainmask file 

To manually edit the white matter follow these two sets of instructions:
    * [White matter edits on wm.mgz](http://freesurfer.net/fswiki/FsTutorial/WhiteMatterEdits_freeview)
    * [Adding control points](http://freesurfer.net/fswiki/FsTutorial/ControlPoints_freeview)

Once you've created the control points save them as ```${SUBJECTS_DIR}/MRI0/tmp/control.dat```

If you need to you can view the control points along with all the other surfaces:

        freeview -v ${SUBJECTS_DIR}/MRI0/mri/T1.mgz \
                    ${SUBJECTS_DIR}/MRI0/mri/brainmask.mgz \
                    ${SUBJECTS_DIR}/MRI0/mri/wm.mgz:colormap=heat:opacity=0.4 \
                 -f ${SUBJECTS_DIR}/MRI0/surf/lh.white:edgecolor=yellow \
                    ${SUBJECTS_DIR}/MRI0/surf/lh.pial:edgecolor=red \
                    ${SUBJECTS_DIR}/MRI0/surf/rh.white:edgecolor=yellow \
                    ${SUBJECTS_DIR}/MRI0/surf/rh.pial:edgecolor=red \
                    ${SUBJECTS_DIR}/MRI0/surf/lh.inflated:visible=0 \
                    ${SUBJECTS_DIR}/MRI0/surf/rh.inflated:visible=0 \
                 -c ${SUBJECTS_DIR}/MRI0/tmp/control.dat

