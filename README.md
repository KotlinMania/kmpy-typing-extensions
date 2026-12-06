# kmpy-typing-extensions

Kotlin Multiplatform transliteration scaffold for [typing-extensions `v4.16.0`][upstream].

- **Upstream archive**: `typing_extensions-4.16.0.tar.gz`
- **SHA-256**: `dc983d19a509c94dba722ee6abd33940f7c05a89e243c47e907eb4db6f1a43e5`
- **License**: `PSF-2.0`
- **Kotlin namespace**: `io.github.kotlinmania.typingextensions`
- **Package source root**: `tmp/typing_extensions-4.16.0/src/` (1 package `.py` modules)
- **Upstream source inventory (excl. tests/docs)**: 3 `.py`
- **Sibling `kmpy-*` dependencies**: none (zero-dependency leaf)

## Transliteration & Verification

```sh
./scripts/regenerate-python.sh
./scripts/regenerate-python.sh --check
./gradlew test
./gradlew build
```

[upstream]: https://github.com/python/typing_extensions
