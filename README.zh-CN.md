# zstd-pure

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 语言（`>=0.22.0`）的纯 Lin RFC 8878 Zstandard（`zstd`）压缩与解压库，内置 XXH64 内容校验和与可复用 `Compressor` / `Decompressor` 上下文。

零外部依赖、零 FFI（`[pure]`），跨目标兼容（`native` 与 `wasm32-wasi`），并与参考实现 `libzstd` / Python `compression.zstd` 逐字节互通。

## 特性

- **XXH64 校验和（`Xxh64`、`Xxh64WithSeed`、`ContentChecksum`）**：完整的 64 位 XXHash64 实现（支持种子与 RFC 8878 32 位内容校验），内核采用 `@NoGC` 定指针与非对齐 `U64`/`U32` 读取及防溢出边界检查。
- **可复用流式解码器（`StreamDecoder`、`NewStreamDecoder`、`NewDefaultStreamDecoder`、`DecompressStreamChunks`）**：增量 `Feed(chunk)` / `Finish()` / `TakeOutput()` 接口，在任意分块边界上支持多帧与 Skippable 帧，强制累计输出上限，并通过 `Reset()` 或 `Decode(data)` 复用；`DecompressWithLimit` / `Decompress` 为一次性封装。
- **完整 RFC 8878 解压器（`Decompress`、`DecompressBounded`、`DecompressWithLimit`、`DecompressString`、`InspectFrame`）**：
  - 支持标准帧（`0xFD2FB528`）、可跳过帧（`0x184D2A50..0x184D2A5F`）与拼接多帧流。
  - 完整解析帧头描述符（`Frame_Content_Size`、`Single_Segment_Flag`、`Window_Descriptor`、`Content_Checksum_Flag`、`Dictionary_ID_Flag`）。
  - 支持全部 3 种块类型：`Raw_Block`、`RLE_Block` 与 `Compressed_Block`。
  - 支持全部 4 种字面量块类型：`Raw_Literals_Block`、`RLE_Literals_Block`、`Compressed_Literals_Block`（单流与 4 流规范哈夫曼，含直接 4 位权重与 2 状态 FSE 压缩权重）以及 `Treeless_Literals_Block`。
  - 完整 FSE 序列解码（LL/ML/OF 支持 Predefined、RLE、自定义 FSE 表与 Repeat 模式），严格遵循 RFC 8878 §3.1.1.5 重复偏移更新（`1, 4, 8`）、重叠匹配拷贝，并在分配或展开声明内容长度、RLE 块及压缩/RLE 字面量段之前即执行防解压炸弹上限校验（`DecompressBounded` / `DecompressWithLimit`）。
- **可复用上下文（`Compressor`、`Decompressor`）**：`Compressor.New()` 配合 `CompressInto` / `Compress` 跨调用复用哈希表与序列缓冲（此前实测连续 64KB 压缩可降低分配 `93.4%`，仅 `14.8 KB/op`、`26.0 MB/s`），`Decompressor.New()` / `WithLimit(maxOutputBytes)` / `Decompress` 提供可复用解压。
- **完整 RFC 8878 压缩器（`Compress`、`CompressLevel`、`CompressWithOptions`、`CompressString`）**：
  - 输出符合 RFC 8878 的帧，支持压缩级别 `0..19`、可选 XXH64 校验和与可选 `Frame_Content_Size`（默认 `checksum = true`，若需省略尾部 4 字节校验请传入 `CompressOptions{ checksum: false }`）。
  - 支持常量块 `RLE_Block` 自动检测、面向不可压缩数据的 `Raw_Block` 回退与自适应快速跳过启发式（`0.2.3` 新增），以及带重复偏移匹配、惰性匹配、RLE/直接权重哈夫曼字面量（1 流与 4 流）和 Predefined/RLE FSE 序列编码的 LZ77 哈希链匹配器。
- **结构化诊断（`ZstdError`）**：覆盖非法魔数、保留位/块、不支持的字典、损坏的 FSE/Huffman/序列流、非法偏移、输入截断、内容长度不匹配、XXH64 校验失败与输出超限。

## 安装

要求 **Lin `>=0.22.0`**（已在 **Lin `0.22.0`** 实测通过）。在 `lin.toml` 中添加 `zstd-pure`（包名含连字符，需使用标识符别名）：

```toml
[dependencies]
zstd = { pkg = "lin-community/zstd-pure", version = "0.2.10" }
```

```bash
lin fetch
```

## 快速上手

```lin
import zstd

pub fun Main() -> I64 {
	// 1. 压缩并解压 UTF-8 字符串
	let compressed = zstd.CompressString("Hello from pure-Lin RFC 8878 Zstandard!\n")
	let text = match zstd.DecompressString(compressed) {
		.Ok(s) => s
		.Err(e) => {
			Println(e.Message())
			return 1
		}
	}
	Print(text)

	// 2. 不解压直接检查帧头信息
	match zstd.InspectFrame(compressed) {
		.Ok(info) => {
			Println("Frame kind=${info.kind.Name()}, contentSize=${info.contentSize}, checksum=${info.hasChecksum}")
		}
		.Err(e) => {
			Println(e.Message())
			return 1
		}
	}

	// 3. 自定义压缩选项并执行带输出上限的解压
	let payload = zstd.StringToBytes("{\"service\":\"metrics\",\"status\":\"ok\"}\n")
	let opts = zstd.CompressOptions{
		level: 6
		checksum: true
		writeContentSize: true
	}
	let frame = zstd.CompressWithOptions(payload, opts)
	match zstd.DecompressWithLimit(frame, 1048576) {
		.Ok(decoded) => {
			let csum = zstd.ContentChecksum(decoded)
			Println("Decompressed ${decoded.Len()} bytes (XXH64 low32=${csum})")
		}
		.Err(e) => {
			Println(e.Message())
			return 1
		}
	}
	0
}
```

## API 概览

- `Compress(data: List[U8]) -> List[U8]`
- `CompressLevel(data: List[U8], level: I64) -> List[U8]`
- `CompressWithOptions(data: List[U8], opts: CompressOptions) -> List[U8]`
- `CompressString(s: String) -> List[U8]`
- `Decompress(data: List[U8]) -> List[U8] ! ZstdError`
- `DecompressBounded(data: List[U8], maxOutputBytes: I64) -> List[U8] ! ZstdError`
- `DecompressWithLimit(data: List[U8], maxOutputBytes: I64) -> List[U8] ! ZstdError`
- `DecompressString(data: List[U8]) -> String ! ZstdError`
- `NewStreamDecoder(maxOutputBytes: I64) -> StreamDecoder`、`NewDefaultStreamDecoder() -> StreamDecoder`
- `StreamDecoder.Feed(chunk: List[U8]) -> Unit ! ZstdError`、`Finish() -> Unit ! ZstdError`、`TakeOutput() -> List[U8]`、`PendingOutputLen() -> I64`、`IsFrameActive() -> Bool`、`Reset()`、`Decode(data: List[U8]) -> List[U8] ! ZstdError`
- `DecompressStreamChunks(chunks: List[List[U8]], maxOutputBytes: I64) -> List[U8] ! ZstdError`
- `InspectFrame(data: List[U8]) -> FrameInfo ! ZstdError`
- `Xxh64(data: List[U8]) -> U64`、`Xxh64WithSeed(data: List[U8], seed: U64) -> U64`、`Xxh64RangeWithSeed(data: List[U8], start: I64, endExclusive: I64, seed: U64) -> U64`
- `ContentChecksum(data: List[U8]) -> U32`、`ContentChecksumRange(data: List[U8], start: I64, endExclusive: I64) -> U32`
- `StringToBytes(s: String) -> List[U8]`、`BytesToString(bytes: List[U8]) -> String`、`EqualBytes(a: List[U8], b: List[U8]) -> Bool`
- `AppendSlice(dst: List[U8], src: List[U8], start: I64, count: I64)`、`AppendRepeated(dst: List[U8], val: U8, count: I64)`

## 性能与共享说明

- **SIMD 与 `@NoGC` 内核（`>=0.22.0`，`0.2.4`）**：`MatchLenAt`、`IsAllSameByte`、`EqualBytes`、`AppendRepeated` 与 `CopyMatchBytes` 通过 `core.cpu.Has(...)` 调度至 `core.simd.U8x32`（AVX2）/ `core.simd.U8x16`（SSE4.2 / ARM64 ASIMD），并保留精确标量回退（`core.bits.TrailingZeros32` 计算首个不匹配偏移）；`AppendSlice` 预留一次容量并通过 `List.AppendSlice` 追加（支持自追加）。`src/xxh64.lin` 使用 `@NoGC` 定指针内核，配合非对齐 `U64`/`U32` 读取与防溢出边界检查。
- **零分配常量表与可复用解码缓冲（`0.2.5`）**：预定义 FSE 归一化表与 LL/ML 基数/附加位表均为 `.rodata` `Slice[I64]` 常量；空解码占位表通过 `std.sync.Once` 共享，FSE/Huffman 建表改用栈上 `Array` 临时缓冲，`FrameDecoderState` / `StreamDecoder` / `Compressor` 跨块与跨调用复用底层缓冲。
- **字节辅助复用说明**：由于 `lin-community/bytes` 尚未在离线注册表发布且禁止 `path` 依赖，`StringToBytes`/`BytesToString`/`EqualBytes` 暂保留为本地实现。

## 测试与基准

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache .
lin test --no-cache --opt speed .
lin test --no-cache --race .
lin test --no-cache --ubsan .
lin bench --opt speed --time 100ms --samples 3 .
```

`lin test --no-cache` 运行单元测试、官方 `libzstd` 黄金解压向量、`0..19` 全部压缩级别往返测试、流式解码边界/多帧/复用/错误测试、解压炸弹与畸形帧安全测试以及并发多工作协程一致性测试。

在 `aarch64-macos` 上使用 **Lin `0.22.0`** 实测（`lin bench --opt speed --time 100ms --samples 3 .`，`v0.2.10`）：

| 基准项 | 中位数 | 吞吐 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: |
| `BenchCompressTiny_48B_L3` | 8.6 us | 5.9 MB/s | 3.6 KB | 23 |
| `BenchCompressText_64KB_L3` | 106.4 us | 45.2 MB/s | 340.7 KB | 113 |
| `BenchCompressText_64KB_L9` | 113.3 us | 42.5 MB/s | 340.7 KB | 113 |
| `BenchCompressRandom_16KB_L3` | 193.9 us | 80.6 MB/s | 718.7 KB | 66 |
| `BenchCompressReuse_64KB_L3` | 71.4 us | 67.4 MB/s | 34.1 KB | 55 |
| `BenchDecompressText_64KB` | 20.3 us | 236.8 MB/s | 13.2 KB | 23 |
| `BenchDecompressRandom_16KB` | 5.5 us | 2.75 GB/s | 32.1 KB | 3 |
| `BenchDecompressStreamText_64KB` | 18.5 us | 260.0 MB/s | 18.5 KB | 26 |
| `BenchXxh64_64KB` | 11.9 us | 5.15 GB/s | 0 B | 0 |

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
