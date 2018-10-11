When using the `get_data_points()` [function](https://github.com/gro-intelligence/api-client/blob/9c2c17642980b5415b8a8167a28276b77e34915c/api/client/__init__.py#L32), you are returned an array of points, each of which is a Python dictionary object that looks something like:

```python
{
  u'input_unit_scale': 1,
  u'region_id': 1038,
  u'end_date': u'2000-12-31T00:00:00.000Z',
  u'input_unit_id': 17,
  u'value': 0.2623,
  u'frequency_id': 9,
  u'available_date': u'2018-07-29T00:00:00.000Z',
  u'item_id': 5187,
  u'reporting_date': None,
  u'start_date': u'2000-01-01T00:00:00.000Z',
  u'metric_id': 5590032
}
```

Below are some explanations of what each of those fields represent:

* "start_date": beginning of the period this point represents
* "end_date": end of the period this point represents
* "available_date": date the point became available in Gro
* "reporting_date": date the source reported this value (only included when source provides reporting date)
* "value": the value, typically a number. In some cases, the value  may be non-numeric.  E.g. when the metric is Crop Calendar, a value of 'planting', represents the fact that the planting period is from 'start_date' to 'end_date'.
* "input_unit_id": this is a Gro unit id you can look up the name/abbreviation/etc. of using the `client.lookup('units', input_unit_id)` function. It's the "input" unit because that's the unit the source provided the data in - different from if you had selected a unit to convert it to. There's also a helper function you can see an example of in the quickstart for getting just the abbreviation from the unit id, `client.lookup_unit_abbreviation(point['input_unit_id'])` ([here](https://github.com/gro-intelligence/api-client/blob/9c2c17642980b5415b8a8167a28276b77e34915c/api/client/samples/quick_start.py#L30)), which is the common case you probably want
* "input_unit_scale": the value may be given as `{value: 100, input_unit: kg, input_unit_scale: 1000}` meaning the source reported "in 1000s of kilograms, the value is 100" AKA actually 100,000kg. It's important you not forget to multiply the scale with the value. You can see an example of that being done in gro_client.py's `print_random_data_series()` function ([here](https://github.com/gro-intelligence/api-client/blob/9c2c17642980b5415b8a8167a28276b77e34915c/api/client/gro_client.py#L44))
* "metric_id": unique id for the metric (i.e. "Export Value (currency)") you selected - get more details (name, definition, ...) using `client.lookup('metrics', metric_id)`
* "item_id": unique id for the item (i.e. "Corn") you selected - get more details (name, definition, ...) using `client.lookup('items', item_id)`
* "region_id": unique id for the region (i.e. "United States") you selected - get more details (name, administrative level, ...) using `client.lookup('regions', region_id)`
* "frequency_id": unique id for the frequency (i.e. "annual") you selected - get more details (name, abbreviation, period length, ...) using `client.lookup('frequencies', frequency_id)`