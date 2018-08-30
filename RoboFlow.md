# **RoboFlow**
**Roboflow** is a computational graph engine for operating on lists of curies.

## Curie List
The input and output object of **RoboFlow** is known as a _curie list_. 

```
[{
  curie: '',
}]
```

A curie list can also contain additional information as provided by other services. Potentially useful information may include the type of biomedical entity and a human readable label to associate with the curie. The only required field is `curie`.
 
```
[{
  curie: '',
  type: '',
  label: '',
}]
```

## **RoboFlow** Services  
A **RoboFlow** service is any URL that can accept a post request with the post data:

```
{
  input: [curieList],
  options: {...}
}
```

and return:

```
[curieList]
```

The `options` field allows for services to expose parameters that alter behavior of the service without needing to create additional. `options` can be omitted if necessary.

## **RoboFlow**
The **RoboFlow** service takes in an input _curie list_ and a defined sequence of operations. 

### **RoboFlow** Operations
A **RoboFlow** _Operation_ is a specification of a service to be called to transform curie lists. Operations are defined as follow

```
{
   input: input
   output: out
   service: http://robokop.renci.org.
}
```

`input` is a string that defines the name of the input curie list. By default an input value of input.

### RoboFlow Workflow



```
{
  input: [curies]
  sequence: [
    {
      input: input
      output: out1
      service: http://robokop.renci.org.
      
    },

  ]
}
```

## Potential Future Development
### 