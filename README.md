# xml

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency XML 1.0 toolkit: a pull event stream (`XmlReader`), flat-arena DOM (`XmlDoc` with `I32` node indices), `std.io` streaming reader/writer (`XmlStreamReader` / `XmlStreamWriter`), and a strict-escaping writer (`XmlWriter`). Requires **Lin `>=0.22.0`**.

### Features

- **Pull-based `XmlReader`**: emits one `XmlEvent` at a time (`XmlDecl`, `StartElement`, `EndElement`, `Text`, `Cdata`, `Comment`, `ProcessingInstruction`, `Eof`) with zero whole-tree memory retention; only the open-element name stack (bounded by `maxDepth`) is kept. `Next` returns a sticky structured error after a fatal parse failure.
- **Flat-arena `XmlDoc` DOM**: all nodes live in `List[XmlNode]` and attributes in `List[XmlAttrEntry]`; parent/child/sibling/attribute links are `I32` indices (`NO_NODE = -1`, `NO_ATTR = -1`, `DOC_NODE = 0`). Query helpers: `GetAttribute`, `GetAttributeOr`, `Attributes`, `ChildNodes`, `ChildElements`, `TextContent`, `FindChild`, `FindChildren`, `NodeAt`, `AttributeCount`, `NodeCount`.
- **Strict-escaping `XmlWriter`**: `WriteDeclaration`, `StartElement`, `EmptyElement`, `EndElement`, `WriteText`, `WriteCdata`, `WriteComment`, `WriteProcessingInstruction`, `Finish`. It validates XML names, UTF-8/XML characters, duplicate attributes, attribute order/state, depth, attribute count, and output byte budget before appending.
- **Security iron rule (XXE / Billion Laughs hardened by construction)**: `<!DOCTYPE` and `<!ENTITY` are **never processed**; encountering either returns `.UnsupportedEntity`. Any non-predefined named entity (`&xxe;`, `&nbsp;`, `&lol;`, ...) also returns `.UnsupportedEntity`. No external DTD, file, HTTP, parameter entity, or entity-expansion path exists. Only the five XML 1.0 predefined entities (`&lt; &gt; &amp; &apos; &quot;`) and numeric character references (`&#...;` / `&#x...;`) are decoded.
- **Strict well-formedness & UTF-8 validation**: rejects invalid/overlong UTF-8, encoded surrogates, NUL/control characters outside XML 1.0 `Char`, malformed tags, duplicate attributes, raw `<` in attribute values, `]]>` in text, `--` in comments, multiple roots, text outside the root, malformed/out-of-order XML declarations, and non-UTF-8 encodings (`.UnsupportedEncoding`). Line endings CRLF/CR normalize to LF; attribute values normalize literal tab/LF/CR to spaces and preserve character references.
- **Hard resource budgets (`XmlLimits`)**: defaults `maxDepth = 128`, `maxAttributes = 256`, `maxBytes = 32 MiB` (`33554432`). Enforced before depth push, attribute append, DOM allocation/parse, and writer output append. Boundary `limit` passes and `limit + 1` returns `.LimitExceeded`.
- **Structured errors**: `XmlError { kind: XmlErrorKind; message: String }`; `ToString` always starts with `"xml: "` (e.g. `xml: unsupported entity or DTD: ...`). No raw `! String` errors.
- **Pure Lin, zero dependencies**: only language built-ins (`core.simd.U8x16`, `core.bits`, `core.mem`, all pointer blocks annotated with `// SAFETY:`); no `std.ffi`/`core.ffi`/`@Extern`/`@Link`, no global mutable caches, no atomic spin locks. Read-only parsed `XmlDoc` values are safe to share across coroutines; concurrent parsing uses independent readers.

### Installation

Requires **Lin `>=0.22.0-rc.1`**.

```toml
[dependencies]
"lin-community/xml" = "0.1.5"
```

```bash
lin fetch
```

### Quick Start

```lin
import xml

pub fun Demo() {
	// Parse once into a flat-arena DOM (SAX-style reader also available).
	let doc = match xml.Parse("<?xml version=\"1.0\"?><catalog id=\"c1\"><item>Tom &amp; Jerry</item></catalog>") {
		.Ok(d) => d
		.Err(e) => {
			Println(e.ToString())
			return
		}
	}
	Println(doc.GetAttributeOr(doc.root, "id", "")) // c1
	match doc.FindChild(doc.root, "item") {
		.Some(item) => Println(doc.TextContent(item)) // Tom & Jerry
		.None => {}
	}

	// Pull events without building a tree.
	match xml.ReadEvents("<r a=\"1\">hi</r>") {
		.Ok(events) => Println(events.Len().ToString())
		.Err(e) => Println(e.ToString())
	}

	// Strict writer: escaping and budgets are automatic.
	var w = xml.XmlWriter.New()
	match w.WriteXmlDecl() {
		.Ok(_) => {}
		.Err(e) => {
			Println(e.ToString())
			return
		}
	}
	match w.StartElement("root", [xml.Attr("id", "a\"b")]) {
		.Ok(_) => {}
		.Err(e) => {
			Println(e.ToString())
			return
		}
	}
	match w.WriteText("x < y & z") {
		.Ok(_) => {}
		.Err(e) => {
			Println(e.ToString())
			return
		}
	}
	match w.EndElement() {
		.Ok(_) => {}
		.Err(e) => {
			Println(e.ToString())
			return
		}
	}
	match w.Finish() {
		.Ok(out) => Println(out) // <?xml version="1.0" encoding="UTF-8"?><root id="a&quot;b">x &lt; y &amp; z</root>
		.Err(e) => Println(e.ToString())
	}
}
```

### Public API

- `errors.lin`: `XmlErrorKind { InvalidSyntax, UnexpectedEof, MismatchedTag, DuplicateAttribute, InvalidAttribute, InvalidName, InvalidCharacter, InvalidUtf8, UnsupportedEntity, UnsupportedEncoding, LimitExceeded, InvalidLimits }`; `XmlError` (`New`, typed constructors, `Kind`, `ToString` with `"xml: "` prefix).
- `limits.lin`: `DEFAULT_MAX_DEPTH = 128`, `DEFAULT_MAX_ATTRIBUTES = 256`, `DEFAULT_MAX_BYTES = 33554432`; `XmlLimits` (`Default`, `New(maxDepth, maxAttributes, maxBytes)`, `IsValid`).
- `types.lin`: `XmlAttribute { name, value }`; `Attr(name, value)`.
- `scanner.lin`: `IsXmlChar`, `IsNameStart`, `IsNameChar`, `IsXmlSpace`, `ValidateXmlBytes`, `ValidateXmlValue`, `ScanName`, `ValidateName`, `LabelName`, `MatchesLiteral`, `AsciiLowerByte`, `AsciiEqualIgnoreCase`, `IsEncName`, `AppendCodepoint`.
- `entities.lin`: `NormalizeNewlines`; internal `DecodeEntityRef` / `PutCodepointToBuffer`.
- `reader.lin` / `reader_tags.lin`: `XmlEvent` variants (`XmlDecl`, `StartElement`, `EndElement`, `Text`, `Cdata`, `Comment`, `ProcessingInstruction`, `Eof`); `XmlDeclInfo`; `XmlReader` (`New`, `NewWith`, `Limits`, `Depth`, `Position`, `Declaration`, `Next`); `ReadEvents`, `ReadEventsWith`.
- `slice_reader.lin`: zero-alloc streaming `Slice[U8]` tokenizer: `XmlSliceTokenKind`, `XmlSliceToken`, `XmlSliceReader` (`New`, `NewWith`, `Limits`, `Depth`, `Position`, `Next`) (added in `0.1.5`).
- `arena.lin`: `NO_NODE`, `NO_ATTR`, `DOC_NODE`; `XmlNodeKind { Document, Element, Text, Cdata, Comment, ProcessingInstruction }`; `XmlNode`, `XmlAttrEntry`, `XmlDoc` (`New`, `NewWith`, `Parse`, `ParseWith`, `ParseSlice`, `ParseSliceWith`, `RootIndex`, `NodeCount`, `NodeAt`, `AttributeCount`, `Attributes`, `GetAttribute`, `GetAttributeOr`, `ChildNodes`, `ChildElements`, `TextContent`, `FindChild`, `FindChildren`, `ToXml`, `ToXmlInto`).
- `writer.lin`: `EscapeText`, `EscapeTextInto`, `EscapeAttributeValue`, `EscapeAttributeValueInto`; `XmlWriter` (`New`, `NewWith`, `WriteXmlDecl`, `WriteDeclaration`, `StartElement`, `StartElementNoAttrs`, `EmptyElement`, `EmptyElementNoAttrs`, `EndElement`, `EndElementNamed`, `WriteText`, `WriteCdata`, `WriteComment`, `WriteProcessingInstruction`, `WriteInto`, `Finish`).
- `stream.lin`: `XmlStreamReader[R]` (`New`, `NextEvent`) and `XmlStreamWriter[W]` (`New`, `StartElement`, `Text`, `EndElement`, `Finish`) for `std.io` streaming (added in `0.1.2`).
- `xml.lin`: top-level `Parse`, `ParseWith`, `ParseSlice`, `ParseSliceWith`, `ToXml`, `ToXmlInto`.

### Performance Benchmarks (`0.1.5`)

Measured on Apple M6 (`aarch64-macos`), `Lin 0.22.0-rc.1 --opt speed` vs `0.1.4` baseline, Python 3.15 `xml.etree.ElementTree` (C Expat), and Go `1.27.5` `encoding/xml`:

- **Key `0.1.5` improvements**:
  - Cross-platform `core.simd.U8x16` vectorized scanning (NEON / SSE2 / WASM SIMD128) for 64-byte unrolled UTF-8/XML1.0 character validation, `<`/`&`/`\r`/`]` text scanning, attribute scanning, comments (`--`), CDATA (`]]>`), and escaping.
  - Zero-copy `String` slicing in `XmlReader` (eliminates per-node/per-attr `String.FromBytes` & linear name interning), direct `mem.Equal` end-tag matching, reusable entity decode buffer, fused single-pass validate-and-escape `List[U8]` writer.
  - Additive zero-alloc APIs (`0 breaking`): `XmlSliceReader`, `ParseSlice`, `ParseSliceWith`, `EscapeTextInto`, `EscapeAttributeValueInto`, `XmlDoc.ToXmlInto`, `ToXmlInto`, `XmlWriter.WriteInto`.

| Benchmark | `xml 0.1.4` | `xml 0.1.5` | Speedup | Notes |
| --- | ---: | ---: | ---: | --- |
| `BenchParseTextHeavy64KBXml` | `107.2 us` (`568.8 MB/s`) | **`21.0 us`** (`2.83 GB/s`) | **5.10×** | 12 allocs |
| `BenchParseDense64KBXml` | `4.8 ms` (`16.9 MB/s`, `5994 allocs`) | **`1.6 ms`** (`50.9 MB/s`, `1460 allocs`) | **3.00×** | 4.11× fewer allocs |
| `BenchParse64KBXml` | `703.4 us` (`85.4 MB/s`, `1033 allocs`) | **`264.6 us`** (`227.0 MB/s`, `124 allocs`) | **2.66×** | 8.33× fewer allocs |
| `BenchParseSmallXml` | `11.7 us` (`10.8 MB/s`) | **`5.6 us`** (`22.5 MB/s`) | **2.09×** | — |
| `BenchWrite64KBXml` | `3.1 ms` (`26.6 MB/s`) | **`1.5 ms`** (`53.0 MB/s`) | **2.07×** | 9 allocs |
| `BenchReader64KBXml` | `3.1 ms` (`25.9 MB/s`) | **`1.6 ms`** (`50.5 MB/s`) | **1.94×** | — |
| `BenchEscapeText1KB` | `14.9 us` (`138.5 MB/s`) | **`8.1 us`** (`255.8 MB/s`) | **1.84×** | — |
| 1 MiB XML (`Parse` full DOM) | `27.99 ms` (`35.7 MB/s`) | **`10.75 ms`** (`93.1 MB/s`) | **2.60×** | **1.14× faster than Python C Expat** (`12.25 ms`, `81.7 MB/s`) & **1.15× faster than Go `encoding/xml`** (`12.34 ms`) |
| 1 MiB XML (`XmlReader`) | `33.29 ms` (`30.0 MB/s`) | **`10.30 ms`** (`97.1 MB/s`) | **3.23×** | **1.20× faster than Go `encoding/xml`** |
| 1 MiB XML (`XmlSliceReader` zero-alloc) | — | **`9.17 ms`** (`109.1 MB/s`) | — | **1.35× faster than Go `encoding/xml` & C Expat** |
| 1 MiB XML (`ToXmlInto`, 0-byte diff) | `18.81 ms` (`53.2 MB/s`) | **`10.64 ms`** (`94.0 MB/s`) | **1.77×** | **2.44× faster than Python `ET.tostring`** (`25.97 ms`, `36.2 MB/s`) |

### Validation Coverage

- **Golden & functional**: canonical `Parse` → `ToXml` golden outputs (declarations, self-closing, nested mixed content, entities, Unicode/CJK, attributes with quotes/tabs/newlines, comments, PI, CDATA, CRLF normalization, namespaced-prefixed opaque names); reader event sequence/state/declaration accessors; sticky errors; DOM query helpers and out-of-range safety; all public writer methods and escape helpers; writer state/name/attribute/comment/CDATA/PI/NUL/UTF-8/budget rejections; `XmlErrorKind` formatting and `XmlLimits.Default`; BOM + single-quoted declaration; `xml-stylesheet` PI.
- **Malformed / UTF-8 matrix**: empty/whitespace-only input, unclosed tags, mismatched/crossed tags, multiple roots, text outside root, duplicate/unquoted/malformed attributes, raw `<` in attributes, broken self-close, `]]>` in text, `--` in comments, unterminated comments/CDATA, CDATA outside root, bad XML declarations, unsupported encoding, malformed entity references, invalid numeric refs (NUL/surrogate/out-of-range), invalid UTF-8 lead/continuation/overlong/surrogate/truncated bytes, and NUL/control characters.
- **Differential / consistency**: `TestDiffEscapeFastVsNaive` compares the slice-based `EscapeText` / `EscapeAttributeValue` paths against 30-line per-byte naive reference escapers over 300 seeded strings (ASCII/Unicode/controls/special chars). `TestDiffReaderDomWriterConsistency` generates 120 seeded multi-shape XML documents and asserts `EventsSignature(ReadEvents(src)) == DocSignature(Parse(src))`, DOM write/reparse structural equality, and canonical idempotent `ToXml` (`ToXml(Parse(ToXml(doc))) == ToXml(doc)`).
- **Adversarial matrix**: 100-level nesting parse/roundtrip; default `maxDepth = 128` pass / 129 fail, custom `8` pass / `9` fail, `maxDepth = 0` rejects, self-closing depth counted, 5,000-level nesting rejected; Billion Laughs entity-bomb variants rejected as `.UnsupportedEntity`; XXE `file://`/`http://`/public/parameter/direct `<!ENTITY>` rejected; unknown/huge named entities rejected; `maxAttributes = 256` pass / 257 fail, custom 2 pass / 3 fail, 0 rejects attrs; `maxBytes` exact-length pass / length − 1 fail, `maxBytes = 0` rejects input, negative limits reject as `.InvalidLimits`; 128 KiB attribute roundtrip, truncated 100 KB attribute, raw `<` deep in 50 KB attribute with concise error, entity in huge attribute.
- **Stress & concurrency**: 24 repeated parses + serializations of a 64 KiB row-heavy document with roundtrip checks; ~256 KiB / 2,830-row parse + DOM traversal + roundtrip; 3,000 small-document parses; 8-coroutine shared read-only `XmlDoc` reads + periodic independent parse/error-injection/serialization race test. Full `lin test --no-cache --race .` passes (including 3 consecutive runs).

### Known Limitations

- **XML 1.0 + UTF-8 only**: no XML 1.1 and no encoding conversion; any declaration encoding other than UTF-8 returns `.UnsupportedEncoding`.
- **DTD/entity support is intentionally absent (XXE / Billion Laughs hardness)**: `<!DOCTYPE`, `<!ENTITY`, and all non-predefined named entity references return `.UnsupportedEntity`; there is no DTD parser, external entity loader, parameter-entity path, or expansion budget to tune. This is a hard security boundary, not a toggle. Predefined entities and numeric character references work normally.
- **No namespace/XSD/XPath/XSLT layer**: `xmlns` is treated as an ordinary attribute and qualified names (e.g. `ns:tag`) are preserved verbatim; no namespace URI resolution or validation; no schema validation, XPath, or XPath-like query engine beyond direct `FindChild`/`FindChildren`.
- **In-memory input only**: `XmlReader` / `XmlDoc.Parse` accept a UTF-8 `String`; there is no file/socket streaming adapter. `maxBytes` is checked before scanning/parsing. `XmlReader` is pull-based and never builds a tree; `XmlDoc` builds the full arena.
- **Canonicalization details**: `ToXml` emits `<a/>` for empty elements (including parsed `<a></a>`), preserves attribute and child order, emits the XML declaration only when parsed input had one (`hasDecl`), and preserves document-level comments/PIs as children of the synthetic document node. Whitespace text inside the root is preserved; whitespace outside the root is not stored in the DOM (still exposed as skipped input by the reader). Line endings normalize to LF; literal attribute whitespace normalizes to spaces.
- **DOM construction/mutation**: `XmlDoc.New()` creates an empty document (no root); parsed DOM is normally built via `Parse`/`ParseWith`. Arena fields are public for interoperability; manually creating cycles is possible, but traversal/serialization methods guard with visit budgets and return `.InvalidSyntax` rather than looping forever. `ToXml` requires a valid root and re-validates through `XmlWriter` under the document's stored `XmlLimits`.
- **`TextContent` and query helpers materialize `List` results** on each call; `XmlDoc.Attributes`/`ChildNodes`/`ChildElements` allocate result lists, while `GetAttribute`/`NodeAt` do not. Hot-path attributes are read directly through `XmlNode.firstAttr` / `XmlDoc.attributes` if needed.
- **Performance**: node-dense documents are allocation-bound in `Lin 0.20.2` (see baselines above); the 1.5 ms `BenchParse64KBXml` reference target was not achieved for the measured 64 KiB samples. No hidden caches, unsafe code, or validation bypasses are used.

### Development

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## License

[Apache-2.0](LICENSE)
