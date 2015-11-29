Step 1:

We suggest using FIJI's rotate feature to get things approximate, and either FIJI's crop tool or the given crop_sample.m file included in the repository. The upside to using the crop_sample.m code is that does not actually damage the original file.

add wiki_img_rotcrop

using FIJI Image > Transform > fghfdgh and Image > Crop

Once you are done, place the results in your DATA folder in the following format

'DATA/sample[number]round[number]_[dataname].tif'

So in the example of our experiments in Murray et al 2015, our files looked like ../../input/sample7sample18_Lectin.tif If this naming method is prohibitive to your use of the system, please File an issue to bump it up the processing queue.

Note that:

The images do not need to be the same size
Be sure to add the Registration code folder (and nested subfolders) to your MATLAB path.