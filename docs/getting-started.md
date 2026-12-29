# Getting started

This tour reads a blog post: its metadata, typed values, and the body after
the block.

## Read the metadata

Save this script as `post.php` next to `vendor/`, then run `php post.php`:

```php
<?php

require __DIR__.'/vendor/autoload.php';

use Alto\FrontMatter\FrontMatter;

$post = <<<'MARKDOWN'
---
title: Hello World
draft: false
tags: [php, alto]
author:
  name: Jane
---
# Hello World

First paragraph.
MARKDOWN;

$metadata = FrontMatter::fromString($post);

echo implode(', ', $metadata->keys()), "\n";
```

```text
title, draft, tags, author
```

`fromString()` takes the content of the document. `fromFile()` takes a path
and reads the file for you.

## Read typed values

Each getter returns one type, and takes a default for a missing key:

```php
// Continued from the previous snippet.

echo $metadata->getString('title'), "\n";
var_dump($metadata->getBoolean('draft'));
echo implode(', ', $metadata->all('tags')), "\n";
echo $metadata->all('author')['name'], "\n";
echo $metadata->getInt('weight', 10), "\n";
```

```text
Hello World
bool(false)
php, alto
Jane
10
```

[Read front matter](metadata.md) lists every getter.

## Read the body

The metadata keeps the position of the block in the document, so the body
is what follows it:

```php
// Continued from the previous snippet.

echo substr($post, $metadata->sourceOffset() + $metadata->sourceLength());
```

```markdown
# Hello World

First paragraph.
```

Positions count bytes of the string you passed: slice that same string.
