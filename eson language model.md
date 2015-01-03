eson implements the programmable declarative language model as an extension to the descriptive declarative language model of JSON.

| eson | example | programmable declarative language model |
|------|---------|-----------------------------------------|
|declaration| `"name": "value"` |statement|
|program |`{"name": "value"}`| statement sequence|
|NA|| empty statement|
|let|`"&let":["red","blue"]`| variable creation |
|attribute|`"$blue": "$red"`| variable-variable binding |
|attribute|`"red": "#ff0000"`| value creation |
|NA|| conditional |
|NA|| pattern matching |
|single |`{"procedure": ["param"]}`| procedure application and then substitution |
|weak-single |`"procedure": ["param"]`| procedure application |

Procedure application can occur with or without substitution of the resulting procedure result. This is due to the non-recursive definition of a JSON object i.e. a JSON object is a JSON value but a JSON object consists of pairs NOT values.