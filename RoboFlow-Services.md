# Robokop RoboFlow Services


## Expand

`expand/typeIn/typeOut?predicate="predicate"`

Find genes associated with a given disease
* Call - `expand/disease/gene?predicate="associated_with"`
* Input - `[diseases]`
* Output - `[genes]`


## Enrichment 

`enrichment/typeIn/typeOut?predicate="predicate"`

Find genes enriched for these diseases
* Call - `enrichment/disease/gene`
* Input - `[diseases]`
* Output - `[genes]`

#### ? - Isn't Enrichment the same as expansion? If we don't threshold why not rank?


## Similarity By 

`similarBy/typeIn/typeThrough/typeOut/?predicateIn="predicate1"?predicateOut="predicate2"`

Get similar genes associated with phenotypes of given diseases
* Call - `similarBy/disease/phenotype/gene`
* Input - `[diseases]`
* Output - `[genes]`


## More Like 

`moreLike/typeIn/typeThrough/`

Get more genes associated with the same diseases as input genes
* Call - `similarBy/gene/disease`
* Input - `[genes]`
* Output - `[genes]`

#### ? - Isn't more like just similarity where typeIn and typeOut are the same, and the inputs are guaranteed in the output?


## Dominant Cluster

`cluster/typeIn`

Find the dominant cluster of genes
* Call - `cluster/gene`
* Input - `[genes]`
* Output - `[genes]`
* Options - `{...}` - Would be critical for defining how


## Representatives - Find Cluster Centers

`representatives/typeIn`

Find the dominant cluster of genes
* Call - `representative/gene`
* Input - `[genes]`
* Output - `[genes]`
* Options - `{...}` - Would be critical for defining how


## Union

`union/`

Union two lists
* Call - `union/`
* Input - `[genes1]`, `[genes2]`
* Output - `[genes1and2]`


## Intersection

`intersect/`

Intersect two lists
* Call - `intersect/`
* Input - `[genes1]`, `[genes2]`
* Output - `[genesOnlyIn1and2]`

## Meta Services

Add additional meta data to the curie list.
