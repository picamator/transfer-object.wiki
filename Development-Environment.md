# Docker
Transfer Object (TO) repository includes development environemnt with Docker SDK shell script.

Running command bellow shows all availabile commands and arguments e.g. phpunit, phpstan etc.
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

# XDebug
Xdebug is truned off by default in order to turn it on:

1. Stop container
```shell
docker/sdk stop
```

2. Rebuild with option `-x`
```shell
docker/sdk -x build
```

3. Start container
```shell
docker/sdk start
```

