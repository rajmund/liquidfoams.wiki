# The processing workflow:
images are in https://lu.box.com/s/wc5dupuo1ya6vvy0xshuj5nasikv41bo

* dk_CF_1_ts1_rec8bit_crop.tif 
 cropped volume
* dk_CF_1_ts1_rec8bit_crop1024.tif
 smaller cropped volume
* dk_CF_1_ts1_rec8bit_crop1024_bin.tif 
 binarized using ImageJ, Otsu segmentation
* dk_CF_1_ts1_rec8bit_crop1024_skelet.tif 
 skeletonized using ImageJ plugin 
* dk_CF_1_ts1_rec8bit_crop1024_bin+skelet.tif
 adding the binary and skeleton image to evaluate visually the correspondance