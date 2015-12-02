# Running `CalculateDescriptorsForTileAtIndices.m`
In the home page we identified six elements to this process. The first two are handled in the [Step 1 link](https://github.com/dgoodwin208/Registration/wiki/Step-1:-Data-Pre-Processing)

1. It is up the user to give a best effort of cropping, zooming and rotating the various experiments by hand, then placing the data into the folder in the right format
2. The images volume is partitioned into subvolumes for parallelization and robustness checking in later steps. 

***
Handled in this section:
<ol start="3">
<li> Keypoints and feature descriptors are calculated per subvolume </li>
<li> Correspondence calculations per subvolume </li>
<li> Affine transformation are calculated on random subsets of the correspondences </li>
<li> Non-linear transform applied across the entire sample using the validated correspondences </li>
</ol>

Once you have set up your data in the proper format as described in [Step 1](http://www.google.com), the first computational step to do on the data is to locate and describe "interesting" points in the image. This is done with  the a 3D Harris Corner Detector ([Original paper](http://www.google.com)) and 
`CalculateDescriptorsForTileAtIndices(run_num,[start_idx,end_idx]) [indicates optional]`



fullfile(params.INPUTDIR,sprintf('%sround%d_%s.tif',...
    params.SAMPLE_NAME,run_num,params.REGISTERCHANNEL));

### Enter a lot.

### Output
The descriptors will output a file that is named for the x_y_width_height.mat of the subvolume processed:
For example: `739-924_1-208.mat`
Inside this file 