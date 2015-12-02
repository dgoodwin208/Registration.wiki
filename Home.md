# Welcome to the Registration wiki!

## Introduction
This is an open source tool for cellular-scale resolution for multiplexed 3D microscopy. It is a feature-based method, implementing a combination of 3D Harris Corner Detectors for keypoints and a 3D-modification of SIFT by [Scovanner et al, 2012](http://www.cs.ucf.edu/~pscovann/)

## Layout of the software
Because the size of these 3D datasets can be rather large, this software is presented as a set of scripts that create intermediate files. The default folder structure for this code is:

     /Registration/Code/ 
     /Registration/Data/input/
     /Registration/Data/output/


These folders can be specified for your needs by the `loadExperimentParams.m` file. 

Each input file is a 
Data format is also important. This module was developed using 3D 16-bit, monochrome stacks. 


## Overview of the steps

The pipeline has six primary components. Each step is explained as a tutorial below.

1. It is up the user to give a best effort of cropping, zooming and rotating the various experiments by hand, then placing the data into the folder in the right format
2. The images volume is partitioned into subvolumes for parallelization and robustness checking in later steps. 
3. Keypoints and feature descriptors are calculated per subvolume
4. Correspondence calculations per subvolume
5. Affine transformation are calculated on random subsets of the correspondences
6. Non-linear transform applied across the entire sample using the validated correspondences




# Other tools of interest

## ExperimentManager.m
Do you have a few dozen experiments and you can't remember which experiment is on which step of processing? Run this and it'll give you a nice little matrix of experiments and each completed steps


## Acknowledgments and Appreciation
* Ignacio Arganda-Carreras for sharing his wisdom and experience for evaluating tool
* Director Leslie Greengard and the colleagues at [Simons Center for Data Analysis] (https://www.simonsfoundation.org/simons-center-for-data-analysis/) 
* Paul Scovanner for sharing his [3D SIFT code] (http://www.cs.ucf.edu/~pscovann/)
* Yang Yang for sharing his [Thin Plate Spline 3D code] (http://www.mathworks.com/matlabcentral/fileexchange/47409-glmdtps-registration-method/content/GLMD_Demo/src/TPS3D.m)
* Fitzgerald J Archibald for sharing his [3D interpolation function] (http://www.mathworks.com/matlabcentral/fileexchange/24315-warping-using-thin-plate-splines/content/tpsWarp/nearestInterp.m)


