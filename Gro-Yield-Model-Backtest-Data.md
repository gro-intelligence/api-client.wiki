# Introduction

[Gro yield models](https://gro-intelligence.com/products/gro-analytics)
provide live forecasts for crops in different regions around the world.
To supplement our in-depth papers on the models, we provide backtesting data for model evaluation and comparisons.

# File formats

For each crop-region pair for which we have a yield model, we provide two csv files for each day in the crop season.

 1. national level backtest:
     - file name is of the following format: {DATE}\_backtesting\_national\_{CROP}\_{REGION}.csv
     - columns in the file are:
         - year: market year of the backtested prediction
         - pred: yield prediction at the country level of that year
         - unit\_id: unit\_id that the prediction is in. You can look up the unit by using `client.lookup('units', input_unit_id)` function.
 2. regional level backtest
     - granularity varies among models
     - file name is of the following format: {DATE}\_backtesting\_{CROP}\_{REGION}.csv
     - columns in the file are:
         - year: market year of the backtested prediction
         - region_id: Gro region id that this prediction is for. You can look up the region by using
         `client.lookup('regions', region_id)` function.
         - pred: yield prediction of that region in that year
         - unit_id: Gro unit id that the prediction is in. You can look up the unit by using `client.lookup('units', input_unit_id)` function

# Download the data by model

## Models

Below are the existing models. Each available link will lead you to backtest data (daily frequency) for a whole crop season.

- [US Corn](https://s3.amazonaws.com/groprod/yield_model_backtest/US_corn_backtest_2001_to_2017.zip)
- [US Soybeans](https://s3.amazonaws.com/groprod/yield_model_backtest/US_soybeans_backtest_2001_to_2017.zip)
- [Argentina Soybeans](https://s3.amazonaws.com/groprod/yield_model_backtest/Argentina_soybeans_backtest_2001_to_2017.zip)
- [Brazil Soybeans](https://s3.amazonaws.com/groprod/yield_model_backtest/Brazil_soybeans_backtest_2001_to_2018.zip)
- [India Wheat](https://s3.amazonaws.com/groprod/yield_model_backtest/India_wheat_backtest_2001_to_2017.zip)
- [Ukraine Wheat](https://groprod.s3.amazonaws.com/yield_model_backtest/Wheat_Ukraine_backtest_2001_to_2017.zip) (Beta)
- [Russia Wheat](https://groprod.s3.amazonaws.com/yield_model_backtest/Winter+wheat_Russia_backtest_2001_to_2018.zip) (Beta)
- [US Hard red winter wheat](https://s3.amazonaws.com/groprod/yield_model_backtest/US_hardRedWinterWheat_backtest_2001_to_2018.zip) (Beta)

NOTE: Our "Beta" models have run for less than one full season. At this stage, each model has been fully backtested at monthly frequency across a whole crop season. However, the beta models are still under active development, so the inputs and parameters to the models might change during the current season.
