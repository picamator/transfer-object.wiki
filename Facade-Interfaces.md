In addition to the Transfer Object (TO) console command, there are Facade Interfaces that can be used directly in your project or scripts.

# Transfer Object Generator

The Transfer Object Generator is typically used via the [console command](https://github.com/picamator/transfer-object/wiki/Command-Configuration). However, in some cases, such as testing, you may need to run custom scripts. For this purpose, you can use the  `Picamator\TransferObject\TransferGenerator\TransferGeneratorFacadeInterface`.

## Important Note

Before using any methods, you must run `loadConfig` to load the configuration. This step is necessary to inject the configuration context into the TO Generator modules, avoiding the need to pass configuration through multiple arguments and objects.

## Methods

| Method Name | Description |
| ---| ---|
| `getTransferGenerator`| Generates TOs iteratively. Each iteration provides details on whether the TO was generated successfully (`TransferGeneratorTransfer.validator.isValid`). The generation process does not stop on errors. |
| `getTransferGeneratorFiber`| Similar to `getTransferGenerator` but based on Fiber. This method is mostly useful for console commands.|
| `generateTransfers`| Generates TOs and stops the process if any error occurs, raising an exception. This method is useful for quick solutions when you don't need to handle errors manually. |
| `loadConfig`| Loads the TO configuration from the provided path. |


## Example Usage

```php
$transferGeneratorFacade = new TransferGeneratorFacade();

// Load Configuration
$configPath = 'path-to-configuraration';
$configTransfer = $transferGeneratorFacade->loadConfig($configPath);

// Generate Transfer Objects
$transferGeneratorFacade->generateTransfers();

```

# Definition Generator

To assist with writing TO definitions, you can use the `Picamator\TransferObject\TransferGenerator\TransferGeneratorFacadeInterface`. This interface allows you to create TO definitions based on arrays, such as decoded JSON API responses.

## Methods

| Method Name | Description |
| ---| ---|
| `generateDefinitions` | Generates PO definition files. This method takes a TO `DefinitionGeneratorTransfer` object with two properties: `content` (an array blueprint and class name) and `definitionPath` (the path where the generated definitions will be saved). |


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
