![transfer-object-generator](https://github.com/user-attachments/assets/87d8b302-a6b7-44a9-8156-bb305a1b34bd)

Welcome to the Transfer Object Generator! 

This tool helps generating Transfer Objects (TO) based on [well structured array](https://github.com/picamator/transfer-object/wiki/Facade-Interfaces#definition-generator) or [YML definitions](https://github.com/picamator/transfer-object/wiki/Definition-File), making it easier to manage and use TOs in your PHP projects.

# Technology Stack

The TO Generator uses modern PHP features and best practices, such as:

- **`PHP 8.4 Property Hooks`:** utilizes the latest PHP 8.4 property hooks feature.
- **`FixedArray`:** uses `FixedArray` for efficient memory usage as the main storage.
- **`Fibers`:** implements fibers for interruptible execution.
- **`Attributes`:** uses PHP attributes for TO metadata.
- **`Interfaces`:** implements standard interfaces such as `IteratorAggregate`, `JsonSerializable`, and `Countable`.

# Key Features

- **Generate Transfer Objects:** [console command](https://github.com/picamator/transfer-object/wiki/Console-Commands#transfer-generate) to generate TOs from `YML` definitions.
- **Generate Definitions:** [console command]([console command](https://github.com/picamator/transfer-object/wiki/Console-Commands#transfer-generate) to build TOs Definitions from well structured array.
- **Supported Types:** BakedEnums, TO Collections, and [more](https://github.com/picamator/transfer-object/wiki/Definition-File).
- **Docker Environment:** ready to use [Docker environment](https://github.com/picamator/transfer-object/wiki/Development-Environment) for easy contribution.