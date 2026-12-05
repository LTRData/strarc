# strarc architecture

strarc is a streaming Windows backup/restore utility and C++ StrArc interface, not a tar/ZIP writer, a whole-system snapshot solution or an integrity-verification format.

| Area | Source |
| --- | --- |
| Executable startup and options | exemain.cpp, parsecmd.cpp |
| Shared library interface and coordination | strarc.hpp, strarc.cpp, constnam.cpp |
| Backup traversal and stream output | backup.cpp |
| Sequential parsing, recovery and restore | restore.cpp |
| Direct backup-stream copying | bfcopy.cpp |
| Registry snapshots | regsnap.cpp |
| Hard-link operations and tracking | lnk.c, lnk.h, linktrack.hpp |
| Format contract and tests | docs/archive-format.md, tests/ |

Data flows from Windows BackupRead into sequential archive framing, then through an archive file, pipe or external filter to the restore parser and BackupWrite. Registry snapshots are distinct from VSS/application-consistent system snapshots. Preserve file data and metadata contracts, but do not claim preservation beyond the documented filesystem/API limits (for example EFS encryption state is not preserved).

The archive format is defined in [docs/archive-format.md](docs/archive-format.md). Successful entries retain historical framing: 20-byte fixed stream prefix, variable name and declared payload. The 0.4.0 failed-entry marker terminates a failed source entry at a parsed stream boundary; it is not passed to BackupWrite. Keep nonseekable input/output support, bounded prefix buffering and 64-bit length accounting. Source failures may require padding already-advertised payloads; cancellation or output failure must stop rather than append behind incomplete framing. Restore must not confuse marker-like payload data with control records.

Restore handles selection, existing-file policy, metadata and link tracking. Discard only the opened failed regular-file destination when appropriate; do not delete skipped/existing destinations or recovered directory children. Overwrite is not transactional. Resynchronization only finds headers in bytes the parser reaches, and the format has no cryptographic integrity guarantee.

The CLI owns argument selection, progress, summary and exit behavior. Keep binary archive stdout free of diagnostics. The reusable StrArc class and source/library build are separate from the executable entry point. Shared native helpers come from include/libsrc, with optional props and external Windows libraries; avoid duplicating them here.

The portable reliability runner uses actual production methods with Win32 doubles; the Windows smoke test exercises native file/pipe restoration. Neither alone proves every NTFS metadata and platform behavior.
