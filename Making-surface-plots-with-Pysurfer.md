# STILL A WORK IN PROGRESS!
## Required Installations

1. Freesurfer
2. [anaconda](http://continuum.io/downloads#all)
3. [VTK](http://www.vtk.org/VTK/resources/software.html#latestcand) by typing ```conda install vtk```
4. [Mayavi](http://mayavi.sourceforge.net/install.html) by typing ```conda install mayavi```
5. [Nibabel](http://nipy.sourceforge.net/nibabel/installation.html#installation) by typing ```pip install nibabel```
5. [pysurfer](http://pysurfer.github.io/install.html) by typing ```pip install pysurfer```

Please note - if you try to google how to install either VTI or mayavi you will end up in a world of pain! Anaconda will be your friend...I hope!

## Plotting parcellation values for the NSPN (308) parcellation

`usage: pysurfer_plot_parcellation_surface_values.py [-h]`
                                                    `[--fsaverageid fsaverage_id]`
                                                    `[-c cmap] [--center]`
                                                    `[-t thresh] [-l lowerthr]`
                                                    `[-u upperthr] [-s surface]`
                                                    `data_dir roi_file`

`Plot values on a freesurfer surface`

`positional arguments:`
  `data_dir              data directory`
  `roi_file              roi file containing list of measure values - one for`
                        `each region - csv format`

`optional arguments:`
  `-h, --help            show this help message and exit`
  `--fsaverageid fsaverage_id`
                        `FSaverage subject id`
  `-c cmap, --cmap cmap  colormap`
  `--center              center the color bar around 0`
  `-t thresh, --thresh thresh`
                        `mask values below this value`
  `-l lowerthr, --lower lowerthr`
                        `lower limit for colorbar`
  `-u upperthr, --upper upperthr`
                        `upper limit for colorbar`
  `-s surface, --surface surface`
                        `surface - one of "pial", "inflated" or "both"`

`Author: Kirstie Whitaker <kw401@cam.ac.uk>`
 
Now, here's the help
```~/SCRIPTS/NSPN_CODE/pysurfer_plot_parcellation_surface_values.py -u 1 -c hsv -t -98 -s pial --center `pwd` temp_testing.txt```

