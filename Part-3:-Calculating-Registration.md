#Overview

This is description page for the `RegisterWithDescriptors.m` file. It assumes that you have successfully ran  `calculateDescriptorsForTile` on at least two different experiments.

In the home page we identified six elements to this process. The first step is described in [Part 1](https://github.com/dgoodwin208/Registration/wiki/Step-1:-Data-Pre-Processing).

1. It is up the user to give a best effort of cropping, zooming and rotating the various experiments by hand, then placing the data into the folder in the right format

***
Handled in [Part 2](https://github.com/dgoodwin208/Registration/wiki/Part-2:-Calculating-Features):
<ol start="2">
<li> The images volume is partitioned into subvolumes for parallelization and robustness checking in later steps. </li>
<li> Keypoints and feature descriptors are calculated per subvolume </li>
</ol>
***
`RegisterWithDescriptors.m` accomplishes the following
<ol start="4">
<li> <a href="https://github.com/dgoodwin208/Registration/wiki/Part-2:-Calculating-Features#step-3-partitioning-the-data">Correspondence calculations per subvolume</a> </li>
<li> <a href="https://github.com/dgoodwin208/Registration/wiki/Part-2:-Calculating-Features#step-3-partitioning-the-data">Affine transformation are calculated on random subsets of the correspondences </a></li>
<li> <a href="https://github.com/dgoodwin208/Registration/wiki/Part-2:-Calculating-Features#step-3-partitioning-the-data">Non-linear transform applied across the entire sample using the validated correspondences </a> </li>
</ol>


## Calculating Correspondences via SIFT

With the descriptors calculated by `CalculateDescriptorsForTileAtIndices.m` stored in your `params.OUTPUTDIR`, the first step is to calculate all corresponding points via the original SIFT method ([Lowe 2004](https://www.cs.ubc.ca/~lowe/papers/ijcv04.pdf)), as implemented by the [VLFeat library](http://www.vlfeat.org/install-matlab.html).
 
## Validating Correspondences via Affine Transformation

In a method closely related to [RANSAC](http://dl.acm.org/citation.cfm?id=358692), we calculate many possible affine transforms on subvolumes of the data. These parameters are described in [Part 2](https://github.com/dgoodwin208/Registration/wiki/Part-2:-Calculating-Features#step-3-partitioning-the-data). The script used to calculate these ~50,000 affine transforms is `calc_affine.m`

![test](https://github.com/dgoodwin208/Registration/blob/master/documentation_imgs/wiki_img_affine.jpg "Sample Affine transform of subvolumes")

These validated correspondences are then saved to a `DATA/OUTPUTDIR/globalkeys_[samplename]round[x].mat` file for quick future loading. Note that the code does not currently ask if you'd like to use previously calculated validations: if you want to recalculate, you must delete this file.

## Applying a Thin Plate Spline

Once there is a set of validated correspondences, we can calculate a Thin Plate Spline ([wikipedia] (https://en.wikipedia.org/wiki/Thin_plate_spline), [original paper](http://user.engineering.uiowa.edu/~aip/papers/bookstein-89.pdf)) using the `TPS3D.m` script written by Yang Yang ([link](http://www.mathworks.com/matlabcentral/fileexchange/47409-glmdtps-registration-method/content/GLMD_Demo/src/TPS3D.m)). Calculation of the TPS can be computationally intensive, on the order of hours, and so there is verbose output of a rough estimate of remaining time left in the calculation.

Interpolation will be necessary as the degree of warping may often mean that the output image does not have a 1-1 pixel map from the warped moving image. To these means, we have used the [`nearestInterp.m`](http://www.mathworks.com/matlabcentral/fileexchange/24315-warping-using-thin-plate-splines/content/tpsWarp/nearestInterp.m)
function written by Fitzgerald J Archibald. For reference, the image below is an artifact that arises in the output image before interpolation is applied. After interpolation there is no noticeable artifact except in the case of extreme and erroneous warping.

![test](https://github.com/dgoodwin208/Registration/blob/master/documentation_imgs/wiki_img_whyinterp.jpg "Interpolation lines example")

The entire Thin Plate Spline code is encapsulated in the `TPS3DApply.m` file, and is called at the end of the `registerWithDescriptors.m` file.

## References:
Used the core code from [TPS3D by Yang Yang](http://www.mathworks.com/matlabcentral/fileexchange/47409-glmdtps-registration-method/content/GLMD_Demo/src/TPS3D.m)

3D interpolation is done by [`nearestInterp.m`](http://www.mathworks.com/matlabcentral/fileexchange/24315-warping-using-thin-plate-splines/content/tpsWarp/nearestInterp.m), written by Fitzgerald J Archibald