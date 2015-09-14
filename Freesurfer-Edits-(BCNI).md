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

We're going to conduct these three edits at the same time as they affect different regions within the brain:

- **brainmask.mgz** - look for problems with the dura being included inside the pial surface
- **wm.mgz** - look for white matter hyperintensities inside deep(-ish) white matter
- **control.dat** - look for parts of white matter that have been mistakenly classes as cortex

The full instructions for fixing these edits are:

* [brainmask.mgz edits](http://freesurfer.net/fswiki/FsTutorial/SkullStripFix_freeview).
* [White matter edits on wm.mgz](http://freesurfer.net/fswiki/FsTutorial/WhiteMatterEdits_freeview)
* [Adding control points](http://freesurfer.net/fswiki/FsTutorial/ControlPoints_freeview)

To manually edit the mask:

* Click on the Recon Edit logo (or on the voxel edit logo and click the "recon editing" box) then increase the brush size to around 10
* If you're editing the **brainmask** file then:
    * Make sure ```brainmask.mgz``` is highlighted in the list on the left side of the screen
    * Use the mouse to fill in the parts of the brain mask that are not currently included
    * OR press shift when you click the mouse to remove part of the dura that has been included
    * Save the ```brainmask.mgz``` file 
* If you're editing the **wm.mgz** file then:
    * Make sure ```wm.mgz``` is highlighted in the list on the left side of the screen
    * Use the mouse to fill in regions that have not been classed as white matter but should have been
    * OR press shift when you click the mouse to tell ```recon-all``` that a voxel is definitely *not* white matter
    * Save the ```wm.mgz``` file 
* If you're creating **control points** then:
    * Open a new points set
    * Click in the parts of white matter that have been mislabeled as cortex to add a point
    * Press shift and click to remove a control point
    * Save the control points as ```${SUBJECTS_DIR}/MRI0/tmp/control.dat```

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

### Change the ownership for the files you've edited

    chown ${USER}:nspn ${SUBJECTS_DIR}/MRI0/mri/wm.mgz
    chown ${USER}:nspn ${SUBJECTS_DIR}/MRI0/mri/brainmask.mgz
    chown ${USER}:nspn ${SUBJECTS_DIR}/MRI0/tmp/control.dat

### Update the google drive document

[Here is the link](https://docs.google.com/spreadsheets/d/1ro3dPek-h-Jh-jGFqOOcpEa51lW-oq51QzcjPcjkXhw/edit?usp=sharing)