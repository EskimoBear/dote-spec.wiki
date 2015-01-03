A single can be thought of as the poor man's s-expression. 

| s-expr lisp | s-expr ebnf| single |
|-------------|------------|--------|
| `(plus)`    | ` plus | nil`| `{"&plus" : null}` |
| `(plus 1)`  | `plus | 1 | nil` | `{"&plus" : [1]}` |
| `(plus 1 2)`| `plus | 1 | 2 | nil` |`{"&plus" : [1, 2]}` |
| `(plus 1 (minus 3 1))`| `plus| 1 | (minus | 3 | 1) | nil` | `{"&plus" : [1, {"&minus": [3, 1] } ]}` |

The similarities are borne out from the fact that both lists and JSON objects are pair based structures. They differ because while lists are recursive data structures, JSON obects are not. JSON objects are an implementation of the record data type, thus all record based notations have similar limitations. However, lists can be built using records meaning that it is not impossible for a record notation to represent s-expressions. 