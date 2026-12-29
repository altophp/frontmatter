<h1 align="center">
  <a href="https://altophp.com/frontmatter">
    <img src=".github/alto-frontmatter.svg" alt="ALTO Front Matter">
  </a>
</h1>

Fast front matter extraction and strict YAML-subset decoding for PHP.

<p align="center">
  <img alt="PHP Version" src="https://img.shields.io/badge/PHP-8.4%2B-00B7FF?logoColor=00B7FF&amp;labelColor=050608">
  <img alt="CI" src="https://img.shields.io/github/actions/workflow/status/altophp/frontmatter/CI.yml?branch=main&amp;label=Tests&amp;labelColor=050608&amp;color=00B7FF">
  <a href="https://packagist.org/packages/alto/frontmatter"><img alt="Packagist" src="https://img.shields.io/packagist/v/alto/frontmatter?label=Packagist&amp;labelColor=050608&amp;color=00B7FF"></a>
  <img alt="License" src="https://img.shields.io/github/license/altophp/frontmatter?label=License&amp;labelColor=050608&amp;color=00B7FF">
  <a href="https://github.com/sponsors/smnandre"><img alt="GitHub Sponsors" src="https://img.shields.io/github/sponsors/smnandre?logo=githubsponsors&amp;logoColor=00B7FF&amp;label=%20Sponsor&amp;labelColor=050608&amp;color=00B7FF"></a>
</p>

ALTO Front Matter reads the metadata block at the top of a Markdown or text
document and gives typed access to its values. Its decoder reads a strict
subset of YAML, with no dependency, and reports the line and column of the
first construct it rejects. It also writes metadata as YAML, JSON, or TOML.

## Installation

```bash
composer require alto/frontmatter
```

ALTO Front Matter requires PHP 8.4 or later and has no runtime dependencies.

## Quick Start

```php
use Alto\FrontMatter\FrontMatter;

$document = <<<'MARKDOWN'
---
title: Hello World
draft: false
tags: [php, alto]
---
# Hello World
MARKDOWN;

$metadata = FrontMatter::fromString($document);

echo $metadata->getString('title'), "\n";
var_dump($metadata->getBoolean('draft'));
echo substr($document, $metadata->sourceOffset() + $metadata->sourceLength()), "\n";
```

```text
Hello World
bool(false)
# Hello World
```

## Documentation

- [Installation](docs/installation.md)
- [Getting started](docs/getting-started.md)
- [Read front matter](docs/metadata.md): typed getters, defaults, enums, dates
- [Write front matter](docs/rendering.md): YAML, JSON, and TOML output
- [Supported YAML](docs/decoding.md): the YAML the decoder accepts
- [Use a container](docs/integration.md)
- [Errors](docs/errors.md)

## Contributing

Contributions of all kinds are welcome. Visit the
[project on GitHub](https://github.com/altophp/frontmatter) to
[report a bug](https://github.com/altophp/frontmatter/issues/new),
[suggest a feature](https://github.com/altophp/frontmatter/issues/new), or
[open a pull request](https://github.com/altophp/frontmatter/pulls).

Before submitting code, run:

```bash
# Runs PHP CS Fixer, PHPStan, and PHPUnit
composer qa
```

Changes to public behavior should include tests and documentation.

Run `composer coverage` separately to enforce the 100% line-coverage floor.

## Support

ALTO Front Matter is open source and independently maintained by
[Simon André](https://smnandre.dev). If it is useful to your work, you can
support its continued development through
[GitHub Sponsors](https://github.com/sponsors/smnandre).

Sharing the package or
[starring it on GitHub](https://github.com/altophp/frontmatter) also helps.

## License

ALTO Front Matter is released by [ALTO PHP](https://altophp.com) under the
[MIT License](LICENSE).
