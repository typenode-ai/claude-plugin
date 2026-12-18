# Wait for input

Configure `fields.input_json_schema` and a required `fields.timeout` between one minute and 365 days. Use schema descriptions to explain what the responder supplies. The fixed handles are `received` and `timeout`; connect both into complete paths. Keep wait steps outside loop bodies. Shared downstream single-input steps require a merge.

The destination validates submitted input before accepting it. Downstream code reads `nodes.review_order.submitted_input`, and who submitted it at `nodes.review_order.submitted_by`. For approve/reject behavior, follow `received` with a decision inspecting the submitted decision value. A timeout is a separate path and supplies neither.

To stop a requester approving their own request, require both IDs, require them to differ, and still check the submitted decision:

```javascript
const requesterId = nodes.input.caller?.principal?.id;
const approverId = nodes.review_order.submitted_by?.principal?.id;
const decision = nodes.review_order.submitted_input?.decision;
const independent =
  typeof requesterId === "string" && typeof approverId === "string" && requesterId !== approverId;
const handles = [];
if (independent && decision === "approve") {
  handles.push("approved");
} else {
  handles.push("fallback");
}
return { handles };
```

To accept an answer only from a member signed in to Typenode, rather than an AI app or an access key, also require `nodes.review_order.submitted_by?.method === "session"`.

Example fields:

```json
{
  "input_json_schema": {
    "type": "object",
    "properties": { "decision": { "type": "string", "enum": ["approve", "reject"] } },
    "required": ["decision"]
  },
  "timeout": "24 hours"
}
```

To answer an existing wait:

1. Read the particular run and its `pending_inputs`; retain the exact `node_key`, schema and deadline. There may be several pending rows. Ask for the intended wait if ambiguous.
2. Collect schema-required values from the authorized responder. An absent `properties` does not imply `{}`: number, boolean, string, null, array and object inputs remain distinct according to the actual schema. Submit `{}` only when it satisfies that schema and intent.
3. Call `resume_execution` with that run ID, step key, a new UUIDv4 `request_id`, and `input_json` containing the JSON serialization of the intended value. A JSON-looking string still needs JSON string quotes.
4. A `received` receipt means accepted delivery. Read the run afterward to verify continuation; it does not prove downstream completion. A schema refusal leaves the input pending. For an answered, timed-out or failed wait, re-read before changing the request.

For an uncertain delivery, preserve the original request identity and complete arguments only when following the tool's explicit replay guidance. Changing the value under the same ID conflicts. Durable input collection may outlast synchronous caller continuation; follow the returned observation path rather than waiting indefinitely or repeating the invocation.

When writing step code or reading branch/loop outputs, read [runtime-data](runtime-data.md).

When a tool fails or an operation's outcome is uncertain, read [repair](repair.md).

When a workflow behaves differently depending on who started it or answered a wait, read [caller-rules](caller-rules.md).
