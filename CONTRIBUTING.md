# Contributing to strarc

strarc remains in practical use. Read [AGENTS.md](AGENTS.md), [BUILD.md](BUILD.md), [ARCHITECTURE.md](ARCHITECTURE.md), [format documentation](docs/archive-format.md) and [tests](tests/README.md).

Explain the failure or use case, affected CLI/library contract, archive compatibility and target Windows/toolchain. Preserve successful archive bytes, older archive reading, streaming I/O, metadata and existing scripts unless an intentional change is approved. Specify format changes precisely, including old-reader limitations and recovery behavior. Do not treat the historical manual as authoritative over current source; keep historical context clear.

Supply a focused regression reproducing the issue, preferably using independent expected archive bytes or a native-produced fixture as appropriate. Exercise truncated/malformed streams, error propagation, cancellation and nonseekable paths where relevant. Use disposable files/NTFS volumes and test permissions, link/reparse behavior and restored content rather than only exit status. Never test destructive restore on production data.

Run the portable reliability harness and relevant native smoke checks; document exact commands, tool versions, revisions, warnings and limitations. Cite applicable API documentation and distinguish specification, observed native results and simulation. Follow local style and existing warning settings; avoid unrelated refactors or duplicate shared helpers.

Preserve the MIT license and historical attribution. Coordinate changes in shared repositories separately. Maintainers decide releases, signing and merges; no private deployment/install paths are needed for development validation.
