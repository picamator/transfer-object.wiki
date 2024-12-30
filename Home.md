![transfer-object-flow-with-background-1280x640](https://github.com/user-attachments/assets/800d6d96-c353-4c70-a75b-39982874a86c)

Welcome to Transfer Object (TO) Generator! 

This tool helps generating Transfer Objects based on well structured array or [YML definitions](https://github.com/picamator/transfer-object/wiki/Definition-File), making it easier to manage and use TOs in your PHP projects.

# Technology Stack

The TO Generator leverages modern PHP features and best practices, including:

- **`PHP 8.4 Property Hooks`:** utilizes the latest PHP 8.4 property hooks feature.
- **`FixedArray`:** uses `FixedArray` for efficient memory usage as the main storage.
- **`Fibers`:** implements fibers for interruptible execution.
- **`Attributes`:** uses PHP attributes for TO metadata.
- **`Interfaces`:** implements standard interfaces such as `IteratorAggregate`, `JsonSerializable`, and `Countable`.

# Key Features

- **Generate Transfer Objects:** [console command](https://github.com/picamator/transfer-object/wiki/Command-Configuration) to generate TOs from `YML` definitions.
- **Generate Definitions:** build [TOs Definitions](https://github.com/picamator/transfer-object/wiki/Facade-Interfaces#definition-generator) from well structured array.
- **Supported Types:** [BakedEnums, TO Collections, and more](https://github.com/picamator/transfer-object/wiki/Definition-File).
- **Docker Environment:** ready to use [Docker environment](https://github.com/picamator/transfer-object/wiki/Development-Environment) for easy contribution.