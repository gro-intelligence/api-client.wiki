Gro's proprietary high resolution crop masks are currently used in the [Gro yield models](https://gro-intelligence.com/products/gro-analytics). These have proven very successful i.e. more accurate for yield modeling than the best available alternatives.   Gro does not plan on developing a yield model for every crop or region in the world, so this will always be limited to the  regions and crops where we can help push the envelope. These crop masks are not yet directly available to  users  in the Gro web app and the API,  but  will be very soon!  

# Introduction and Methodology

## Crop masks for past seasons

In order to remove irrelevant pixels from maps that are not representative of the crop in study, we create/derive crop specific masks for each _past_ crop season. This is necessary for each year, due to crop rotations and other changes in the where crops are planed. Moreover, even with the per-season masks, there is an additional challenge  for in-season crop yield forecasting, because the current season crop masks is usually not available or not classifiable until the beginning of the following year. 

Current season crop masks is usually not available or not classifiable until the beginning of the following year. 

## In-season crop mask 

In order to meet our needs for in-season crop masks, we produced alternative static masks. The basic principle behind the static masks is that we combine the individual crop season masks that are available with different confidence levels. The high confidence mask is an example of an ‘and’ mask and the low confidence mask is an example of an ‘or’ mask. For example, in the US we make high and low confidence masks based off the USDA NASS Cropland Data Layers (CDL). The low confidence mask is created by choosing pixels that have been the crop in question for at least one year in the history of the cropland data layers, whereas the high confidence mask is created by selecting pixels that have always been the crop in question over the entire history of the CDL data, so long as that state has been in the data layers. Therefore, the low confidence mask answers the question ‘was the crop planted here in 2000 or in 2001 or in 2002...’ whereas the high confidence mask answers the question ‘was the crop planted here in 2000 and in 2001 and in 2002…’ hence the difference between ‘and’ and ‘or’ masks. Necessary cleaning and refining processing were performed on these masks respectively: clumped version of static masks were obtained by removing clusters with a total number of less than eight pixels.
