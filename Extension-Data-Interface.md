Each time an extension is rendered, the extension's render callback is passed the end user's current data set via the `renderConfig.data` argument.  The data set's overall structure is defined by the set of [buckets](https://github.com/ibi/wf-extensions-chart/wiki/Extension-Configuration-with-properties.json#databuckets) listed in the extension's [`properties.json`](https://github.com/ibi/wf-extensions-chart/wiki/Extension-Configuration-with-properties.json), while the data's specific content is defined by the data fields the end user has added to each data bucket.

Some example data:

Car | Country | Seats
----|---------|------:
BMW | Germany | 5
Audi | Germany | 4
Peugeot | France | 5
Alfa Romeo | Italy | 4
Maserati | Italy | 2
Toyota | Japan | 4

Each example will show the JSON used in the `dataBuckets` block of `properties.json`, the end user's choices from the above data set in the WF bucket UI, and the resulting data set passed into the extension's render callback.

The data set is passed into an extension via the `data` property of the render callback's first argument, typically named `renderConfig`.  Additional information about the current set of fields in each bucket is in `renderConfig.dataBuckets`.

A data set is represented in JavaScript as arrays of (potentially deeply nested arrays of) objects.  If an extension defines only custom buckets, the data set will be a flat array of objects.  If an extension uses some built-in buckets, the data set may contain deeply nested arrays of arrays.  `renderConfig.dataBuckets.depth` will be set to the number of array dimensions in the current data set.

#### Custom Buckets

Each innermost object within the arrays of data is called a 'datum'. Each datum object will have one property for each data bucket that contains a field.  Each property will be the `id` of a custom bucket, as defined in the `dataBuckets.buckets` section of `properties.json`.  The type of values of these properties depend on the bucket type: `dimension` buckets have string values while `measure` buckets have numeric values. eg: 

```
properties.json:
    dataBuckets: 
        buckets: [
            {id: "label", type: "dimension"}
        ]

WF bucket UI:
    "Car" -> "label" bucket

Extension's render callback:
    renderConfig.data = [
        {label: "BMW"},
        {label: "Audi"},
        {label: "Peugeot"}, 
        {label: "Alfa Romeo},
        {label: "Maserati"},
        {label: "Toyota"}
    ]
    renderConfig.dataBuckets = {
        depth: 1, buckets: {label: {title: "Car"}}
    }
```

If a bucket contains more than one field, the associated property in each datum will be an array of string or number values.  eg:

```
properties.json:
    dataBuckets: 
        buckets: [
            {id: "label", type: "dimension"},
            {id: "value", type: "measure"}
        ]

WF bucket UI:
    "Car" -> "label" bucket
    "Country" -> "label" bucket
    "Seats" -> "value" bucket

Extension's render callback:
    renderConfig.data = [
        {labels: ["Alfa Romeo", "Italy"], value: 4},
        {labels: ["Audi", "Germany"], value: 4},
        {labels: ["BMW", "Germany"], value: 5},
        {labels: ["Maserati", "Italy"], value: 2},
        {labels: ["Peugeot", "France"], value: 5},
        {labels: ["Toyota", "Japan"], value: 4}
    ]
    renderConfig.dataBuckets = {
        depth: 1,
        buckets: {
            label: {title: ["Car", "Country"]},
            value: {title: "Seats"}
        }
    }
```

#### Built-in Buckets

An extension can also use buckets that are built-in and predefined by WebFocus.  The `series-break` built-in data bucket will break the data set up into one array for each entry in the chosen series break field.  From the previous example, if we move the 'Country' field into the `series-break` bucket:

```
properties.json:
    dataBuckets:
        series_break: true,
        buckets: [
            {id: "label", type: "dimension"},
            {id: "value", type: "measure"}
        ]

WF bucket UI:
    "Country" -> "series_break" bucket
    "Car" -> "label" bucket
    "Seats" -> "value" bucket

Extension's render callback:
    renderConfig.data = [
        [{labels: "PEUGEOT", value: 5}],
        [{labels: "ALFA ROMEO", value: 4}, {labels: "MASERATI", value: 2],
        [{labels: "TOYOTA", value: 4}],
        [{labels: "AUDI" ,value: 4}, {labels: "BMW", value: 5}]
    ]
    renderConfig.dataBuckets = {
        depth: 2,
        buckets: {
            label: {title: "Car"},
            value: {title: "Seats"}
        }
    }
```

Note how the name of each 'Country' is no longer in the data set. That's because `series-break` uses the chart engine's 'series-dependent' properties, and the Country names are now listed in those series-dependent properties.  Each entry in the series-break field will generate a corresponding series property object in the chart engine, retrievable with `renderConfig.moonbeamInstance.getSeries(x)', where `x` is an integer for the series to be retrieved.  `getSeries` returns an object with properties like `color` and `label`, which are unique to the chosen series.

If an extension uses the `matrix` built-in bucket, the data set will be nested first by the matrix `column` sub-bucket, and then nested again by the matrix `row` sub-bucket.