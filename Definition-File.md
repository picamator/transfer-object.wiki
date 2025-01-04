# Definition Structure

The Transfer Object (TO) definition is a `YML` file with name matching pattern `*.transfer.yml`.
Definition file can inclide one or more TO definitions.

* Each root level represents a new TO name.
* The second level represents property names.
* The third level represents the property type, supporting keys: `type`, `collectionType`, `enumType`, `required`.
* One of third level key `type`, `collectionType`, `enumType` is required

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

Additionally, the `type` key can include the name of a dependent TO (without the  `Transfer` prefix).

## Example

```yml
Product:
  sku:
    type: string
  details:
    type: Details
```

# Collection Type

The `collectionType` key should include the TO name without the Transfer prefix.

## Example

```yml
Agent:
  merchants:
    collectionType: Merchant
```

# Enum Type

The `enumType` key supports only BakedEnum and should include Enum name with namespace.

## Example

```yml
Merchant:
  country:
    enumType: '\Picamator\Doc\Samples\TransferObject\Enum\CountryEnum'
```

# Required

The `required` key doesn't support any value. It is marking property as not `null`.

By default all types except:

1. `ArrayObject`
2. `array`
3. TO collections 

are not nullable.

## Example

```yml
Merchant:
  merchantReference:
    type: string
    required:
  isActive:
    type: bool
    required:
```

# Union and Intersection Types

Union and Intersection types, such as `string|bool` or `CustomerInterface&Customer`, are not supported.


