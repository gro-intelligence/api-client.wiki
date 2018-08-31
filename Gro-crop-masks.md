# Introduction

Gro's proprietary high resolution crop masks are currently used in the [Gro yield models](https://gro-intelligence.com/products/gro-analytics). These have proven very successful i.e. more accurate for yield modeling than the best available alternatives.   Gro does not plan on developing a yield model for every crop or region in the world, so this will always be limited to the  regions and crops where we can help push the envelope. These crop masks are not yet directly available to  users  in the Gro web app and the API,  but  will be very soon!  

# Methodology

## Crop masks for past seasons

In order to remove irrelevant data pixels (i.e. pixels that are not representative of the crop in study), we create/derive crop specific masks for each _past_ crop season. This is necessary for each year, due to crop rotations and other changes in the where crops are planed. Moreover, even with the per-season masks, there is an additional challenge  for in-season crop yield forecasting, because the current season crop masks is usually not available or not classifiable until the beginning of the following year. 

## In-season crop mask 

For the current season forecasting, since we're starting before the planting period ends, and certainly before the growing period, there is no universal approach that provides the best mask.  We estimate it using  the series of masks for prior seasons to create a few different masks for the current season. Together, these current season masks  can be thought of as providing upper and lower bounds on the underlying truth of where the crops will be planted, which together, provide the information needed for yield forecasting purposes.

For any mask, the following *current season* masks are created:
* a **low confidence** version is created by an OR of the years, i.e. choosing pixels that have been the crop in question _for at least one year_ in the history of the cropland data layers. In other words, the low confidence mask answers the question ‘was the crop planted here in 2000 or in 2001 or in 2002...’.   This can be  thought of as an upper bound of the true area. Or equivalently, for each pixel,  a prediction with high recall and low precision.

* a **high confidence mask** version is created by an AND of the years, i.e. selecting pixels that have always been the crop in question over the entire history of the prior season masks, so long as that region has been in the data layers. In other words, it answers the question ‘was the crop planted here in 2000 and in 2001 and in 2002 …’  This it can be seen as a *lower* bound of the true area. Or equivalently, for each pixel, a prediction with low recall and high precision.

Additional refinements: 

* a **clumped** version  is obtained by removing clusters with a total number of less than eight pixels.

# US Corn

Yearly corn masks (binary) of US corn belt, which includes ten states: Illinois, Indiana, Iowa, Kansas, Minnesota, Missouri, Nebraska, Ohio, South Dakota, and Wisconsin, from 1999 to 2015 were extracted from USDA NASS Cropland Data Layers (CDL). Note that not all states were covered in the yearly masks prior to 2008 due to growing coverage of NASS CDL from 1999 to 2008.   A low confidence mask and a high confidence mask were made from those yearly crop masks. Each of them were further clumped to remove erroneous pixels, which gave us two more static corn masks.

Example masks:
* [low confidence](https://s3.amazonaws.com/groprod/gro_crop_masks/us_corn/LCCorn99_15_Tile_f3.tif.tif)
* [high confidence](https://s3.amazonaws.com/groprod/gro_crop_masks/us_corn/MOS_High_conf_mask.tif_f3.TIF)
* [low confidence clumped](https://s3.amazonaws.com/groprod/gro_crop_masks/us_corn/MOS_Low_conf_corn_Mask.f3_clump.tif)
* [high confidence clumped](https://s3.amazonaws.com/groprod/gro_crop_masks/us_corn/MOS_High_conf_mask.f3_clump.tif)

# US Soy

Yearly soy masks were extracted from the NASS CDL the same way as corn, except that the entire contiguous US was included. 
In this case we end up using only one mask:

*   [low confidence mask](https://s3.amazonaws.com/groprod/gro_crop_masks/us_soy/LC08_17_tile_GMOD09Q1_A2003225_08d_latlon_x09y04_5v3_NDVI.tif
) was made from yearly masks for 2008 to 2017.

We start in 2008, because including years prior to 2008 reduces the accuracy for yield modeling purposes. 
A high confidence mask is not used, as it was found to not help the yield modeling accuracy.   Both of these observations seem to reflect the fact that, in the US, the areas where soybeans are planted have been changing relatively more than the corn areas, which  makes older crop masks less informative in this case. 