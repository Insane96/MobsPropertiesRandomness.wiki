The Range object is used to set a min and max value of a property.
Range inherits from ([[Modifiable Value Object|[Version-4.11]-Modifiable-Value]]) so can use modifiers and rounding.  

## Range
* **`min`**: (Number) minimum value. `value` is an alias 
* **`max`**: (Number) maximum value. Can be omitted and will be equal to min
* **`modifiers_behaviour`**: (String) Defines how modifiers behave:
    * "both" (default): Modifiers will affect both min and max
    * "min_only"
    * "max_only"

## Shortened version
Ranges can be shortened in various ways  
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
[[Potion Effect|[Version-4.11]-Potion-Effect]] has an example using a Range Object.