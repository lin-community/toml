# toml

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin、零依赖 TOML v1.0 解析器、文档 AST、点分路径查询与确定性序列化库。

## 特性

- **完整 TOML v1.0 解析器（`Parse` 与 `ParseTable`）**：
  - 返回结构化 `TomlError`（`kind: TomlErrorKind`、`message: String`，均实现 `Eq` 与 `ToString`）。
  - 严格禁止标量隐式 trim：符合 TOML 1.0 的键/值/分隔符周围空白均可接受（如 `k =  42  `），但拒绝非法嵌入空白、畸形整数/浮点数、重复键与过深嵌套（`> 128`），并给出从 1 开始的行号诊断。
  - 支持裸键（`[A-Za-z0-9_-]`）、引号键（`"..."`、`'...'`）与点分键（`a.b.c = 1`、`site."google.com" = true`）。
  - 支持基本字符串（`"..."`）、多行基本字符串（`"""..."""`，自动裁剪首行换行并支持 `\` 行续接）、字面量字符串（`'...'`）与多行字面量字符串（`'''...'''`），含完整 `\uXXXX` / `\UXXXXXXXX` Unicode 标量值校验。
  - 支持十进制（`+99`、`-17`、`1_000_000`）、十六进制（`0xdead_beef`）、八进制（`0o755`）与二进制（`0b1101_0110`）64 位整数，严格校验前导零、下划线与溢出。
  - 支持 IEEE-754 浮点数（`3.14`、`-0.01`、`5e+22`、`1e06`、`6.626e-34`、`inf`、`+inf`、`-inf`、`nan`），采用精确十进制到 binary64 舍入；同时支持 RFC 3339 / ISO 8601 Offset Date-Time、Local Date-Time、Local Date 与 Local Time 字面量。
  - 支持含注释与尾逗号的多行数组、内联表（`{ x = 1, y = "a" }`）、`[table]` 表头以及 `[[array_of_tables]]` 嵌套子表，对冲突与重定义给出带 1-based 行号的诊断。
- **递归 `Value` AST 与路径查询**：
  - `Value` 代数枚举：`Str(String)`、`Int(I64)`、`Float(F64)`、`Bool(Bool)`、`Datetime(String)`、`Array(List[Value])`、`Table(Map[String, Value])`。
  - 点分路径查询辅助函数（支持引号段与数组下标）：`GetPath`、`HasPath`、`GetString` / `GetStringOr`、`GetInt` / `GetIntOr`、`GetFloat` / `GetFloatOr`、`GetBool` / `GetBoolOr`、`GetDatetime` / `GetDatetimeOr`、`GetArray`、`GetTable` 与结构化相等 `Equals`。
- **确定性序列化器（`Format` 与 `FormatTable`）**：
  - 先按字典序输出标量键，再输出 `[subtables]` 与 `[[array_of_tables]]` 节，确保 `Parse(Format(doc))` 无损往返。
  - 精确的纯 Lin IEEE-754 十进制格式化，保证跨 native、WASM 与 JS 目标输出确定且幂等。
- **零依赖高性能实现**：
  - 内置 `@NoGC` 分类器、`fixed` 指针扫描、单遍标量分类、预分配尺寸的 AST Map 以及格式化前缀复用；IEEE-754 `F64 <-> U64` 位重解释均附 `// SAFETY:` 契约。

## 安装

```toml
[dependencies]
"lin-community/toml" = "0.2.1"
```

需要 Lin `>=0.22.0`。

```bash
lin fetch
```

## 使用示例

```lin
import toml

pub fun Main() -> I64 {
	let src = """
[package]
name = "demo"
version = "0.1.0"

[dependencies]
"lin-community/toml" = "0.2.1"

[[generators]]
name = "bindgen"
phase = "pre"
"""
	let doc = match toml.Parse(src) {
		.Ok(v) => v
		.Err(err) => {
			Println(err.ToString())
			return 1
		}
	}

	Println(doc.GetStringOr("package.name", ""))
	Println(doc.GetStringOr("dependencies.\"lin-community/toml\"", ""))
	Println(doc.GetStringOr("generators.0.name", ""))

	if let .Ok(formatted) = toml.Format(doc) {
		Print(formatted)
	}
	0
}
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
