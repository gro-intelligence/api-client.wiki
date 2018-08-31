# Introduction

Gro's proprietary high resolution crop masks are currently used in the [Gro yield models](https://gro-intelligence.com/products/gro-analytics). These have proven very successful i.e. more accurate for yield modeling than the best available alternatives.   Gro does not plan on developing a yield model for every crop or region in the world, so this will always be limited to the  regions and crops where we can help push the envelope. These crop masks are not yet directly available to  users  in the Gro web app and the API,  but  will be very soon!  

# Methodology

## Crop masks for past seasons

In order to remove irrelevant pixels from maps that are not representative of the crop in study, we create/derive crop specific masks for each _past_ crop season. This is necessary for each year, due to crop rotations and other changes in the where crops are planed. Moreover, even with the per-season masks, there is an additional challenge  for in-season crop yield forecasting, because the current season crop masks is usually not available or not classifiable until the beginning of the following year. 

## In-season crop mask 

In order to meet our needs for in-season crop masks, we produced alternative static masks. The basic principle behind the static masks is that we combine the individual crop season masks that are available with different confidence levels.  The high confidence mask is an example of an ‘AND’ mask and the low confidence mask is an example of an ‘OR’ mask. In other words, the low confidence mask answers the question ‘was the crop planted here in 2000 or in 2001 or in 2002...’ whereas the high confidence mask answers the question ‘was the crop planted here in 2000 and in 2001 and in 2002…’     This concept is applied to any series of masks over time. For example, in the US we make high and low confidence masks based off the USDA NASS Cropland Data Layers (CDL). 

For any mask:
* The **low confidence** version is created by an OR of the years, i.e. choosing pixels that have been the crop in question _for at least one year_ in the history of the cropland data layers

* The **high confidence mask** version is created by an AND of the years, i.e. selecting pixels that have always been the crop in question over the entire history of the CDL data, so long as that state has been in the data layers. 

In addition, we perform additional cleaning and refining: 

* the **clumped** version  is obtained by removing clusters with a total number of less than eight pixels.

# US Corn

Yearly corn masks (binary) of US corn belt, which includes ten states: Illinois, Indiana, Iowa, Kansas, Minnesota, Missouri, Nebraska, Ohio, South Dakota, and Wisconsin, from 1999 to 2015 were extracted from NASS CDL. Noticing that not all states were covered in the yearly masks prior to 2008 due to growing coverage of NASS CDL from 1999 to 2008.   A low confidence mask and a high confidence mask were made from those yearly crop masks. Each of them were further clumped to remove erroneous pixels, which gave us two more static corn masks. 

Example masks:
* computations_input/landcover/2017Q3updates_batch1/us_corn/new_low_conf_corn_us/LCCorn99_15_Tile_f3.tif.tif
* computations_input/landcover/2017Q3updates_batch1/us_corn/new_high_conf_corn_us/High_conf_mask_Tiled/MOS_High_conf_mask.tif_f3.TIF
* computations_input/landcover/2017Q3updates_batch1/us_corn/new_low_conf_clumped_corn_us/MOS_Low_conf_corn_Mask.f3_clump.tif
* computations_input/landcover/2017Q3updates_batch1/us_corn/new_high_conf_clumped_corn_us/MOS_High_conf_mask.f3_clump.tif

# US Soy