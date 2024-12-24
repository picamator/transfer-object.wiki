# Definition Structure

The Transfer Object (TO) definition is a YML file that can contain one or multiple definitions.

* Each root level represents a new TO name.
* The second level represents property names.
* The third level represents the property type, supporting two keys: type and collectionType.

## Example
```yml
Customer:
    firstName:
        type: string
    lastName:
        type: string
```

# Type

The `type` key supports the following PHP built-in types:

1. `bool`
2. `true`
3. `false`
4. `int`
5. `float`
6. `string`
7. `array`
8. `ArrayObject`
9. `iterable` 

Additionally, the `type` key can include the name of a dependent TO (without the  `Transfer` prefix).

# Collection Type

The `collectionType` key should include the TO name without the Transfer prefix.

# Reserved Properties

The property `_data` is reserved and cannot be used in any TO definitions.

# Nullable

All properties except `ArrayObject`, `array`, and collections can be `null.

# Union Types

Union types, such as `string|bool`, are not supported.


