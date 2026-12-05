# strarc agent instructions

Read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md), [BUILD.md](BUILD.md), [CONTRIBUTING.md](CONTRIBUTING.md), [archive-format.md](docs/archive-format.md) and [tests/README.md](tests/README.md). strarc remains in practical use. Preserve existing backup, restore and scripting behavior; do not treat historical build paths as evidence that the project should be retired.

- Preserve successful archive bytes and backward reading compatibility. The on-disk stream header is 20 bytes, not sizeof(WIN32_STREAM_ID). Follow the format document for failed-entry records, lengths, framing, short reads/writes, nonseekable streams and resynchronization.
- Do not silently report incomplete backups/restores as successful. Preserve failure reporting, cancellation, archive attributes, hard-link tracking and the distinction between source, output and destination failures. A failed-entry record is not a pathname deletion instruction.
- Preserve NT backup API contracts, backup context and handle ownership, metadata/security streams, sparse files, reparse points, alternate streams and directory/link semantics. Consider privileges, path confinement and malformed archives. Consult applicable Windows API documentation and distinguish actual native behavior from modeled behavior.
- Keep CLI switches, binary stdout, diagnostics on stderr and existing exit/reporting contracts compatible. Avoid whole-file staging or seeking assumptions in streaming paths.
- Add regression cases to the existing production-method fault-injection harness and run it. Use the native Windows smoke test on a freshly built executable and disposable NTFS data for relevant changes; distinguish portable doubles from native integration results.
- Preserve legacy configurations and warning policy unless a deliberate change is approved. Use shared [include](https://github.com/LTRData/include), [libsrc](https://github.com/LTRData/libsrc) and [props](https://github.com/LTRData/props) rather than duplicate helpers. Follow local style and keep changes scoped.
- Preserve MIT notices; do not alter release/signing/publishing settings or merge PRs without authorization.
