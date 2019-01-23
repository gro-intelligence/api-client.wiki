## Exploring What's Available

### Q: Is it possible to get how region_ids are related to each other? Like Missouri is a subsidiary of the US, Buenos Aires belongs to Argentina, etc.?

Yes. Our ontology is defined in terms of a graph, with metrics/items/regions containing others as appropriate. In each case, you can see the `'contains'` property in the output of `lib.lookup(type, id)`. For example

```python
lib.lookup('regions', UNITED_STATES_ID)['contains'] # [ARKANSAS_ID, NEW_YORK_ID, VIRGINIA_ID, CALIFORNIA_ID, ...]
```

Once you have those IDs, you can use the `lib.lookup()` function to find more info, like their names:

```python
provinces_in_US = []
for sub_region_id in client.lookup('regions', UNITED_STATES_ID)['contains']:
  sub_region = client.lookup('regions', sub_region_id)
  if(sub_region['level'] === 4): # level 4 is "province" (in the US, states)
    sub_region_id.append(client.lookup('regions', sub_region_id)['name'])
print(provinces_in_US) # ['Wisconsin', 'Georgia', 'Arizona', 'West Virginia', ...]
```

Note that the above example you can't assume that all the direct children of a region are of the same geographic level (e.g. a city may belong to a district, or it may belong to a province directly), but you can check the 'level' property to make sure you're looking at sub-regions of the level you intend.

There is also a helper function, `lib.lookup_belongs(type, id)`, to get a list of all entities which contain the given entity. For example:

```python
lib.lookup_belongs('regions', UNITED_STATES_ID)
# [{id: NORTH_AMERICA_ID, name: 'North America', contains: [UNITED_STATES_ID, CANADA_ID, MEXICO_ID, ...], level: 2}, ...]
```

### Q: Why is it that when I use lib.search() to find metrics/items/regions I'm interested in, sometimes lib.get_data_series() doesn't have any data for those metrics/items/regions?

`lib.search()` provides a way to search across everything we have identified and defined in our ontology. Sometimes, data doesn't exist for a particular result for a number of reasons, most commonly because we may have defined new entries in preparation for an incoming source which is undergoing testing. `lib.get_data_series()` will tell you what data is actually available. You can intersect the results from those two functions to find things programmatically, or you can use the web application to explore what data is available, intersected already.

## Data Retrieval

### Q: How do I see previous values for a time-series point to see how the value changed over time?

You can add `'show_revisions': True` to your `lib.get_data_points()` input object. Now, if the source provides revisions, you may see multiple different points for the same start_date and end_date which have different reporting_dates. Without the `show_revisions: True` flag, only the point with the latest `reporting_date` is returned.

### Q: I specified an end_date when calling get_data_points(), but I am getting points with other end_dates:

start_date and end_date behave as ranges. Specifying end_date is interpreted as "all points with an end date prior to this date" and start_date is "all points with a start_date later than this date." Both can be specified to narrow down the range.

## Account

### Q: I tried using my Gro username and login but am getting a 401 Unauthorized error

A Gro account gives you access to the web application at app.gro-intelligence.com. API access is sold as an add-on product you need to be activated for. To learn more about getting an API account, contact our sales team using the link at https://gro-intelligence.com/products/gro-api

## Gro Models

### Q: Do your predictive models only run during the crop season?

We provide predictions year around (always for the current market year, so for US it is also always the current calendar year). Take the US for an example: before planting ends (Jan to May) we predict at country level with long term trend. Between planting and harvesting (May to Oct) we predict at district level with daily updates. After harvesting until the end of the year, we only adjust the previous predictions if there is any adjustment from the sources that we used for the in-season predictions.