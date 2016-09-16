# How to get set up with this code:

## Make a clone of this repository 

## - Get the associated datasets from google drive 
https://drive.google.com/drive/folders/0B8NE96_OxASHOS01Wmc2THR6bmc?usp=sharing

This DATASETS file is very large because it contains all the tomography datasets and the global bathymetry database gebco_08.nc. It will take a few minutes to zip and download on a good internet connection

Unzip the DATASETS folder and copy the contents of the directory 'Ritsema_models' into slabpy/Ritsema_extraction_tools/models. This contains some tomography models in Ritsema's format in case you want to use his plotting tools (theres an option to do this in 'Mapper.py')

## Compile the Ritsema and Becker codes

### Ritsema
Go to slabpy/Ritsema_extraction_tools/lib and delete any .a file that might be there. Then enter libS20 and type 'make'. If you have gcc this should work

Now go to slabpy/Ritsema_extraction_tools/src and type 'make'

### Becker 

Go to slabpy/grd2vtk and type make. This will compile the codes needed for use the T.Becker's tomography extraction program and put them in bin

add the following two lines to your .bashrc or .bash_profile 

## grd2vtk codes (for tomography plotting program)
export PATH="/Volumes/TOSHIBA EXT/Workshops/CIDER_2016/Slab_group2/software/grd2vtk/bin:$PATH"
export PATH="/Volumes/TOSHIBA EXT/Workshops/CIDER_2016/Slab_group2/software/grd2vtk/scripts:$PATH"
 
Replacing the path definition with the path to grd2vtk/bin and grd2vtk/scripts

## Set the dataset variables within the code 

Open Tools.py and set the variables 'becker_data_directory' and 'topofile' to the backer tomography directory and gebco_08.nc files within DATASETS, e.g.

becker_data_directory = '/Users/rmartinshort/Documents/Berkeley/CIDER/plotting_code/DATASETS/Becker_Tomo_Datasets/Tomo_datasets'
topofile = '/Users/rmartinshort/Documents/Berkeley/CIDER/plotting_code/DATASETS/Bathy'

You'll need to do the same in 'generate_slab1.0_azimuths.py' if you want to use this code (but this is not required for the slicing GUI to work)'

Also set the slabdir variable in 'read_slab1.0.py', for example:
slabdir='/Users/rmartinshort/Documents/Berkeley/CIDER/plotting_code/DATASETS/data/slab1.0/'

And variable self.faults in Mapper.py e.g:
self.faults = read_faults('slabdir=/Users/rmartinshort/Documents/Berkeley/CIDER/plotting_code/DATASETS/data/plates.xy')

This is hardly ideal and could easily be improved

