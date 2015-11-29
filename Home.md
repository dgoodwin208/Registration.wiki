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

1. It is up the user to give a best effort of cropping, zooming and rotating the various experiments by hand, then placing the data into the folder in the right format
2. The images volume is partitioned into subvolumes for parallelization and robustness checking in later steps. 
3. Keypoints and feature descriptors are calculated per subvolume
4. Correspondence calculations per subvolume
5. Affine transformation are calculated on random subsets of the correspondences
6. Non-linear transform applied across the entire sample using the validated correspondences


### Step 1: 
We suggest using FIJI's rotate feature to get things approximate, and either FIJI's crop tool or the given `crop_sample.m` file included in the repository. The upside to using the `crop_sample.m` code is that does not actually damage the original file. 

add wiki_img_rotcrop

using `FIJI Image > Transform > fghfdgh` and `Image > Crop`

Once you are done, place the results in your DATA folder in the following format

'DATA/sample[number]round[number]_[dataname].tif'

So in the example of our experiments in [`Murray et al 2015`](http://www.google.com), our files looked like `../../input/sample7sample18_Lectin.tif` If this naming method is prohibitive to your use of the system, please [File an issue](http://www.google.com) to bump it up the processing queue.

Note that:
* The images do not need to be the same size
* Be sure to add the Registration code folder (and nested subfolders) to your MATLAB path.




### Step 2: `CalculateDescriptorsForTileAtIndices`

CalculateDescriptorsForTileAtIndices(sample_num,run_num,start_idx,end_idx)


fullfile(params.INPUTDIR,sprintf('sample%dround%d_%s.tif',sample_num,run_num,params.REGISTERCHANNEL));


### Other tools of interest
## ExperimentManager.m
Do you have a few dozen experiments and you can't remember which experiment is on which step of processing? Run this and it'll give you a nice little matrix of experiments and each completed steps


### Acknowledgments
Ignacio 
