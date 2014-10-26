This page is a work in progress but it's basically a record of various commands that are useful when conducting freesurfer group analyses.

It's heavily inspired by [this Freesurfer tutorial](https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/GroupAnalysis).

# Smoothing

**An example command to smooth data that has been resampled to fsaverage space**

```bash
mri_surf2surf 
  --hemi lh                              # Hemisphere \
  --s fsaverage                          # Source and target subject \
  --sd $SUBJECTS_DIR                     # Set the subjects dir if it isn't already set \
  --sval lh.gender_age.thickness.00.mgh  # Input surface file - can be 3D or 4D \
  --fwhm 10                              # Smooth surface to full width half maximum of (eg) 10 \
  --cortex                               # Only smooth vertices that are within the cortex label \
  --tval lh.gender_age.thickness.10B.mgh # Output surface file - will be same dimensions as the input file \
```

**Useful descriptions from the help documentation of `mri_surf2surf`**

`--fwhm`
>```
>--fwhm-trg fwhmtrg (can also use --fwhm)
>    Smooth the source or target with a gaussian with the given fwhm (mm). This is
>    actually an approximation done using iterative nearest neighbor smoothing.
>    The number of iterations is computed based on the white surface. This
>    method is similar to heat kernel smoothing. This will give the same
>    results as --nsmooth-{in,out}, but automatically computes the the
>    number of iterations based on the desired fwhm.
>```

`--cortex`  
>```
>--label-src sourcelabel
>--label-trg targetlabel
>--cortex
>--no-cortex
>     Only smooth within the given label. If --cortex is specified, then
>     ?h.cortex.label will be used (this is created by automatically be
>     recon-all). Even if you do not have a label of interest, it is
>     recommended that you only smooth within cortex in order to prevent
>     values from the medial wall from being smoothed into the
>     surrounding cortical areas. At some point, this will be the
>     default at which point you will have to use --no-cortex to turn it
>     off.  This documentation will reflect the change. For --label-src
>     and --label-trg, if you do not give it a full path, it will look
>     in the subjects label dir. There is no need to specify both source
>     and target unless you are smoothing on both (which you probably
>     should not be doing).
>```