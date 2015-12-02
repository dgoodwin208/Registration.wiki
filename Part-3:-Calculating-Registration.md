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
<li> Correspondence calculations per subvolume </li>
<li> Affine transformation are calculated on random subsets of the correspondences </li>
<li> Non-linear transform applied across the entire sample using the validated correspondences </li>
</ol>
