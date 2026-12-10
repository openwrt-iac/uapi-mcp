# uapi-mcp

MCP server that exposes uapi, the native HTTP REST API of OpenWrt, to LLM agents as tools. Runs locally on the agent's host as a stdio process spawned by the MCP client, and talks to a router's uapi endpoint over HTTP. Go, one static binary, no runtime state of its own.

Third member of the openwrt-iac family: uapi is the server, terraform-provider-uapi drives it from IaC, uapi-mcp drives it from an agent's session. Module path: `github.com/openwrt-iac/uapi-mcp`.

This file is the founding document and the every-turn meta document: project identity, non-negotiables, tool design, and pointers to the family.

## Non-negotiables

1. **uapi over HTTP only.** The server consumes the curated REST endpoints of the router's uapi. No ssh, no uci, no ubus, no `/etc/config` access. The API is the only supported path to the box.
2. **Local stdio process.** The MCP host (OpenCode, Claude Code, gh-aw) spawns the binary and owns its lifecycle; stdio is the only transport. No daemon, no listening socket, no transport auth to design.
3. **Same client discipline as the provider.** Its four forward-compatibility invariants, verbatim:
   - read responses into a map and pick known keys; never strict-decode into structs that reject unknown fields, uapi adds response fields within a major
   - no client-side enum validation; `proto`, `target` and friends are strings checked server-side, and uapi may add values within a major
   - branch on HTTP status, not on the error `code` string
   - never hardcode the API major; the version lives in the user-supplied endpoint path
4. **Credentials from the environment, same names and semantics as the provider:** `UAPI_ENDPOINT`, `UAPI_TOKEN`, `UAPI_INSECURE`. The token carries the authority (scope syntax in uapi `docs/tokens.md`); the server adds none of its own.
5. **One tool call, one request.** A uapi write is a transaction (stage, validate, commit, reload) in a single HTTP request, so no tool spans several requests and none needs client-side batching.

## Tool design

- One tool per curated endpoint, named after it: `network_interfaces_list`, `network_rule_replace`, `firewall_rule_delete`. Action words map to verbs: list/read (GET), create (POST), an action (POST on a literal segment after the item id: `firewall_rule_adopt`, `uapi_service_recover`), replace (PUT), merge (PATCH, RFC 7396 only: the tool never sends RFC 6902 JSON Patch), delete (DELETE).
- Collection tools keep the plural resource name, item tools take the singular (`network_interfaces_list` against `network_interface_replace`). The 4.1.1 spec yields 272 tools; the count lives in the generator tests and moves only with the vendored spec.
- Full read and write surface from the first release, same parity as the provider. `/raw` is excluded: the provider forbids it, and an agent gains nothing from uci field names that no release promises to keep. The catalog is the spec, minus `/raw`.
- Tool inputs: path parameters and user-facing query parameters (`managed`, `validate`) are top-level arguments; a request body is the whole input when the endpoint has no path parameters, and a `body` object beside the id otherwise. ETag preconditions (`if_match`, `if_none_match`) are deliberately not exposed: reads do not surface ETags, so an agent has nothing to guard with, and an interactive agent re-reads anyway. `limit` and `cursor` are not exposed either: the client walks every page, and an agent cursor would answer a partial list that reads as the whole collection.
- Annotations tell the truth: `readOnlyHint` on reads, `destructiveHint` on delete and replace, `idempotentHint` where the verb is. PUT with `id` is replace; the response says what uci holds now. `openWorldHint` is false: the domain of every tool is this one router.
- Errors carry the endpoint, the HTTP status, and uapi's error envelope (`code` + `message`, `docs/errors.md`) verbatim: the field errors, then every other top-level field as one `name: value` line, sorted by name, such as `reload_error` and `restore_error` of a failed reload. A field that a uapi minor adds needs no release here. Retry 423 locked and 429 within a wall-clock budget as the provider does, then surface the last status. An agent that reads the error must learn what to do next, not that something failed.
- Reads return the JSON payload as received. The host and the agent format; the server does not render markdown. Writes return the payload as their own content block, so it stays valid JSON for hosts, and append the advisory headers uapi sent (every `X-Reload-*` and `X-Kernel-*` header and `X-Mgmt-Path-Warning`, sorted by name, so a header that a uapi minor adds needs no release here: uapi `docs/versioning.md` promises that these prefixes stay advisory) as a second block, a bodiless 204 included, because they say what the transaction did beyond committing uci. The WireGuard kernel peer reads carry `X-Kernel-Unread` in the same second block, merged over every page: the payload holds no peer for the interfaces it names, so an empty list beside it is not a kernel without drift. A DELETE that answers 404 is success: the section is already absent, and the result says so and quotes uapi's message. An older uapi answers the same 404 for a path that it has no handler for, and only the message tells the two apart. The instructions tell the agent what that message means.

### Generation

The catalog is generated, never hand-edited: `internal/gen` reads the vendored spec (`internal/gen/openapi.json`, copied from uapi's `build/openapi.json`) and writes `internal/tools/catalog.json`, embedded with `go:embed` and wired by `internal/tools`. `make gen` regenerates; CI fails when the committed catalog is stale.

Input schemas are the spec's request schemas, then softened, so the client never rejects a payload the server accepts:

- enums fold into property descriptions (`One of (may grow): ...`), never into validation
- defaults fold into property descriptions (`Reads <value> when unset.`): a default is the value that a field reads while its uci option is unset
- patterns, bounds (`minimum`, `maxLength`, ...) and format keywords are dropped
- `allOf` conditionals are dropped; the field descriptions carry what they taught
- every object accepts unknown properties, at every depth
- types, descriptions, `required` and `deprecated` stay
- `<Name>Patch` bodies take their field descriptions from `<Name>Request`, which the spec leaves out to save bytes on the router; the borrow happens before softening, so the Patch enum, `null` included, folds after the borrowed text

A uapi minor can add enum values, fields and query parameters, and loosen bounds: all of that passes through the softened schemas without a uapi-mcp release. The generator tests hold the line: no forbidden keyword survives anywhere in any input schema.

## Version numbering

Mirrors uapi the way the provider does: `x.y` tracks the uapi `x.y` wire surface, the patch line is our own. A uapi minor with new resources or fields maps to a uapi-mcp minor (bump the vendored spec, `make gen`, update the endpoint count in the generator tests); a uapi major maps to a major.

## Family pointers

- `~/repo/uapi`: the server, in ucode. `docs/resources.md` is the endpoint catalog, `docs/versioning.md` the stability contract, `docs/errors.md` the error shapes, `docs/tokens.md` the auth model. Its CLAUDE.md carries the org-wide workflow rules.
- `~/repo/terraform-provider-uapi`: the reference Go client. `internal/client` owns bearer auth, 423/429 retry, idempotency keys, cursor pagination and error decoding; uapi's served spec (`/api/v4/openapi.json`, vendored in the repo at `build/openapi.json`) drives its generated schemas. Reuse the patterns, ignore the tfsdk layer.
- SDK: `github.com/modelcontextprotocol/go-sdk`, the official Tier 1 Go SDK, package `mcp`.

## House style (openwrt-iac, org-wide)

- Priorities, in order: simplicity, maintainability, modularity, readability. No over-engineering, no defensive code for cases the rest of the code makes unreachable.
- All changes land via a PR, never a direct push to `main`. Branches: `feat/<topic>`, `fix/<topic>`, `release/v<version>`. One-line commit messages.
- No em-dashes, in code, comments, docs or commits. Comments are rare; when one exists it explains a non-obvious why, never the what.
- Every PR adds its `CHANGELOG.md` entry under `## [Unreleased]`, ending with `(#<PR>)`.

## Testing

Three layers, each one watching a different thing:

- Unit tests against `httptest` stubs, for the client and the tool layer: they assert handler and client behavior in isolation.
- Host-eye tests in `internal/server`: an SDK client over the in-memory transport asserts what a host receives on the wire. Both defects of the first live run (an empty collection answering `null`, the transaction footer glued to the payload) were invisible from the inside and obvious from the host side, so result shapes live here, not in the handler tests: a result that carries a payload keeps its first content block valid JSON, a write with transaction headers carries the footer as a second block, so do a DELETE 204 and a list with `X-Kernel-Unread`, and every list path has its empty-collection case.
- `make smoke` (scripts/smoke.py) drives the built binary over stdio against a real box running a real uapi; it is the gate before every tag. Anything that asserts what the router actually did needs this run, and the PR says so plainly.
