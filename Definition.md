# Structure
The TO defintion is an `YML` file, that can contain one or many definitions.

 - Each root level is a new TO name
 - Second level is a property name
 - Third level is a property type supporting only two keys `type` and `collectionType`

For instance
```yml
Customer:
    firstName:
        type: string
    lastName:
        type: string
```

# Type
Definition key `type` supports following PHP BuildIn Types

1. `bool`
2. `true`
3. `false`
4. `int`
5. `float`
6. `string`
7. `array`
8. `ArrayObject`
9. `iterable` 

Addtionally `type` can include dependent TO name written without prefix `Transfer`.

# CollectionType
Definition key `collectionType` shold include TO anme without prefix `Transfer`.

# Reserved Properties
Property `_data` is reserved and can not be used in any TOs.

# Nullable
All properties exept `ArrayObject`, `array` and collections can be `null`.

# Union Types
Unition Types e.g. `string|bool` is not supported.

