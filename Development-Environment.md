# Docker
The Transfer Object (TO) repository includes Docker with a container named `transfer-object-php`.

In order to start work with TO please install [Docker](https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/install/) first.

# Project Installation
1. Build Containers

```shell
docker compose build
````

2. Run container in background

```shell
docker compose up -d
````

3. Install composer's dependencies

```shell
docker exec -i transfer-object-php-8.4 composer install
````

4. Install [CaptainHooks](https://github.com/captainhookphp/captainhook)
```shell
docker exec -i transfer-object-php-8.4 composer captainhook install --only-enabled --run-mode=docker --run-exec="docker exec -i transfer-object-php-8.4
````

5. Check installed CaptainsHooks

```shell
docker exec -i transfer-object-php-8.4 composer captainhook config:info
````

# PHPUnit
[PHPUnit](https://github.com/sebastianbergmann/phpunit) runs automatically as a pre-commit hook.
To start it manually, the following commands should be executed.

```shell
docker exec -i transfer-object-php-8.4 composer phpunit
````

# PHPStan
[PHPStan](https://github.com/phpstan/phpstan) runs as a pre-commit hook. To start it manually, the following commands should be executed.

```shell
docker exec -i transfer-object-php-8.4 composer phpstan
````

# Generate internally used TOs

```shell
docker exec -i transfer-object-php-8.4 composer generate-transfer -- -c /home/transfer/transfer-object/config/generator.yml
```

# Generate Samepls TOs

```shell
docker exec -i transfer-object-php-8.4 composer generate-transfer -- -c /home/transfer/transfer-object/doc/Samples/config/generator.yml
```
