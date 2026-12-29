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
- **Zero-dependency SIMD & Zero-Copy Performance (`0.2.3`)**:
  - `core.simd.U8x16` vectorized string, literal, comment, escape, and UTF-8 ASCII scanners (`src/simd_scan.lin`).
  - Direct single-pass `Map[String, Value]` AST construction (no intermediate AST copy), single-key & single-header fast paths, exact IEEE-754 float fast path (`mant < 2^53`, `|decExp| <= 22` with BigInt fallback), and single-buffer `List[U8]` serializer.
  - Additive zero-alloc buffer APIs: `ParseSlice`, `ParseTableSlice`, `FormatInto`, and `FormatTableInto`.

## Benchmarks

Measured on Apple M6 (`aarch64-macos`), `Lin 0.22.0-rc.1 --opt speed` vs `0.2.2` baseline and Python 3.15 `tomllib`:

| Workload | `toml 0.2.2` | `toml 0.2.3` | Speedup | Reference |
| --- | ---: | ---: | ---: | ---: |
| `BenchTomlParseAndFormat/parse_64_sections` | `336.7 us` (`17.4 MB/s`, `1491 allocs`) | **`128.5 us`** (`45.6 MB/s`, `423 allocs`) | **2.62×** | — |
| `BenchTomlParseAndFormat/format_64_sections` | `183.3 us` (`32.0 MB/s`, `911 allocs`) | **`100.8 us`** (`58.1 MB/s`, `168 allocs`) | **1.82×** | — |
| 1 MiB mixed TOML (`Parse`) | `42.49 ms` (`23.6 MB/s`) | **`10.53 ms`** (`95.3 MB/s`) | **4.03×** | Python 3.15 `tomllib`: `39.81 ms` (`25.1 MB/s`, **3.78× faster**) |
| 1 MiB mixed TOML (`ParseSlice`) | — | **`10.79 ms`** (`93.1 MB/s`) | — | — |
| 1 MiB mixed TOML (`FormatInto`, 0-byte diff) | `29.82 ms` (`27.8 MB/s`) | **`9.99 ms`** (`82.9 MB/s`) | **2.99×** | — |

## Installation

```toml
[dependencies]
"lin-community/toml" = "0.2.3"
```

Requires Lin `>=0.22.0-rc.1`.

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
"lin-community/toml" = "0.2.3"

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
