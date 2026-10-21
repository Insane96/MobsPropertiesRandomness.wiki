Properties in a mob json apply on spawn. Events are a special property that applies properties to the target when certain actions happen, like on attack or on death.

Each event has the following keys:
* **`event`**: (String) the event type
* **`id`**: (String) custom id for the event, required as it's saved in the target's NBT to use the event. Must be unique: an event with an `id` already used by another event fails to load
* **`target`**: (this|other) to whom the event properties will be applied to, "this" always refers to the target mob, "other" to the attacker/attacked mob (if available)
* **`apply_properties`**: ([[Property|[Version-6]-Mobs]] list) to apply on trigger
* **`conditions`**: ([[Conditions|[Version-6]-Conditions]] list) to check before applying the properties

This `target` only decides where `apply_properties` end up. It's independent from the [[`target` field on a condition|[Version-6]-Conditions#target]] (usable both here and on a property's own `conditions` inside `apply_properties`), which decides which entity that specific condition is checked against. So you can e.g. apply an effect to `"this"` gated on a condition checking `"other"`, or the other way around.

Each property inside `apply_properties` also accepts its own [[`target`|[Version-6]-Properties]], overriding this event's `target` just for that property. This lets a single trigger apply different properties to `"this"` and `"other"` at the same time.

This example gives a 50% chance, on attack, to speed the zombie up while weakening whoever it hit, both from the same roll
```json
{
    "property": "event",
    "event": "attack",
    "id": "mprwiki:speed_and_weaken",
    "conditions": [
        {
            "condition": "chance",
            "chance": 0.5
        }
    ],
    "target": "this",
    "apply_properties": [
        {
            "property": "potion_effect",
            "target": "this",
            "effect": "minecraft:speed",
            "duration": 5
        },
        {
            "property": "potion_effect",
            "target": "other",
            "effect": "minecraft:weakness",
            "duration": 5
        }
    ]
}
```

Applying the same event more than once to the same mob doesn't make it trigger multiple times.

### Event presets
If the same event is used by multiple mobs or presets, you can write it once as an event preset, in `data/<namespace>/mobs_properties_randomness/presets/events/`. An event preset contains a single event, the same JSON of an `event` property without `"property": "event"`. `id` is optional and defaults to the preset id.

`data/mprwiki/mobs_properties_randomness/presets/events/weakness_if_victim_has_totem.json`
```json
{
    "event": "attack",
    "conditions": [
        {
            "condition": "equipment",
            "target": "other",
            "slot": "offhand",
            "items": "minecraft:totem_of_undying"
        }
    ],
    "target": "this",
    "apply_properties": [
        {
            "property": "potion_effect",
            "effect": "minecraft:weakness",
            "duration": 5
        }
    ]
}
```

Then reference it with `preset` instead of writing the event. The property can still have its own `conditions` and `target`. Every reference shares the same event, so the preset can be used by multiple mobs/presets without `id` conflicts. An event property can't have both `event` and `preset`.
```json
{
    "property": "event",
    "preset": "mprwiki:weakness_if_victim_has_totem"
}
```

Each integrated event is in the `mobspropertiesrandomness` namespace which can be omitted when writing them  
`"event": "tick"` is the same as `"event": "mobspropertiesrandomness:tick"`

### Hurt Data
Many events use the hurt data, some keys that define info about damage:
* **`direct_indirect`**: (direct|indirect) If the damage was direct or indirect (e.g. through a projectile)
* **`damage_type`**: (Damage Type or Tag) the damage type or tag at which the event can trigger (e.g. `minecraft:trident` or `#minecraft:is_projectile`) 
* **`require_entity`**: (Boolean) if true, the event triggers only if the damage was caused by a living entity (e.g. ignores fall damage, lava, `/kill`). Defaults to false

# Available events
All the keys are required unless default values are specified

* [Tick](#tick)
* [Death](#death)
* [Damaged](#damaged)
* [Attack](#attack)
* [Kill](#kill)
* [Change Target](#change_target)

## tick
Triggers every `update_interval` seconds. Always applies to `"target": "this"`.
* **`update_interval`**: ([[Range Object|[Version-6]-Range]]) the interval in seconds between each trigger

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

## death
Triggers on death, even if the mob dies without a killer (e.g. fall damage, lava, `/kill`). `"target": "other"` refers to the killer, if any. Uses [Hurt Data](#hurt-data), set `require_entity` to `true` to trigger only when killed by a living entity
* **`cancel_death`**: (Boolean) if true, the mob will not die and stay at 0.01 health. The health is set before `apply_properties`, so they can change it (e.g. with a `heal`). Doesn't work with damage that bypasses invulnerability (e.g. `/kill`, void). Defaults to false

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

## damaged
Triggers when the target is damaged. `"target": "other"` refers to the attacker. Uses [Hurt Data](#hurt-data)
* **`damage_amount`**: ([[Range Object|[Version-6]-Range]]) the damage range at which the event should trigger (defaults to 0~Infinite)
* **`damage_modifier`**: ([[Range Object|[Version-6]-Range]]) Modifier that applies to the damage dealt. Can be omitted
* **`damage_modifier_operation`**: (add|multiply) if `damage_modifier` should affect the damage additively or multiplicatively. Required if `damage_modifier` is set
* **`health_left`**: ([[Range Object|[Version-6]-Range]]) the health percentage (0~1) range at which the event should trigger (defaults to 0~Infinite). If not satisfied, `damage_modifier` isn't applied either
* **`flat_health_left`**: (Boolean) if true, the `health_left` check will check for the amount of health left (not percentage)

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

## attack
Triggers when the target attacks. `"target": "other"` refers to the attacked entity. Uses same fields as `damaged`

## kill
Triggers when the target kills another entity. Doesn't trigger if the victim's death was canceled (e.g. by a `death` event with `cancel_death`). `"target": "other"` refers to the killed entity. Uses [Hurt Data](#hurt-data)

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

## change_target
Triggers when the mob gets, changes or loses its target. Works with brain based mobs too (e.g. piglins, hoglins).
* **`type`**: (new_target|switch_target|lost_target) "new_target" if the mob had no target before the change, "switch_target" if the mob had a target before and now has another one, "lost_target" if the mob had a target before and now doesn't have one

This example makes the target get a speed effect on change of target (in vanilla they rarely change target)
```json
{
    "property": "event",
    "event": "change_target",
    "id": "mprwiki:speed_boost_on_change_target",
    "target": "this",
    "type": "switch_target",
    "apply_properties": [
        {
            "property": "potion_effect",
            "effect": "minecraft:speed",
            "duration": 10
        }
    ]
}
```