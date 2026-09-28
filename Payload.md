JSON Schema для валидации выражения

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$defs": {
    "sexp": {
      "anyOf": [
        {
          "type": "object",
          "properties": {
            "a": { "enum": [ "=", "+", "-", "*", "/", "if" ] },
            "b": {
              "type": "array",
              "items": { "$ref": "#/$defs/sexp" },
              "minItems": 1
            }
          },
          "additionalProperties": false,
          "required": ["a"]
        },
        { "type": "number" },
        { "type": "string" },
        { "type": "boolean" }
      ]
    }
  },
  "$ref": "#/$defs/sexp"
}
```

Пример выражения в формате JSON:

```json
{
  "a": ">",
  "b": [
    {
      "a": "+",
      "b": [1, 2]
    },
    3
  ]
}
```

Пример этого же выражения польской нотацией:

```lisp
(if (> (+ 1 2) 3) 4 5)
```

Или привычной инфиксной, на Java:

```java
if (1 + 2 > 3) {
  return 4;
} else {
  return 5;
}
```