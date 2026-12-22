<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# compression

**DEFLATE, gzip, bzip2, LZ4, LZMA, XZ and Zstandard**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

The common compression formats behind similar functions: bytes in, bytes or an error out. Every implementation is written in SultanC and needs no external library.

## Features

- Compression and decompression for every format except bzip2, which is decompression only
- DEFLATE and gzip also work on data that arrives in pieces
- Limits on the decompressed size, so a small input cannot claim gigabytes
- Format checksums are verified
- Zstandard dictionaries when decompressing

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add compression
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `compression.deflate` | `ضغط.ديفليت` | Raw DEFLATE (RFC 1951) |
| `compression.gzip` | `ضغط.جي_زيب` | The gzip format |
| `compression.bzip2` | `ضغط.بي_زيب2` | Decompressing bzip2 |
| `compression.lz4` | `ضغط.إل_زد4` | LZ4 blocks and frames |
| `compression.lzma` | `ضغط.إل_زد_إم_إيه` | LZMA and LZMA2 |
| `compression.xz` | `ضغط.إكس_زد` | The XZ container |
| `compression.zstd` | `ضغط.زد_ستد` | Zstandard (RFC 8878) |

## Notes

- For untrusted input, choose a decompression function that takes an output limit.
- LZ4 frames that need a dictionary are not supported.

## Dependencies

Installed automatically: [checksum](https://github.com/supax0/checksum), [crypto](https://github.com/supax0/crypto), [data_encoding](https://github.com/supax0/data_encoding), [xxhash](https://github.com/supax0/xxhash)

## License

[MIT](../../LICENSE)
