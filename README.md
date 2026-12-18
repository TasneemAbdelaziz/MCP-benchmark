# MCP Tri-Consistency Benchmark

A dataset of Model Context Protocol (MCP) tools from open-source servers, for studying whether a tool's
**code (C)**, **description (D)** and **annotations (A)** agree. Annotations are the behavioral hints a developer
declares on a tool: `readOnlyHint`, `destructiveHint`, `idempotentHint` and `openWorldHint`.

Built for the paper *Behavioral tri-consistency of MCP servers* (Tasneem AbdElaziz, Menna Samy, Mohammed Elkholy,
Alamein International University). Code, detector and full replication package:
<https://github.com/TasneemAbdelaziz/mcp-tri-consistency>.

## At a glance

| Item | Count |
|---|---|
| Sampling frame (repositories, after merging sources and removing forks and duplicates) | 51,473 |
| Repositories sampled (fixed-seed shuffle), each pinned to one commit | 5,000 |
| Repositories analyzed | 3,832 |
| Tool registrations found (Python and TypeScript/JavaScript) | 62,375 |
| Tools with at least one explicit hint (`true`/`false`) | 32,353 |
| Random tri-consistency sample A (tools with code, description and annotations) | 500 |
| Independent tri-consistency sample B (repositories of A excluded) | 500 |
| Human-labeled development set | 40 |
| Human-labeled evaluation set | 20 (18 after two repositories were deleted) |

## Sources

1. **Official MCP Registry:** 14,861 servers published as npm or PyPI packages.
2. **GitHub code search** for the annotation names in Python and TypeScript/JavaScript files: 41,108 repositories.
3. **Census of remote servers:** anonymous `tools/list` requests reached 3,718 servers with 77,084 tools. These are
   used only to find the repositories; remote tools without code are not part of this dataset.

The frame targets annotated tools; it does not represent every MCP server.

## Layout

```
frame/
  repositories_frame.csv              the 51,473-repository sampling frame and the source(s) of each repository
  repositories_sample5000_scan.csv    the 5,000 sampled repositories: pinned commit, scan status, tool counts
tools/
  tools_v3.csv                        all 62,375 tools, one row each (description, hints, effects, rules, GitHub link)
  by_repo/<owner>__<repo>.jsonl       the full record of every tool, one file per repository (2,733 files)
  tools_v3.jsonl.gz                   the same full records in a single compressed file
samples/
  tri500_A_sample.jsonl               sample A (seed 2030) and its population (population.json)
  tri500_B_sample.jsonl               sample B and its population
  rq1_eval20_sample.csv               the evaluation set
  mutation_hosts_*.csv                repositories used as hosts for mutation testing
labels/
  rules_v1.0_FROZEN.md, mapping_v0.4.md   labeling rules and the code/description-to-annotation mapping
  human/                              human labels: development set (code and description), evaluation set (code)
  model/                              model-generated description claims for samples A and B (prompt DA v0.2)
mutation/                             mutation-testing reports
```

## Tool records (`tools/by_repo/*.jsonl`, `tools/tools_v3.jsonl.gz`): one record per tool registration

| Field | Meaning |
|---|---|
| `repo`, `sha` | GitHub repository and the pinned commit |
| `file`, `line`, `tool`, `style` | where and how the tool is registered, and its name |
| `lang` | `python` or `ts` |
| `description` | the tool description as written in the source |
| `annotations`, `annotations_kind` | the declared hints, as read statically |
| `has_explicit_hint` | true if at least one hint is explicitly `true` or `false` (the 32,353-tool set) |
| `handler`, `handler_line`, `entry` | the resolved handler function; empty `entry` means no handler was resolved |
| `effects` | code effects found by the static detector (v3): category, sink, file, line, call path |
| `inconsistencies`, `inconsistencies_lenient` | code–annotation contradictions under the strict and lenient rules |
| `review` | findings flagged for manual review |
| `mcp_imports`, `package_root` | MCP imports and the analyzed package root |

`effects` and `inconsistencies` are **detector output**, not ground truth. The detector follows calls up to depth
three and only through a curated sink catalog, so a missing effect is weak evidence that the effect is absent.

`tools/tools_v3.csv` flattens the same records: one column per hint, effects as `category:sink@file:line`,
rule names for the strict and lenient inconsistencies, and a link to the registration at the pinned commit.

The source code of the repositories is not included: it belongs to its owners, and many repositories carry no
license that permits redistribution. Every record points to the exact commit, so the code can be fetched from GitHub.

## Label provenance

- **Human labels** (`labels/human/`): labeled under the frozen rules v1.0. The development set was labeled
  independently by two annotators and adjudicated by consensus; the evaluation set was labeled by one annotator,
  blind to the detector.
- **Model-generated labels** (`labels/model/`): description claims extracted by a language model with the frozen
  prompt DA v0.2. Every evidence span is an exact substring of the description. They are model output, not human
  ground truth.

## Notes and limitations

- Descriptions and code belong to their original repositories and stay under their original licenses. This dataset
  stores pointers (repository, commit, file, line), the extracted description text and derived labels.
- About 4.5% of the sampled repositories were later deleted or made private.
- Remote-only servers enter only through their descriptions and are not included as tools.

## Citation

If you use this dataset, please cite the paper (citation to be added on publication).

## License

Labels, annotations of the authors and documentation: CC BY 4.0. Third-party descriptions and code remain under
their original licenses.
