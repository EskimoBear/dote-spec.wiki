JSON can be defined in terms of the descriptive declarative kernel language model taken from [Van Roy and Haridi](http://www.info.ucl.ac.be/~pvr/book.html). Descriptive declarative refers to the category of languages where the user can only define records. Other examples of this include other data notations such as edn and YAML; markup languages such as HTML and XML; and serialization formats such as avro json schema, avro IDL, Thrift IDL and the protocol buffer language.

| JSON | example |descriptive declarative language model |
|------|---------|----------------------------------|
|pair  | `"key": "value"`  |     statement            |
|pair  | `"variable": "value"` | simultaneous variable and value creation| 
|object| `{"key": "value"}`| statement sequence|
|  NA  | | separate variable creation |
|  NA  | | variable-variable binding  |
|  NA  | | empty statement   |

While the model is not complete, eson reuses the semantics of this model in it's internal implementation. eson does not define separate syntax for statements, statement sequences and simultaneous variable and value creation. As a result, eson documents are interpreted as valid JSON by JSON parsers.