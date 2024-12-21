TO Generator command requires path to `YML` configuration file. 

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