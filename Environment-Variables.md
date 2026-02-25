There are several optional environemnt variables, Transfer Object and Definition File Generator support.


| Variable Name       | Description                                        |
| --------------------|---------------------------------------------------------|
| `PICAMATOR_TRANSFER_OBJECT_PROJECT_ROOT` | Project root path. It is used to render path on the [Transfer Generator configuration](https://github.com/picamator/transfer-object/wiki/Console-Commands#configuration).  |
| `PROJECT_ROOT` | Deprecated `PICAMATOR_TRANSFER_OBJECT_PROJECT_ROOT` alias. |
| `PICAMATOR_TRANSFER_OBJECT_MAX_FILE_SIZE_MB` | Overwrites default Transfer Definition and Definition Generator JSON blueprint max file size. The default value is `10`. The value is accepted up to `1024`. |