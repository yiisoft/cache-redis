# Internals

> The tests use a connection to a running Redis cluster. If you are not using Docker, you must start the cluster
> yourself before running the tests.

## Testing in Docker

### Prepare

```shell
# {{ v }} = 8.0, 8.1, 8.2. Default PHP 8.1
make build v=8.1
```

### Unit testing

```shell
# {{ v }} = 8.0, 8.1, 8.2. Default PHP 8.1
make test v=8.1

# With code coverage report (coverage.xml)
make test v=8.1 coverage=1
```

### Mutation testing

```shell
# {{ v }} = 8.0, 8.1, 8.2. Default PHP 8.1
make mutation-test v=8.0
```

## Unit testing

The package is tested with [PHPUnit](https://phpunit.de/). To run tests:

```shell
./vendor/bin/phpunit
```

## Mutation testing

The package tests are checked with [Infection](https://infection.github.io/) mutation framework. To run it:

```shell
./vendor/bin/infection
```

## Static analysis

The code is statically analyzed with [PHPStan](https://phpstan.org/). To run static analysis:

```shell
./vendor/bin/phpstan
```

## Code style

Use [Rector](https://github.com/rectorphp/rector) to make codebase follow some specific rules or
use either newest or any specific version of PHP:

```shell
./vendor/bin/rector
```

## Dependencies

Use [Composer Dependency Analyser](https://github.com/shipmonk-rnd/composer-dependency-analyser) to detect unknown,
shadow, and unused [Composer](https://getcomposer.org) dependencies:

```shell
./vendor/bin/composer-dependency-analyser
```
