Additionally to TO consloe command there are Facade Interfaces to be used directly in your project or snippets.

# Transfer Object Generator

TO Generator is desined to use [console command](https://github.com/picamator/transfer-object/wiki/Command-Configuration).

But some cases e.g. testing require running custom script, for that purpose 
facade interface `Picamator\TransferObject\TransferGenerator\TransferGeneratorFacadeInterface` can be used.

> All methods require to run `loadConfig` first.
> Load configuration is neesesary to allow inject configuration context into TO Generator modules, otherwise it is need to pass configuration from argument to argument, from object to object.

| Method name | Description|
| ---| ---|
| `getTransferGenerator`| Generates TO one by one iterating over `Generator`. Each iterated items includes details wherever TO was generated sucessfully or not, `TransferGeneratorTransfer.validator.isValid`. TO generation is not stopped on error. |
| `getTransferGeneratorFiber`| Similar to the `getTransferGenerator` but based on `Fiber`. It is mosly usefull for console commands.|
| `generateTransfers`| Generates Transfers or fail, each error rises exeption and stop generation process. It is usefull for quick solutions without need to take care about error handling. |
| `loadConfig`| Load TO configuration by provided path. |


## Example Usage

```php
$transferGeneratorFacade = new TransferGeneratorFacade();

// ----- Load Configuration
$configPath = 'path-to-configuraration';
$configTransfer = $transferGeneratorFacade->loadConfig($configPath);

// ----- Generate Transfer Objects
$transferGeneratorFacade->generateTransfers();

```

# Definition Generator

To help writing TO defintions - facade `Picamator\TransferObject\TransferGenerator\TransferGeneratorFacadeInterface` can be used.
It allows to create TO definitions based on array, e.g. decoded JSON API Response.

| Method name | Description|
| ---| ---|
| `generateDefinitions` | Generate PO defintions files. Argument method is a TO `DefinitionGeneratorTransfer` with two properties: `content`, where array blueprint and class name are stored; `definitionPath`, path where to save generated definition; |


## Example Usage

```php

$generatorTransfer = new DefinitionGeneratorTransfer()
    ->fromArray([
        DefinitionGeneratorTransfer::DEFINITION_PATH => 'path-where-to-save-definitions',
        DefinitionGeneratorTransfer::CONTENT => [
            DefinitionGeneratorContentTransfer::CLASS_NAME => 'content-data-root-class-name',
            DefinitionGeneratorContentTransfer::CONTENT => [], // content-data
        ],
    ]);

$generatedDefinitions = new DefinitionGeneratorFacade()->generateDefinitions($generatorTransfer);

```
