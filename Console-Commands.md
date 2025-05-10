# Transfer Generate

```shell
$ ./vendor/bin/transfer-generate [-c|--configuration CONFIGURATION]
```

With verbosity option `-v` command shows generated transfer object names. 

## Configuration

The Transfer Object Generator command requires a path to a YML configuration file. 

Below is configuration file example:

```yml
generator:
  transferNamespace: "Picamator\\TransferObject\\Generated"
  transferPath: "${PROJECT_ROOT}/transfer-object/src/TransferObject/Generated"
  definitionPath: "${PROJECT_ROOT}/transfer-object/config/definition"
```

where `${PROJECT_ROOT}` replaced automatically with project root path. 

The project root path is resolved as:

* use environment variable `PROJECT_ROOT` 
* when environment variable is not set use current working directory [getcwd()](https://www.php.net/manual/en/function.getcwd.php).

# JSON Schema

In order to use JSON schema please add un top of Definition Files path to definition file:

```yml
# $schema: https://raw.githubusercontent.com/picamator/transfer-object/refs/heads/main/schema/config.schema.json
```

Alternatively select relative path to the vendor `{relative-path-from-definition}/vendor/picamator/transfer-object/schema/config.schema.json` directory.

## Configuration Keys

| Key Name            | Description                                             |
| --------------------|---------------------------------------------------------|
| `generator`         | The root configuration element.                         |
| `transferNamespace` | The namespace for the generated Transfer Objects (TOs). |
| `transferPath`      | The path where the generated TOs will be saved.         |
| `definitionPath`    | The path where the TO definitions are located.          |

## Key Descriptions

* **`generator`**: This is the root element of the configuration file. It groups all configuration options related to the TO Generator.
* **`transferNamespace`**: Specifies the namespace under which the generated Transfer Objects will be organized. This should follow the PHP namespace convention.
* **`transferPath`**: Defines the file system path where the generated Transfer Object classes will be stored.
* **`definitionPath`**: Indicates the directory path where the TO definition files are located. These definition files are used by the generator to create the corresponding Transfer Objects.


# Definition Generate

```shell
$ ./vendor/bin/definition-generate
```

## Input questions

Defintion generator command builds definition files based on JSON file. The JSON file is e.g. API response or payoload.
The command includes following input questions to initiate generator.

| Input Question           | Description                                             |
| --------------------|---------------------------------------------------------|
| `Definition directory path:` | Relative, from project directory, path where the generated definition file should be saved. |
| `Transfer Object class name:` | What is the root Tramsfer Object name. |
| `JSON file path:` | Relative, from project directory, path to the JSON file. |
