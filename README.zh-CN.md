# zstd-pure

纯 Lin（`[pure]`）、零依赖的 RFC 8878 Zstandard 压缩与解压库，内置可复用 `Compressor` / `Decompressor` 上下文与完整 XXH64 校验。

## 特性

- **零依赖、零 FFI**，严格执行 `maxOutputBytes` 解压炸弹防御。
- **可复用上下文（减分配 `93.4%`）**：`Compressor.New()` + `CompressInto` 复用哈希表与序列缓冲，连续 64KB 压缩仅 `14.8 KB/op`（`26.0 MB/s`，对比一次性 `225.6 KB`）。
- **模块化结构**：全部非测试源码 `<= 540L`。
- **结构化错误**：`ZstdError` / `ZstdErrorKind`。

## 安装与验证

```bash
lin add lin-community/zstd-pure
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
