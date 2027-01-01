# The YAML subset the decoder reads

The decoder reads a strict subset of YAML, the part metadata needs, and types
values by the YAML 1.2 core schema. A construct outside the subset stops the
decoding with its line and column, so a value never changes meaning in
silence.

```php
use Alto\FrontMatter\FrontMatter;

$values = FrontMatter::parse(<<<'YAML'
title: Hello
weight: 007
ratio: 1.5e3
draft: false
reviewer: ~
published: 2026-07-08
tags: [php, alto]
YAML);

var_dump($values);
```

```text
array(7) {
  ["title"]=>
  string(5) "Hello"
  ["weight"]=>
  int(7)
  ["ratio"]=>
  float(1500)
  ["draft"]=>
  bool(false)
  ["reviewer"]=>
  NULL
  ["published"]=>
  string(10) "2026-07-08"
  ["tags"]=>
  array(2) {
    [0]=>
    string(3) "php"
    [1]=>
    string(4) "alto"
  }
}
```

`parse()` takes the content of a block without its fences.
`FrontMatter::fromString()` finds the block in a document first.

For files, `fromFile()` raises PHP's `RuntimeException` when the file is
missing or unreadable. To handle parsing and writing together, catch
`Alto\FrontMatter\Exception\FrontMatterExceptionInterface`. Here the
decoder reports the missing closing bracket in the YAML list.

```php
use Alto\FrontMatter\Exception\FrontMatterExceptionInterface;
use Alto\FrontMatter\FrontMatter;

$document = "---\ntitle: [unterminated\n---\n# Draft\n";

try {
    FrontMatter::fromString($document);
} catch (FrontMatterExceptionInterface $exception) {
    echo $exception::class, ': ', $exception->getMessage(), "\n";
}
```

```text
Alto\FrontMatter\Exception\SyntaxError: unterminated flow sequence, expected "]" at line 2, column 1
```

## The block

A block starts on the first line of the document, after an optional UTF-8
byte order mark, with `---` alone on its line. It ends at the next line
holding `---` or `...`. Spaces and tabs may follow a fence, and lines may end
with `\n` or `\r\n`.

A document without that first line, or whose block never closes, has no
front matter: `fromString()` returns empty metadata.

```php
use Alto\FrontMatter\FrontMatter;

var_dump(count(FrontMatter::fromString("---\ntitle: Draft\n")));
```

```text
int(0)
```

## Supported syntax

- Block mappings and sequences.
- Flow collections, such as `[a, b]` and `{name: Jane}`, so a JSON object is
  valid inside the fences.
- Plain, single-quoted, and double-quoted scalars, with Unicode escapes.
- Literal (`|`) and folded (`>`) block scalars.
- Comments.

## Scalar types

| Input | Value |
| --- | --- |
| `true`, `True`, `TRUE`, and the same for `false` | Boolean |
| `~`, `null`, `Null`, `NULL`, nothing | `null` |
| `42`, `+42`, `007` | Integer |
| `1.5`, `.5`, `1.5e3` | Float |
| `2026-07-08`, `yes`, `tRUe`, `1_000` | String |

Quote values that must stay strings. For example, the decoder converts
`007` to the integer `7` and keeps `"007"` as a three-character identifier.

## Check YAML syntax

The decoder reports the first unsupported construct as a `SyntaxError`.
Check the following when importing YAML from another tool.

- Tabs in indentation
- Anchors, aliases and merge keys
- Tags and directives
- Multiple documents and complex keys
- Duplicate keys
- Hexadecimal and octal integers, infinities, NaN and sexagesimal numbers

```php
use Alto\FrontMatter\Exception\SyntaxError;
use Alto\FrontMatter\FrontMatter;

try {
    FrontMatter::parse("title: Hello\ntitle: World\n");
} catch (SyntaxError $exception) {
    echo $exception->getMessage(), "\n";
}
```

```text
duplicate key "title" at line 2, column 1
```

Replace the construct with plain values. `line()` and `column()` start
at 1 inside the block. Add the opening fence's line number to `line()`
to find the line in the document.

## TOML blocks

A block fenced with `+++` is TOML. The decoder finds it and throws
`UnsupportedSyntaxError`: convert the block to YAML, or decode it with your
own [decoder](integration.md). The renderer writes TOML; see
[Write front matter](rendering.md).
