# toml

纯 Lin（`[pure]`）、零依赖的 TOML v1.0.0 解析器、序列化器与严格校验库。

## 特性

- **零外部依赖、零 FFI、全文件 `<= 535L`**（按语义拆分为 `toml` / `errors` / `decimal` / `datetime` / `lexer` / `parser` / `value` / `format`）。
- **结构化错误契约**：所有可失败公开函数返回 `! TomlError`（`kind: TomlErrorKind`、`message: String`，实现 `Eq` 与 `ToString`）。
- **安全注释完备**：IEEE-754 `F64 <-> U64` 位重解释均附 `// SAFETY:` 契约。

## 安装与验证

```bash
lin add lin-community/toml
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
