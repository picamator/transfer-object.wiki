# Configuration

TO Generator command requires path to configuration file. Configuration file is a `YML` file like

```yml
generator:
  transferNamespace: "Picamator\\TransferObject\\Generated"
  transferPath: "/home/transfer/transfer-object/src/TransferObject/Generated"
  definitionPath: "/home/transfer/transfer-object/config/definition"
```

where

| Key Name            | Description                               |
| --------------------|-------------------------------------------|
| `generator`         | Configuration name.                       |
| `transferNamespace` | TO namespace.                             |
| `transferPath`      | Path where generated TOs should be saved. |
| `definitionPath`    | Path where TO definitions are located.    |