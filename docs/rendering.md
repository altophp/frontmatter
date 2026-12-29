# Write front matter as YAML, JSON, or TOML

Rendering writes metadata back: to create a document, or to update the block
of an existing one. `generate()` returns a complete document, fences and body
included:

```php
use Alto\FrontMatter\FrontMatter;

echo FrontMatter::generate(
    data: ['title' => 'Hello', 'tags' => ['php', 'alto']],
    body: "# Hello\n",
);
```

```markdown
---
"title": "Hello"
"tags":
  - "php"
  - "alto"
---
# Hello
```

`render()` returns the content of the block alone, ready to place between
fences.

## Formats

The third argument of `generate()`, or the second of `render()`, picks the
format:

```php
use Alto\FrontMatter\FrontMatter;
use Alto\FrontMatter\RenderFormat;

$data = ['title' => 'Hello', 'author' => ['name' => 'Jane']];

echo FrontMatter::render($data, RenderFormat::Json);
echo FrontMatter::render($data, RenderFormat::Toml);
```

```text
{
    "title": "Hello",
    "author": {
        "name": "Jane"
    }
}
"title" = "Hello"

["author"]
"name" = "Jane"
```

| Format | Fences | Values |
| --- | --- | --- |
| `RenderFormat::Yaml` (default) | `---` | Scalars, lists, maps, `null` |
| `RenderFormat::Json` | `---` | Scalars, lists, maps, `null` |
| `RenderFormat::Toml` | `+++` | Scalars, lists of scalars, maps |

YAML output quotes every key and string, so the decoder reads back the same
values.

## Limits and failures

- A value outside the format throws `RenderError`, and nothing is written:
  an object, `null` in TOML, or a list of maps in TOML.
- The decoder reads YAML and JSON blocks; a TOML block you render needs a
  decoder of your own to be read back.
