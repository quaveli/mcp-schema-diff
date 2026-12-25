# MCP Schema Diff

Compare two MCP `tools/list` snapshots and see which schema changes could break existing agents before you release.

**Use it in the browser:** https://mcp-schema-diff.vitnag17.workers.dev/mcp-schema-diff

Free. No account, no API key. The comparison runs locally in your browser: snapshots are not uploaded, and the tool never calls your server or executes your tools.

## Results

| Result | Meaning |
| --- | --- |
| `PASS` | The supported checks found no breaking change. This is not a guarantee of runtime compatibility. |
| `REVIEW` | A constraint changed, the input was incomplete, or compatibility could not be established. |
| `BLOCK` | A tool that existed before is gone. Agents that call it will need an update. |

It looks for removed tools, new required fields, narrowed input types and enums, tighter numeric limits, removed input properties and similar input-schema changes. You can download the report as JSON.

## How to use it

1. Save the full `tools/list` response of your current release.
2. Save the same response of your release candidate.
3. Paste both and press **Compare snapshots**.

Follow `nextCursor` until you have every page, then combine the tools into one snapshot.

## Limits

- Up to 128 KiB and 200 tools per snapshot.
- External references are not resolved.
- Schema features the comparator does not support lead to `REVIEW`, not to a silent `PASS`.

## About this repository

It holds the documentation and the issue tracker. The tool itself is served at the link above.

Found a wrong verdict? Please open an issue with two small snapshots, with private data removed.

Made by [Quaveli Labs](https://quaveli.com).
