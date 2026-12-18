# Action

An action makes exactly one `fetch` and returns the parsed provider body unchanged. Include semantic `mode:"read"|"write"` on add, and update it when the operation's effect changes. Judge the effect from provider behavior rather than the HTTP verb.

The publish validator admits this ordered skeleton:

1. Leading `const` or `let` declarations for upstream inputs and request construction. `secrets.NAME` may be used directly anywhere in them, for example inside a header value.
2. `const response = await fetch(url, init)` (or the one-argument form).
3. `const body = await response.json()` or `.text()`; with `responseType: "file"` in `init`, `.file()` keeps the response as a File.
4. `const accepted = ...` using provider-documented acceptance.
5. `if (!accepted) throw new Error(...)` immediately afterward, with secret-free error text.
6. Final `return body`.

Build URL/query and JSON or form payloads as expressions in leading declarations; a request body may also be a File, or `files.multipart([[name, text or File], …])`. Optional fields may use conditional object spreads. Bind `response`, `body` and `accepted` by those exact names, with `const`. Reassigning a declared name is not supported. No second HTTP call, response reshaping, extra response branch, or additional statements belong in this skeleton. `fetch` is the Runtime's one outside call: declaring, destructuring to, aliasing or spreading it is `RESERVED_NAME_VIOLATION`. Every code Problem names its line and column.

## Read example

Read a public sample record without credentials or Workspace data.

```javascript
const response = await fetch("https://jsonplaceholder.typicode.com/todos/1");
const body = await response.json();
const accepted = response.ok;
if (!accepted) throw new Error("Sample record lookup failed");
return body;
```

## Write to an authenticated provider

Use the endpoint and method documented by the intended provider. Derive the request body from the required workflow inputs or upstream results. Set the Action mode to write when the provider operation changes data.

Use a Secret or connected Credential already configured for the selected Environment. If the required credential is missing, use Typenode's browser setup and verify its metadata before continuing. In the leading request declaration, reference the configured credential by name using the Action Runtime's `secrets.NAME` field. Apply it only where the provider's authentication scheme requires it. For bearer authentication, build the Authorization header with the Bearer prefix followed by the configured credential. For a JSON request, declare the content type and serialize the payload before making the request. Keep credential values out of chat, source text, results and errors.

Use the same single-request structure as the read example. Parse the body as documented by the provider, check the provider's acceptance condition and return the parsed body unchanged. Keep errors free of credentials and request data.

For a documented JSON 404 meaning no matching record, `const accepted = response.ok || response.status === 404` can accept that business outcome. A following transformation reads the recorded status and normalizes it. Select `.text()` for an empty/text endpoint instead of assuming every response contains JSON. An action's returned body becomes the exchange's `response.body`; downstream readers retain status and headers alongside it.

When writing step code or reading branch/loop outputs, read [runtime-data](runtime-data.md).

When configuring connections, credentials, or consequential actions, read [handoffs](handoffs.md).
