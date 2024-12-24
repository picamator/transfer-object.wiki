![transfer-object-flow-with-background-1280x640](https://github.com/user-attachments/assets/800d6d96-c353-4c70-a75b-39982874a86c)

Welcome to the Transfer Object (TO) Generator project! 

This tool helps in generating Transfer Objects based on YML definitions, making it easier to manage and use data transfer objects in your PHP projects.

# Technology Stack

The TO Generator leverages modern PHP features and best practices, including:

- **`PHP 8.4 Property Hooks`:** utilizes the latest PHP 8.4 features for property hooks.
- **`FixedArray`:** uses FixedArray for efficient memory usage as the main storage.
- **`Fibers`:** implements fibers for interruptible execution.
-  **`Attributes`:** uses PHP attributes for TO metadata.
- **`Interfaces`:** implements standard interfaces such as `IteratorAggregate`, `JsonSerializable`, `Serializable`, and `Countable`.

# Key Features

- **Generate Transfer Objects:** automatically generate TOs from `YML` definitions.
- **Generate Definitions:** automatically generate TOs Definitions from well structured array.
- **Configuration Flexibility:** easily configure TO generation using a structured configuration file.
- **Docker Environment:** includes a Docker-based development environment for easy setup and use.
- **Comprehensive Integration:** integrates with tools like Composer, PHPStan, PHPUnit, and CaptainHook for a complete development workflow.