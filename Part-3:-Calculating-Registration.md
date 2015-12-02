#Overview
In the home page we identified six elements to this process. The first step is described in [Part 1](https://github.com/dgoodwin208/Registration/wiki/Step-1:-Data-Pre-Processing).

1. It is up the user to give a best effort of cropping, zooming and rotating the various experiments by hand, then placing the data into the folder in the right format

***
Handled in [Part 2](https://github.com/dgoodwin208/Registration/wiki/Part-2:-Calculating-Features):
<ol start="2">
<li> The images volume is partitioned into subvolumes for parallelization and robustness checking in later steps. </li>
<li> Keypoints and feature descriptors are calculated per subvolume </li>
</ol>
***
Explained in the section below:
<ol start="4">
<li> <a href="https://github.com/dgoodwin208/Registration/wiki/Part-2:-Calculating-Features#step-3-partitioning-the-data">Correspondence calculations per subvolume</a> </li>
<li> <a href="https://github.com/dgoodwin208/Registration/wiki/Part-2:-Calculating-Features#step-3-partitioning-the-data">Affine transformation are calculated on random subsets of the correspondences </a></li>
<li> <a href="https://github.com/dgoodwin208/Registration/wiki/Part-2:-Calculating-Features#step-3-partitioning-the-data">Non-linear transform applied across the entire sample using the validated correspondences </a> </li>
</ol>

## Calculating Correspondences

## Validating Correspondences via Affine Transformation

## Applying a Thin Plate Spline
TPS3DWarpWhole.m 

Interpolation will be necessary as the degree of warping may often mean that the output image does not have a 1-1 pixel map from the warped moving image. To these means, we have used the [`nearestInterp.m`](http://www.mathworks.com/matlabcentral/fileexchange/24315-warping-using-thin-plate-splines/content/tpsWarp/nearestInterp.m)
function written by Fitzgerald J Archibald
![test](http://nemanjakovacevic.net/wp-content/uploads/2013/07/placeholder.png "Interpolation lines example")

## References:
Used the core code from [TPS3D by Yang Yang](http://www.mathworks.com/matlabcentral/fileexchange/47409-glmdtps-registration-method/content/GLMD_Demo/src/TPS3D.m)

3D interpolation is done by [`nearestInterp.m`](http://www.mathworks.com/matlabcentral/fileexchange/24315-warping-using-thin-plate-splines/content/tpsWarp/nearestInterp.m), written by Fitzgerald J Archibald