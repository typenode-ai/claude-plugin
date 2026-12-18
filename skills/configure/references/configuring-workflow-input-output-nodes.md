# Input and output contracts

A Draft has exactly one Input step and one Output step, identified by type rather than key. Adding a second is refused; a Draft holding extras can remove them. Include descriptions that explain the caller's fields and the returned result.

Input `fields.input_json_schema` defines the payload expected from the actual caller. Webhook, email and schedule admission are selected by the separate trigger's `trigger_type`. Tool invocation and transport envelopes have different roles. Schema property descriptions carry caller instructions. Collect only data needed for the task.

Every schema is checked as JSON Schema 2020-12, and any 2020-12 construct is accepted except `$dynamicRef` and `$dynamicAnchor`, which the payload check cannot enforce. Leaving `$schema` out is fine; a `$schema` naming another draft is `UNSUPPORTED_SCHEMA_DIALECT`. The Input schema's root is `"type": "object"` (`INPUT_SCHEMA_ROOT_NOT_OBJECT`). A root `anyOf`, `oneOf` or `allOf` is `NO_COMPOSITION_AT_SCHEMA_ROOT`: AI clients may reject the tool, and with it every other tool on its connector, so nest the alternatives under a property. Each schema Problem names the setting as a JSON Pointer.

Output `fields.output_json_schema` documents the returned object for authors and callers. Its root is `"type": "object"` (`OUTPUT_SCHEMA_ROOT_NOT_OBJECT`). A literally empty schema `{}` is rejected. An object schema with empty `properties` is permitted; it does not require invented response fields. Set `required` and `additionalProperties` to the intended contract. The immediate predecessor must be a transformation that returns this shape. No Run is refused because its result differs from the schema, but a Run started through MCP must return a JSON object.

Example schema:

```json
{
  "type": "object",
  "properties": { "customer_id": { "type": "string" }, "found": { "type": "boolean" } },
  "required": ["found"],
  "additionalProperties": false
}
```

Test required fields, missing versus explicit null, nested types and every branch's final output. Define an explicit expected-negative response rather than making a provider failure look like a successful result.

When defining caller input or accessing trigger payloads, read [ingress](ingress.md).

When a workflow behaves differently depending on who started it or answered a wait, read [caller-rules](caller-rules.md).
