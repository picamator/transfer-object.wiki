# Definition Structure

The Transfer Object definition is a `YML` file with name matching pattern `*.transfer.yml`.
Definition file can inclide one or more Transfer Object definitions.

* Each root level represents a new Transfer Object name.
* The second level represents property names.
* The third level represents the property type, supporting keys: 
  * `type`
  * `collectionType`
  * `enumType`
  * `dateTimeType`
  * `numberType`
  * `required`
  * `protected`

## Example

```yml
Customer:
    firstName:
        type: string
    lastName:
        type: string
```

# JSON Schema

In order to use JSON schema please add un top of Definition Files path to definition file:

```yml
# $schema: https://raw.githubusercontent.com/picamator/transfer-object/refs/heads/main/schema/definition.schema.json
```

Alternatively select relative path to the vendor `{relative-path-from-definition}/vendor/picamator/transfer-object/schema/definition.schema.json` directory.

# Defintion Keys

## Type

The `type` key supports the following PHP built-in types:

1. `bool`
2. `true`
3. `false`
4. `int`
5. `float`
6. `string`
7. `array`
8. `ArrayObject`

> The `type` key can include the name of a dependent Transfer Oobject (without the  `Transfer` suffix).

> Union and Intersection types, such as `string|bool` or `CustomerInterface&Customer`, are not supported.

### Example

```yml
Product:
  sku:
    type: string
  details:
    type: Details
```

## Collection Type

The `collectionType` key should include the Transfer Object name without the Transfer suffix.

### Example

```yml
Agent:
  merchants:
    collectionType: Merchant
```

## Enum Type

The `enumType` key supports only BakedEnum and should include Enum name with namespace.

### Example

```yml
Merchant:
  country:
    enumType: "Picamator\\Doc\\Samples\\TransferObject\\Enum\\CountryEnum"
```

The `enumType` key also supports alias.

```yml
Merchant:
  country:
    enumType: "Picamator\\Doc\\Samples\\TransferObject\\Enum\\CountryEnum as CountryEnumAlias"
```

## DateTime Type

The `dateTimeType` key supports `DateTimeInterface` implementation such us `DateTime`, `DateTimeImmutable` or any of sub-classes with namespace.

### Example

```yml
Merchant:
  createdAt:
    dateTimeType: "DateTimeImmutable"
  updatedAt:
    dateTimeType: "DateTime"
```

The `dateTimeType` key also supports alias.


## Number Type

The `numberType` key supports arbitary precision mathematic class [BcMath\\Number](https://www.php.net/manual/en/class.bcmath-number.php).

### Example

```yml
Product:
  price:
    numberType: "BcMath\\Number"
```

## Required

The `required` key doesn't support any value. It is marking property as not `null`.

By default following types

1. `ArrayObject`
2. `array`
3. Transfer Object collections 

are not nullable.

### Example

```yml
Merchant:
  merchantReference:
    type: string
    required:
  isActive:
    type: bool
    required:
```

## Protected

The `protected` key doesn't support any value. It is marking adding asymmetric `protected(set)` visibility.

### Example

```yml
Credentials:
  login:
    type: string
    protected:
  token:
    type: string
    protected:
```

# Advanced Usage

## Multi-Module Transfer Object

The basic definition file builds to hold all Transfer Objects in one namespace.

In cases where each application module holds its own Transfer Objects and requires cross-module connections, the `type` and `collectionType` fields should contain the full namespace, optionally with a namespace alias.

### Example

Let's assume there are two Transfer Objects:

1. `MyShop\Cart\Generated\CartTransfer`
2. `MyShop\Customer\Generated\CustomerTransfer`

and the task is to create a new Transfer Object `CheckoutTransfer` in `MyShop\Checkout` to hold both `CartTransfer` and `CustomerTransfer`.

The `MyShop\Checkout` should contain following definition file:

```yml
Checkout:
  customer:
    type: "MyShop\\Customer\\Generated\\CustomerTransfer as CustomerAlias"
  cart:
    type: "MyShop\\Cart\\Generated\\CartTransfer"
```

**Important:** The namespace should be in double quotes, containing full Transfer Object name **with**  the `Transfer` suffix.

Running the Transfer Object generation console commands builds `CheckoutTransfer` with **non-nullable** properties: `customer` and `cart`.
Using the full namespace enforces the use of non-nullable rules.

The alias `CustomerAlias` is helpful when there are multiple objects with the same name used in the Transfer Object.

## Custom Transfer Object

Transfer Object supports connecting custom Data Transfer Objects or third-party DTOs such as [Spatie Laravel Data](https://packagist.org/packages/spatie/laravel-data) or [Spryker Transfer](https://packagist.org/packages/spryker/transfer).

To integrate a custom Transfer Object, follow steps should be followed:

1. The custom Transfer Object should implement `Picamator\TransferObject\Transfer\TransferInterface` interface.
2. Optionally, Transfer Object can use one of the available adapters:
   - `Picamator\TransferObject\Transfer\DummyTransferAdapterTrait`
   - `Picamator\TransferObject\Transfer\TransferAdapterTrait`

### Example

Let's consider there is a custom Data Transfer Object:

```php

class CredentialsData
{
    public string $login {
        get => $this->login;
        set => $this->login = $value;
    }

    public string $token {
        get => $this->token;
        set => $this->token = $value;
    }
}

```

After implementing the interface and dummy trait, it looks like:

```php
use Picamator\TransferObject\Transfer\DummyTransferAdapterTrait;
use Picamator\TransferObject\Transfer\TransferInterface;

class CredentialsData implements TransferInterface
{
    use DummyTransferAdapterTrait;

    public string $login {
        get => $this->login;
        set => $this->login = $value;
    }

    public string $token {
        get => $this->token;
        set => $this->token = $value;
    }
}
```

Finally, the custom Data Transfer Object can be registered in the definition file:

```yml
Customer:
  credentials:
    type: "MyShop\\Customer\\TDO\\CredentialsData"
```

