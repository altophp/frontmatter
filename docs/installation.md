# Installation

ALTO Front Matter needs PHP 8.4 or later, with no extension and no other
Composer package.

## Requirements

- PHP 8.4 or later.

## Install the package

```bash
composer require alto/frontmatter
```

## Verify

```bash
composer show alto/frontmatter
```

Then read one value:

```php
use Alto\FrontMatter\FrontMatter;

echo FrontMatter::fromString("---\nstatus: ready\n---\n")->getString('status');
```

```text
ready
```

When this works, continue with [Getting started](getting-started.md).
