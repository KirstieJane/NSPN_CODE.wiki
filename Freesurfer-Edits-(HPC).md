While Freesurfer surface reconstructions are generally very good, they often experience errors along the inferior aspects of the temporal and orbitofrontal cortices.

There are two main steps to fixing these errors:
* Fixing the brain mask
* Fixing the white matter surface

These instructions are for if you're using the [HPC](http://www.hpc.cam.ac.uk/) for your edits. There are slightly simpler instructions for conducting your edits on the BCNI [here](https://github.com/KirstieJane/NSPN_CODE/wiki/Freesurfer-Edits-(BCNI)).

### Connecting to the HPC

It's important that you [connect to one of the graphics nodes of the HPC](http://www.hpc.cam.ac.uk/using-clusters/remote-desktops-and-3d/darwin-turbovnc) otherwise you won't be able to see your edits.

You'll also have to make sure you have the correct version of [Freesurfer](http://freesurfer.net/fswiki/DownloadAndInstall) installed on the HPC.

### Accessing the data on the HPC

You have to make your own copy of the ```SUB_DATA``` directory in your ```scratch``` folder.

For example: ```/scratch/kw401/UCHANGE_COMPLETE/SUB_DATA/```

And then copy over the directory using [```rsync```](http://linux.die.net/man/1/rsync):

    rsync -avrtu <bcni_address>:<bcni_sub_data_full_path> <hpc_sub_data_full_path>

For example:
    
    rsync -avrtu ${USER}@bcni.psychol.cam.ac.uk:/work/imagingG/NSPN/workspaces/${USER}/UCHANGE/COMPLETE/SUB_DATA/ \ 
                    /scratch/${USER}/UCHANGE_COMPLETE/SUB_DATA

Note the difference between the ```/``` at the end of ```SUB_DATA``` for the BCNI path, and the lack of a ```/``` at the end of ```SUB_DATA``` for the HPC path. This command means that you will move everything in ```SUB_DATA``` on the BCNI into ```SUB_DATA``` on the HPC.

The `-ut` flag means that you'll only bring over new files that are not in the HPC folder already

The `-r` flag for rsync means that you're bring over all the subdirectories

The `-v` flag means you'll get a "level 1" verbose output

The `-a` flag means you're going to use the [archive settings](http://linux.die.net/man/1/rsync)

After you've copied this data over you must delete the ```fsaverage``` links that are in each of the ```${sub}/SURFER``` directories by typing (from inside the ```SUB_DATA``` folder):

    rm */SURFER/fsaverage

You should also remove the ```IsRunning``` files if they're there:

    rm */SURFER/MRI0/scripts/IsRunning.lh+rh

### Setting up the terminal

Start by setting a few useful variables so your work goes more smoothly

    # Save the nspnID as sub
    sub=12345

    # Print the nspnID to screen
    echo SUB: ${sub}

    # Set the SUBJECTS_DIR variable
    SUBJECTS_DIR=/scratch/${USER}/UCHANGE_COMPLETE/SUB_DATA/${sub}/SURFER/
    
    # and make that directory
    mkdir -p ${SUBJECTS_DIR}

    # Copy the data from 1.0-preprocessed to the directory you're working in
    source_dir=/work/imagingG/NSPN/data_ready/1.0-preprocessed/*/SURFER/*/${sub}/MRI0
    cp -r ${source_dir} ${SUBJECTS_DIR}

It may be the case that when you create a directory you need to re-set the permissions to allow your fellow researchers to access it, using the command:

    chown <userID>:<groupID> directory_name

    # For example:
    chown kw401:nspn 12345


### Fixing the brain mask

The full instructions for fixing the brain mask can be found [here](http://freesurfer.net/fswiki/FsTutorial/SkullStripFix_freeview).

Briefly:
* Open up the T1.mgz image in greyscale and the brainmask.mgz image with the heat colormap and at 40% opacity in [Freeview](https://surfer.nmr.mgh.harvard.edu/fswiki/FreeviewGuide/FreeviewGeneralUsage/FreeviewQuickStart)

        freeview -v ${SUBJECTS_DIR}/MRI0/mri/T1.mgz \
                    ${SUBJECTS_DIR}/MRI0/mri/brainmask.mgz:colormap=heat:opacity=0.4

* Scroll down to the inferior aspects of the temporal lobes and look for any parts of the brain that are not included in the mask
* If there are errors you have two options:
    * Close freeview and re-run the skull strip step of recon-all with a higher watershed value (eg: 60):
    
            recon-all -skullstrip -wsthresh 52 -clean-bm -subjid MRI0

    * Manually edit the mask:
        * Click on the Recon Edit logo (or on the voxel edit logo and click the "recon editing" box) then increase the brush size to around 10
        * Make sure that **brainmask.mgz** is highlighted in the list on the left side of the screen
        * Use the mouse to fill in the parts of the brain mask that are not currently included
        * Save the brainmask file 
* When you're done, quit Freeview and re-make the brainmask.mgz file:

        mris_calc --output ${SUBJECTS_DIR}/MRI0/mri/brainmask.mgz \
                   ${SUBJECTS_DIR}/MRI0/mri/T1.mgz \
                   masked ${SUBJECTS_DIR}/MRI0/mri/brainmask.mgz

* Then run the recon-all command to re-make the surfaces

        recon-all -autorecon2-cp -autorecon3 -subjid MRI0


### Fixing the white matter surface

* Open up the T1.mgz, brainmask.mgz and wm.mgz volumes, and overlay the left and right pial and white matter surfaces in freeview:

        vglrun freeview -v ${SUBJECTS_DIR}/MRI0/mri/T1.mgz \
                           ${SUBJECTS_DIR}/MRI0/mri/brainmask.mgz \
                           ${SUBJECTS_DIR}/MRI0/mri/wm.mgz:colormap=heat:opacity=0.4 \
                        -f ${SUBJECTS_DIR}/MRI0/surf/lh.white:edgecolor=yellow \
                           ${SUBJECTS_DIR}/MRI0/surf/lh.pial:edgecolor=red \
                           ${SUBJECTS_DIR}/MRI0/surf/rh.white:edgecolor=yellow \
                           ${SUBJECTS_DIR}/MRI0/surf/rh.pial:edgecolor=red \
                           ${SUBJECTS_DIR}/MRI0/surf/lh.inflated:visible=0 \
                           ${SUBJECTS_DIR}/MRI0/surf/rh.inflated:visible=0 

* There are two edits that you're looking for now:
    * [White matter edits on wm.mgz](http://freesurfer.net/fswiki/FsTutorial/WhiteMatterEdits_freeview)
    * [Adding control points](http://freesurfer.net/fswiki/FsTutorial/ControlPoints_freeview)

* Once you've created the control points save them as ```${SUBJECTS_DIR}/MRI0/tmp/control.dat```
* You can view the control points along with all the other surfaces:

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

* When your white matter edits and control points are saved, run the recon-all command to re-make the surfaces

        recon-all -autorecon2-cp -autorecon3 -subjid MRI0

    Note that when you run the command you may be asked to remove the ```IsRunning.lh+rh``` file by typing

        rm ${SUBJECTS_DIR}/MRI0/scripts/IsRunning.lh+rh



