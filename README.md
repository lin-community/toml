# toml

English | [简体中文](README.zh-CN.md)

Pure-Lin TOML v1.0 parser, document AST, dotted-path query helpers, and deterministic serializer for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Full TOML v1.0 parser (`Parse` & `ParseTable`)**:
  - Returns structured `TomlError` (`kind: TomlErrorKind`, `message: String`, implementing `Eq` and `ToString`).
  - Strict no-trim scalar parsing: whitespace around keys/values/separators is accepted per TOML 1.0 (`k =  42  `), while illegal embedded whitespace, malformed integers/floats, duplicate keys, and excessive nesting depth (`> 128`) are rejected with 1-based line diagnostics.
  - Bare keys (`[A-Za-z0-9_-]`), quoted keys (`"..."`, `'...'`), and dotted keys (`a.b.c = 1`, `site."google.com" = true`).
  - Basic (`"..."`), multiline basic (`"""..."""` with leading-newline trimming and `\` line-continuation), literal (`'...'`), and multiline literal (`'''...'''`) strings with full `\uXXXX` / `\UXXXXXXXX` Unicode scalar validation.
  - Decimal (`+99`, `-17`, `1_000_000`), hex (`0xdead_beef`), octal (`0o755`), and binary (`0b1101_0110`) 64-bit integers with strict leading-zero, underscore, and overflow checks.
  - IEEE-754 floats (`3.14`, `-0.01`, `5e+22`, `1e06`, `6.626e-34`, `inf`, `+inf`, `-inf`, `nan`) parsed with exact decimal-to-binary64 rounding, plus RFC 3339 / ISO 8601 Offset Date-Time, Local Date-Time, Local Date, and Local Time literals.
  - Multi-line arrays with comments and trailing commas, inline tables (`{ x = 1, y = "a" }`), `[table]` sections, and `[[array_of_tables]]` with nested subtables and conflict/redefinition diagnostics including 1-based line numbers.
- **Recursive `Value` AST & Path Queries**:
  - `Value` algebraic enum: `Str(String)`, `Int(I64)`, `Float(F64)`, `Bool(Bool)`, `Datetime(String)`, `Array(List[Value])`, `Table(Map[String, Value])`.
  - Dotted-path lookup helpers supporting quoted segments and array indices: `GetPath`, `HasPath`, `GetString` / `GetStringOr`, `GetInt` / `GetIntOr`, `GetFloat` / `GetFloatOr`, `GetBool` / `GetBoolOr`, `GetDatetime` / `GetDatetimeOr`, `GetArray`, `GetTable`, and structural `Equals`.
- **Deterministic Serializer (`Format` & `FormatTable`)**:
  - Emits lexicographically sorted scalar keys first, followed by `[subtables]` and `[[array_of_tables]]` sections so `Parse(Format(doc))` round-trips cleanly.
  - Exact pure-Lin IEEE-754 decimal formatting keeps float output deterministic and idempotent across native, WASM, and JS targets.
- **Zero-dependency Performance**:
  - `@NoGC` classifiers, `fixed`-pointer scans, single-pass scalar classification, pre-sized AST maps, and format prefix reuse keep parsing and formatting lean with zero external dependencies.

## Installation

```toml
[dependencies]
"lin-community/toml" = "0.2.1"
```

Requires Lin `>=0.22.0`.

```bash
lin fetch
```

## Usage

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

## License

Apache-2.0
