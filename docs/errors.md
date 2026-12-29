# Errors

Every exception of the package implements
`FrontMatterExceptionInterface`: catch it once around reading or writing a
document.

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

| Exception | Thrown when |
| --- | --- |
| `SyntaxError` | The block breaks the YAML subset |
| `UnsupportedSyntaxError` | The block is TOML |
| `UnexpectedTypeError` | A getter finds another type than it returns |
| `RenderError` | A value has no form in the chosen format |

They live in `Alto\FrontMatter\Exception`.

## Line and column

`SyntaxError::line()` and `column()` give the position of the error, from 1,
inside the block: line 1 is the first line after the opening fence.

```php
use Alto\FrontMatter\Exception\SyntaxError;
use Alto\FrontMatter\FrontMatter;

try {
    FrontMatter::fromString("---\ntitle: Hello\ntags: &shared [php]\n---\n");
} catch (SyntaxError $exception) {
    echo $exception->line(), ':', $exception->column(), "\n";
}
```

```text
2:7
```

Add the line of the opening fence to find the line in the document.

## Files

`fromFile()` throws `RuntimeException` when the file is missing or
unreadable. Catch this PHP exception separately or read the file yourself
and call `fromString()`.
