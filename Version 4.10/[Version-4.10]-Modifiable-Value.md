The Range object is used to set a value of a property.  
Inherits Modifiable Object, so can be modified with modifiers.

## Modifiable Value (Inherits from [[Modifiable|[Version-4.10]-Modifiable]])
* **`value`**: the value

## Notes
This:
```json
"modifiable_value": 10
```
equals to:
```json
"modifiable_value": {
    "value": 10
}
```

Simple round example. This will round the value to _8_:
```json
"modifiable_value": {
    "value": 8.25,
    "round": 0
}
```

## Example
Check other properties pages for examples.