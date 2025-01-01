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

# Xdebug Configuration
Xdebug is disabled by default. To enable Xdebug, follow these steps:

1. **Stop Container:**

```shell
$ docker/sdk stop
```

2. **Rebuild with Xdebug Enabled:**
```shell
$ docker/sdk -x build
```

3. **Start the Container:**

```shell
$ docker/sdk start
```

