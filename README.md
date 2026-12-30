# tigr_openai_client

Unofficial, OpenAI-API-compatible HTTP client for Tigr. Not affiliated with
or endorsed by OpenAI.

Sends `chat/completions` requests to any server that implements the OpenAI
chat completions API, over plain HTTP (no TLS — see "HTTPS limitation"
below), streaming the reply through Server-Sent Events and parsing tool
calls.

## Install

```
daomai install tigr_openai_client
```

## Quick start

```tigr
from openai_client import ChatSettings, ChatClient, Message

def on_delta(text: str) -> None:
    print(text)

settings: ChatSettings = ChatSettings()
settings.base_url = "http://127.0.0.1:8080/v1"
settings.api_key = "sk-..."
settings.model = "some-model"

client: ChatClient = ChatClient(settings)
result = client.send([Message("user", "Hello!", "", [])], [], on_delta)
print(result.content)
print(result.error)
```

`on_delta` is called with each new piece of text as it streams in. The
client always sends `stream: true`; pass a no-op function (`def noop(text:
str) -> None: pass`) if you only want the final `result.content` and don't
care about incremental text — Tigr's `Callable` type has no null value, so a
real function is always required, unlike the `on_delta(text) (có thể null)`
note in `CORE_INTERFACE.md`.

## HTTPS limitation

This module is built only on `tigr_http`, `tigr_sse` and `tigr_json`.
`tigr_http`'s client (`tigr_http.netclient`) talks plain TCP only — it has no
TLS — so `settings.base_url` must be an `http://` URL. An `https://` URL
fails fast with `ChatTurnResult.error = "unsupported scheme (tigr_http has no
TLS; only http:// is supported)"`. To reach a TLS-only API (most public
ones), run a local plain-HTTP proxy in front of it, or wait for a version of
this module built on `tigr_tls`.

## Public API

See `openai_client/MODULE_MAP.md` for the frozen struct/field names
(`ChatSettings`, `ChatClient`, `ChatTurnResult`, `Message`, `ToolSpec`,
`ToolCall`) and which file uses which dependency.

## Tests

```
daomai run --path . tests\test_parse_unit.tg   # offline, no network
daomai run --path . tests\test_live_api.tg     # needs a reachable http:// endpoint
```
