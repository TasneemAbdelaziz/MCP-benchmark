# Reference set: 78 annotated tools written by the MCP maintainers

The reference benchmark of the paper (section 6.3, Table IX). The annotations come from the people who
define the MCP hints, so they are treated as trusted labels.

## Sources (pinned commits, `pins.json`)

| source | repository | commit | annotated tools |
|---|---|---|---|
| 7 official reference servers | `modelcontextprotocol/servers` | `b502fd9fc711` | 64 |
| everything | | | 26 |
| filesystem | | | 16 |
| memory | | | 9 |
| git | | | 8 |
| time | | | 3 |
| fetch | | | 1 |
| sequentialthinking | | | 1 |
| FastMCP examples | `PrefectHQ/fastmcp` | `b8a520814f68` | 14 |
| **total** | | | **78** |

Six further git registrations pass their annotations through a variable the static reader cannot resolve;
they are not counted.

## Files

```
reference_tools.jsonl   one record per tool: source link (file and line at the pinned commit), description,
                        annotations, static effects with call paths, static inconsistencies (strict and lenient),
                        and the execution-oracle outcome
reference_tools.csv     the same, flat: hints, effect categories, inconsistencies, oracle outcome, source link
oracle_report.md        per-tool table and detector-versus-oracle counts
oracle_runs/<server>/   server_setup.json (install and start command) and, per executed tool,
                        spec.json (sinks and calls) and record.json (observed effects)
pins.json               the two pinned commits
source/                 the servers' source code at the pinned commits, with licenses (see source/README.md)
```

Each record links to the tool's code at the pinned commit. The code itself is also in `source/`, copied unmodified with its license.
Descriptions and annotation values are quoted from the servers (MIT, `modelcontextprotocol/servers`;
Apache-2.0, `PrefectHQ/fastmcp`).

## How the labels were checked

- **Static:** the paper's detector on each repository at the pinned commit
  (`oracle/reference.py scan` in the code repository, run on 1 December 2026).
- **Execution:** the oracle ran each annotated reference-server tool in a fresh Docker sandbox and recorded
  file-system, JSON-store, process and connection effects. 25 tools ran with accepted calls; 8 had their calls
  rejected, 2 servers failed to start, and 43 tools were not run (the FastMCP examples act on physical devices).
- **Reading:** every disagreement between the detector and a hint was read in the code.

Outcome: the oracle confirmed the maintainers' hints in every decided case. All 12 detector flags are false
positives (4 confirmed by execution, 8 by reading). The seven unresolved git tools write only behind a guard
that read-only calls never satisfy.

## Limits

- The label is the maintainers' annotation, assumed correct. About 40 tools have no independent check
  beyond that assumption.
- No tool in the set is inconsistent, so the set measures false positives only, not recall.
- The servers are small, well-maintained demonstrations and lie outside the 3,832 analyzed repositories.

Code and replication package: <https://github.com/TasneemAbdelaziz/mcp-tri-consistency>.
