# Docker
The Transfer Object (TO) repository includes Docker with a container named `transfer-object-php`.
Shell script `docker/sdk` wrap up nessesary commands.

To see all available Docker SDK arguments, please run
```shell
docker/sdk
```

# Project Installation
In order to start work with TO please install [Docker](https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/install/) first.

1. Build Containers
```shell
docker/sdk build
```

2. Run container in background
```shell
docker/sdk start
````

3. Install composer's dependencies

```shell
docker/sdk composer install
```

4. Install [CaptainHooks](https://github.com/captainhookphp/captainhook)
```shell
docker/sdk hook-install
```

5. Check installed CaptainsHooks
```shell
docker/sdk hook config:info
```

# PHPUnit
[PHPUnit](https://github.com/sebastianbergmann/phpunit) runs automatically as a pre-commit hook.
To start it manually, the following commands should be executed.

```shell
docker/sdk phpunit
```

# PHPStan
[PHPStan](https://github.com/phpstan/phpstan) runs as a pre-commit hook. To start it manually, the following commands should be executed.

```shell
docker/sdk phpstan
```

# Generate internally used TOs
```shell
docker/sdk to-generate
```

# Generate Samepls TOs
```shell
docker/sdk to-samples-generate
```
