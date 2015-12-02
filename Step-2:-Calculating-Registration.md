# Running `CalculateDescriptorsForTileAtIndices.m`
In the home page we identified six elements to this process. The first two are handled in the [Step 1 link](https://github.com/dgoodwin208/Registration/wiki/Step-1:-Data-Pre-Processing)

1. It is up the user to give a best effort of cropping, zooming and rotating the various experiments by hand, then placing the data into the folder in the right format

***
Handled in this section:
<ol start="2">
<li> The images volume is partitioned into subvolumes for parallelization and robustness checking in later steps. </li>
<li> Keypoints and feature descriptors are calculated per subvolume </li>
</ol>
***
Explained in [Step 3 link](https://github.com/dgoodwin208/Registration/wiki/Step-1:-Data-Pre-Processing)
<ol start="4">
<li> Correspondence calculations per subvolume </li>
<li> Affine transformation are calculated on random subsets of the correspondences </li>
<li> Non-linear transform applied across the entire sample using the validated correspondences </li>
</ol>

## Part 3: Partitioning the Data

The code in this repository treats subvolumes independently until the final step of calculating the Thin Plate Spline. This is done both for parallization (explained [below](http://www.google.com) )
 
Once you have set up your data in the proper format as described in [Step 1](http://www.google.com), the first computational step to do on the data is to locate and describe "interesting" points in the image. This is done with  the a 3D Harris Corner Detector ([Original paper](http://www.google.com)) and 
`CalculateDescriptorsForTileAtIndices(run_num,[start_idx,end_idx]) [indicates optional]`



fullfile(params.INPUTDIR,sprintf('%sround%d_%s.tif',...
    params.SAMPLE_NAME,run_num,params.REGISTERCHANNEL));


## Output
The descriptors will output a file that is named for the x_y_width_height.mat of the subvolume processed:
For example: `739-924_1-208.mat`
Inside this file 

## Parallelization: 

It is computationally expensive to calculate the 3D Harris Corners keypoints and to identify the most distinctive points via 3D SIFT. Fortunately, the process is embarrassingly parallel. The `CalculateDescriptorsForTileAtIndices(run_num,[start_idx,end_idx])` function allows you to specify which of the subvolumes you'd like to operate on. This allows for parallelization to occur via your method of choice - such as on a cluster with bash scripts or using MATLAB's Parallel Toolbox. If you do have access 

```matlab
parpool(); % spawn MATLAB parallel pool with the max number of cores
loadExperimentParams; % management file for the code system
experiment_number_to_process = 1; % pick your experimental round to process
parfor i = 1:params.ROWS_DESC*params.COLS_DESC
    CalculateDescriptorsForTileAtIndices(experiment_number_to_process ,i,i);
end
```