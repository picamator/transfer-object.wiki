The TO Generator command requires a path to a YML configuration file. Below is configuration file example:

```yml
generator:
  transferNamespace: "Picamator\\TransferObject\\Generated"
  transferPath: "${PROJECT_ROOT}/transfer-object/src/TransferObject/Generated"
  definitionPath: "${PROJECT_ROOT}/transfer-object/config/definition"
```

where `${PROJECT_ROOT}` replaced automatically by environemnt variable `PROJECT_ROOT` representing application root directory.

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

## Example Usage

To use the TO Generator command, provide the path to your configuration file as an argument:

```shell
docker/sdk to-generate -c /path/to/your/config.yml
```

This command will generate the Transfer Objects based on the settings specified in your YML configuration file.