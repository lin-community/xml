# xml

[English](README.md) | 简体中文

纯 Lin 零依赖 XML 1.0 工具包：拉取式事件流 `XmlReader`、扁平 Arena DOM（`XmlDoc`，节点按 `I32` 索引）、`std.io` 流式读写器（`XmlStreamReader` / `XmlStreamWriter`）与严格转义写入器 `XmlWriter`。最低要求 **Lin `>=0.22.0`**。

### 特性

- **拉取式 `XmlReader`**：一次只产出一个 `XmlEvent`（`XmlDecl`、`StartElement`、`EndElement`、`Text`、`Cdata`、`Comment`、`ProcessingInstruction`、`Eof`），不保留整棵 DOM 树，仅维护受 `maxDepth` 约束的开放元素栈。发生致命解析错误后 `Next` 返回粘性结构化错误。
- **扁平 Arena `XmlDoc` DOM**：所有节点存入 `List[XmlNode]`、属性存入 `List[XmlAttrEntry]`，父子/兄弟/属性链全部使用 `I32` 索引（`NO_NODE = -1`、`NO_ATTR = -1`、`DOC_NODE = 0`）。查询 API：`GetAttribute`、`GetAttributeOr`、`Attributes`、`ChildNodes`、`ChildElements`、`TextContent`、`FindChild`、`FindChildren`、`NodeAt`、`AttributeCount`、`NodeCount`。
- **严格转义 `XmlWriter`**：提供 `WriteDeclaration`、`StartElement`、`EmptyElement`、`EndElement`、`WriteText`、`WriteCdata`、`WriteComment`、`WriteProcessingInstruction`、`Finish`。写入前校验 XML 名称、UTF-8/XML 字符、重复属性、标签状态、嵌套深度、属性数量与输出字节预算，并自动转义 `& < > " '` 以及属性中的制表/换行/回车。
- **安全铁律（默认彻底禁止 XXE 与 Billion Laughs）**：`<!DOCTYPE` 与 `<!ENTITY` **永不解析**，遇到立即返回 `.UnsupportedEntity`；任何非预定义命名实体（`&xxe;`、`&nbsp;`、`&lol;` 等）同样返回 `.UnsupportedEntity`。不存在外部 DTD、文件/HTTP 实体、参数实体或任何实体展开路径；仅支持 XML 1.0 五个预定义实体（`&lt; &gt; &amp; &apos; &quot;`）与数字字符引用（`&#...;` / `&#x...;`）。
- **严格良构与 UTF-8 校验**：拒绝非法/过长 UTF-8、代理项编码、NUL/控制字符、畸形标签、重复属性、属性值中的裸 `<`、文本中的 `]]>`、注释中的 `--`、多根元素、根外文本、畸形/乱序 XML 声明和非 UTF-8 编码（`.UnsupportedEncoding`）。CRLF/CR 行尾统一归一化为 LF；属性值中的字面 tab/LF/CR 归一化为空格，数字字符引用保留原字符。
- **硬资源上限（`XmlLimits`）**：默认 `maxDepth = 128`、`maxAttributes = 256`、`maxBytes = 32 MiB`（`33554432`），在深度压栈、属性追加、DOM 解析分配与 writer 输出追加前检查；边界 `limit` 通过、`limit + 1` 返回 `.LimitExceeded`。
- **结构化错误**：`XmlError { kind: XmlErrorKind; message: String }`，`ToString` 固定以 `"xml: "` 开头（如 `xml: unsupported entity or DTD: ...`），不返回裸 `! String`。
- **纯 Lin、零依赖、零 `unsafe`**：仅使用语言内建类型；无 `std.ffi`/`core.ffi`/`@Extern`/`@Link`、无全局可变缓存、无原子自旋锁。解析后的只读 `XmlDoc` 可跨协程共享；并发解析使用各自独立的 reader。

### 安装

要求 **Lin `>=0.22.0`**。

```toml
[dependencies]
"lin-community/xml" = "0.1.3"
```

```bash
lin fetch
```

### 快速示例

```lin
import xml

pub fun Demo() {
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

	match xml.ReadEvents("<r a=\"1\">hi</r>") {
		.Ok(events) => Println(events.Len().ToString())
		.Err(e) => Println(e.ToString())
	}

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
		.Ok(out) => Println(out)
		.Err(e) => Println(e.ToString())
	}
}
```

### 公开 API

- `errors.lin`：`XmlErrorKind { InvalidSyntax, UnexpectedEof, MismatchedTag, DuplicateAttribute, InvalidAttribute, InvalidName, InvalidCharacter, InvalidUtf8, UnsupportedEntity, UnsupportedEncoding, LimitExceeded, InvalidLimits }`；`XmlError`（`New`、各类型构造、`Kind`、带 `"xml: "` 前缀的 `ToString`）。
- `limits.lin`：`DEFAULT_MAX_DEPTH = 128`、`DEFAULT_MAX_ATTRIBUTES = 256`、`DEFAULT_MAX_BYTES = 33554432`；`XmlLimits`（`Default`、`New(maxDepth, maxAttributes, maxBytes)`、`IsValid`）。
- `types.lin`：`XmlAttribute { name, value }`、`Attr(name, value)`。
- `scanner.lin`：`IsXmlChar`、`IsNameStart`、`IsNameChar`、`IsXmlSpace`、`ValidateXmlBytes`、`ValidateXmlValue`、`ScanName`、`ValidateName`、`LabelName`、`MatchesLiteral`、`AsciiLowerByte`、`AsciiEqualIgnoreCase`、`IsEncName`、`AppendCodepoint`。
- `entities.lin`：`NormalizeNewlines`；内部 `DecodeEntityRef` / `PutCodepointToBuffer`。
- `reader.lin` / `reader_tags.lin`：`XmlEvent` 变体（`XmlDecl`、`StartElement`、`EndElement`、`Text`、`Cdata`、`Comment`、`ProcessingInstruction`、`Eof`）；`XmlDeclInfo`；`XmlReader`（`New`、`NewWith`、`Limits`、`Depth`、`Position`、`Declaration`、`Next`）；`ReadEvents`、`ReadEventsWith`。
- `arena.lin`：`NO_NODE`、`NO_ATTR`、`DOC_NODE`；`XmlNodeKind { Document, Element, Text, Cdata, Comment, ProcessingInstruction }`；`XmlNode`、`XmlAttrEntry`、`XmlDoc`（`New`、`NewWith`、`Parse`、`ParseWith`、`RootIndex`、`NodeCount`、`NodeAt`、`AttributeCount`、`Attributes`、`GetAttribute`、`GetAttributeOr`、`ChildNodes`、`ChildElements`、`TextContent`、`FindChild`、`FindChildren`、`ToXml`）。
- `writer.lin`：`EscapeText`、`EscapeAttributeValue`；`XmlWriter`（`New`、`NewWith`、`WriteXmlDecl`、`WriteDeclaration`、`StartElement`、`StartElementNoAttrs`、`EmptyElement`、`EmptyElementNoAttrs`、`EndElement`、`EndElementNamed`、`WriteText`、`WriteCdata`、`WriteComment`、`WriteProcessingInstruction`、`Finish`）。
- `stream.lin`：`std.io` 流式接口 `XmlStreamReader[R]`（`New`、`NextEvent`）与 `XmlStreamWriter[W]`（`New`、`StartElement`、`Text`、`EndElement`、`Finish`）（`0.1.2` 新增）。
- `xml.lin`：顶层 `Parse(input)`、`ParseWith(input, limits)`、`ToXml(doc)`。

### 近期性能优化（`0.1.3`）

- `src/scanner.lin` / `src/reader.lin` / `src/reader_tags.lin` 采用 8 字节 SWAR UTF-8、文本与属性扫描。
- `src/writer.lin` 单遍完成转义与校验。
- `src/arena.lin` 使用 `mem.Equal` 进行字符串驻留对比。

### 性能基线（Performance Baselines）

历史基线，使用隔离官方 `Lin 0.20.2` 工具链在 `aarch64-macos` 实测：

```bash
lin bench . --samples 5 --time 200ms
```

| 基准 | 中位数 | ± | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchParse64KBXml`（均衡 64 KiB 目录文档，约 780 节点） | 7.5 ms | 19.2% | 225.9 KB | 1047 |
| `BenchParseDense64KBXml`（724 行密集 64 KiB 文档，约 3,600 节点） | 25.7 ms | 24.0% | 1.2 MB | 6114 |
| `BenchReader64KBXml`（密集 64 KiB 事件流） | 22.8 ms | 16.6% | 258.4 KB | 6826 |
| `BenchWrite64KBXml`（密集 64 KiB DOM 写回 XML） | 11.4 ms | 8.2% | 256.3 KB | 17 |
| `BenchParseTextHeavy64KBXml`（64 KiB，8 节点，约 64 KB 文本） | 3.4 ms | 20.7% | 64.5 KB | 27 |
| `BenchParseSmallXml`（约 250 B 文档） | 114.5 µs | 19.9% | 2.5 KB | 42 |
| `BenchEscapeText1KB`（1 KiB 文本转义） | 91.1 µs | 51.5% | 5.8 KB | 3 |

如实说明（不做压测特判、不绕过校验、不使用 `unsafe`）：

- **参考目标 `BenchParse64KBXml < 1.5 ms` 在本机 `0.20.2 / aarch64-macos` 环境未达成**：均衡 64 KiB 文档实测约 7.5 ms，节点密集文档约 25.7 ms。`0.20.2` 下解析耗时主要来自按节点/字符串的 GC 分配而非字节扫描：仅 27 次分配的 64 KiB 文本型文档约 3.4 ms，单次 64 KiB 输入 UTF-8/字符校验约 0.6 ms；节点密集文档分配次数上升（约 1,047~6,114 次/op）随之线性增长。所有校验、深度/属性/字节上限与转义在基准与生产路径上始终生效。
- 均衡、密集与文本型 64 KiB 基准均在 4 组确定性样本间轮转；每个 `@Bench` 都通过 `b.Keep` 与累计 `sink` 消费结果并在结束后校验 `sink` 非零。
- 时间复杂度对输入字节数线性增长；内存/分配随节点、属性、字符串数量线性增长（64 KiB 输入的 `B/op ≈ 0.23–1.2 MB` 取决于节点密度）。

### 验证覆盖（Validation Coverage）

- **黄金用例与功能**：`Parse` → `ToXml` 规范化黄金输出（XML 声明、自闭合、混合内容嵌套、实体、中文/Unicode、属性引号/tab/换行、注释、PI、CDATA、CRLF 归一化、带前缀的命名空间风格名称）；reader 事件顺序/状态/声明查询；粘性错误；DOM 查询与越界安全；全部 writer 方法及转义辅助；writer 状态/名称/属性/注释/CDATA/PI/NUL/UTF-8/预算拒收；`XmlErrorKind` 格式化与 `XmlLimits.Default`；BOM + 单引号声明；`xml-stylesheet` PI。
- **畸形 / UTF-8 矩阵**：空串/纯空白、未闭合标签、错配/交叉标签、多根、根外文本、重复/未加引号/畸形属性、属性值裸 `<`、错误自闭合、文本 `]]>`、注释 `--`、未闭合注释/CDATA、根外 CDATA、畸形 XML 声明、非 UTF-8 编码、畸形实体引用、非法数字引用（NUL/代理项/越界）、非法 UTF-8 首字节/续字节/过长编码/代理项/截断、NUL/控制字符。
- **差分对拍 / 一致性**：`TestDiffEscapeFastVsNaive` 用 30 行逐字节朴素参考实现对 300 组确定性字符串（ASCII/Unicode/控制字符/特殊字符）对拍 `EscapeText` / `EscapeAttributeValue` 快路径；`TestDiffReaderDomWriterConsistency` 生成 120 篇确定性多形态 XML，断言 `EventsSignature(ReadEvents(src)) == DocSignature(Parse(src))`、DOM 写回再解析结构一致、以及规范实现幂等（`ToXml(Parse(ToXml(doc))) == ToXml(doc)`）。
- **对抗测试矩阵**：100 层嵌套解析/往返；默认 `maxDepth = 128` 通过、129 失败；自定义 8 通过、9 失败；`maxDepth = 0` 拒收；自闭合深度计数；5,000 层嵌套拒收；Billion Laughs 实体炸弹变体全部 `.UnsupportedEntity`；XXE `file://`/`http://`/Public/参数实体/直接 `<!ENTITY>` 全部拒收；未知/超长命名实体拒收；`maxAttributes = 256` 通过、257 失败；自定义 2 通过、3 失败；0 拒收属性；`maxBytes` 精确长度通过、减 1 失败；`maxBytes = 0` 拒收；负 limits 返回 `.InvalidLimits`；128 KiB 属性往返；100 KB 截断属性；50 KB 属性深处裸 `<` 返回精简错误；超长属性内实体。
- **压测与并发**：24 次 64 KiB 密集文档解析 + 序列化 + 往返校验；约 256 KiB / 2,830 行大文档解析、DOM 遍历与往返；3,000 次小文档解析；8 协程共享只读 `XmlDoc` 读取并周期性并发独立解析/错误注入/序列化。`lin test --no-cache --race .` 连续 3 次全部通过。

### 已知限制（Known Limitations）

- **仅 XML 1.0 + UTF-8**：不支持 XML 1.1 与编码转换；XML 声明中非 UTF-8 编码一律返回 `.UnsupportedEncoding`。
- **刻意不支持 DTD / 实体声明（XXE / Billion Laughs 硬防护）**：`<!DOCTYPE`、`<!ENTITY` 与所有非预定义命名实体引用均返回 `.UnsupportedEntity`；没有 DTD 解析器、外部实体加载器、参数实体路径或可调展开预算。这是硬安全边界而非开关。预定义实体与数字字符引用正常工作。
- **不做命名空间 / XSD / XPath / XSLT**：`xmlns` 按普通属性保留，带前缀名称（如 `ns:tag`）原样保存；不解析命名空间 URI，不做 schema 校验、XPath 或高级查询（仅提供 `FindChild` / `FindChildren`）。
- **仅内存输入**：`XmlReader` / `XmlDoc.Parse` 接收 UTF-8 `String`，不提供文件/socket 流式适配器；`maxBytes` 在扫描/解析前校验。`XmlReader` 为纯拉取式不建树，`XmlDoc` 构建完整 Arena。
- **规范化细节**：`ToXml` 对空元素输出 `<a/>`（包括输入 `<a></a>`）；保留属性顺序与子节点顺序；仅当解析输入带 XML 声明时输出声明（`hasDecl`）；文档级注释/PI 保存为合成文档节点的子节点。根内空白文本保留，根外空白不进入 DOM（reader 会跳过并继续）。行尾归一化为 LF；属性字面空白归一化为空格。
- **DOM 构建与手工修改**：`XmlDoc.New()` 创建无根空文档，通常通过 `Parse`/`ParseWith` 得到 DOM。Arena 字段公开以便互操作；手工修改链接可能产生环，但 `TextContent`、`ToXml` 等遍历方法带访问预算，遇环返回 `.InvalidSyntax` 而不会死循环。`ToXml` 要求有效根，并始终通过 `XmlWriter` 在文档存储的 `XmlLimits` 下重新校验。
- **查询辅助分配**：`Attributes` / `ChildNodes` / `ChildElements` / `TextContent` 每次调用会物化 `List` 或 `String`，而 `GetAttribute` / `NodeAt` 不分配；热点路径可直接读 `XmlNode.firstAttr` / `XmlDoc.attributes`。
- **性能**：`Lin 0.20.2` 下节点密集文档受 GC 分配制约（见上方基线）；实测 64 KiB 样本未达到 1.5 ms 的 `BenchParse64KBXml` 参考目标。代码未使用隐藏缓存、`unsafe` 或校验绕过。

### 本地开发检查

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
