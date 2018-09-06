# **Flowbokop**
**Roboflow** is a computational graph engine for operating on lists of curies.

## Input and Output Data Types
The input and output object of **Flowbokop** is a list of curies. These can be specified in several ways.

## Curie Object
A _curie object_ has one required key `curie`. A _curie object_ can also contain additional information as provided by other services. Potentially useful information may include the type of biomedical entity and a human readable label to associate with the curie. The only required key is `curie`.
 
```
{
  "curie": "a:curie",
  "type": "biolink_model_type",
  "label": "a nice name for a human for this curie",
}
```


## List of Curies
A _curie list_ is a list of _curie objects_

```
[
  {
    "curie": "a:curie1",
  },
  {
    "curie": "a:curie2",
  },
]
```

## Curie Dictionary
For some purposes it is convenient to pass multiple curie lists in one package. A _curie dictionary_ is an object that provides named _curie lists_.

```
{
  "diseases": [
     {
       "curie": "disease:001",
     },
     {
       "curie": "disease:002",
     },
  ],
  "genes":  [
     {
       "curie": "gene:001",
     },
     {
       "curie": "gene:002",
     },
  ],
}
```

## Nomenclature
In the remainder of this document we will use `[curieList]` to refer to any object of one of the defined types above.

## **Flowbokop** Services  
A **Flowbokop** _Service_ is one that is capable of receiving and responding with the curie list types described above. Therefore it is any URL that can accept a post request with the post data:

```
{
  "input": [curieList],
  "options": {...}
}
```

and return:

```
[curieList]
```

* `input` is a `[curieList]` and therefore can be one of
  * a single curie object
  * a list of curie objects
  * a curie dictionary - the keys provide the service a way to reference each list
* `options` is a flexible object specific to the service. This allow for services to expose parameters that alter behavior of the service without needing to create additional endpoints. `options` can be omitted.
* the response is a `[curieList]` and therefore can be any one of the same possibilities as `input`

## **Flowbokop**
**Flowbokop** is an implementation of a **Flowbokop** _Service_ where the options define a sequence of other **Flowbokop** services to process a `[curieList]`. Therefore the input is a `[curieList]` and a defined sequence of operations.

### **Flowbokop** Operations
A **Flowbokop** _Operation_ is a specification for a service to be called in the sequence of operations. Operations are defined as:

```
{
   "input": "var1",
   "output": "var2",
   "service": "http://robokop.renci.org/simple/expand",
   "options": {...}
}
```

* `input` can be one of the following
  * _string_ - A variable name. Variables are used to reference inputs and outputs of other operations. Therefore this string can refer to one of the input fields of the **Flowbokop** _Workflow_ (see below) or one of the output fields of another **Flowbokop**  _operation_ within a **Flowbokop** _Workflow_ (see below)
  * _list of strings_ as above to define multiple inputs
* `output` - a variable name to assign to the output. This output name can be used as the input to another **Flowbokop**  _operation_ in a **Flowbokop** _Workflow_ (see below), or to define the output of the **Flowbokop** _Workflow_ (see below)
* `service` is a url of the service to be called. A post request will be made.
* `options` (optional) additional options for the service

### Flowbokop Workflow
A _Workflow_ is a set of interconnected operations with consistent variable names to define the processing flow.

```
{
  "output": "combinedGenes",
  "operations": [
    {
      "input": "diseases",
      "output": "genes1",
      "service": "http://robokop.renci.org/simple/expand/disease/gene",
    },
    {
      "input": "genes1",
      "output": "goTerms1",
      "service": "http://robokop.renci.org/simple/expand/gene/biological_process",
    },
    {
      "input": "goTerms1",
      "output": "genes1Enriched",
      "service": "http://robokop.renci.org/simple/enrich/biological_process/gene",
    },
    {
      "input": "diseases",
      "output": "diseases2",
      "service": "http://robokop.renci.org/simple/similarBy/disease/phenotype",
    },
    {
      "input": "diseases2",
      "output": "genes2",
      "service": "http://robokop.renci.org/simple/expand/disease/gene",
    },
    {
      "input": ["genes1", "genes2"],
      "output": "combinedGenes",
      "service": "http://robokop.renci.org/simple/union",
    },
  ]
}
```

#### Notes:
* `input`
  * If a single curie or a list of curies is used as the input, the variable name `"input"` is automatically assigned and can be used within the workflow.
* `output`
  * Must be specified
  * It can be a string that matches any variable within the operations graph
  * It can be a list of strings each matching a variable within the operations graph
  * It can be the reserved string 'all' that specifies to return all variables in a _curie dictionary_.
* The directed graph defined by the operations must be acyclic


### Calling Flowbokop
As mentioned above **Flowbokop** is an implementation of a **Flowbokop** service where `options` defines a _Workflow_.

```
{
  "input": {
      "diseases": [curieList],
  },
  "options": [workFlow]
}
```


#### Notes:
* If a single curie or a list of curies is used as the input, the variable name "input" is automatically assigned and can be used in the workflow.
* Because **Flowbokop** is itself a **Flowbokop** _service_, they are composable.

## Potential Future Enhancements
* Dependencies - some services may need metadata other than just `curie`
* Paths and history - higher-level reasoning may want to know more information about how an answer got to a certain point in the graph. This information is currently discarded.


## Concerns
* This specification is simple but should we use something more standard - [CWL](https://github.com/common-workflow-language/common-workflow-language)