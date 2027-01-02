# zstd-pure

English | [简体中文](README.zh-CN.md)

Pure-Lin RFC 8878 Zstandard (`zstd`) compression and decompression library with built-in XXH64 content checksum support for the [Lin](https://github.com/linlang-dev/lin) programming language (`>=0.22.0`).

Zero external dependencies, zero FFI (`[pure]`), cross-target compatible (`native` & `wasm32-wasi`), and byte-for-byte interoperable with reference `libzstd` / Python `compression.zstd`.

## Features

- **XXH64 Checksum (`Xxh64`, `Xxh64WithSeed`, `ContentChecksum`)**: Full 64-bit XXHash64 implementation with seed support and RFC 8878 32-bit Content Checksum verification.
- **Reusable Streaming Decoder (`StreamDecoder`, `NewStreamDecoder`, `NewDefaultStreamDecoder`, `DecompressStreamChunks`)**: Incremental `Feed(chunk)` / `Finish()` / `TakeOutput()` API that decodes complete blocks and frames as input arrives, supports multi-frame and skippable streams across arbitrary chunk boundaries, enforces a cumulative output cap, and can be reused via `Reset()` or `Decode(data)`. `DecompressWithLimit`/`Decompress` remain the one-shot wrappers.
- **Full RFC 8878 Decompressor (`Decompress`, `DecompressBounded`, `DecompressWithLimit`, `DecompressString`, `InspectFrame`)**:
  - Standard frames (`0xFD2FB528`), Skippable frames (`0x184D2A50..0x184D2A5F`), and concatenated multi-frame streams.
  - Complete Frame Header Descriptor decoding (`Frame_Content_Size`, `Single_Segment_Flag`, `Window_Descriptor`, `Content_Checksum_Flag`, `Dictionary_ID_Flag`).
  - All 3 block types: `Raw_Block`, `RLE_Block`, and `Compressed_Block`.
  - All 4 literals block types: `Raw_Literals_Block`, `RLE_Literals_Block`, `Compressed_Literals_Block` (single-stream and 4-stream canonical Huffman with both direct 4-bit weights and 2-state FSE-compressed weights), and `Treeless_Literals_Block`.
  - Full FSE (Finite State Entropy) sequence decoding for Literals Length (LL), Match Length (ML), and Offset (OF) supporting Predefined, RLE, FSE-compressed custom tables, and Repeat modes, exact RFC 8878 §3.1.1.5 repeat-offset updates (`1, 4, 8`), overlapping match copies, and fail-closed output-size bounds (`DecompressBounded` / `DecompressWithLimit`) checked before allocating or expanding declared content sizes, RLE blocks, or compressed/RLE literal sections.
- **Reusable Contexts (`Compressor`, `Decompressor`)**: `Compressor.New()` with `CompressInto` / `Compress` reuses hash tables and sequence buffers across calls, and `Decompressor.New()` / `WithLimit(maxOutputBytes)` / `Decompress` provide reusable decompression.
- **Full RFC 8878 Compressor (`Compress`, `CompressLevel`, `CompressWithOptions`, `CompressString`)**:
  - Emits RFC 8878 compliant frames with configurable compression level (`0..19`), optional XXH64 content checksum, and optional `Frame_Content_Size`. Note: `Compress` / `CompressOptions` defaults to `checksum = true` (unlike `zstd` CLI default of no checksum); pass `CompressOptions{ checksum: false }` for frames without the 4-byte trailing checksum.
  - Automatic `RLE_Block` detection for constant blocks, `Raw_Block` fallback with adaptive incompressible fast-skip heuristic (added in `0.2.3`) preventing expansion on incompressible blocks, and LZ77 hash-chain match finder with repeat-offset matching, lazy matching, RLE/direct-weight Huffman literals (1-stream & 4-stream), and Predefined/RLE FSE sequence encoding.
- **Structured Diagnostics (`ZstdError`)**: Rich error variants for malformed magic, reserved bits/blocks, unsupported dictionaries, corrupt FSE/Huffman/sequence streams, invalid offsets, truncated input, content size mismatch, XXH64 checksum mismatch, and output limit exceeded.

## Installation

Requires **Lin `>=0.22.0`** (verified on **Lin `0.22.0`**). Add `zstd-pure` to your `lin.toml` (using an identifier alias since the package name contains a hyphen):

```toml
[dependencies]
zstd = { pkg = "lin-community/zstd-pure", version = "0.2.10" }
```

```bash
lin fetch
```

## Usage

```lin
import zstd

pub fun Main() -> I64 {
	// 1. Compress and decompress a UTF-8 string
	let compressed = zstd.CompressString("Hello from pure-Lin RFC 8878 Zstandard!\n")
	let text = match zstd.DecompressString(compressed) {
		.Ok(s) => s
		.Err(e) => {
			Println(e.Message())
			return 1
		}
	}
	Print(text)

	// 2. Inspect a frame header without decompressing
	match zstd.InspectFrame(compressed) {
		.Ok(info) => {
			Println("Frame kind=${info.kind.Name()}, contentSize=${info.contentSize}, checksum=${info.hasChecksum}")
		}
		.Err(e) => {
			Println(e.Message())
			return 1
		}
	}

	// 3. Compress with custom options and decompress with a strict output cap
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

## API Overview

- `Compress(data: List[U8]) -> List[U8]`
- `CompressLevel(data: List[U8], level: I64) -> List[U8]`
- `CompressWithOptions(data: List[U8], opts: CompressOptions) -> List[U8]`
- `CompressString(s: String) -> List[U8]`
- `Decompress(data: List[U8]) -> List[U8] ! ZstdError`
- `DecompressBounded(data: List[U8], maxOutputBytes: I64) -> List[U8] ! ZstdError`
- `DecompressWithLimit(data: List[U8], maxOutputBytes: I64) -> List[U8] ! ZstdError`
- `DecompressString(data: List[U8]) -> String ! ZstdError`
- `NewStreamDecoder(maxOutputBytes: I64) -> StreamDecoder`, `NewDefaultStreamDecoder() -> StreamDecoder`
- `StreamDecoder.Feed(chunk: List[U8]) -> Unit ! ZstdError`, `Finish() -> Unit ! ZstdError`, `TakeOutput() -> List[U8]`, `PendingOutputLen() -> I64`, `IsFrameActive() -> Bool`, `Reset()`, `Decode(data: List[U8]) -> List[U8] ! ZstdError`
- `DecompressStreamChunks(chunks: List[List[U8]], maxOutputBytes: I64) -> List[U8] ! ZstdError`
- `InspectFrame(data: List[U8]) -> FrameInfo ! ZstdError`
- `Xxh64(data: List[U8]) -> U64`
- `Xxh64WithSeed(data: List[U8], seed: U64) -> U64`
- `Xxh64RangeWithSeed(data: List[U8], start: I64, endExclusive: I64, seed: U64) -> U64`
- `ContentChecksum(data: List[U8]) -> U32`
- `ContentChecksumRange(data: List[U8], start: I64, endExclusive: I64) -> U32`
- `StringToBytes(s: String) -> List[U8]`, `BytesToString(bytes: List[U8]) -> String`, `EqualBytes(a: List[U8], b: List[U8]) -> Bool`
- `AppendSlice(dst: List[U8], src: List[U8], start: I64, count: I64)`, `AppendRepeated(dst: List[U8], val: U8, count: I64)`

## Performance & Sharing Notes

- **SIMD & `@NoGC` kernels (`>=0.22.0`, `0.2.4`)**: `MatchLenAt`, `IsAllSameByte`, `EqualBytes`, `AppendRepeated`, and `CopyMatchBytes` dispatch to `core.simd.U8x32` (AVX2) / `core.simd.U8x16` (SSE4.2 / ARM64 ASIMD) gated via `core.cpu.Has(...)` with exact scalar fallbacks (`core.bits.TrailingZeros32` for first-mismatch offset); `AppendSlice` reserves once then appends through `List.AppendSlice` (self-append safe). `src/xxh64.lin` uses a `@NoGC` fixed-pointer kernel with unaligned `U64`/`U32` loads and overflow-free bounds checks.
- **Zero-allocation tables & reusable decoder scratch (`0.2.5`)**: predefined FSE norm vectors and LL/ML base+extra bit tables are `.rodata` `Slice[I64]` constants; empty decoder placeholder tables are shared via `std.sync.Once`, FSE/Huffman table construction uses stack-allocated `Array` scratch buffers, and `FrameDecoderState` / `StreamDecoder` / `Compressor` reuse backing buffers across blocks and calls.
- **Shared byte helpers (SH-2/SH-10)**: `StringToBytes`/`BytesToString`/`EqualBytes` remain local duplicates of the workspace `bytes` package; migration is blocked because `lin-community/bytes` is not yet published in the offline registry and `path` dependencies are not allowed.

## Testing & Benchmarks

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache .
lin test --no-cache --opt speed .
lin test --no-cache --race .
lin test --no-cache --ubsan .
lin bench --opt speed --time 100ms --samples 3 .
```

`lin test --no-cache` runs unit tests, official `libzstd` golden decompression vectors, all compression levels `0..19` round-trips, streaming decoder boundary/multi-frame/reuse/error tests, decompression-bomb & malformed-frame security tests, and concurrent multi-worker parity tests.

Measured on `aarch64-macos` with **Lin `0.22.0`** (`lin bench --opt speed --time 100ms --samples 3 .`, `v0.2.10`):

| Benchmark | Median | Throughput | B/op | allocs/op |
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

## License

Apache-2.0
