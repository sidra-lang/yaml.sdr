# yaml.sdr

Pure-Sidra YAML 1.2 (Core Schema) parser, zero-copy 8-byte flat-tape `YamlDoc`, lossless `YamlNode` AST, and canonical serializer, built on [`parsec`](https://github.com/sidra-lang/parsec.sdr) and `std.codec` (`native`, `wasm32`, `wasm-gc`, `js`, `ios`).

## Installation

Add `yaml` to your `sidra.toml`:

```toml
[deps]
yaml = { git = "github.com/sidra-lang/yaml.sdr", version = "0.3.0" }
```

## Quick Example (`YamlDoc` Zero-Copy API)

```sidra
use sys.fs.mmapBytes
use std.eff.{Fail, runFail, failFromResult}
use yaml.{parseDoc, getPathStr, getPathInt}

def loadPort(path: String): Int / Fail String = {
    let raw = failFromResult(mmapBytes(path));
    let doc = parseDoc(raw);
    getPathInt(doc, "services.0.port")
}
```

## Features

- **Zero-Copy High-Throughput `YamlDoc` (`yaml.doc`)**: Pure functional zero-`Cell`, zero-`while`, zero-`unsafe` 8-byte flat-tape DOM (`std.vec.Vec`), Z3-verified bit-packing & SWAR/SIMD scanners (`sidra verify`), L1 `QueryOut` / `ChildVisit` effects, O(1) indexed block sequences, anchors `&a` / aliases `*a` / merge keys `<<:`, and official `yaml-test-suite` decoder CLI (`tools/yaml_test_decoder.sdr`).
- **100% `std.codec` compatible**: `parse`, `parseError`, `parseNamed`, `decodeString`, `stringify`, `toYaml` mirror `json.sdr` and `toml.sdr`, plus multi-document `parseAll` / `decodeAll` / `stringifyAll`.
- **Lossless `YamlNode` AST**: `parseNode` / `parseNodes` preserve source `Span`, `Tag`, `ScalarStyle`, and non-string keys before lowering to `std.codec.Value`.

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 sidra fmt --check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra verify
MACOSX_DEPLOYMENT_TARGET=14.0 sidra doc yaml
MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
```
