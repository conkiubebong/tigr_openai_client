# tigr_openai_client

Unofficial, OpenAI-API-compatible HTTP client for Tigr. Not affiliated with
or endorsed by OpenAI.

Sends `chat/completions` requests to any server that implements the OpenAI
chat completions API, over `http://` or `https://` (TLS via `tigr_tls`),
streaming the reply through Server-Sent Events, parsing tool calls, and
reading token usage when the server reports it.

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
settings.base_url = "https://api.example.com/v1"
settings.api_key = "sk-..."
settings.model = "some-model"

client: ChatClient = ChatClient(settings)
result = client.send([Message("user", "Hello!", "", [])], [], on_delta)
print(result.content)
print(result.error)
print(result.prompt_tokens, result.completion_tokens, result.total_tokens)
```

`on_delta` is called with each new piece of text as it streams in. The
client always sends `stream: true`; pass a no-op function (`def noop(text:
str) -> None: pass`) if you only want the final `result.content` and don't
care about incremental text — Tigr's `Callable` type has no null value, so a
real function is always required, unlike the `on_delta(text) (có thể null)`
note in `CORE_INTERFACE.md`.

## Token usage

Streamed requests ask for `stream_options.include_usage`. If the server
honors it, the final SSE chunk carries a `usage` object and
`result.prompt_tokens`/`completion_tokens`/`total_tokens` are filled in; a
server that ignores the option leaves all three at 0.

## Public API

See `openai_client/MODULE_MAP.md` for the frozen class/field names
(`ChatSettings`, `ChatClient`, `ChatTurnResult`, `Message`, `ToolSpec`,
`ToolCall`) and which file uses which dependency.

## Tests

```
daomai run --path . tests\test_parse_unit.tg   # offline, no network
daomai run --path . tests\test_live_api.tg     # needs a reachable http:// or https:// endpoint
```
