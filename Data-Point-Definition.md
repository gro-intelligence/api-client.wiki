Gro defines a "data point" as a discrete result produced by our API.  

The specific content of a data poin is defined in the [Data Point Field Definitions](https://github.com/gro-intelligence/api-client/wiki/Data-Point-Field-Definitions).

For example, if you requested NDVI for Bureau county Illinois for a particular 8-day time period,  the Gro API would yield a single response that would count as a single data point.  Even though the value is computed which from tens of thousands of underlying pixels, the API response counts as a single point because we are returning the value at the county level. 

Another example is if you get weekly precipitation data for a given region in a given week, the value counts as a single point. On the other hand, if you get *daily* precipitation for a given region for a period of a week, it will count as 7 data points.