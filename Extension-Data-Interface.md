Each time an extension is rendered, the extension's render callback is passed the end user's current data set via the `renderConfig.data` argument.  The data set's overall structure is defined by the set of [buckets](https://github.com/ibi/wf-extensions-chart/wiki/Extension-Configuration-with-properties.json#databuckets) listed in the extension's [`properties.json`](https://github.com/ibi/wf-extensions-chart/wiki/Extension-Configuration-with-properties.json), while the data's specific content is defined by the data fields the end user has added to each data bucket.

Example data to use going forward:

Car | Country | Seats
----|---------|------:
BMW | Germany | 5
Audi | England | 4
Peugeot | France | 5
Alfa Romeo | Italy | 4
Maserati | Italy | 2
Toyota | Japan | 4

Each example will show the JSON used in the `dataBuckets` block of `properties.json`, the end user's choices from the above data set in the WF bucket UI, and the resulting data set passed into the extension's render callback.

A data set is represented in JavaScript as arrays of (potentially deeply nested arrays of) objects.  If an extension defines only `custom` buckets, the data set will be a flat array of objects.  If an extension uses some `built-in` buckets, the data set may contain deeply nested arrays of arrays.  eg:

```
properties.json:
    dataBuckets: 
        buckets: [
            {id: "label", type: "dimension"}
        ]

WF bucket UI:
    "Car" -> "label" bucket

Extension's render callback:
    data = [{label: "BMW"}, {label: "Audi"}, {label: "Peugeot"}, {label: "Alfa Romeo}, {label: "Maserati"}, {label: "Toyota"}]
```

Each innermost object within the arrays of data is called a 'datum'. Each datum object will have one property for each data bucket that contains a field.  Each property will be the `id` of a `custom` bucket, as defined in the `dataBuckets.buckets` section of `properties.json`.  The type of values of these properties depend on the bucket type: `dimension` buckets have string values while `measure` buckets have numeric values. If a bucket contains more than one field, the associated property in each datum will be an array of string or number values.



If an extension uses the `series-break` built-in data bucket, there will be one array of data for each entry in the chosen series-break field.  If an extension uses the `matrix` built-in bucket, the data set will be nested first by the matrix `column` sub-bucket, and then nested again by the matrix `row` sub-bucket.