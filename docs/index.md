# ALTO Front Matter

ALTO Front Matter reads the metadata block at the top of a Markdown or text
document and gives typed access to its values. Its decoder reads a strict
subset of YAML, with no dependency, and reports the line and column of the
first construct it rejects.

```php
use Alto\FrontMatter\FrontMatter;

$document = <<<'MARKDOWN'
---
title: Release notes
weight: 3
---
# Release notes
MARKDOWN;

$metadata = FrontMatter::fromString($document);

echo $metadata->getString('title'), "\n";
echo $metadata->getInt('weight'), "\n";
```

```text
Release notes
3
```

The package also writes metadata back, as YAML, JSON, or TOML.

## Documentation

- [Installation](installation.md): requirements, install, verify.
- [Getting started](getting-started.md): read a document, its typed values,
  and its body.
- [Read front matter](metadata.md): typed getters, defaults, enums, and dates.
- [Write front matter](rendering.md): write metadata as YAML, JSON, or TOML.
- [Supported YAML](decoding.md): the YAML the decoder accepts, and how it types
  values.
- [Use a container](integration.md): the decoder and renderer interfaces.
- [Errors](errors.md): the exceptions and what raises them.
