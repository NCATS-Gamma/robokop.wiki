# **RoboFlow**
**Roboflow** is a computational graph engine for operating on lists of curies.

## Curie List
The input and output object of **RoboFlow** is known as a _curie list_. 

```
[{
  "curie": "a:curie",
}]
```

A curie list can also contain additional information as provided by other services. Potentially useful information may include the type of biomedical entity and a human readable label to associate with the curie. The only required field is `curie`.
 
```
[{
  "curie": "a:curie",
  "type": "biolink_model_type",
  "label": "a nice name for a human for this curie",
}]
```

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
  * an object where each field is a curie object or list of curie objects. The property names provide references to the specific lists.
* `options` allows for services to expose parameters that alter behavior of the service without needing to create additional. `options` can be omitted if necessary.


## **RoboFlow**
The **RoboFlow** service takes in an input _curie list_ and a defined sequence of operations. 

### **RoboFlow** Operations
A **RoboFlow** _Operation_ is a specification of a service to be called to transform curie lists. Operations are defined as follow

```
{
   "input": "in",
   "output": "out",
   "service": "http://robokop.renci.org/simple/expand",
   "options": {...}
}
```

* `input` can be one of the following
  * _string_ that defines the name of the input curie list. An `input` value of can refer to one of the input fields of the **RoboFlow** _Workflow_ (see below) or one of the output fields of a **RoboFlow** _Workflow_
  * _list of strings_ as above to define multiple inputs
* `output` is a string that defines a name for the output curie list. This output name can be used as the input to another operation in a **RoboFlow** _Workflow_ (see below)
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
  "options": [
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
      "input": "diseases2"
      "output": "genes2"
      "service": "http://robokop.renci.org/simple/expand/disease/gene",
    },
    {
      "input": ["genes1", "genes2"] 
      "output": "combinedGenes"
      "service": "http://robokop.renci.org/simple/union",
    },
  ]
}
```

## Potential Future Development
### 