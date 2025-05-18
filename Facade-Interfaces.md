In addition to the Transfer Object console command, there are Facade Interfaces that can be used directly in your project or scripts.

# Transfer Object Generator

The Transfer Object Generator is typically used via the [console command](https://github.com/picamator/transfer-object/wiki/Command-Configuration). However, in some cases, such as testing, you may need to run custom scripts. For this purpose, you can use the  `Picamator\TransferObject\TransferGenerator\TransferGeneratorFacadeInterface`.

## Methods

| Method Name | Description |
| ---| ---|
| `getTransferGeneratorFiber`|  Generates Transfer Objects iteratively based on Fiber. The Fiber start accepts the path to the Transfer Object configuration file. |
| `getTransferGeneratorBulkFiber`|  Generates Transfer Objects iteratively based on Fiber. The Fiber start accepts the path to the Transfer Object configuration file list. |
| `generateTransfersOrFail`| Generates Transfer Objects raises an exception on any error that occurs. This method is useful for snippets. |

## Example Usage

Method `TransferGeneratorFacadeInterface::generateTransfersOrFail()`:

```php
$configPath = 'path-to-configuraration/to.generator.config.yml';
new TransferGeneratorFacade()->generateTransfersOrFail($configPath);

```

Method `TransferGeneratorFacadeInterface::getTransferGeneratorFiber()`:

```php
$configPath = 'path-to-configuraration/to.generator.config.yml';
$generatorFiber = new TransferGeneratorFacade()->getTransferGeneratorFiber();

$generatorTransfer = $generatorFiber->start($configPath);
while (!$generatorFiber->isTerminated()) {
    $generatorTransfer = $generatorFiber->resume();
}

$result = $generatorFiber->getReturn();
```

# Definition Generator

To assist with writing TO definitions, you can use the `Picamator\TransferObject\TransferGenerator\TransferGeneratorFacadeInterface`. This interface allows you to create TO definitions based on arrays, such as decoded JSON API responses.

## Methods

| Method Name | Description |
| ---| ---|
| `generateDefinitionsOrFail` | Generates PO definition files. This method takes a TO `DefinitionGeneratorTransfer` object with two properties: `content` (an array blueprint and class name) and `definitionPath` (the path where the generated definitions will be saved). |
| `createDefinitionGeneratorBuilder` | Creates a flow interface to build definition generator transfer, the `content` is taken from the provided `JSON` file. |

## Example Usage

```php
$generatorTransfer = new DefinitionGeneratorTransfer([
    DefinitionGeneratorTransfer::DEFINITION_PATH => 'path-where-to-save-definitions',
    DefinitionGeneratorTransfer::CONTENT => [
        DefinitionGeneratorContentTransfer::CLASS_NAME => 'content-data-root-class-name',
        DefinitionGeneratorContentTransfer::CONTENT => [], // content-data
    ]
]);

$generatedDefinitions = new DefinitionGeneratorFacade()->generateDefinitionsOrFail($generatorTransfer);
```
