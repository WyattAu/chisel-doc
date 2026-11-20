# Pattern adoption

Chisel Docs is an industrial-hardening fork of PdfCraft: a 33-crate
pure-Rust PDF workspace under a defence-grade gate program. The rows
below cover only what this repository's code genuinely realizes;
platform-side mechanisms (audit chain implementation, content-addressed
assets, JWT sessions) live in chisel-platform.

| Pattern | Status | Evidence |
|---|---|---|
| P67 | adopted | crates/cos/fuzz/fuzz_targets/lexer_object.rs (structure-aware fuzz targets over the untrusted PDF parsers, alongside crates/cos/fuzz/fuzz_targets/parse_indirect.rs; further targets under crates/filters/fuzz and crates/js/fuzz) |
| P83 | partial | crates/audit/src/lib.rs:227 (every redaction becomes a chain entry rather than a history-panel row; the chain itself is owned by the published chisel-audit crate, this repo is the seam) |
| T49 | partial | crates/oracle/src/lib.rs:1 (renderer output is checked against independent oracle implementations; a missing oracle is a declared skip or a failure, never a silent pass) |
