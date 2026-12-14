# PDFium fixes applied in this fork

Applied to every build by `steps/03-patch.sh`, in file name order.

| Patch | Problem | Fix |
|---|---|---|
| `0001-font-map-key-by-dict.patch` | `FPDFPage_GenerateContent` caches fonts by `BaseFont` + `Subtype` only. macOS Quartz writes several subsets of one font (e.g. Latin and Cyrillic `ArialMT`); after regeneration all of them use the first one's resource, so text is drawn with the wrong glyphs and the other subsets are dropped. | The cache key also includes the font dictionary's object number. |
| `0002-tounicode-first-codepoint.patch` | `FPDFText_LoadFont(..., cid=true)` builds `/ToUnicode` from a glyph → code point multimap, and the last code point wins. In Arial U+002D and U+00AD share a glyph, so "-" is extracted as a soft hyphen. | Keep the first (lowest) code point per glyph. |

Both patches are against branch `chromium/8206`.
