# lzham-ex

**A maintained line of LZHAM**: Richard Geldreich's lossless codec, with compression ratios close to
LZMA's and 1.5x-8x faster decompression, kept building and tested without changing the bitstream or the
C ABI.

| Component | Status |
|---|---|
| CI | [![CI][ciBadge]][ciLink] |
| Latest release | [![Release][relBadge]][relLink] |
| Bitstream / ABI | `0x1010` (`LZHAM_DLL_VERSION`), frozen |
| Tests | 5 CTest tests, two fuzzers, ASan/UBSan/TSan |

```sh
lzhamtest c file file.lz        # today: LZH0 container
lzhamtest d file.lz file
```

A bare stream (no container) comes from `lzham_compress`:

```sh
lzham_compress file stream.lzham [dict_size_log2] [level]
```

Upstream has had no commits since January 2022 and never published a release. This fork keeps the codec
building on current compilers, fixes the memory-safety and concurrency bugs found since, and keeps every
1.x stream readable. The unified `lzham` command-line front-end (`a`, `x`, `t`, `list`, `info`, `bench`,
`selftest`) is planned for the next release.

## What this line adds

- **Builds where upstream does not.** The missing `UINT*_MAX` declarations on current toolchains,
  macOS's removed `std::__is_pod` and the MSVC-only `int3` inline assembly stopped upstream from
  compiling with current GCC, Clang and Apple Clang. The fixes come from the useful parts of upstream
  PRs #30, #34, #35, #31 and #8.
- **Corrupt streams are rejected, not trusted (1.1.1).** Match distances are validated, the dictionary is
  zeroed and the decoder no longer calls `memcpy()` with overlapping ranges. Fuzzing found it; the
  regression is in `lzham_malformed`.
- **The match finder is race-free (1.1.1).** ThreadSanitizer reported 104 data races; the wait loop now
  uses atomic loads with acquire semantics, which also removes a potential infinite loop on ARM.
- **Windows XP SP3 x86 support (1.1.0).** `-DLZHAM_TARGET_WINDOWS_XP=ON` builds 32-bit binaries that
  import only `KERNEL32.dll` and `msvcrt.dll`; CI checks the imports, and the XP VM runs the roundtrip as
  part of the release checklist.
- **The 4 GB limit is reported, not a crash.** `lzham_compress_memory()` returns
  `LZHAM_COMP_STATUS_FAILED_OUTPUT_LIMIT` instead of corrupting memory (upstream #19). This fork also fixes
  the zlib bound (#22), raw deflate streams (#13), dictionary size 0 (#14) and the failure codes (#18).
- **ARM64 is first-class.** Upstream silently fell back to the ANSI path, which disables multithreaded
  compression; ARM64 now uses pthreads, atomics and real memory barriers.
- **A real build and install.** CMake 3.15+ on Linux, Windows (MSVC and MinGW) and macOS, install rules,
  `find_package(lzham)`, `lzham::lzham_static` and `pkg-config lzham`.

## Compatibility

`lzham_get_version()` returns `0x1010`, and the public structs, symbols and calling conventions are
unchanged. **Every stream any 1.x version wrote still decodes**, on every supported architecture and by
upstream LZHAM 1.0. The pre-1.0 alpha line (`0x1008`, polar codes) is incompatible in both directions.
Corrupt input is refused with a status code; the trailing Adler-32 is checked when the caller enables
`LZHAM_DECOMP_FLAG_COMPUTE_ADLER32` (`lzhamtest d` does it by default). lzham-ex does not repair or
authenticate streams. See [Compatibility and format][wCompat].

## Install

lzham-ex ships as source: each release attaches a reproducible tarball and a `SHA256SUMS` file. It builds
on Linux x86/x64/ARM64, Windows x86/x64 (Windows 7 or newer), Windows XP SP3 x86 and macOS arm64.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
ctest --test-dir build --output-on-failure
cmake --install build --prefix /usr/local
```

Release archives, checksums, the MSVC commands and the CMake package are in [Installing][wInstall].

## Using lzham

The unified `lzham` front-end is in progress. The tools that ship today:

| Tool | What it does |
|---|---|
| `lzhamtest c IN OUT` | Compress to the 13-byte `LZH0` container |
| `lzhamtest d IN OUT` | Decompress; verifies the Adler-32 by default |
| `lzhamtest a DIR` | Compress every file under a directory to a temporary file (removed on success); with `-v`, also decompress and compare |
| `lzhamtest` | Prints the usage and runs the built-in memory-to-memory self-test |
| `lzham_compress IN OUT [dict] [level]` | Compress to a bare, deterministic stream |

`lzhamtest` takes `-m0..4`, `-d15..29` (maximum 26 on x86, 29 on x64), `-t[0-64]`, `-e`, `-x`, `-o`, `-v`,
`-c`, `-u`, `-aFILE` and `-r`, plus `-h[0-20]` for the Huffman table update rate. It has no help flag:
running it with no arguments prints the usage. For deterministic output use `-t0` and/or `-e`; with helper
threads and no `-e` the bytes can vary between runs. See [Using lzham][wUsing] for every option and the
exit codes.

## Benchmarks

Silesia (211,938,580 bytes), dictionary 2^26, single-threaded, deterministic parsing:

| Level | Compressed | Ratio | Compress | Decompress |
|---|---:|---:|---:|---:|
| 4 (uber, default) | 50,715,244 | 23.93% | 0.81 MB/s | 134 MB/s |
| 1 (faster) | 54,406,865 | 25.67% | 1.29 MB/s | 133 MB/s |

lzham-ex 1.1.1, Intel Xeon E5-2697A v4 @ 2.60 GHz, Linux x86_64, GCC 14.2.0. Decompression is the
"decompression only" time from `lzhamtest` (no init or I/O). Method and the per-file table:
[Benchmarks][wBench].

## Library

The public API is `include/lzham.h`, C-compatible and usable from C and C++. There are two entry points
per direction: the memory API (`lzham_compress_memory()` / `lzham_decompress_memory()`, one call, 4 GB
output limit) and the streaming API (`lzham_compress_init()` / `lzham_compress()` /
`lzham_compress_deinit()`, and the decompression equivalents). A subset of the zlib API is also
available; it is not a deflate implementation.

```c
lzham_compress_params p = {0};
p.m_struct_size = sizeof(p);
p.m_dict_size_log2 = 20;
p.m_level = LZHAM_COMP_LEVEL_UBER;
p.m_max_helper_threads = 0;              /* deterministic */
size_t out_len = out_capacity;
lzham_compress_memory(&p, out, &out_len, in, in_len, NULL);
```

The decompressor needs the same dictionary size, table update rate and seed that were used to compress;
the stream does not store them. See [Library API][wAPI].

## Safety and robustness

- 1.1.1: fuzzing (80,000+ decompressor inputs, 1,200+ roundtrip inputs), AddressSanitizer,
  UndefinedBehaviorSanitizer and Valgrind clean; ThreadSanitizer clean after the match-finder fix.
- A damaged stream is refused with a status code; `FAILED_ADLER32` reports a checksum mismatch when the
  caller enables the Adler check (`lzhamtest d` does by default). It never crashes the decoder.
- It does not repair or authenticate streams.
- The current tools write directly. `lzhamtest a` uses a temporary file in the current directory and
  removes it on success; an interrupted run can leave it behind. The planned `lzham` front-end writes
  atomically, refuses output = input and cleans its temporary on Ctrl+C.

Report bugs through the [FAQ][wFAQ] page.

## Building

CMake 3.15 or newer and a C++98/C++03 compiler. `-fno-strict-aliasing` is mandatory with GCC and Clang;
the CMake build adds it for you.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
ctest --test-dir build --output-on-failure
```

Cross-compilation, Windows XP, the CMake options and the package are in [Building][wBuilding].

## License

Public domain; see [LICENSE](LICENSE). LZHAM was written by Richard Geldreich. This fork keeps the
bitstream and the API and updates the build, the safety fixes and the tooling around them.

[ciBadge]: https://github.com/YadeWira/lzham-ex/actions/workflows/ci.yml/badge.svg "Continuous Integration"
[ciLink]: https://github.com/YadeWira/lzham-ex/actions/workflows/ci.yml
[relBadge]: https://img.shields.io/github/v/release/YadeWira/lzham-ex "Latest release"
[relLink]: https://github.com/YadeWira/lzham-ex/releases/latest
[wInstall]: https://github.com/YadeWira/lzham-ex/wiki/Installing
[wUsing]: https://github.com/YadeWira/lzham-ex/wiki/Using-lzham
[wCompat]: https://github.com/YadeWira/lzham-ex/wiki/Compatibility-and-format
[wBench]: https://github.com/YadeWira/lzham-ex/wiki/Benchmarks
[wAPI]: https://github.com/YadeWira/lzham-ex/wiki/Library-API
[wFAQ]: https://github.com/YadeWira/lzham-ex/wiki/FAQ
[wBuilding]: https://github.com/YadeWira/lzham-ex/wiki/Building
