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

> The `type` key can include the name of a dependent TO (without the  `Transfer` prefix).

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

The `collectionType` key should include the TO name without the Transfer prefix.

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
    enumType: '\Picamator\Doc\Samples\TransferObject\Enum\CountryEnum'
```

## Required

The `required` key doesn't support any value. It is marking property as not `null`.

By default following types

1. `ArrayObject`
2. `array`
3. TO collections 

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

# Advanced Usage

## Multi Module TO

Basic definition file builds to hold all TOs in one namespace.

In case each application module holds own Transfer Objects and requires cross module connection - `type` and `collectionType` should contains full namespace, optionally with namespace alias.

### Example

Let's assume there are two TOs:

1. `MyShop\Cart\Generated\CartTransfer`
2. `MyShop\Customer\Generated\CustomerTransfer`

and task to create a new TO `CheckoutTransfer` on `MyShop\Checkout` to hold both `CartTransfer` and `CustomerTransfer`.

The `MyShop\Checkout` should contain following definition file:

```yml
Checkout:
  customer:
    type: "MyShop\\Cart\\Generated\\CustomerTransfer as CustomerAlias"
  cart:
    type: "MyShop\\Cart\\Generated\\CartTransfer"
```

**Important:** Namespace should be in double quote, containing full TO name **with** `Transfer` suffix.

Running TO generatgion console commands build `CheckoutTransfer` with not nullable properties: `customer` and `cart`.
Full namespace usage forces to use not nullable rule.

Alias `CustomerAlias` is helfull when there are several objects with the same name are used on TO.

## Custom TO

TO supports connect custom Data Transfer Object or from 3-rd part such as Laravel DTO.

In orde to integrate custom TO two steps should be made:

1. Custom TO should implement `Picamator\TransferObject\Transfer\TransferInterface` interface
2. Optionally TO might use `Picamator\TransferObject\Transfer\DummyTransferAdapterTrait` with already implemented `TransferInterface` methods

### Example

Let's consider there is an custom Data Transfer Object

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

After implementing interface and dummy trait it looks like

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

finally custom Data Transfer Object can be registered on definition file

```yml
Customer:
  credentials:
    type: "MyShop\\Customer\\TDO\\CredentialsData"
```

