# Developing & integrating

This document covers `bundesrat-cli` as a **TypeScript library**, plus its
architecture, testing and release setup. If you just want to use the command-line
tool, start with the **[README](README.md)** and **[Usage.md](Usage.md)** instead.

The package ships both a CLI (`bundesrat`) and a typed API client
(`BundesratClient`) for the Bundesrat's public data feeds — the data behind the
official Bundesrat iOS app, served by `www.bundesrat.de`.

**Design goals**

- **Zero runtime HTTP dependencies** — built on Node's built-in `http`/`https`
  (no axios, no fetch polyfill) and a **hand-rolled, dependency-free XML parser**
  (no `fast-xml-parser`, no `xmldom`).
- **One small dependency** for the CLI: [`commander`](https://github.com/tj/commander.js).
- **Strongly typed** — typed `Member` / `AgendaItem` / `Session` / `Appointment`
  shapes over the parsed XML, projected to their openly-licensed factual fields.
- **Open data only** — each result is projected down to a whitelist of factual
  fields; the feeds' copyright-protected editorial content (HTML `detail`/biography
  fragments, teaser `abstract`s, images) and the wholly-editorial feeds (news,
  BundesratKOMPAKT, the Stimmverteilung graphic, the Präsidium/next-sitting pages)
  are **not** exposed. See [DATA_LICENSE.md](DATA_LICENSE.md).
- **Well tested** — unit tests on Node's built-in test runner (`node --test`),
  every HTTP response mocked. The XML parser has its own edge-case suite.

## The one thing to know: `?view=renderXml`

The Bundesrat feeds are served by a Government Site Builder CMS. **A plain GET of a
feed URL returns the website's HTML shell, not XML.** You only get XML by appending
the render parameter **`?view=renderXml`**:

```
https://www.bundesrat.de/iOS/SharedDocs/3_Plenum/plenum_aktuelleSitzung_table.xml?view=renderXml
```

The client adds this parameter to every request automatically. If a response ever
comes back as HTML anyway (the feed moved, or a proxy stripped the query), the
engine detects the `<!doctype html>` / `<html>` (also behind an XML declaration or a
comment, and an XHTML `<html>` root) and throws a `BundesratParseError` with a
plain-language message rather than a cryptic parse failure. Any other XML that is not
`<iOS>` with exactly one `<list>` (an XML error envelope, a bare `<list>`, no `<list>`)
is a `BundesratParseError` too ("GET <url>: unexpected response shape: expected …"),
so a broken feed never reads as an empty one; a real empty feed is `<iOS><list/></iOS>`. So is a
list whose entries come under another name (`<person>` where `<employee>` belongs, `<item>` for
`<top>`): "expected <employee> entries in <list>, … the feed may have changed". `findMembers` also
refuses a members feed with nobody, no full member (`mitglied` written `1`), no party or no Land on
any record: the Bundesrat always has its 69 members. The MCP tool `getAgenda` says in its `reason`
when five or more items list no Drucksache at all (a renamed `<topdrucksache>`). The upstream
[bund.dev spec](https://bundesrat.api.bund.dev) documents the paths but the render
parameter is easy to miss — this was confirmed by probing the live endpoints.

## Build from source

```bash
npm install
npm run build        # compiles every workspace (tsc -b) to its dist/
```

Run the locally built CLI without a global install:

```bash
node apps/cli/dist/src/cli/index.js --help    # or: npm start -- --help
# or, after `npm link --workspace apps/cli`:
bundesrat --help
```

## Library usage

```ts
import { BundesratClient, BundesratParseError, filterMembers } from "@maschinenlesbar.org/bundesrat-cli";

const client = new BundesratClient();

const session = await client.session();     // { title, sitzung, header, stand, tops: [...] }
console.log(session.title, session.tops.length);
for (const top of session.tops) console.log(top.toptitle, top.topdrucksache);

const members = await client.members();      // Member[] (name, party, Land, flags)
const bavaria = await client.members({ state: "Bayern" });  // same filter as --state
const greens = filterMembers(members, { party: "grüne" });   // on a list already fetched

try {
  await client.appointments();               // Appointment[] (title, dates)
} catch (err) {
  if (err instanceof BundesratParseError) console.error(err.message);
}
```

### Client options

```ts
new BundesratClient({
  baseUrl: "https://www.bundesrat.de",
  timeoutMs: 15_000,
  maxRetries: 3,               // 429/503 and resets; linear backoff, or a longer Retry-After (<= 30 s)
  maxResponseBytes: 100 << 20, // the default (100 MiB); set to 0 for no limit
  userAgent: "my-app/1.0",
  transport: customTransport,
});
```

`429`/`503` and reset connections (`ECONNRESET`, `EPIPE`, `ECONNABORTED`, undici's
`UND_ERR_SOCKET`, anywhere in the error's `cause` chain) are retried up to `maxRetries`
(`0`–`10` in the CLI); a refused connection, a DNS failure and a timeout are not. Each
retry waits `retryDelayMs * attempt` (200 ms × attempt by default), or a `429`/`503`'s
`Retry-After` — delay-seconds or an IMF-fixdate HTTP-date, parsed by `parseRetryAfter` —
when that is longer. **Retries never burst:** the backoff is the floor, so `Retry-After: 0`
or a date in the past no longer sends the retries back to back. A `Retry-After` longer
than `MAX_RETRY_AFTER_MS` (30 s) is not retried: the `BundesratApiError` surfaces at
once, names the requested wait and carries it as `retryAfterMs`.
`apps/cli/test/conformance-p6-retry-policy.test.ts` checks both.

Each retry is announced: the engine option `onRetry(event: RetryEvent)` (exported type:
`{ retry` (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (userinfo
redacted) `}`) is called once per retry right before the sleep, never when there is none, and
a throw in it is swallowed. The CLI's `action()` sets it to log one `WARN` record of
`bundesrat.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s` (`retryMessage`; host only, whole
seconds, ms under 1 s). Tests: `packages/client/test/retry-hook.test.ts`, `apps/cli/test/retry-log.test.ts`.

`onWarning(message: string)` is told, once per answer, when text that was not valid was
replaced with U+FFFD (see "The XML parser"); a throw in it is swallowed, and the CLI's
`action()` logs it as a `WARN` record of `bundesrat.api`.

The engine enforces the transport contract itself, so the limits hold for a custom
transport (a `fetch` wrapper, a raw `node:http` one) too: every call races a deadline of
`timeoutMs` and gets an `AbortSignal` (`HttpRequest.signal`, honoured by the default
transport) that fires then, with the engine's timeout error as its reason (the default transport
stops with that reason, and for a signal some other caller aborted, the MCP server's tool call:
its deadline, a cancellation, it says "Request aborted by its caller before it finished", never a
timeout it didn't have; the default transport joins small chunks of a body as they arrive,
at most 1024 of them or 64 KiB, so its memory follows the bytes, not the number of chunks a
server sends); the body it gets back is checked against `maxResponseBytes`
("Response exceeded the size limit of N bytes (maxResponseBytes; --max-response-bytes on
the CLI)"); headers are read from a plain object in any key case, a fetch `Headers` or a
`Map`; the body may be any ArrayBuffer view (a `Uint8Array` from `fetch`) or an
`ArrayBuffer`, from any realm, and is decoded by the feed's declared encoding like a
`Buffer`; a response without a valid status, headers object or byte body is a
`BundesratNetworkError`. `apps/cli/test/conformance-p5-transport-contract.test.ts` covers it.

Every `BundesratNetworkError` names the request it belongs to: a timeout, the size cap, a
refused connection, a DNS failure and a reset read `GET <url> failed: <reason>` (userinfo
redacted, e.g. `GET https://www.bundesrat.de/iOS/…/mitglieder_table.xml?view=renderXml failed:
connect ECONNREFUSED 127.0.0.1:443`), with the transport's original error, scrubbed, as the
`cause`; the CLI logs that message as an ERROR record of `bundesrat.http` (exit 6). Every
error about an answer names it too, as `GET <url>: <reason>` (`describeUrl`: userinfo redacted,
cut at 500 characters): the HTML shell (`expected XML but received an HTML page`), an empty
body, an unknown charset, XML that does not parse (`the answer is not valid XML: <reason>`) and
the wrong shape (`unexpected response shape: expected …`), so a mirror given with
`--base-url` is identifiable; the CLI logs it as an ERROR record of `bundesrat.api` (exit 1).

Every option (and every `MemberFilter` key) is typed `?: T | undefined`, and `undefined` means
the same as leaving it out, so a consumer compiled with `exactOptionalPropertyTypes` can pass
`{ baseUrl: process.env.BUNDESRAT_BASE_URL }` (`packages/client/test/types.test.ts`).

The numeric options are validated in the constructor: `timeoutMs` 0..`MAX_TIMEOUT_MS`,
`maxRetries` 0..`MAX_RETRIES` (10), `retryDelayMs` 0..`MAX_RETRY_AFTER_MS`,
`maxResponseBytes` 0..`Number.MAX_SAFE_INTEGER`, integers only. Anything else (NaN,
negative, `Infinity`, fractional) throws a `BundesratValidationError` rather than
silently disabling the timeout or retrying for ever.

`baseUrl` is checked on the raw value, before trailing slashes are stripped, by the
exported `validateBaseUrl` (rule: `baseUrlProblem`, the same one the CLI's `--base-url`
uses). A blank value, surrounding or inner whitespace or control characters (`new URL()`
would hide them, so `"https://h/ "` would request `/%20/iOS/...`), an unparseable URL, a
scheme other than `http:`/`https:`, a query or fragment, a backslash (WHATWG ends an http(s)
host at `\`, so `https://u:pw@a.example\@b.example` sends the credentials to `a.example` while
a text-based reader sees `b.example`), a scheme not followed by exactly `//` and the host
(`http:host`, `http:/host`, `http:///host`, which WHATWG repairs into `http://host` silently:
`Expected an absolute http(s) URL ("https://" and the host).`), and a `%` in the userinfo that isn't an escape
(Node would fail to decode it for the Authorization header; write `%25`) each throw a
`BundesratValidationError`
(`Invalid baseUrl: <reason>`) — a configuration error, not a `BundesratNetworkError`.
Only an omitted `baseUrl` selects the default. Requests go to the base URL as WHATWG parses it
(`validateBaseUrl` returns that spelling: host lower-cased, a default port dropped, the path
percent-encoded where WHATWG does it), the reading every check of it makes, so a custom
transport that reads the request URL as text reaches the same host. `credentialsIn` reads a
userinfo where WHATWG does: after the slashes and backslashes a special scheme skips
(`http:///u:pw@h`, `https:\\u:pw@h`), up to a backslash too, so a refused value is never
echoed with its password.

A `user:password@` in the base URL (a mirror behind a login) never reaches the CLI's
output. `credentialsIn(value)` finds the exact userinfo of a URL, parseable or not, and
`redactCredentials(text, list)` replaces each `secret@` with `***@`; `redactUrl` falls
back to them for a value that doesn't parse. Only a URL with a scheme counts (a bare
`a:b@c` is a file name, a party name or a User-Agent as often as a credential), except as
the `--base-url` value, which is read as if it had one; it is found anywhere in an argument
(`urlsWithin`: each `://` found with indexOf and its scheme by walking back, so the search is
linear; at most 64 per argument), not only at its start: a padded `" https://user:pw@host"`, one after a dash
or inside a phrase reached the `--party` "no member" note, the `--state`, `-o` and
`--user-agent` refusals and commander's echo. Its percent-encoded form with the `@` (as a
request URL carries it) is replaced too.
`run()` starts with `withRedactedOutput(deps, argv)`, which collects the credentials of
every argument (and of the value part of `--opt=value`, `redactionFor`) and redacts
every line printed on stdout and every log record on stderr — commander's usage errors
echo rejected values (`argument '…' is invalid`, `unknown command '…'`, `too many
arguments … got 1: …`). The forms a server echoes a userinfo back in are replaced too:
the `Basic` value and the decoded `user:password` on stdout and stderr, the password
alone (4 characters or more) on stderr only, since it may well occur in the data. Behind
these exact strings, the userinfo of every URL in a printed text is replaced as a pattern
(`redactUrlUserinfo`, client `errors.ts`): one linear pass (each `://` found with indexOf, its
scheme by walking back), which also catches a URL glued onto the one before it
(`https://host://u:p@h`); the scheme regex it replaces was quadratic on a run of scheme
characters (`a.a.a.…`) in an answer. A
userinfo without a password (`https://TOKEN@host`, `https://TOKEN:@host`) is a token: Node
sends it as Basic `TOKEN:`, so that value, `TOKEN:` and the token itself are the forms. The
log replaces them in each record's *message*, before the record is cut and escaped, and
writes it to the raw stderr: the frame (time, level, topic) is never touched, and a
password with DEL, C1 or bidi characters is matched in its raw form.
`apps/cli/test/conformance-p1-cli-redaction.test.ts` checks ten passwords in seven URL shapes at
nine argv positions (the schemeless shape as the `--base-url` value only).

A base URL (`--base-url`, and the environment variable where the CLI reads one) is read as
a URL however its scheme is typed (`typedUrlCredentials`): missing (`alice:pw@host`) or
mistyped (`http//alice:pw@host`, the colon left out, whose userinfo is everything between the
first slashes and the last `@`), so commander's echo of a refused one shows no password.

A plain-`http:` base URL gets a warning, not a refusal. `cleartextProblem(baseUrl,
secrets)` (engine, exported) returns one sentence naming the host (`url.host`, never the
userinfo) and what travels unencrypted — the base URL's credentials when it carries
userinfo — or `undefined` for `https:`, an unparseable URL and loopback hosts
(`localhost`, `127.0.0.0/8`, `::1`). The CLI's `action()` wrapper (`shared.ts`,
`warnOnCleartext`) logs it once per run as a `WARN` record of `bundesrat.http` on stderr, after the
options are parsed and before the first request; `--help`, `--version` and usage errors
never get there. `apps/cli/test/conformance-p20-cleartext-warning.test.ts` checks it.

The library keeps them out of what a caller logs, too. The engine holds the base URL in
a real `#private` field (so `console.log(client)`, `util.inspect` and `JSON.stringify`
never show it) next to its userinfo, raw and percent-decoded, and the forms a server
echoes it back in (the `Basic` value, the decoded `user:password`, the password alone
from 4 characters — the user name when there is no password, a token sent as Basic
`TOKEN:`: `echoedCredentialForms`; each also percent-encoded, and the userinfo also as WHATWG
writes it), and scrubs them from error bodies (`BundesratApiError.body`/`detail`), transport
error text and the `cause` chain. An error body that is JSON and spells a credential with
escapes (`\"`, `\u00e4`), which the scrub of the text as sent misses but a caller who parses
`.body` sees, is kept as the decoded JSON written again with the credential as `***` (and the
`detail` snippet is taken from that); one too deeply nested to write again is `""`. Every value
of a 2xx answer the client quotes into its own errors — the root element's name, a tag name in
the parser's reason, the declared charset — is scrubbed too, before it is cut
(`RequestEngine.quoteServerValue(value)` for API code). `BundesratApiError.url` is the request URL with its userinfo redacted. Whatever
a custom transport throws (a string, fetch's `TypeError` naming the URL) reaches the
caller as a `BundesratNetworkError` with the original, scrubbed, as its `cause`.
`apps/cli/test/conformance-p2-library-redaction.test.ts` checks the client, nine failing
transports and five rejected base URLs.

`userAgent` and every `defaultHeaders` value are checked there too, with the same rule
as the CLI's `--user-agent` (`headerValueProblem`, also exported as
`assertHeaderValue(name, value)`): a blank value, a control character other than tab
(CR/LF would inject a header), DEL or a character above U+00FF throws a
`BundesratValidationError` before any request. Only an omitted `userAgent` selects the
default `bundesrat-cli`. `defaultHeaders` names must be HTTP tokens.

### Methods (one per open-data feed)

Only the three feeds that return open data are exposed. Each result is projected to
a whitelist of factual fields (`MEMBER_FIELDS` / `TOP_FIELDS` / `APPOINTMENT_FIELDS`
in `client.ts`); copyright editorial/image fields are dropped. The whitelist vouches
for a field's **plain text** only: a whitelisted element that holds markup
(`<topheader><p>…</p></topheader>`) or is repeated is dropped too, so inline
editorial HTML never passes as a nested object and every surfaced field is a
string. So is a field whose *text* holds markup — HTML inside CDATA
(`<title><![CDATA[<div class="abstract">…</div>]]></title>`, the form the feeds use for
all their editorial content) or escaped tags (`&lt;p&gt;`): the parser keeps CDATA
verbatim, so this used to pass as the field's text. A lone `<` in prose ("a < b") is not
a tag and stays. The one exception is `topdrucksache` (`REPEATABLE_FIELDS`): a TOP that covers
several Drucksachen repeats it, and each occurrence is a reference of its own, so their
plain texts are joined with `REPEAT_SEPARATOR` (`"; "`) — dropping them made the TOP
look like a procedural item. Attributes on a text element are ignored and its text is kept.

> **Maintenance:** the whitelists are fixed, so a *new* field the feed later serves is
> dropped silently — including a factual one. Revisit the lists in `client.ts` when the
> upstream feeds change; don't assume new fields flow through.

| Method | Feed | Returns |
|---|---|---|
| `session()` | current plenary sitting | `{ title?, sitzung?, header?, stand?, tops: AgendaItem[] }` (TOPs with `topurl`) |
| `members(filter?)` | members | `Member[]` (name, party, Land, status flags, url) |
| `appointments()` | Termine | `Appointment[]` (title, dates, url) |

`members({ state, party })` filters the full list the feed returns, exactly as the
CLI's `--state` / `--party` do: `state` names one of the sixteen Länder (`LAENDER`,
rule `stateProblem`) and matches it exactly, `party` a substring of the party name,
compared case-insensitively after both sides — the filter value and the member's field —
are put in one canonical form (`normalizeText`, exported: trimmed, NFC; inner whitespace
kept), and a member without the field never matches. A key the filter doesn't have (`State`, `states`, a `__proto__` key
from `JSON.parse`), a state that is not a Land (`Thueringen`, `Bay`), a non-string value,
and a value that could only match nothing each reject with `BundesratValidationError` before
any request. `state` is a token (`tokenProblem`, exported: not blank, not only invisible
characters or combining marks, no lone surrogate, no control or format character at all);
`party` is a text (`textProblem`, exported: the same, but TAB/LF/CR and ZWJ/ZWNJ allowed);
both quote the value with `quoteValue`, so `\u200b` shows. The kit's `normalizeToken`,
`splitList` and `listProblem` are exported too (this CLI has no list option). For a key
(`Invalid filter: Unknown key "State"; expected one of state, party.`): the misspelled
key used to be ignored and all 193 members came back. So is an unknown client option
(`timeout` for `timeoutMs`; the known ones are `ENGINE_OPTION_KEYS`). The same rule is
exported as the pure `filterMembers(list, filter)`. The CLI's `--state` uses the same
`stateProblem`, and an empty `--party` result gets a note on stderr, since the feed can't
tell "no such party" from "nobody". `apps/cli/test/conformance-p10-strict-filters.test.ts` checks
unknown keys, unknown Länder, arrays and NaN, and repeated `--state`/`--party` flags.

The wholly-editorial feeds (news, BundesratKOMPAKT, Stimmverteilung, Präsidium,
next-sittings) are intentionally **not** methods — their payload is
copyright-protected editorial text or images, not open data (DATA_LICENSE.md).

## The XML parser

[`parseXml`](packages/client/src/xml.ts) turns a feed document into a plain JS value:

- a leaf element → its (entity-decoded, trimmed) text;
- **CDATA content is kept verbatim** — not entity-decoded, not re-parsed (the
  `detail` fields hold HTML fragments in CDATA);
- an element with children → an object keyed by child tag name;
- **repeated siblings of the same name → an array** (a single occurrence stays a
  scalar/object — the client's `asArray` helper normalises 0/1/many);
- attributes → `@name` keys (only `<iOS version="…">` uses one);
- empty / self-closing elements → `""`.

The engine decodes the body by the encoding it is declared in: a byte-order mark (UTF-8,
UTF-16), then the XML declaration's `encoding` (`encoding="ISO-8859-1"`), then the
Content-Type's `charset`, else UTF-8. The declaration comes before the header — the
reverse of RFC 7303 — because the CMS stamps `charset=utf-8` on every feed, so a
document that declares another encoding is the better witness. An encoding
`TextDecoder` doesn't know is a `BundesratParseError`. Text is never changed silently (D2 of
the 2026-10-21 fix plan): bytes invalid in the declared encoding (an unpaired surrogate in a
UTF-16 document too) and a numeric reference to a lone surrogate (`&#xD800;`; a high and a
low reference in a row, `&#xD83D;&#xDE00;`, are the character they encode) become U+FFFD, so
the result is well-formed text `jq` reads, and the engine option `onWarning` is told how many,
naming the request: `GET <url>: 2 characters of the answer were not valid text (invalid bytes
or a lone surrogate) and replaced with U+FFFD.` The CLI logs it as a `WARN` record of
`bundesrat.api`. One bad character never sinks a whole answer. A reference past U+10FFFF is
left as text. `decodeEntities` reads one reference at a time and joins the pieces in batches
(`TextBuilder`), so millions of references (six million lone ones, 48 MB) are decoded within a
128 MB heap. A body too large to become one string (512 MB and more, possible only with
`maxResponseBytes: 0` or `--max-response-bytes 0`) is a `BundesratParseError`, `GET <url>: the
answer is too large to read as text (N bytes; the longest string is 536870888 characters).`,
not a plain `Error` ("Unexpected error" in the CLI); an error status with such a body keeps its
`BundesratApiError`, without the body.

It is deliberately **not** a general-purpose parser (no namespaces, DTDs, or full
mixed-content reconstruction) — just enough for these shallow feeds, and exercised
hard in [`packages/client/test/xml.test.ts`](packages/client/test/xml.test.ts).

The tokenizer is a single forward scan that finds every terminator with `indexOf`,
so parsing time is linear in the body size. An unterminated comment, CDATA section,
processing instruction, declaration, tag or attribute value is a parse error, and so
is nesting deeper than 512 levels. (A regex tokenizer once retried each unterminated
`<?` to the end of the input: 500 KB took 21 s.) A root element that is never closed, a
body cut short at an element boundary, is `Unterminated element <iOS>: the document ends
before </list>` (naming the outermost and the innermost open element), not "No root
element found", which is kept for a document without any element.

## Architecture

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/bundesrat-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/bundesrat-client
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/bundesrat-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  test/              # tests that only touch the client, + the transport helpers and fixtures
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag (npm run bump)
tools/sbom/          # the CycloneDX SBOM tool, own lockfile (release.yml's sbom job only)
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so a later MCP app can share it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { BundesratClient } from
  "@maschinenlesbar.org/bundesrat-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/bundesrat-client/internal/engine`) for what the
  CLI needs beyond that; `"./test/*"` reaches the client's test helpers and fixtures from
  the CLI's tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`.** The root has none; a plain
  `npm version` at the root is refused. Release with `npm run bump -- <patch|minor|major>`,
  which bumps the app, commits (the bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    xml.ts       # dependency-free XML parser + entity decoder
    types.ts     # Member / AgendaItem / Session / Appointment (open fields only)
    query.ts     # dependency-free query-string builder
    http.ts      # the Transport interface + default node:http/https transport
    engine.ts    # URL building, retry/backoff, XML decode + HTML-shell guard, errors
    errors.ts    # BundesratError / …ApiError / …NetworkError / …ValidationError / …ParseError
    validate.ts  # the Problem type + assertValid: input rules shared by library and CLI
    client.ts    # BundesratClient — session/members/appointments + open-field projection
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    io.ts        # injectable I/O seam (stdout/stderr, the -o file: OutputFiles), the logger and the clock
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers, global-option resolver
    output.ts    # the output sink: JSON rendering (escapes, deep/huge answers) and -o
    commands/    # feeds.ts — one command per feed (members has --state/--party)
    program.ts   # assembles the commander program from injectable deps
    run.ts       # parses argv -> exit code (no process.exit; testable)
    index.ts     # #! bin shim
```

**Rendering** (`output.ts`, `renderJson`). JSON is pretty-printed, or compact with
`--compact`, and DEL, C1 and bidi controls are escaped (`escapeControlChars`). An answer it
can't print is an `OutputError` (an ERROR record of `bundesrat.output`, exit 1) naming the
cause, never "Unexpected error": "nested too deeply" for a stack overflow (none of the
projected feeds is deep, but the rule is the kit's), "too large (more than 536870888
characters of JSON)" for a text past V8's longest string. "try --compact" is added only when
the compact form of that very answer prints (`compactPrints`): it is probed, because whether
compact output survives deep nesting depends on the Node version (iterative only from Node 26)
and the machine's stack. `--compact` takes V8's fast path unless the answer holds a string or
key of 64 Mi characters or more (`holdsHugeString`, an iterative walk by index and `for…in`,
without an allocation per value): on Node 26 the fast path aborts the process on a ~250 MB
string, while it is also the only path that prints very deep nesting there. The escaping is
measured first and built in chunks of 64 Ki characters (`escapeControlChars`): each escaped
character becomes six, so an answer whose escaped text would pass V8's longest string is an
`OutputError` ("The answer is too large to print (N characters once its control characters
are escaped).") before anything is built, and any other prints within memory (one `+=` per
character made a rope of 100 M pieces on an answer of DEL characters and crashed the heap).
`apps/cli/test/output.test.ts` pins the path with a mocked `JSON.stringify`;
`conformance-p27-big-and-odd-answers` runs the built bin under a small heap.

**`-o` integrity** (`output.ts`, `checkOutputTarget`; the file seam `OutputFiles` in `io.ts`,
`nodeFiles` for the real file system, `CliDeps.files` for tests). Before any request,
`--force` without `-o`, a directory, an existing path (a dangling link too) without `--force`,
and a file whose directory is missing, not a directory or not writable (`parentProblem`:
`Cannot write to "<path>": the directory "<dir>" does not exist.`, also through `--force`'s
links, and a link loop) are usage errors (exit 2); `-o -` is stdout. A stream
(`nodeFiles.state` → `"stream"`: a character device, a FIFO, a socket, `/dev/stdout`,
`/dev/stderr`, `/dev/fd/N`, `/proc/self/fd/N`) is written in place, opened for appending, with
no claim, no temporary file and no `--force` needed: 0.6.0 refused `/dev/null` as an existing
file, failed after the request on `/dev/stdout` and `>(…)`, and replaced a FIFO with a regular
file. The open creates nothing (`O_WRONLY | O_APPEND`, no `O_CREAT`) and the descriptor is
checked (`fstat`): a path that is no FIFO, device or socket by then (a link switched to a
regular file after the check) is not appended to but takes the way of a file below, so without
`--force` it is refused (a descriptor path keeps whatever the shell opened). A file is written atomically: without `--force` the name is claimed with an exclusive
create (a file that appears during the request is not overwritten either: an `OutputError`,
exit 1), the data goes to a temporary file beside the target (`.<name>.<pid>-<random>.tmp`,
the name shortened to stay within NAME_MAX, so a valid name of up to 255 bytes is written) and
is renamed over it, an existing file's mode is kept, and `--force` writes through a symlink to
the file it points at, creating it when the link dangles (the link stays). The links are read
by hand (`linkTarget`), so the kernel's `fs.protected_symlinks` never sees them; the same rule
is applied at every hop instead: a link is followed only when the caller or the owner of its
directory made it, or nobody else can write to that directory (neither sticky nor writable by
others). Another user's link in `/tmp` is refused (`… is a link another user made in a
directory others can write to; it is not followed`, exit 2 before the request, an output error
at write time). `nodeFilesFor(owners)` takes the user id and the owner lookup (`LinkOwners`) as
a seam, so a test can be another user without root. A path `state()` can't inspect (EACCES on
the way to a link's target) is reported as that (exit 2), not taken for an existing file
that `--force` may replace. SIGINT, SIGTERM and
SIGHUP during a file write remove the claim and the temporary file, then exit 130, 143 or 129.
On failure no temporary file and no claimed name is left (`Could not write to "<path>":
<reason>`, an ERROR record of `bundesrat.output`; Node's `, open '<path>'` tail, which named
the temporary file, is dropped). Not kept: the owner and hard links of a replaced file.
`apps/cli/test/output.test.ts` and `conformance-p26-output-integrity` (a write cut short under
`ulimit -f`, also on a redirected stdout; `/dev/null`, a FIFO and `/dev/stdout`; a missing
directory; a dangling link; a 255-byte name; a signal mid-write) check it.

**Closed pipes.** The bin shim installs `handleOutputErrors()` (`io.ts`) before `run()`:
an EPIPE on stdout (`| head`, a `jq` that exits early) exits 0 quietly; an EPIPE on
stderr is ignored, so a failed run keeps its own exit code (`2>&1 | true` must not turn
a usage error into 0); any other stdout write error is an ERROR record of
`bundesrat.output` (`Could not write to stdout: …`, in the format argv asks for:
`processLogger`) and exits 1. stdout redirected to a regular file (`> out.json`) is written
with every byte checked (`stdoutWriter`, `defaultIO.out`): Node's stream ignored a short write,
so a file-size limit or a full disk cut the output with exit 0 and nothing on stderr; now
EFBIG or ENOSPC is that ERROR record and exit 1, never exit 0. Pipes and terminals go
through the stream as before.
`apps/cli/test/conformance-p7-pipes-exit-codes.test.ts` runs the built bin for both.

**Two seams make the whole thing testable in-process (no subprocesses):**
`Transport` (the single HTTP function; tests inject a mock returning canned XML)
and `CliDeps` (a client factory + I/O object; `run.ts` returns an exit code
instead of calling `process.exit`).

### Error types

[`errors.ts`](packages/client/src/errors.ts): `BundesratApiError` (non-2xx, carries
`status`/`detail`, with `isRetryable`/`isNotFound`), `BundesratNetworkError`
(transport failure/timeout, and the default transport's per-hop scheme check; a bad
configured `baseUrl` is a `BundesratValidationError` instead), `BundesratParseError` (the body was not a feed — usually
the HTML shell, or XML of the wrong shape), and `BundesratValidationError` (a rejected
input, thrown before any request), all extending `BundesratError`. A wrong-typed input is
that validation error too, never a raw `TypeError`: a non-object filter or options value
(`members("Bayern")`, `members(null)`, `new BundesratClient(null)`), a non-array list for
`filterMembers`, a `transport` or `sleep` that isn't a function. Echoed values and
server text are cut at 500 characters in messages (a user's value is quoted with `quoteValue`,
exported: JSON-quoted with DEL, C1, every format character such as a bidi override or a
zero-width space, U+2028/2029 and a lone surrogate escaped as `\uXXXX`, so a refusal shows
what was typed instead of hiding or reordering it, and the "…" of a cut after the closing
quote; `cutForMessage`,
`MAX_MESSAGE_VALUE_LENGTH`: an option value, an unexpected root element's name (quoted with
`RequestEngine.quoteServerValue`, the base URL's credentials scrubbed before the cut), the
`--party` value the CLI's note quotes), a server's error text at 200, never inside a
surrogate pair (`cutText`), so the message stays well-formed and bounded for a library
caller too; the error's properties keep the full value. Server text bound for a message (an
error body's snippet, the parser's reason, transport text) is cleaned by `sanitizeServerText`
(engine): it reads at most the first 16 384 characters, drops whole terminal escape sequences
(CSI, OSC and the other control strings, not only their control bytes; a control string ends at
the next introducer), then the remaining C0/C1 controls, DEL and every format character (bidi
controls, zero-width characters, soft hyphen, BOM), and folds whitespace into single spaces;
each step is one linear regex replace, so a hostile answer (a 16 MB tag name in the parser's
reason, a run of unterminated control-string introducers) costs neither seconds nor the heap.
An error body's snippet is that cleaned text cut at 200 characters (a 16 MB body ends in one
short message under a small heap).
`apps/cli/test/conformance-p8-p9-p13-responses-and-errors.test.ts`
checks the declared charset (P8), the feed's document shape (P9) and twenty-one
wrong-typed calls (P13).

### Input validation

The library owns every rule about what a request may contain; the CLI calls the same
functions instead of keeping its own copy. A rule is a pure, exported `Problem`
([`validate.ts`](packages/client/src/validate.ts)): it returns the reason a value is invalid, or
`undefined`. The library enforces it with `assertValid(name, value, problem)`, which
throws `BundesratValidationError` with the message `Invalid <name>: <reason>` before
any request (a constructor throws; a method returning a promise rejects). The CLI's
commander parsers turn the same reason into a usage error (exit 2), and `run.ts` maps a
`BundesratValidationError` raised during an action to exit 2 too, logged as an `ERROR`
record of `bundesrat.cli`.

## Testing

```bash
npm test          # builds, then runs `node --test` over each workspace's dist/test
npm run coverage  # the same tests in one run, with a coverage report
node --test apps/cli/dist/test/cli.test.js   # one file, after a build
```

The client's tests are in `packages/client/test/` (`xml`, `query`, `http`, `engine`,
`client`, `retry-hook`, `types`), with the transport helpers (`helpers.ts`, which
`apps/cli/test/helpers.ts` re-exports next to the CLI's own helpers) and the canned feeds
(`fixtures.ts`); everything that drives the CLI is in `apps/cli/test/`.

- **`xml.test.ts`** — the XML parser: CDATA verbatim, entity decoding,
  repeated→array, single→scalar, attributes, empty/self-closing, real feed shapes.
- **`query.test.ts`** — query-string serialisation.
- **`http.test.ts`** — the default transport against a real loopback server.
- **`engine.test.ts`** — XML decoding, the HTML-shell guard, `429`/`503` retry,
  error mapping — mocked transport.
- **`client.test.ts`** — per-feed paths, the `view=renderXml` parameter, and the
  `asArray` normalisation — mocked transport.
- **`cli.test.ts`** — command parsing, the `members` `--state`/`--party` filters,
  `--output`, and exit codes — mocked client.
- **`log.test.ts`** — the record helpers of `apps/cli/src/cli/log.ts` on their own
  (`escapeForRecord`, `formatLogRecord`, `installWarningLog`); the CLI-level checks are
  P23's.
- **`io.test.ts`** — `handleOutputErrors` and `stderrAfterStdout` with fake streams: a
  closed pipe, a stdout write error as a record, a record held behind stdout's backlog.
- **`validate.test.ts`** — `assertValid`, the `run.ts` mapping of
  `BundesratValidationError`, and the `parity()` helper (`apps/cli/test/helpers.ts`), which sends
  one input through `run()` and through the library on one recording mock transport so
  a test can assert both give the same outcome.
- **`conformance-*.test.ts`** — the shared checks of the 2026-10-05 fix patterns, the
  same files as in the other `*-cli` repos with only the adapter block at the top
  changed: P1 (no base-URL password in any CLI output), P2 (none in a logged client or
  error), P4 + P19 (base-URL validation; P19 is skipped, no environment variable), P5
  (`timeoutMs`, `maxResponseBytes`, headers, bodies and errors for any transport), P6
  (retry backoff and `Retry-After`), P7 (closed pipes and exit codes, on the built bin),
  P8 + P9 + P13 (declared charset, feed shape, wrong-typed input), P10 (strict filter
  keys and Länder), P12 (`-o -`), P20 (the stderr warning for a plain-`http:` base URL;
  the env-variable and other-secret cases are skipped: no environment variable, no key),
  P21 (the README's relative links: README.md ships to npmjs.com, so a link to a document
  the `files` allowlist leaves out must be an absolute GitHub URL), P23 (the log on
  stderr: record format, `--log-format jsonl`, no secret in either format), P24 (the input
  corpus: every text filter and path id canonicalised or refused — empty here, since
  `--state`/`--party` filter client-side and the feeds have fixed paths; its refusal corpus
  runs through both in `parity.test.ts`, `normalizeText` is checked in `client.test.ts`), P25
  (the response corpus: an inexact number is an error — the number cases are skipped, the
  feeds are XML text; the empty and the malformed answer run, each naming the request), P26 (`-o` never
  loses a file: a write cut short under `ulimit -f`, also on a redirected stdout, an existing
  file without `--force`, a missing directory, `/dev/null`, a FIFO and `/dev/stdout` written in
  place, a dangling link with `--force`, a 255-byte name, a signal mid-write), P27 (a big or odd
  answer: 20 MB of DEL printed escaped under a 512 MB heap, 90 MB of DEL an ERROR record of
  `bundesrat.output` rather than a crash, a lone surrogate reference and invalid UTF-8 replaced
  with U+FFFD and a WARN of `bundesrat.api`, an answer in two million one-byte chunks read under
  a 256 MB heap; the large flat answer is skipped, a feed value is an element's text), P28
  (hostile error answers: control-string introducers cleaned in linear time, a 16 MB error
  message and six million lone surrogate references within a 128 MB heap, a credential behind
  JSON escapes in an error body and one in a redirect's Location scrubbed; the number case is
  skipped, a feed value is never a number, and so is the quoted-2xx-value case, the client
  quotes only XML names from an answer), P29 (base-URL credentials: a token userinfo scrubbed,
  a backslash or a scheme not followed by `//` and the host refused, requests to the parsed
  host, linear stdout redaction, glued URLs), P30 (`-o --force` follows no other user's link in
  a shared directory, at every hop; EACCES isn't "exists"; a stream checked on the descriptor),
  P31 (the release pipeline: the SBOM tool locked in `tools/sbom/`, three jobs, every action
  pinned).

## Continuous integration

GitHub Actions workflows under `.github/workflows/`:

- **ci.yml** — type-check, build and test on Node 22/24 for every push and PR; then pack each
  published app (the CLI and the MCP server), check the pack left nothing behind, install it
  globally with the registry out of reach and run its bins; `interop` runs the MCP server against
  the official client. **images.yml** builds, smoke-tests and scans both container images on every
  push and weekly (see [Container image](#container-image)).
- **release.yml** — on a `v*` tag (made by `npm run bump`), three jobs. **pack** (read-only):
  verify the tag matches `apps/cli/package.json`, test, `npm pack --workspace apps/cli`, record
  the tarball's and the notes' sha256 as job outputs. **sbom** (read-only): `npm ci
  --ignore-scripts`, then the CycloneDX tool from the isolated, lockfile-pinned `tools/sbom/`
  toolchain (`npm ci --ignore-scripts --prefix tools/sbom`, run from its `node_modules/.bin`,
  never `npx`), two SBOMs scoped to the `apps/cli` workspace. **release** (the only job with
  `contents: write`): download both artifacts, check them against the pack job's digests,
  create the GitHub Release with `gh` (tarball, SBOMs, notes). So no third-party code runs
  where the tarball is built or where the write token is. Update the tool by changing its
  version in `tools/sbom/package.json` and running `npm install --package-lock-only
  --ignore-scripts` there; don't chain its install into an npm script.
  Conformance test P31 (`apps/cli/test/conformance-p31-release-pipeline.test.ts`) reads the
  workflow and the lockfile and checks it.
- **publish.yml** — manual dispatch from the release tag (`gh workflow run publish.yml --ref vX.Y.Z`; the version is the tag's): both release tarballs to npm via OIDC **Trusted Publishing** (no stored `NPM_TOKEN`) with provenance, and both image archives to ghcr.io (see [Container image](#container-image)).
- **docs.yml** — build the project website (`site/`, English and German) with the TypeDoc API docs
  under `/api/`, and deploy both to GitHub Pages on each `v*` tag.
  TypeDoc runs from the isolated, lockfile-pinned `tools/docs/` toolchain because it
  needs the TypeScript 6 compiler API, which TypeScript 7 no longer ships; locally,
  run `npm ci --prefix tools/docs` once before `npm run docs`.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/bundesrat-mcp` (bin
`bundesrat-mcp`), released in lockstep with the CLI: `npm run bump` bumps every
published app under `apps/` together, one version, one tag. Its npm README is the root
`MCP.md` (prepack packs `<APP>.md` for an app that has one).

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions (getAgenda, listAppointments, findMembers), with their traps built in. Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the three tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions, the licence, the hints the server's messages give. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`BundesratClient` as `Client`, `BundesratError` as `ClientError`, …, `apiBase`). This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) and the caller's cancellation, carried to every request through the limiter (the client's calls take no signal of their own), cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop; never here, since this client follows no redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

Accepted SDK behaviour on stdio: a client that sends `notifications/initialized` and a request
before the answer to its `initialize` (the MCP lifecycle says it must wait) gets its answers
late, at the next event on the connection, because `serveStdio` decides the protocol era from
the opening exchange. Real clients wait (the official one: three concurrent calls in ~10 ms), so
nothing is worked around here.

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../bundesrat-cli` (run in create-cli-template; `--check` lists the
drift).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the
kit's `harness.ts`). The rules every server follows are the shared conformance tests
`conformance-m1-…` to `conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin,
stdio with the built bin, config, limiter, result shaping, drain, call errors, MCP.md,
credentials, the HTTP bearer token of `--auth-token-file`: `auth.ts`, required where `api.ts`
exports `HTTP_NEEDS_AUTH_TOKEN = true`, for an API called with a personal account), each with
an adapter block naming this repo's calls and mock answers (this API needs no credentials, so
the credentials tests are skipped); `tools.test.ts` holds this server's
own (the three tools, the traps). The stdio tests start the built bin (30 s each). `tools/interop/` checks the built server against the official
client 2.5.0 (stdio and HTTP; legacy, auto and pinned 2026-07-28) in ci.yml's `interop` job;
it has its own lockfile and is never installed by the workspace, release or publish runs; the
calls it makes and the mock's answers are in `tools/interop/interop.json`.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian 13, `nonroot`, uid 65532), so the image
holds exactly the files npm users get. The base, BuildKit, the test registry, skopeo (local runs
only), syft and grype are pinned in `pins.json`; bump them in the deps round. A Node or Debian
security fix reaches the image only through a new base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error, one request to a mock upstream (`smoke.json`), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5000:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5000/bundesrat-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5000/bundesrat-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.
`publish.yml` publishes the release's own files: both tarballs to npm and both archives to
`ghcr.io/maschinenlesbar-org/bundesrat-cli` and `…/bundesrat-mcp` (with the run's `GITHUB_TOKEN`), each checked
first against the immutable release (`gh release verify-asset`) and the provenance `release.yml`
signed for that tag (`gh attestation verify`).
`apps/cli/test/conformance-p32-image-pipeline.test.ts` (shared) pins these rules.

As PID 1 the bin shim listens for SIGINT, SIGTERM and SIGHUP (`exitOnSignalsAsPid1`): without
a listener the kernel drops them, and `docker stop` would wait 10 s and kill.

## Website

The project website — <https://maschinenlesbar.org/bundesrat-cli/> in English and
<https://maschinenlesbar.org/bundesrat-cli/de/> in German — is built from `site/`
with [Jekyll](https://jekyllrb.com/), [banira](https://sebs.github.io/banira/) web components
and [Fylgja](https://fylgja.dev/) CSS, and deployed by `docs.yml` together with the TypeDoc API
reference under `/api/`. Its content comes from this repository: the README intro and quick
start, the command tree of the built CLI (`site/scripts/cli-reference.mjs`), `Usage.md`,
`GLOSSARY.md` and its German version `GLOSSARY.de.md`, the skills, and the skill examples in
`EXAMPLE.md` and `EXAMPLE.de.md`. The only repo-specific files are `site/_config.yml` (which
also says where the published manifest and the built program are: `manifest:
apps/cli/package.json`, `program: apps/cli/dist/src/cli/program.js`) and
`site/_data/project.yml` (the German intro and the access requirements); the rest of `site/` is
identical in every maschinenlesbar.org CLI, so change it in all of them together. When the
README intro changes, update the German intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/bundesrat-cli/
```

## License

Licensed under **[AGPL-3.0-or-later](LICENSE)** —
see **[LICENSING.md](LICENSING.md)**. This project does **not** accept external
code contributions; see **[CONTRIBUTING.md](CONTRIBUTING.md)**.

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `bundesrat.<area>`. `--log-format text` (the default)
writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path, can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a
character, which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`),
and a message longer than `MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a
code point and ends in `… (N more characters)`. The areas are `cli` (usage errors, commander's messages, unexpected errors, the
note on an empty `--party` result), `api` (the server's answers: an error status, the hint
after a 3xx, the WARN about text replaced with U+FFFD, and a malformed answer, a `BundesratParseError`: a feed that does not parse,
the HTML shell, the wrong shape, an empty body, an unknown charset), `http` (the connection, the size-cap hint, the cleartext warning)
and `output` (`Wrote N bytes` after `-o`, or any failure to write that file: an
`OutputError`, and a stdout write error). Code logs through `logOf(deps)` and never writes
diagnostics with `io.err` directly. `run()` builds the logger from argv before commander
parses it (`logFormatFromArgv`, which skips the value of one of the program's own value options, as
commander does, and is used only for the records of a parse error; a `preAction` hook
then sets the format commander parsed, so `--user-agent --log-format=jsonl` logs text),
so commander's own usage errors are records too: its `error: …` an ERROR of
`cli` (a `(Did you mean …?)` line joined to it), the help it shows after one an INFO
record per line, and the program run with options but no command an ERROR "missing
command: `bundesrat <subcommand>`" before that help, so every failed run has an ERROR
record (`writeCommanderErr`). The log is built with the run's redaction
(`withRedactedOutput`), which replaces a secret in the message only, before it
is escaped: the frame is never touched, and a secret is kept out of the log in either
format. `CliDeps.now` makes the
timestamps testable. stdout carries data only. What happens outside `run()`, in the bin
shim, is logged too, through `processLogger(argv)` (the format argv asks for, the run's
redaction): a stdout write error (`handleOutputErrors`) as an ERROR of `bundesrat.output`,
the last-resort `Unexpected error: …` when `run()` itself rejects as an ERROR of
`bundesrat.cli`, and Node's own process warnings (`NODE_TLS_REJECT_UNAUTHORIZED=0`) as
WARN records of `bundesrat.cli`: the shim installs `installWarningLog`, which removes
Node's default `warning` listener and logs `(node) <name>: <message>`. In `defaultDeps`
a record waits for stdout (`stderrAfterStdout`): it is held while stdout has a backlog and
written, in order, once it is gone, so with `2>&1 |` and a slow reader it never lands
inside the data. Conformance test P23 checks all of this, and its body is
shared across the *-cli repos.
