# Usage SDK specification

How every Update Prompt usage SDK behaves, whatever the language. Follow it and your SDK reports the same way as the official ones. The [Go SDK](https://github.com/Update-Prompt/usage-sdk-go) is the reference implementation.

**Keep the SDK simple.** It collects facts and sends them. Validation, normalisation, limits and every other rule live in Update Prompt. When in doubt, leave it out of the SDK.

## 1. Configuration

| Setting | Default |
|---|---|
| API key | `UPDATE_PROMPT_API_KEY`. Missing: the SDK does nothing and logs once; the application keeps running |
| Base URL | `https://usage.updateprompt.com`. `UPDATE_PROMPT_URL` overrides it, for tests. It must be `https`, except `http` to `localhost`, `127.0.0.1` or `[::1]`, so the API key never leaves the machine unencrypted. Any other: the SDK does nothing and logs once, like a missing key. Redirects aren't followed |
| Consumer id | Set per request by the application, or a function. Unset means no consumer id |
| Route | From the framework, or a function |

The send interval and the memory limit are constants, not settings.

## 2. One call

| Field | Value |
|---|---|
| `method`, `host` | As received |
| `route` | The router's template, such as `/orders/{id}`, sent to `POST /v1/usage` |
| `path` | The raw path without its query string, only when there is no template, sent to `POST /v1/usage/paths` |
| `consumer` | As set by the application, or left out |
| `timestamp` | When the request started, rounded down to the minute, UTC |
| `applied` | What the SDK applied from the deprecation signals (§7): `{"headers": [names], "status": code}`. `headers` are the names of the headers it added from the signals entry, never other headers of the response; `status` is the refusal status, left out when the application answered. `{"headers": []}` when the signals are loaded and no entry applies. Left out only before the signals were ever loaded |

Nothing from the query string is sent, neither names nor values.

The one rule in the SDK: a call with **no template that answered 404 or 405** isn't counted, so scanners and made-up methods don't create endpoints. That is the router's own answer for a path or method your API doesn't have. Only the SDK knows the status.

## 3. Counting and sending

```mermaid
flowchart LR
    C[call] -->|"+1"| B["counts: key → count"]
    B -->|"every 10 s"| F["batches of ≤ 1,000"]
    F -->|"one at a time"| G[Usage API]
    F -->|"429 / 5xx / network"| F
```

| Rule | Value |
|---|---|
| Key | Method, host, route or path, consumer, minute and `applied`. A call whose key is over 8 KB is dropped, so junk requests can't fill memory |
| Send | Every 10 s ±20% jitter: take the counts, start new ones, and split them into batches of at most 1,000 reports and under 1 MB, one endpoint per batch |
| In flight | One request at a time, oldest batch first |
| Memory limit | 16 MiB of reports, counting and waiting together, counted in bytes: each report as the bytes of its key plus 64, whatever the language holds it in. When full, calls that need a new report are dropped; existing ones keep counting. A batch's bytes are released once it is done or dropped |
| Idempotency-Key | 128 random bits, base64url, per batch, kept on every retry |
| Timeout | 10 s per request |
| Shutdown | `close` sends what's left until the application's deadline, then drops the rest |
| Serverless | `flush` at the end of an invocation |

## 4. Answers

| Answer | The SDK |
|---|---|
| 2xx (202, 207) | Done, without reading the body |
| 429, 5xx, network error | Retries the same batch after `Retry-After` (seconds or a date, at most 5 minutes), else after a backoff from 1 s doubling to 60 s, ±20%. A `Retry-After` of zero, below zero or in the past asks for no wait, so the backoff applies. A request the SDK cancels itself, such as on shutdown, isn't a failure and is retried at once |
| Any other 4xx, such as 403 when every report is over a limit | Drops the batch and logs once |

The API decides everything else: invalid reports and reports over a limit, such as the workspace's calls per month (207 when some are stored, 403 when none fit a limit), reports over 24 hours old (refused, so retries end), revoked keys (401) and rate limits (429). Reports over a limit are dropped, not retried: they are refused until the limit allows them again.

## 5. Requests

Every request to the Usage API carries:

| Header | Value |
|---|---|
| `Authorization` | `Bearer <API key>` |
| `Content-Type` | `application/json` |
| `Idempotency-Key` | The batch's key (§3) |
| `User-Agent` | `<sdk name>/<version> (<runtime>/<version>)`, such as `usage-sdk-go/0.1.0 (go1.27.3)` |

The body is `{"reports": [ ... ]}` with the fields of §2 plus `count`. The [Usage API reference](https://updateprompt.com) has the full schema and every answer.

## 6. Stats and logs

`stats` returns the calls `counted`, `sent` and `dropped`. Logs are off unless the application passes a logger, with at most one line per problem an hour.

## 7. Deprecation signals

Read `GET /v1/deprecation-signals` once a minute and add its headers and refusals to your responses.

### Reading the signals

| Step | What your SDK does |
|---|---|
| Read | `GET /v1/deprecation-signals` once a minute, with `If-None-Match` set to the last answer's `ETag`. 304 means unchanged: keep the document you have |
| Size | Read at most 16 MB of the document. A larger one can't be read |
| Can't read | Keep using the last document. Before one was ever read, apply nothing and leave `applied` out |
| Keep | Only entries whose `appliesTo` is `ALL`. Skip `NEW` entries: applying them needs each consumer's first call, which the API doesn't give yet, so new consumers get the same entry as everyone else |
| List | For each call, the `responses` of its endpoint in `endpoints` when it is listed there (see [Endpoint signals](#endpoint-signals)), else the top-level `responses` |
| Pick | The last kept entry of that list whose `from` has passed; entries come in order of `from`. None: send the API's response as it is |
| Unknown fields | Ignore them, so a document with new fields still works |

### Endpoint signals

An endpoint deprecated on its own is listed in `endpoints`, with its own `responses`:

```json
{
  "responses": [],
  "endpoints": [
    {
      "method": "POST",
      "host": "api.example.com",
      "route": "/v1/devices/register",
      "responses": [
        {
          "from": "2026-12-10T09:00:00Z",
          "appliesTo": "ALL",
          "headers": {
            "Deprecation": "@1796893200",
            "Sunset": "Wed, 10 Mar 2027 00:00:00 GMT",
            "Link": "<https://example.com/migrate>; rel=\"deprecation\"; type=\"text/html\""
          }
        },
        {
          "from": "2027-03-10T00:00:00Z",
          "appliesTo": "ALL",
          "status": 410,
          "code": "ENDPOINT_SUNSET",
          "headers": {
            "Deprecation": "@1796893200",
            "Sunset": "Wed, 10 Mar 2027 00:00:00 GMT",
            "Link": "<https://example.com/migrate>; rel=\"deprecation\"; type=\"text/html\""
          }
        }
      ]
    }
  ]
}
```

A call to a listed endpoint uses that endpoint's `responses` **instead of** the top-level ones, even when none of them has started yet. They already hold the API's deprecation where it is stricter, so never combine the two lists.

A call matches an endpoint when all three parts match:

| Part | Matches when |
|---|---|
| `method` | It is the call's method, ignoring case |
| `host` | It is the `host` your SDK reports for the call (§2), ignoring case, with its port if it has one |
| `route` | It is the call's route, exactly, with case. With a template, the route is the template as your SDK reports it (§2), such as `/orders/{id}` or `/orders/:id`. Without one, it is the `path` your SDK reports with every segment that is an id replaced by `{id}`: digits only, a UUID (8-4-4-4-12 hex digits) or 16 or more hex digits, in either case. Either way, without the query string, starting with `/`, and without trailing `/` (`/` alone stays `/`), as Update Prompt stores it |

| Call | Route it matches |
|---|---|
| Template `/orders/{id}` | `/orders/{id}` |
| No template, path `/orders/8812/items/` | `/orders/{id}/items` |
| No template, path `/keys/3f2a9c1e7b4d6a80` | `/keys/{id}` |
| No template, path `/orders/export` | `/orders/export`, never `/orders/{id}` |

Each endpoint is listed once. Look endpoints up once per document, such as in a map by method, host and route, so each call costs one lookup even with 1,000 endpoints.

### Refusals

An entry with a `status` refuses the call: answer with that status, the entry's headers, `Cache-Control: no-store` and an `application/problem+json` body (RFC 9457) instead of calling the handler:

| `code` | `type` | `title` | `detail` |
|---|---|---|---|
| `API_SUNSET` | `https://docs.updateprompt.com/errors/api-sunset` | API sunset | This API is no longer available. The Link header points to its migration guide. |
| `ENDPOINT_SUNSET` | `https://docs.updateprompt.com/errors/endpoint-sunset` | Endpoint sunset | This endpoint is no longer available. The Link header points to its migration guide. |
| Any other | `https://docs.updateprompt.com/errors/<code in lowercase, _ as ->` | The status's reason phrase | Left out |

The body also has `status` and `code`. An entry without a `code` gets `type` `about:blank` and the reason phrase as `title`, with no `code` or `detail`.

### Which calls get signals

Apply signals to every call to a route your API has, including routes added since the last report. Leave out only the calls the router answers itself with 404 or 405, for paths and methods your API doesn't have. Then your SDK answers like every other SDK, whatever the router:

| Call | What your SDK does |
|---|---|
| To a route your API has, whatever it answers, such as a 404 for a missing order | Add the headers, and refuse when the signals say so |
| To a path or method your API doesn't have, so the router answers 404 or 405 itself | Nothing: send the router's answer as it is |
| No router to ask, such as a plain handler | Treat every call as a call to a route |

Decide before the handler runs, since a refused call never reaches it. If your router only matches inside its own handler, ask it which route would match.

### What to report

Each call's report says what your SDK applied, as `applied` (§2), so Update Prompt can show how many calls get the right responses:

| Call | `applied` |
|---|---|
| Signals loaded, no entry applies or the call gets none | `{"headers": []}` |
| Entry with headers only | `{"headers": ["Deprecation", "Link", "Sunset"]}`: the entry's header names |
| Entry with a refusal | `{"headers": [...], "status": 410}`: its header names and status |
| Signals never loaded yet | Left out |

Copy the names from the entry you applied, in canonical form such as `Deprecation`, so a header added to the signals later is reported without an SDK update. Leave out a header the refusal overwrites, such as `Cache-Control`. Never list the response's other headers: they can hold information that isn't Update Prompt's to collect. Values aren't reported either.

## 8. Conformance

Every SDK tests, against a fake Usage API:

| Area | Cases |
|---|---|
| Configuration | No key or a base URL that isn't `https` (other than localhost): nothing is counted or sent; redirects aren't followed |
| Call to report | Method, host, route or path, the 404 and 405 rule, nothing from the query string, minute rounding |
| Counting | Same key adds up, a new minute splits, the 16 MiB limit keeps existing reports and drops new ones, a batch's bytes free up once it is done, keys over 8 KB are dropped |
| Sending | Batches split at 1,000 reports and 1 MB, the same Idempotency-Key on every retry, `Retry-After` in seconds and as a date, capped at 5 minutes, and zero, negative (also very large negative) or past values backing off as without one |
| Answers | 2xx done, 429 / 5xx / network retried, other 4xx dropped |
| Shutdown | `close` sends what's left, then drops the rest at its deadline |
| Deprecation signals | `If-None-Match` with the last `ETag` and 304 keeps the document; the last `ALL` entry whose `from` has passed is applied, `NEW` entries never; a call to an endpoint in `endpoints` (method and host in any case, a template, a path with ids, a trailing `/`) gets that endpoint's entries and never the top-level ones, also before they start; a similar route, such as `/orders/export` next to `/orders/{id}`, gets the top-level ones; refusals with `API_SUNSET` and `ENDPOINT_SUNSET` have their bodies; every call to a route your API has gets them, also when it answers 404; the router's own 404 and 405 get none; `applied` per §7, and different `applied` values split the report |

Shared test cases that any SDK can run are planned for this repository.
