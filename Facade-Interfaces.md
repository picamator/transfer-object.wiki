In addition to [Console Commands](https://github.com/picamator/transfer-object/wiki/Command-Configuration), there are Facade Interfaces that can be used directly in your project or scripts.

# Transfer Object Generator

Alternativelly to console command, facade `Picamator\TransferObject\TransferGenerator\TransferGeneratorFacadeInterface` can be used to generate Transfer Objects.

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

Alternativelly to console command, facade `Picamator\TransferObject\TransferGenerator\TransferGeneratorFacadeInterface` can be used to generate definition files. 

This interface allows you to create Transfer Object definitions based on arrays, such as decoded JSON API responses.

## Methods

| Method Name | Description |
| ---| ---|
| `generateDefinitionsOrFail` | Generates Transfer Object definition files. This method takes a Transfer Object `DefinitionGeneratorTransfer` object with two properties: `content` (an array blueprint and class name) and `definitionPath` (the path where the generated definitions will be saved). |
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
