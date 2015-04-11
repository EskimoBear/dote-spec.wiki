eson implements the programmable declarative language model as an extension to JSON.

| eson | example | programmable declarative language model |
|------|---------|-----------------------------------------|
|declaration| `"key": "value"` |statement|
|program |`{"key": "value"}`| statement sequence|
|NA|| empty statement|
|let|`"&let":["red","blue"]`| variable creation |
|attribute|`"$blue": "$red"`| variable-variable binding |
|attribute|`"red": "#ff0000"`| value creation (with simultaneous variable creation)|
|NA|| conditional |
|NA|| pattern matching |
|single |`{"proc":["arg"]}`| procedure application and then substitution |
|call |`"proc": ["arg"]`| procedure application |

Procedure application can occur with or without substitution of the resulting procedure result. This is due to the non-recursive definition of a JSON object i.e. a JSON object is a JSON value but a JSON object consists of pairs NOT values.