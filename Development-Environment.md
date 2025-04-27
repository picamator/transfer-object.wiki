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
# source the autocompletion script
if [ -f ~/{project-path}/docker/sdk-autocomplete.sh ]; then
  source ~/{project-path}/docker/sdk-autocomplete.sh
fi

alias ds="docker/sdk"
```

2. Reload shell

```shell
$ source ~/.bashrc
```

3. Test alias autocompletion typing `ds` followed by `<tab>`
4. Test sdk autocompletion typing `docker/sdk` followed by `<tab>`

# Debug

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

