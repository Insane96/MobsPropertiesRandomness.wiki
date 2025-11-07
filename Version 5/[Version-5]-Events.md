Properties in a mob json apply on spawn. Events are a special property that applies properties to the target when certain actions happen, like on attack or on death.

Each event has the following keys:
* **`event`**: (String) the event type
* **`id`**: (String) custom id for the event, required as it's saved in the target's NBT to use the event
* **`target`**: (this|other) to whom the event properties will be applied to, "this" always refers to the target mob, "other" to the attacker/attacked mob (if available)
* **`function`**: (Resource Location) mcfunction executed when the event triggers. The function is executed as the `target` and at the `target` position
* **`apply_properties`**: ([[Property|[Version-5]-Mobs]] list) to apply on trigger
* **`conditions`**: ([[Conditions|[Version-5]-Conditions]] list) to check before applying the properties

Each integrated event is in the `mpr` namespace which can be omitted when writing them  
`"event": "tick"` is the same as `"event": "mpr:tick"`

### Hurt Data
Many events use the hurt data, some keys that define info about damage:
* **`direct_indirect`**: (direct|indirect) If the damage was direct or indirect (e.g. through a projectile)
* **`damage_type`**: (Damage Type or Tag) the damage type or tag at which the event can trigger (e.g. `minecraft:trident` or `#minecraft:is_projectile`) 

# Available events
All the keys are required unless default values are specified

* [Tick](#mprtick)
* [Death](#mprdeath)
* [Damaged](#mprdamaged)
* [Attack](#mprattack)
* [Kill](#mprkill)
* [Change Target](#mprchange_target)

## mpr:tick
Triggers every `update_interval` seconds
* **`update_interval`**: ([[Modifiable Value Object|[Version-5]-Modifiable-Value]]) the interval in seconds between each trigger

This example makes the target get a speed effect for 2 seconds every 2 to 5 seconds
```json
{
    "property": "event",
    "event": "tick",
    "id": "mprwiki:speed_effect",
    "update_interval": {
        "min": 2,
        "max": 5
    },
    "apply_properties": [
        {
            "property": "potion_effect",
            "effect": "minecraft:speed",
            "duration": 2
        }
    ]    
}
```

## mpr:death
Triggers on death. `"target": "other"` refers to the killer. Uses [Hurt Data](#hurt-data)
* **`cancel_death`**: (Boolean) if true, the mob will not die and stay at 0.01 health. Defaults to false

This example makes the target give a slowness effect to the killer on death, if they killed it with a direct attack
```json
{
    "property": "event",
    "event": "death",
    "id": "mprwiki:slowness_effect",
    "target": "other",
    "apply_properties": [
        {
            "property": "potion_effect",
            "effect": "minecraft:slowness",
            "duration": 2
        }
    ]
}
```

## mpr:damaged
Triggers when the target is damaged. `"target": "other"` refers to the attacker. Uses [Hurt Data](#hurt-data)
* **`damage_amount`**: ([[Range Object|[Version-5]-Range]]) the damage range at which the event should trigger (defaults to 0~Infinite)
* **`damage_modifier`**: ([[Range Object|[Version-5]-Range]]) Modifier that applies to the damage dealt. Can be omitted
* **`damage_modifier_operation`**: (add|multiply) if `damage_modifier` should affect the damage additively or multiplicatively. Can be omitted
* **`health_left`**: ([[Range Object|[Version-5]-Range]]) the health percentage (0~1) range at which the event should trigger (defaults to 0~Infinite)
* **`flat_final_health`**: (Boolean) if true, the `health_left` check will check for the amount of health left (not percentage)

This example makes the target apply a slowness effect to the attacker but reduces the damage by 50%
```json
{
    "property": "event",
    "event": "damaged",
    "id": "mprwiki:slowness_effect",
    "target": "other",
    "damage_modifier": 0.5,
    "damage_modifier_operation": "multiply",
    "apply_properties": [
        {
            "property": "potion_effect",
            "effect": "minecraft:slowness",
            "duration": 2
        }
    ]
}
```

## mpr:attack
Triggers when the target attacks. `"target": "other"` refers to the attacked entity. Uses same fields as `mpr:damaged`

## mpr:kill
Triggers when the target kills another entity. `"target": "other"` refers to the killed entity. Uses [Hurt Data](#hurt-data)

This example makes the target get a speed effect on kill
```json
{
    "property": "event",
    "event": "kill",
    "id": "mprwiki:speed_boost_on_kill",
    "target": "this",
    "apply_properties": [
        {
            "property": "potion_effect",
            "effect": "minecraft:speed",
            "duration": 10
        }
    ]
}
```

## mpr:change_target
Triggers when the mob gets, changes or looses its target.
* **`change_type`**: (new_target|switch_target|lost_target) "new_target" if the mob had no target before the change, "switch_target" if the mob had a target before and now has another one, "lost_target" if the mob had a target before and now doesn't have one

This example makes the target get a speed effect on change of target (in vanilla they rarely change target)
```json
{
    "property": "event",
    "event": "change_target",
    "id": "mprwiki:speed_boost_on_change_target",
    "target": "this",
    "change_type": "switch_target",
    "apply_properties": [
        {
            "property": "potion_effect",
            "effect": "minecraft:speed",
            "duration": 10
        }
    ]
}
```