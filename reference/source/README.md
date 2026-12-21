# Source code of the reference servers

Copied unmodified from the pinned commits, so the 78 tools can be read without leaving this repository.

| folder | origin | commit | license |
|---|---|---|---|
| `modelcontextprotocol-servers/` | https://github.com/modelcontextprotocol/servers | `b502fd9fc711de7285977396db3b8a732d1c9f64` | MIT (`modelcontextprotocol-servers/LICENSE`) |
| `fastmcp/` | https://github.com/PrefectHQ/fastmcp | `b8a520814f68c1321765daed4921ad752475d790` | Apache-2.0 (`fastmcp/LICENSE`) |

Contents:
- `modelcontextprotocol-servers/src/`: the seven servers (everything, fetch, filesystem, git, memory,
  sequentialthinking, time), plus the root `package.json`, `package-lock.json` and `tsconfig.json`
  that the TypeScript servers build with;
- `fastmcp/examples/`: the files that register the 14 annotated example tools (`get_file.py` and the
  `smart_home` example package).

Copyright remains with the original authors. No file was changed. The `file` and `line` fields in
`../reference_tools.jsonl` refer to paths inside these folders (FastMCP paths start at `examples/`).
