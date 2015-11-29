### Overview

### File format 

### Approximation:

We suggest using FIJI's rotate feature to get things approximate, and either FIJI's crop tool or the given crop_sample.m file included in the repository. The upside to using the crop_sample.m code is that does not actually damage the original file.

add wiki_img_rotcrop

If you want to use do it all with FIJI, you can use `FIJI Image > Transform > Rotate` and `Image > Crop`. 

Once you are done, place the results in your DATA folder in the following format

'DATA/[what do you call your sample]round[number]_[w].tif'

So in the example of our experiments in Murray et al 2015, our files looked like ../../input/samplename7round18_Lectin.tif If this naming method is prohibitive to your use of the system, please file an issue to bump it up the processing queue.

Note that:

* The images do not need to be the same size
* Be sure to add the Registration code folder (and nested subfolders) to your MATLAB path.