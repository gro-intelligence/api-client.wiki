Gro defines a "data series" as a series of [data points](https://github.com/gro-intelligence/api-client/wiki/Data-Point-Definition) over time.  

Each data series is defined by  a unique selection of:
* item 
* metric
* region
* partner_region (optional)
* frequency
* source

For example, if you select item=Wheat, metric=Production mass, region=India, frequency=Annual, source=FAO, that would be one data series. Partner region is optional and used only in series that represent a flow between two places, e.g. if the metric is exports,  the region would be the exporter and the partner region would be the importer. 

To get all the available data series for a given selection of entities, [use the `get_data_series` function as described in the FAQ](https://github.com/gro-intelligence/api-client/wiki/FAQ#q-how-do-i-get-data-series).
