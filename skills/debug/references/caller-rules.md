# Who started a run

Step code can see how a run started and who started it, as Typenode verified them when it admitted the run. It never sees what that caller may do. Admission has already decided who may start the run (the trigger's authentication, and a member's roles and resource access) and who may answer its waits, and step code runs after that: a rule in step code can only route an admitted run differently, never admit one.

- `nodes.input.trigger` is `{ kind, id, test }`. `kind` is `webhook`, `mcp`, `manual`, `email` or `schedule`; `id` names the trigger for webhook, email and schedule runs; `test` is true on a test run.
- `nodes.input.caller` is who started the run. Schedule, email and open webhook (authentication `none`) runs have none.
  - `{ method: "session", principal }`: a member signed in to Typenode.
  - `{ method: "access_key", principal, key: { id } }`: an access key; `principal` is the key's holder.
  - `{ method: "agent", principal, agent: { id, name, app } }`: an AI app acting for the member through its grant.
  - `{ method: "secret" | "signature", secret }`: a webhook verified by a static secret or a signature; `secret` is the matched secret's name, which identifies the partner.
- `principal` is `{ kind, id }`, where `kind` is `member` or `service_account`.
- `nodes.<wait_key>.submitted_by` is who submitted a received Wait for input step's input, in the same shape without the secret forms. A timed-out wait has none.

Key a rule on `principal.id`, or on `secret` for a per-partner webhook; a rule on `principal.id` keeps working when an Agent reconnects. `agent.name` and `agent.app` are labels any app can register under, so a rule on them restricts nothing. `method` says how a call was proven, not whether a person was present: a member's personal access key pasted into an AI tool reports `access_key`.

Every rule fails closed. A missing `caller`, `principal` or `submitted_by` means "not allowed", never "someone else" or "not the same person". Check that the ID exists before comparing it, because an unset variable compared with a missing ID is `undefined === undefined`, which is true:

```javascript
const callerId = nodes.input.caller?.principal?.id;
const allowed = typeof callerId === "string" && callerId === vars.FINANCE_LEAD_ID;
const handles = [];
if (allowed) {
  handles.push("allowed");
} else {
  handles.push("fallback");
}
return { handles };
```

For a per-partner webhook, compare the matched secret's name:

```javascript
const partner = nodes.input.caller?.secret;
const handles = [];
if (partner === "ACME_WEBHOOK_SECRET") {
  handles.push("acme");
} else {
  handles.push("fallback");
}
return { handles };
```

A run's caller and a wait's submitter hold IDs and a secret's name only, never a member's name or email. To turn a name or email the builder gives into a member ID, call `list_members` when it is available; show the builder the member it found, or every candidate when it finds several, and use only the one they confirm. When it finds none or is unavailable, ask the builder who they mean rather than guessing an ID. A service account's ID comes from `list_service_accounts`. Keep allowed IDs in a variable such as `vars.FINANCE_LEAD_ID`, set in every environment the workflow runs in, so the rule can change without editing code; an unset variable allows no one.
