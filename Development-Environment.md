# Docker
The Transfer Object (TO) repository includes a development environment facilitated by a Docker SDK shell script.

To view all available commands and arguments (e.g., `phpunit`, `phpstan`, etc.), run the following command:

```shell
$ docker/sdk
```

# Project Installation
To begin working with the Transfer Object (TO) project, please ensure you have [Docker](https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/install/) installed on your system.

Follow these steps to set up the project:

1. **Build Containers:**

```shell
$ docker/sdk build
```

2. **Run Container in Background:**

```shell
$ docker/sdk start
````

3. **Install Composer Dependencies:**

```shell
$ docker/sdk composer install
```

4. **Install CaptainHook:**
[CaptainHook](https://github.com/captainhookphp/captainhook) is a Git hook library for PHP projects.

```shell
$ docker/sdk hook-install
```

5. **Verify CaptainHook Installation:**

```shell
$ docker/sdk hook config:info
```

# Shell configuration

In order to add `docker/sdk` autocomplition and its alias `ds`:

1. Add to `~/.bashrc`, replacing `{project-path}` with your project path:

```shell
# source the composer autocompletion script
if [ -f {project-path}/docker/bash/sdk-autocomplete.sh ]; then
  source {project-path}/docker/bash/sdk-autocomplete.sh
fi

# ds alias
alias ds="docker/sdk"
```

2. Reload shell

```shell
$ source ~/.bashrc
```

3. Test alias autocompletion by typing `ds` followed by `<tab>`
4. Test full command autocompletion by typing `docker/sdk` followed by `<tab>`

# Debug

## Transfer Object

The TO generator might fail in the middle showing the error message. The process is sucessfull when all TOs are generated.
The TOs that was processed without errors are stay on `{path-to-generated-directory}/_tmp` preventing to break application with incomplete generation.

## Definition File

Each TO's dock block includes which defintiion file was used to generate it:

```php
/**
 * Specification:
 * - Class is automatically generated based on a definition file.
 * - To modify it, please update the corresponding definition file and run the generator again.
 *
 * Note: Do not manually edit this file, as changes will be overwritten.
 *
 * @see /doc/samples/config/transfer-generator/definition/customer.transfer.yml Definition file path.
 */
final class CustomerTransfer extends AbstractTransfer
```

it helps to find faster the nessesary definition file.

## Xdebug Configuration
Xdebug is disabled by default. 

To enable Xdebug, execute:

```shell
$ docker/sdk -x start
```

To enable Xdebug profiler, execute:

```shell
$ docker/sdk -xp build
```

Alternativelly Xdebug mode can be managed by `.env` 

```shell
XDEBUG_MODE=off
```

with following 

```shell
$ docker/sdk build
```

and 

```shell
$ docker/sdk start
```

