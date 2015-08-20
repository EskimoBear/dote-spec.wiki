Dote implements the programmable declarative language model as an extension to JSON.

| dote | example | programmable declarative language model |
|------|---------|-----------------------------------------|
|program |`{"key": "value"}`| statement sequence|
|let|`"&let":["red","blue"]`| variable creation |
|attribute|`"blue": "$red"`| variable-variable binding |
|attribute|`"red": "#ff0000"`| value creation (with simultaneous variable creation)|
|single |`{"proc":["arg"]}`| procedure application with substitution |
|call |`"proc": ["arg"]`| procedure application |
|NA|| empty statement|
|NA|| conditional |
|NA|| pattern matching |

Procedure application can occur with or without substitution of the resulting procedure result. This is due to the non-recursive definition of a JSON object i.e. a JSON object is a JSON value but a JSON object consists of pairs NOT values.