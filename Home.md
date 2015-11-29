Welcome to the Registration wiki!

### Introduction
This is an open source tool for cellular-scale resolution for multiplexed 3D microscopy. It is a feature-based method, implementing a combination of 3D Harris Corner Detectors for keypoints and a 3D-modification of SIFT by [Scovanner et al, 2012](http://www.cs.ucf.edu/~pscovann/)

### Layout of the software
Because the size of these 3D datasets can be rather large, this software is presented as a set of scripts that create intermediate files. The default folder structure for this code is:

     /Registration/Code/
     /Registration/Data/input/
     /Registration/Data/output/

These folders can be specified for your needs by the `loadExperimentParams.m` file. 

What is, unfortunately, hard-coded in this system is the file name of the input files. The 

Data format is also important. This module was developed using 3D 16-bit, monochrome stacks. 


### Overview of the steps

The pipeline has six primary components. Each step is explained as a tutorial below.

1. It is up the user to give a best effort of cropping, zooming and rotating the various experiments by hand.
2. The images volume is partitioned into subvolumes for parallelization and robustness checking in later steps. 
3. Keypoints and feature descriptors are calculated per subvolume
4. Correspondence calculations per subvolume
5. Affine transformation are calculated on random subsets of the correspondences
6. Non-linear transform applied across the entire sample using the validated correspondences


### Step 1:
We suggest using FIJI's crop and rotate feature


Iage
### Step 2: 

Each subvolume then identifies distinguishable keypoints using a 3D Harris Corner Detector [3]  and uses a 3D modification of SIFT [4] to create a descriptor vector associated with the keypoint. The third step is that each subvolume of the experiment to be warped searches for corresponding keypoints in the appropriate subvolume in the reference experiment using the SIFT metric for measuring similarity between descriptors. The fourth step is that the keypoint correspondences are validated via calculating affine transformations of random subsets of 4 corresponding keypoints, and the number of inliers of the resulting transformation assessed by a pixel distance threshold of 1.5. Each time a pair of corresponding points is counted as an inlier, it receives a vote, and the correspondence pairs with at least 80% of the votes of the highest voted pair are kept as legitimate correspondences. Finally, the validated correspondences are used to calculate a thin plate spline  [5] for the entire volume.

### Other tools of interest
## ExperimentManager.m
Do you have a few dozen experiments and you can't remember which experiment is on which step of processing? Run this and it'll give you a nice little matrix of experiments and each completed steps


### Acknowledgments
Ignacio 
