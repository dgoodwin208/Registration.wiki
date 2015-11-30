### Step 2: `CalculateDescriptorsForTileAtIndices`

Once you have set up your data in the proper format as described in [Step 1](http://www.google.com), the first computational step to do on the data is to locate and describe "interesting" points in the image. This is done with  the a 3D Harris Corner Detector ([Original paper](http://www.google.com)) and 
`CalculateDescriptorsForTileAtIndices(run_num,[start_idx,end_idx]) [indicates optional]`


fullfile(params.INPUTDIR,sprintf('sample%dround%d_%s.tif',sample_num,run_num,params.REGISTERCHANNEL));



### Enter a lot.

### Output
The descriptors will output a file that is named for the x_y_width_height.mat of the subvolume processed:
For example: `739-924_1-208.mat`
Inside this file 
