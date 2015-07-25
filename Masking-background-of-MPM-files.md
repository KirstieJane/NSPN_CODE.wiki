###Why?

Multi-parametric mapping (MPM) allows us to calculate quantitative voxel-wise measures of longitudinal relaxation time (R1 = 1/T1), relative transverse relaxation time (R2* = 1/T2*), magnetisation transfer (MT) and proton density (A).

These maps are calculated from three weighted maps (T1w, MTw and PDw) along with two field maps. First the scans are all aligned to the proton density weighted (PDw) image and then the data are fed into biologically principled equations and in the brain provide sensible, quantitative measurements.

However, outside the brain and particularly outside the head, where there is very little signal at all, these equations often give some pretty odd looking values. Imagine dividing by a very small number: you'd get a great big one, except for when you subsequently multiplied by a very large number, then it might be very small. The point is: the noise in the background of the MRI scan is going to come out as wildly variable.

![Raw R1 image](https://github.com/HappyPenguin/NSPN_CODE/blob/master/DATA_SETUP/wiki_raw.png)

This variability in the background is totally fine - the models aren't designed to explain the air outside the head - but it may cause some neuroimaging pre-processing tools to fail. This is because they're expecting the largest values in the image to be in the brain.

### How?

The solution is very easy. We're going to find the edge of the head on the PDw image and use the "head mask" to apply zeros to all the calculated scans. (Which, you'll remember, are created in PDw space).

The only important command is this one from [FSL](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/):

    bet PDw.nii.gz PDw_brain.nii.gz –A

And then the application command, using R1 as the example:

    fslmaths PDw_brain_outskin_mask.nii.gz \
                -bin \
                -mul R1.nii.gz \
                R1_head.nii.gz

![R1 head image](https://github.com/HappyPenguin/NSPN_CODE/blob/master/DATA_SETUP/wiki_head.png)
You can also get, for free, a brain extraction which is likely to be good but not great - I'd recommend checking it carefully.

    fslmaths PDw_brain.nii.gz \
                -bin \
                -mul R1.nii.gz \
                R1_brain.nii.gz

![R1 brain](https://github.com/HappyPenguin/NSPN_CODE/blob/master/DATA_SETUP/wiki_brain.png)

I've written a little wrapper called `mpm_masking_brainextraction.sh` which takes an input MPM folder and creates all the brains.

### Usage

    mpm_masking_brainextraction.sh <PDw file in MPM output folder>

eg: 

    mpm_masking_brainextraction.sh ~/KW_EXAMPLES/MPM_DIR/Sub0001/PDw.nii


### Checking

Open up your images in `FSLview` and overlay the _brain and _head images on top of the raw calculated image.
![FSLview overlay - head](https://github.com/HappyPenguin/NSPN_CODE/blob/master/DATA_SETUP/wiki_head_overlay.png)
![FSLview overlay - brain](https://github.com/HappyPenguin/NSPN_CODE/blob/master/DATA_SETUP/wiki_brain_overlay.png)