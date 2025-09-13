![transfer-object-generator](https://github.com/user-attachments/assets/87d8b302-a6b7-44a9-8156-bb305a1b34bd)

Welcome to the Symfony-compatible Transfer Object Generator! 

This tool helps generate Transfer Objects based on well-structured [array](https://github.com/picamator/transfer-object/wiki/Facade-Interfaces#definition-generator)/[json](https://github.com/picamator/transfer-object/wiki/Console-Commands#definition-generate) or [YML definitions](https://github.com/picamator/transfer-object/wiki/Definition-File), making it easier to manage and use Transfer Objects in your PHP projects.

# Technology Stack

The Transfer Object Generator uses modern PHP features and best practices, such as:

- **`PHP 8.4`:** utilizes the latest features such as property hooks and asymmetric visibility.
- **`FixedArray`:** uses `FixedArray` for efficient memory usage as the main storage.
- **`Fibers`:** implements fibers for interruptible execution.
- **`Attributes`:** uses PHP attributes for Transfer Object metadata.
- **`Lazy Objects`:** builds object only when they are used.
- **`Interfaces`:** implements standard interfaces such as `IteratorAggregate`, `JsonSerializable`, and `Countable`. 

# Key Features

- **Generate Transfer Objects:** [console command](https://github.com/picamator/transfer-object/wiki/Console-Commands#transfer-generate) to generate Transfer Objects from `YML` definitions.
- **Generate Definitions:** [console command](https://github.com/picamator/transfer-object/wiki/Console-Commands#transfer-generate) to build Transfer Objects Definitions from well structured array.
- **Supported Types:** BakedEnums, Transfer Object Collections, and [more](https://github.com/picamator/transfer-object/wiki/Definition-File).
- **Docker Environment:** ready to use [Docker environment](https://github.com/picamator/transfer-object/wiki/Development-Environment) for easy contribution.