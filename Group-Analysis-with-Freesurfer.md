This page is a work in progress but it's basically a record of various commands that are useful when conducting freesurfer group analyses.

It's heavily inspired by [this Freesurfer tutorial](https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/GroupAnalysis).

## Combining subjects in a common space

`mris_preproc` is a wrapper command that primarily calls `mri_surf2surf`. There are many options, run with the `--help` flag for more details.

```
mris_preproc \
  --fsgd gender_age.fsgd                `# Freesurfer group descriptor file (see more info below)` \
  --target fsaverage                    `# Target file to which all inputs will be aligned` \
  --hemi lh                             `# Hemisphere` \
  --meas thickness                      `# Surface measure to be represented in target space` \
  --out lh.gender_age.thickness.00.mgh  `# Output file with one frame per subject`
```


### Freesurfer group descriptor (fsgd) file

Note that you do not have to run `mris_preproc` with an fsgd file, but if you're going to conduct group analyses I'd strongly recommend that you create one as Freesurfer behaves much more predictably if you "play by their rules" and give each command the data in the format they suggest.

Briefly, an fsgd file contains a list of subjects and any behavioural data that may be used for group analyses (with, for example, `mri_glmfit`). There is more information available at the [FSGD Freesurfer wiki page](https://surfer.nmr.mgh.harvard.edu/fswiki/FsgdFormat).

## Smoothing

**An example command to smooth data that has been resampled to fsaverage space**

```bash
mri_surf2surf \
  --hemi lh                              `# Hemisphere` \
  --s fsaverage                          `# Source and target subject` \
  --sd $SUBJECTS_DIR                     `# Set the subjects dir if it isn't already set` \
  --sval lh.gender_age.thickness.00.mgh  `# Input surface file - can be 3D or 4D` \
  --fwhm 10                              `# Smooth surface to full width half maximum of (eg) 10` \
  --cortex                               `# Only smooth vertices that are within the cortex label` \
  --tval lh.gender_age.thickness.10B.mgh `# Output surface file - will be same dimensions as the input file` \
```

**Useful descriptions from the help documentation of `mri_surf2surf`**

* `--fwhm`
> ```
> --fwhm-trg fwhmtrg (can also use --fwhm)
>     Smooth the source or target with a gaussian with the given fwhm (mm). This is
>     actually an approximation done using iterative nearest neighbor smoothing.
>     The number of iterations is computed based on the white surface. This
>     method is similar to heat kernel smoothing. This will give the same
>     results as --nsmooth-{in,out}, but automatically computes the the
>     number of iterations based on the desired fwhm.
> ```

* `--cortex`  
> ```
> --label-src sourcelabel
> --label-trg targetlabel
> --cortex
> --no-cortex
>      Only smooth within the given label. If --cortex is specified, then
>      ?h.cortex.label will be used (this is created by automatically be
>      recon-all). Even if you do not have a label of interest, it is
>      recommended that you only smooth within cortex in order to prevent
>      values from the medial wall from being smoothed into the
>      surrounding cortical areas. At some point, this will be the
>      default at which point you will have to use --no-cortex to turn it
>      off.  This documentation will reflect the change. For --label-src
>      and --label-trg, if you do not give it a full path, it will look
>      in the subjects label dir. There is no need to specify both source
>      and target unless you are smoothing on both (which you probably
>      should not be doing).
> ```

Note that the command `mris_preproc` which is a useful wrapper around `mri_surf2surf` and which is used to prepare multiple subjects for group analysis they suggest smoothing on the *target surface* rather than on the source surface. (In other words, they suggest smoothing after registration rather than before).

## Combining multiple subjects

The command `mri_concat` is useful for combining multiple subjects. It conducts some of the tasks that `fslmaths` performs with FSL.

For example:

* Calculate the mean of all inputs in `$SUBJECTS_DIR` that start with f:  
  
  `mri_concat f*.mgh --o coutmn.mgh --mean`  
  
  Additional useful flags are `--sum`, `--var`, `--std`, `--max`, `--min`, `--median`, 

* Add a constant value to each input and multiply by another:  
  
  `mri_concat input.mgh --o output.mgh --add 5 --mul 10`   
  
  Additional useful flags are `--abs`, `--pos`, `--neg`

There are a few other useful computations that this code performs such as `--sort`, `--vote`, `--rep N`, `--max-bonfcor`. See `mri_concat --help` for more detail.

## Viewing surfaces in Freeview

Here's a very useful example command for loading up overlays in Freeview. Note that when you enter the command properly all the surfaces after the `-f` flag are linked together - _there are no spaces or new lines permitted around the `:` symbol_. Here new lines have been inserted for ease of reading.

```
freeview \
-f $SUBJECTS_DIR/fsaverage/surf/lh.inflated \
:annot=aparc.annot \
:annot_outline=1 \
:overlay=lh.Age_Male.thickness.15.MEAN.mgh \
:overlay_threshold=2,5 \
-viewport 3d \
-cam azimuth 180
```

## Correcting for multiple comparisons

If this is your command:

```mri_glmfit-sim \
  --glmdir lh.gender_age.glmdir \
  --cache 4 neg \
  --cwp  0.05\
  --2spaces```

The `4` represents your cluster forming threshold. This is equivalent to a p value of less than 0.0001. You might want to stick with a more liberal threshold of 1.3 which represents a p value of less than 0.05.

The next step is to choose your p value *after cluster wise 