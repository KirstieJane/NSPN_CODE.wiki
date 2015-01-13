### Required Installations

1. [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
2. [anaconda](http://continuum.io/downloads#all)
3. [VTK](http://www.vtk.org/VTK/resources/software.html#latestcand) by typing ```conda install vtk```
4. [Mayavi](http://mayavi.sourceforge.net/install.html) by typing ```conda install mayavi```
5. [Nibabel](http://nipy.sourceforge.net/nibabel/installation.html#installation) by typing ```pip install nibabel```
6. [pysurfer](http://pysurfer.github.io/install.html) by typing ```pip install pysurfer```

Please note - if you try to google how to install either VTK or mayavi you will end up in a world of pain! Anaconda will be your friend...I hope!

### Getting Kirstie's code


### Plotting parcellation values for the NSPN (308) parcellation


 
Now, here's the help
```~/SCRIPTS/NSPN_CODE/pysurfer_plot_parcellation_surface_values.py -u 1 -c hsv -t -98 -s pial --center `pwd` temp_testing.txt```

Document where the PNGs are saved.

http://matplotlib.org/examples/color/colormaps_reference.html

### Viewing the pictures you've made

```gthumb *png```

