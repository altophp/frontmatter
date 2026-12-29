# Inject the decoder and renderer

The static `FrontMatter` class holds one decoder and one renderer. In a
service container, inject them through their interfaces instead, to replace
or decorate them:

```php
use Alto\FrontMatter\Decoder;
use Alto\FrontMatter\DecoderInterface;
use Alto\FrontMatter\Renderer;
use Alto\FrontMatter\RendererInterface;
use Alto\FrontMatter\RenderFormat;

final class MetadataNormalizer
{
    public function __construct(
        private DecoderInterface $decoder,
        private RendererInterface $renderer,
    ) {}

    public function normalize(string $yaml): string
    {
        return $this->renderer->render($this->decoder->decode($yaml), RenderFormat::Yaml);
    }
}

$normalizer = new MetadataNormalizer(new Decoder(), new Renderer());

echo $normalizer->normalize("title: Hello\ntags: [php]\n");
```

```text
"title": "Hello"
"tags":
  - "php"
```

- `DecoderInterface::decode(string $yaml): array` decodes a block without its
  fences.
- `RendererInterface::render(array $data, RenderFormat $format): string`
  writes the content of a block.
- `RendererInterface::document(array $data, string $body, RenderFormat $format): string`
  writes a complete document.

`Decoder` and `Renderer` are the implementations `FrontMatter` uses. The
static class always uses them: to read a document with another decoder,
call that decoder on the block yourself.
