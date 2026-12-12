# Graph Merge Action

Review the exact GitHub pull request or merge-queue candidate and point to the source of workflow configuration failures. The Action reads committed Git files and uses Relate to trace supported cross-file relationships.

## Quick start

Run on a Linux x64 runner. Use the default event checkout so GitHub checks out the candidate commit. The Action needs no API key or separate database server.

```yaml
name: Graph Merge
on:
  pull_request:
  merge_group:
    types: [checks_requested]
permissions:
  contents: read
jobs:
  graph-merge:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6
        with:
          persist-credentials: false
      - uses: Prathamesh51-debug/graph-merge-action@v0.1.0
        with:
          policy: workflow-needs
          workflow: .github/workflows/ci.yml
```

Once the release is available, you can replace the version tag with its full commit SHA. Start with an optional check so you can tune the policy to your workflows.

## Choose a policy

| Policy | Inputs | Check |
| --- | --- | --- |
| `buf-version` | `task` and `workflow` | Compare a Taskfile Buf installer version with explicit Buf Action pins and trace downstream jobs. |
| `task-entry` | `task`, optionally `workflow` | Trace direct and supported indirect CI calls to a Taskfile task and flag calls to internal tasks. |
| `source-syntax` | `source`, optionally `workflow` | Parse a committed `.mjs`, `.ts`, or `.mts` module. |
| `workflow-needs` | `workflow` | Report missing job names and cycles in declared `needs` relationships. |

Set `repository-path` when the candidate was checked out into a subdirectory. It defaults to the workflow workspace. A pass exits 0, a confirmed finding exits 1, and an inconclusive check or setup error exits 2. Review the annotations and job summary for context. The Action installs Node.js 24 and a checksum-pinned Relate binary. It reads candidate files without executing their commands.

See the [original Graph Merge project and incident replays](https://github.com/Prathamesh51-debug/GraphMerge/tree/3fc9b24d014aa5beae2dc287d91414137856a9f4).
