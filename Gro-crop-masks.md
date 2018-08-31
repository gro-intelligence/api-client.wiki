# Introduction

Gro's proprietary high resolution crop masks are currently used in the [Gro yield models](https://gro-intelligence.com/products/gro-analytics). These have proven very successful i.e. more accurate for yield modeling than the best available alternatives.   Gro does not plan on developing a yield model for every crop or region in the world, so this will always be limited to the  regions and crops where we can help push the envelope. These crop masks are not yet directly available to  users  in the Gro web app and the API,  but  will be very soon!  

# Methodology

## Crop masks for past seasons

In order to remove irrelevant data pixels (i.e. pixels that are not representative of the crop in study), we create/derive crop specific masks for each _past_ crop season. This is necessary for each year, due to crop rotations and other changes in the where crops are planed. Moreover, even with the per-season masks, there is an additional challenge  for in-season crop yield forecasting, because the current season crop masks is usually not available or not classifiable until the beginning of the following year. 

## In-season crop mask 

For current season forecasting, since we're starting well before the growing period, there is no universal approach that provides the best mask.  We estimate it using  the series of masks for prior seasons to create a few different masks for the current season. Together, these current season masks  can be thought of as providing upper and lower bounds on the underlying truth of where the crops will be planted, which together, provide the information needed for yield forecasting purposes.

For any mask, the following *current season* masks are created:
* a **low confidence** version is created by an OR of the years, i.e. choosing pixels that have been the crop in question _for at least one year_ in the history of the cropland data layers. In other words, the low confidence mask answers the question ‘was the crop planted here in 2000 or in 2001 or in 2002...’.   This can be  thought of as an upper bound of the true area. Or equivalently, for each pixel,  a prediction with high recall and low precision.

* a **high confidence mask** version is created by an AND of the years, i.e. selecting pixels that have always been the crop in question over the entire history of the prior season masks, so long as that region has been in the data layers. In other words, it answers the question ‘was the crop planted here in 2000 and in 2001 and in 2002 …’  This it can be seen as a *lower* bound of the true area. Or equivalently, for each pixel, a prediction with low recall and high precision.

Additional refinements: 

* a **clumped** version  is obtained by removing clusters with a total number of less than eight pixels.

# US Corn

Yearly corn masks (binary) were extracted from USDA NASS Cropland Data Layers (CDL) for the US corn belt, which includes ten states: Illinois, Indiana, Iowa, Kansas, Minnesota, Missouri, Nebraska, Ohio, South Dakota, and Wisconsin, from 1999 to 2015 . Note that not all states were covered in the yearly masks prior to 2008 due to growing coverage of NASS CDL from 1999 to 2008.   

In-season masks:

A low confidence mask and a high confidence mask were made from those yearly crop masks. Each of them were further clumped to remove erroneous pixels, which gave us two more static corn masks.

* [low confidence](https://s3.amazonaws.com/groprod/gro_crop_masks/us_corn/LCCorn99_15_Tile_f3.tif.tif)
* [high confidence](https://s3.amazonaws.com/groprod/gro_crop_masks/us_corn/MOS_High_conf_mask.tif_f3.TIF)
* [low confidence clumped](https://s3.amazonaws.com/groprod/gro_crop_masks/us_corn/MOS_Low_conf_corn_Mask.f3_clump.tif)
* [high confidence clumped](https://s3.amazonaws.com/groprod/gro_crop_masks/us_corn/MOS_High_conf_mask.f3_clump.tif)

# US Soy

Yearly soy masks were extracted from the NASS CDL the same way as corn, except that the entire contiguous US was included. 
In this case we end up using only one mask:

In-season masks:

*   [low confidence mask](https://s3.amazonaws.com/groprod/gro_crop_masks/us_soy/LC08_17_tile_GMOD09Q1_A2003225_08d_latlon_x09y04_5v3_NDVI.tif
) was made from yearly masks for 2008 to 2017.

We start in 2008, because including years prior to 2008 reduces the accuracy for yield modeling purposes. 
A high confidence mask is not used, as it was found to not help the yield modeling accuracy.   Both of these observations seem to reflect the fact that, in the US, the areas where soybeans are planted have been changing relatively more than the corn areas, which  makes older crop masks less informative in this case.

# Argentina Soy 

## Current 
Argentina does not have an equivalent of the US CDL data, so annual soybean mask had to be created by Gro. These masks were created annually and ranged from 2007-2016 using the following methodology. The signals for  classification of soy in Argentina were from optical sensors from Landsat 5, 7, and 8 along with Sentinel-2. First, a set of false color images were created from the Shortwave infrared (SWIR ~1.62µm) band, Near infrared (NIR ~0.85µm) band, and visible Red (Red ~0.66µm) band. which were temporally classified using the crop calendars in Gro for the primary season of soybean production over the country. These were divided into two images, one taking the median pixel value over the time period that planting occurred and the other taking the median pixel value over the time period of when growth occurred. The false color image was created. This was done because studies have shown that SWIR-NIR-Red false color composites accurately discriminate between vegetation, soil, and water due to the spectral properties of the channels. After this was completed, the false color images were transformed from a normal RGB (Red-Green-Blue) color space into a Hue-Saturation-Value (HSV) color space where the Hue band is subsequently isolated. By isolating the Hue pixel values, we solve the problems resulting from variations in brightness level (owed to the Value) and chromatic modulation (from the Saturation) from pixel to pixel. By doing this the hue pixel values identified as soil generally range on the low end of pixel values while vegetation accounts for the middle range with water taking up the high end range. By subtracting the vegetation hue layer from the soil hue layer and isolated the top portion of the of the pixels values (pixels greater than or equal to 0.14), what’s left is an image which highlights areas which were soil during the planting phase and vegetation during the growth phase. Those areas are inclined to only be crops during those specific times during the crop cycle (i.e. forests, grasslands, and pastures tend to not change in sync with the cropland) although it is not yet know what specific crops they are, only that their growth cycle matches that of the crop cycle given in the crop calendars. Once those unidentifiable crops have been found, a simple ratio was used to identify soy from other crops. For the case of soy, we use a simple ratio of: SWIR/Red, where SWIR represents the shortwave infrared band (~1.62µm) and Red represents the Red band in the visible spectrum (~0.66µm), was created during the growth period. High values of this simple ratio were shown to be very distinctive at identifying soy when validated against the NASS Cropland Data Layers in the US.

A low confidence mask and a high confidence mask were made from those yearly crop masks. Each of them were further clumped to remove erroneous pixels, which gave us two more static corn masks.

In-season masks:
* [low confidence mask](https://s3.amazonaws.com/groprod/gro_crop_masks/argentina_soy/ArgLC07_16ndvitile_4.tif)
* [high confidence mask](https://s3.amazonaws.com/groprod/gro_crop_masks/argentina_soy/ArgHC07_16ndvitile_4.tif)
* [low confidence clumped](https://s3.amazonaws.com/groprod/gro_crop_masks/argentina_soy/ArgLC07_16Clumpedndvitile_4.tif)
* [high confidence clumped](https://s3.amazonaws.com/groprod/gro_crop_masks/argentina_soy/ArgHC07_16Clumpedndvitile_4.tif)

# India Wheat

Since India also does not possess CDL type maps available to the public, a similar technique was used to create the Argentina soybean masks outlined above. They were also classified annually and span years 2007-2017. The methodology was refined slightly in three ways though. 
Instead of using a single crop calendar for the entire country, crop calendars specific to individual states were used to create the planting and growth phase images. Subsequently, the corresponding years were mosaicked together before the creation of the confidence masks.
The simple ratio of SWIR/Red was not used for the identification of wheat. Instead, when comparing images to CDL masks in the US the combination which most closes identified with wheat was the high end of Hue*NDVI*NDWI during the growth phase.
The final change that was made was the addition of eliminating pixels that were on a slope that was greater than 10°.
A low confidence mask and a high confidence mask were made from those yearly crop masks. Each of them were further clumped to remove erroneous pixels, which gave us two more static corn masks.

In-season masks:
* [low confidence] (https://s3.amazonaws.com/groprod/gro_crop_masks/india_wheat/IndiaWheat_07_17_LC_tile282.tif)
* [high confidence] (https://s3.amazonaws.com/groprod/gro_crop_masks/india_wheat/IndiaWheat_07_17_HC_tile283.tif)
* [low confidence clumped](https://s3.amazonaws.com/groprod/gro_crop_masks/india_wheat/IndiaWheat_07_17_LC_Clump_tile282.tif)
* [high confidence clumped](https://s3.amazonaws.com/groprod/gro_crop_masks/india_wheat/IndiaWheat_07_17_HC_Clump_tile282.tif)


