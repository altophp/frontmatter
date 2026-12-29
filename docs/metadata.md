# Read typed values

The decoder reads `3` as an integer and `true` as a boolean. Typed getters
check the decoded value and throw `UnexpectedTypeError` on a type mismatch.
A missing key or a null value returns the default.

```php
use Alto\FrontMatter\Exception\UnexpectedTypeError;
use Alto\FrontMatter\FrontMatter;

$metadata = FrontMatter::fromString("---\ntitle: Hello\nweight: 3\n---\n");

echo $metadata->getInt('weight'), "\n";
echo $metadata->getInt('order', 0), "\n";

try {
    $metadata->getInt('title');
} catch (UnexpectedTypeError $exception) {
    echo $exception->getMessage(), "\n";
}
```

```text
3
0
Front matter key "title" is string, expected an integer
```

## Getters

Each getter takes the key and a default, `null` unless you pass one:

| Getter | Returns | Also accepts |
| --- | --- | --- |
| `getString()` | `string` | Integers and floats, as strings |
| `getInt()` | `int` | Nothing else |
| `getFloat()` | `float` | Integers, as floats |
| `getBoolean()` | `bool` | Nothing else |

A key whose value is `null` (`~`, `null`, or empty) returns the default, as a
missing key does. A string never becomes a number: quote `'3'` and
`getInt()` throws.

## Untyped access

- `get(string $key, mixed $default = null)`: the value as decoded, or the
  default.
- `all()`: every key and value, as an array.
- `all(string $key)` returns the array at a key or `[]` for a missing or null
  value. Any other type throws `UnexpectedTypeError`.
- `has(string $key)`: `true` when the key exists, even with a `null` value.
- `keys()`: the keys, in document order.

`Metadata` is countable and iterable over its keys and values. Getters read
top-level keys: reach a nested value through `all()`, as in
`$metadata->all('author')['name']`.

## Enums

`getEnum()` takes a backed enum class and returns its case:

```php
use Alto\FrontMatter\FrontMatter;

enum Status: string
{
    case Draft = 'draft';
    case Published = 'published';
}

$metadata = FrontMatter::fromString("---\nstatus: published\n---\n");

var_dump($metadata->getEnum('status', Status::class));
var_dump($metadata->getEnum('visibility', Status::class, Status::Draft));
```

```text
enum(Status::Published)
enum(Status::Draft)
```

A mismatched backing type or an unknown enum value throws `UnexpectedTypeError`.

## Dates

The decoder keeps dates as strings. `getDate()` turns one into a
`DateTimeImmutable` when you ask for it:

```php
use Alto\FrontMatter\FrontMatter;

$metadata = FrontMatter::fromString("---\npublished: 2026-07-08\n---\n");

echo $metadata->get('published'), "\n";
echo $metadata->getDate('published')->format('l j F Y'), "\n";
```

```text
2026-07-08
Wednesday 8 July 2026
```

`getDate()` accepts five absolute forms. The original string remains
available through `get()` and `getString()`.

| Example | Time zone |
| --- | --- |
| `2026-07-08` | PHP default, at midnight |
| `2026-07-08 14:30` | PHP default, with zero seconds |
| `2026-07-08 14:30:45` | PHP default |
| `2026-07-08T14:30:45+02:00` | Supplied offset |
| `2026-07-08T12:30:45Z` | UTC |

Use two digits for each month, day, hour, minute and second. Relative
expressions such as `tomorrow`, incomplete dates, impossible dates and
fractional seconds throw `UnexpectedTypeError`. A missing key returns the
supplied default or `null`.

## Position in the document

`sourceOffset()` and `sourceLength()` give the position of the block in
bytes, both fences included. The offset is 0, or 3 after a UTF-8 byte order
mark. Without a block, both are 0.
