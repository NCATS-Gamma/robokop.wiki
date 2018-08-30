# **RoboFlow**
**Roboflow** is a computational graph engine for operating on lists of curies.

## Input and Output Data Types
The input and output object of **RoboFlow** is fundamentally lists of curies. These can be specified in several ways.

## Curie Object
A _curie object_ has one required key `curie`.

```
{
  "curie": "a:curie",
}
```

A _curie object_ can also contain additional information as provided by other services. Potentially useful information may include the type of biomedical entity and a human readable label to associate with the curie. The only required key is `curie`.
 
```
[{
  "curie": "a:curie",
  "type": "biolink_model_type",
  "label": "a nice name for a human for this curie",
}]
```


## Curie List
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

## Curie Dict

## **RoboFlow** Services  
A **RoboFlow** service is any URL that can accept a post request with the post data:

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

* `input` can be
  * a single curie object
  * a list of curie objects
  * an object where each field is a curie object or list of curie objects. The property names provide the service a way to reference each list
* `options` allows for services to expose parameters that alter behavior of the service without needing to create additional. `options` can be omitted if necessary.


## **RoboFlow**
The **RoboFlow** service takes in an input _curie list_ and a defined sequence of operations. 

### **RoboFlow** Operations
A **RoboFlow** _Operation_ is a specification of a service to be called to transform curie lists. Operations are defined as:

```
{
   "input": "in",
   "output": "out",
   "service": "http://robokop.renci.org/simple/expand",
   "options": {...}
}
```

* `input` can be one of the following
  * _string_ - a variable name. Variables can refer to one of the input fields of the **RoboFlow** _Workflow_ (see below) or one of the output fields of another **RoboFlow** _Workflow Operation_ (see below)
  * _list of strings_ as above to define multiple inputs
* `output` - a variable name to assign to the output. This output name can be used as the input to another operation in a **RoboFlow** _Workflow_ (see below), or to define the output of the Workflow (see below)
* `service` is a url of the service to be called
* `options` (optional) is a JSON object of additional options to be delivered to the service

### RoboFlow Workflow
A _Workflow_ is a specification of a set of interconnected operations. To be compatible with 

```
{
  "input": {
    "diseases": [curies]
  },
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
* if a single curie or a curie list the variable name "input" is automatically assigned
* A valid output variable name must be provided
* The directed graph defined by the operations must be acyclic

## Potential Future Enhancements
* Dependencies - some services may need on other meta data other than just `curie`
* Previous history - Higher level reasoning may want to know more information about how an answer got there.


## Concerns
* This specification is simple but should we use something more standard - [CWL](https://github.com/common-workflow-language/common-workflow-language)