Welcome to the hyperspectral wiki!
Work in progress
### Current file structure of raw images:
Contained in "rootDirectory":
 *  List of all image ID's

Contained in "imgID[i]":
 * 1000ms and 200ms exposures folders, ".hdr" file for each

Contained in 1000ms and 200ms exposure folders:
 * 80 images of unique leaf at different wavelegnth values
 * ".hdr" file containing wavelength values and corresponding gain offset values
 * ".dat" file which can be extracted as hypercube of dimensions [1024 x 1024 x 80]

Contained in ".hdr":
 * gain values for 1000ms and 200ms exposures 
 
#### ex. root/imgID/1000ms/imgs[1:80]