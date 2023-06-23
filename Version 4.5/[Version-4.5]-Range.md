The Range object is used to set a min and max value of a property.  

## Range
* **`min`**: ([[Modifiable Value Object|[Version-4.5]-Modifiable-Value]]) minimum value. `value` is an alias 
* **`max`**: ([[Modifiable Value Object|[Version-4.5]-Modifiable-Value]]) maximum value. Can be omitted and will be equal to min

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
that equals to:
```json
"range": {
    "min": {
        "value": 10
    },
    "max": {
        "value": 10
    }
}
```

Simple round example. This will round the value to the nearest integer:
```json
"range": {
    "min": {
        "value": 0,
        "round": 0
    },
    "max": {
        "value": 5,
        "round": 0
    },
}
```

## Example
[[Potion Effect|[Version-4.5]-Potion-Effect]] has an example using a Range Object.