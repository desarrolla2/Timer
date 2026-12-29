# Timer

[![CI](https://github.com/desarrolla2/Timer/actions/workflows/ci.yml/badge.svg)](https://github.com/desarrolla2/Timer/actions/workflows/ci.yml)
[![Latest version](https://img.shields.io/packagist/v/desarrolla2/timer.svg)](https://packagist.org/packages/desarrolla2/timer)
[![Downloads](https://img.shields.io/packagist/dt/desarrolla2/timer.svg)](https://packagist.org/packages/desarrolla2/timer)

A small timer for PHP: mark points in your code and get the time and memory spent between them. No dependencies.

## Installation

```bash
composer require desarrolla2/timer
```

## Usage

```php
use Desarrolla2\Timer\Formatter\Human;
use Desarrolla2\Timer\Timer;

$timer = new Timer(new Human());

foreach ($operations as $operation) {
    $operation->run();
    $timer->mark('Finished '.$operation->name);
}

print_r($timer->getAll());
```

Creating the timer sets the first mark. Each mark is an array with:

| Key                       | Value                                              |
|---------------------------|----------------------------------------------------|
| `text`                    | the text you gave it                               |
| `time.raw`                | the Unix time, with microseconds                   |
| `time.from_start`         | time since the timer was created                   |
| `time.from_previous`      | time since the previous mark (`false` on the first) |
| `memory.raw`              | peak memory, in bytes                              |
| `memory.total`            | peak memory, formatted                             |
| `memory.from_start`       | peak memory gained since the timer was created     |
| `memory.from_previous`    | peak memory gained since the previous mark (`false` on the first) |

`mark()` returns the mark it has just made, and `getAll()` returns every mark.

## Formatters

- `Raw`, the default, returns seconds and bytes as numbers.
- `Human` returns text, such as `10ms`, `2m30s` or `3.91KB`.

For another format, implement `Desarrolla2\Timer\Formatter\FormatterInterface`.

## License

[MIT](LICENSE)
