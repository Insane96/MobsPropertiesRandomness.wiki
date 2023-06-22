The Range object is used to set a min and max value of a property.  
Inherits Modifiable Object, so can be modified with modifiers.

## Range (Inherits from [[Modifiable|[Version-4.4]-Modifiable]])
* **`min`**: minimum value. `value` is an alias 
* **`max`**: maximum value. Can be omitted and will be equal to min

This:
```json
"range": 10
```
equals to:
```json
"range": {
    "value": 10
}
```
that equals to:
```json
"range": {
    "min": 10,
    "max": 10
}
```

Simple round example. This will round the value to the nearest integer:
```json
"range": {
    "min": 0,
    "max": 5,
    "round": 0
}
```

## Example
[[Potion Effect|[Version-4.4]-Potion-Effect]] has an example using a Range Object.