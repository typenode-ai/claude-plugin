# Author the graph

1. Read `get_workflow` with `include:["steps"]` for an existing workflow; its default summary is not the graph. Preserve returned `steps[]` keys. Create a workflow only for an authorized new-work request.
2. Add or patch steps with `update_workflow_steps`. Supply `key`, `type`, a concise purpose `description`, and `code.javascript` or `fields` for that type. Action steps also require semantic `mode:"read"|"write"`. Only a Decision step may carry connections when it is added, as its custom handles. Every other Step is added without connections, gets its fixed handles automatically and is connected afterwards; an Action or Transformation step has one exit, `success`. An unknown `fields` key is refused (`UNKNOWN_SETTING`) and nothing is saved.
3. Connect handles after their target steps exist. Respect the actual batch bound; add/configure and connect are phases that may span multiple atomic calls. A failed batch applies none of its operations.
4. Each saved edit returns the Step-rule Problems of the Steps it touched; an Edit check refusal saves nothing. Call `validate_workflow` for every Step and Workflow rule of the whole draft, including the publish source-size limit, plus its build. Repair every Problem at its Step, line and column, then re-read with `include:["steps"]`. Report a validated draft as a draft; configuration and publication have separate completion evidence.
5. Publication runs the Publish rules before accepting anything: it refuses a draft that breaks any rule, does not build, or uses a Secret or Variable with no value in the target environment. Each refusal is a Problem naming the Step, the name and the environment. Run checks are left to what only a Run can know.

| Type                                 | Fixed handles                           |
| ------------------------------------ | --------------------------------------- |
| Input, action, transformation, merge | `success`                               |
| Decision                             | `fallback` plus declared custom handles |
| Loop                                 | `loop_body`, `done`                     |
| Wait for input                       | `received`, `timeout`                   |
| Output                               | None                                    |

Operations are `add_node`, `patch_node`, `remove_node`, `connect_node_handle` and `disconnect_node_handle`. Their inputs still use the contract's `node`/`node_key` coordinates even though reads expose `steps[]`. Copy the advertised operation schema instead of inventing spellings. A Draft has exactly one Input step and one Output step, identified by type rather than key; adding a second is refused, and a Draft holding extras can remove them. A single-input step cannot receive two branches directly; connect them through a merge with at least two incoming paths.

Example connection operation, inside the tool's `operations` array:

```json
{
  "op": "connect_node_handle",
  "source_node_key": "fetch_customer",
  "source_handle": "success",
  "target_node_key": "format_customer"
}
```

Input/output and wait steps use `fields`; action/transformation/decision/loop use `code.javascript`; merge needs no code. Inspect saved keys before patching or connecting. Keep descriptions meaningful for the person viewing the workflow.

## Complete graph read

```json
{
  "tool": "get_workflow",
  "arguments": { "workflow_id": "00000000-0000-4000-8000-000000000001", "include": ["steps"] }
}
```

When writing step code or reading branch/loop outputs, read [runtime-data](runtime-data.md).

When a tool fails or an operation's outcome is uncertain, read [repair](repair.md).
