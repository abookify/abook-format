# Abook Format Specification

**Version**: 0.1 (Draft)
**Status**: Open for proposals
**License**: [CC BY-SA 4.0](LICENSE) (spec text) / your-choice for implementations
**Canonical URL**: https://github.com/abookify/abook-format

A lightweight open container format for bundling an audiobook with its ebook counterpart and word-level synchronization data. Designed to be simple, portable, and tooling-friendly — anyone can produce, consume, or extend it without specialized SDKs.

## Goals

- **Interoperable**: Any tool can open it. The container is ZIP; everything inside is JSON or HTML or standard audio.
- **Lossless**: Round-trip an audiobook + ebook + sync without quality loss.
- **Streamable**: Per-chapter independence — a reader can start at chapter 5 without loading 1–4.
- **Gracefully degraded**: Without sync data, it's still an audiobook + ebook. Without audio, an ebook. Without text, an audiobook.
- **No DRM**: This is a format for user-owned content. Tools that want DRM can layer their own envelope.

## Container

An `.abook` file is a **ZIP archive** with the `.abook` extension. Standard ZIP tools can open it. No compression is required for the audio (already compressed); JSON and HTML files SHOULD be deflated.

```
book.abook
├── manifest.json
├── text/
│   ├── chapter-001.html
│   ├── chapter-002.html
│   └── ...
├── audio/
│   ├── chapter-001.mp3
│   ├── chapter-002.mp3
│   └── ...
├── sync/
│   ├── chapter-001.json
│   ├── chapter-002.json
│   └── ...
└── cover.jpg      (optional)
```

Filenames inside the archive are case-sensitive and SHOULD use UTF-8 only when necessary (ASCII-safe names recommended for cross-platform compatibility).

## manifest.json

The manifest is the entry point. Readers MUST load `manifest.json` first and use its `chapters` array as the authoritative ordering.

```json
{
  "format": "abook",
  "version": 1,
  "title": "Frankenstein; or, The Modern Prometheus",
  "author": "Mary Wollstonecraft Shelley",
  "language": "en",
  "description": "The 1818 edition.",
  "created": "2026-04-12T00:00:00Z",
  "generator": "your-tool-name v0.1.0",
  "chapters": [
    {
      "index": 0,
      "title": "Letter 1",
      "text": "text/chapter-001.html",
      "audio": "audio/chapter-001.mp3",
      "sync": "sync/chapter-001.json",
      "duration_secs": 245.3,
      "word_count": 1204
    }
  ],
  "tts_voice": "en_US-lessac-high",
  "stt_model": "whisper-large-v3",
  "source": {
    "text_origin": "Project Gutenberg #84",
    "audio_origin": "LibriVox (read by Cori Samuel)"
  }
}
```

### Required fields

| Field | Type | Description |
|---|---|---|
| `format` | string | MUST be `"abook"` |
| `version` | integer | Format version. Currently `1`. |
| `title` | string | Work title |
| `chapters` | array | Ordered list of chapter objects |

### Optional fields

| Field | Type | Description |
|---|---|---|
| `author` | string | Primary author |
| `language` | string | BCP 47 language tag |
| `description` | string | Free-form description |
| `created` | string | ISO 8601 timestamp |
| `generator` | string | Tool name + version that produced this file |
| `tts_voice` | string | Voice identifier if audio was TTS-generated |
| `stt_model` | string | Model identifier if sync was STT-derived |
| `source` | object | Provenance for the text and audio inputs |

### Chapter objects

| Field | Type | Description |
|---|---|---|
| `index` | integer | Zero-based position in the ordered chapter list |
| `title` | string | Chapter title |
| `text` | string | Relative path to the text file (optional if audio-only) |
| `audio` | string | Relative path to the audio file (optional if text-only) |
| `sync` | string | Relative path to the sync file (optional) |
| `duration_secs` | number | Audio duration in seconds (optional) |
| `word_count` | integer | Text word count (optional) |

## Text Files (`text/*.html`)

Clean, semantic HTML. No external dependencies (no `<link>`, no `<script>`, no remote images). Minimal markup is encouraged but rich-text constructs (lists, blockquotes, emphasis) are permitted.

```html
<h1>Letter 1</h1>
<p>To Mrs. Saville, England.</p>
<p>St. Petersburgh, Dec. 11th, 17—.</p>
<p>You will rejoice to hear that no disaster has accompanied
the commencement of an enterprise which you have regarded
with such evil forebodings...</p>
```

### Word-level anchors

Each word that has corresponding sync data SHOULD be wrapped in a `<span>` with a `data-w` attribute containing the zero-based word index:

```html
<p><span data-w="0">You</span> <span data-w="1">will</span> <span data-w="2">rejoice</span>...</p>
```

The `data-w` attribute is optional. Readers that don't support sync render the HTML normally.

## Audio Files (`audio/*.*`)

One audio file per chapter. Acceptable formats:

| Format | Extension | Notes |
|---|---|---|
| MP3 | `.mp3` | Recommended default. 64–128 kbps for spoken word. |
| AAC / M4A | `.m4a` | Smaller files at equivalent quality |
| FLAC | `.flac` | Lossless; use when archival is the goal |
| Ogg Vorbis | `.ogg` | Royalty-free alternative |
| WAV | `.wav` | Uncompressed; large files |

Readers SHOULD support at least MP3. Other formats are optional.

## Sync Files (`sync/*.json`)

Word-level timestamp mapping. Compact array format to keep size down:

```json
{
  "format": "word_timestamps",
  "version": 1,
  "words": [
    [0.00, 0.25, "You"],
    [0.25, 0.52, "will"],
    [0.52, 1.10, "rejoice"],
    [1.10, 1.28, "to"],
    [1.28, 1.65, "hear"]
  ]
}
```

Each entry: `[start_seconds, end_seconds, "word"]`. Word indices map positionally to `data-w` attributes in the corresponding text file (entry 0 = `data-w="0"`).

### Paragraph-level sync (alternative)

For readers that only need paragraph-level highlighting:

```json
{
  "format": "paragraph_timestamps",
  "version": 1,
  "paragraphs": [
    [0.00, 12.5, 0, 45],
    [12.5, 28.3, 46, 102]
  ]
}
```

Each entry: `[start_secs, end_secs, first_word_index, last_word_index]`.

Both formats MAY coexist (e.g., a `.json` file with both `words` and `paragraphs` arrays). Readers use whichever they support.

## Cover Art (`cover.jpg` or `cover.png`, optional)

A single cover image at the root of the archive. JPEG or PNG. No required dimensions; 600×900 px is a reasonable default.

## Size Estimates

For a typical novel (~80,000 words, ~10 hours audio):

| Component | Size |
|---|---|
| Text (HTML) | ~500 KB |
| Audio (64 kbps MP3) | ~280 MB |
| Sync (word-level JSON) | ~2 MB |
| manifest.json | ~5 KB |
| **Total** | **~283 MB** |

Sync data is negligible compared to the audio.

## MIME Type

The proposed media type is `application/vnd.abook+zip`. Registration with IANA is planned once the format reaches a stable release.

## Versioning

The `version` field in both `manifest.json` and sync files is an integer. Breaking changes increment the version. Readers SHOULD reject manifests with unknown versions and report a clear error.

The current format version is `1`.

## Design Principles

1. **ZIP-based**: Any tool can open it.
2. **JSON for metadata and sync**: Human-readable, easy to generate and parse.
3. **HTML for text**: Renderable in any browser or webview.
4. **Graceful degradation**: Each component is independently useful.
5. **No DRM**: Open format for user-owned content.
6. **Streamable chapters**: Each chapter is independent.

## Relationship to other formats

| Format | Purpose | Why Abook is different |
|---|---|---|
| EPUB 3 | Ebook with optional media overlays | EPUB3 supports audio sync via SMIL, but tooling is sparse and consumer support is uneven. Abook simplifies to JSON. |
| M4B | Audiobook chapter container (Apple-derived) | Audio-only; no text or sync. |
| AAX | Audible's DRM'd audiobook | Proprietary, DRM-encumbered, audio-only. |
| OPDS | Catalog protocol | Catalog, not a file format. Complementary, not competitive. |

## Contributing

Proposals, schema improvements, and reference implementations are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the process.
