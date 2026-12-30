# Module map

Clean-room implementation written for this project; no upstream code was
copied, so there is no `LICENSE-UPSTREAM`.

## Dependencies

| Module | Version | Used in | For |
| --- | --- | --- | --- |
| `tigr_http` | v0.4.23 | `openai_client/_internal.tg` | `netclient` (connect, send request, read response) for `http://`; `client.split_url`/`Target`/`ClientSession` (sans-IO framing, shared by both schemes); `message.Request`/`Response`; `_bytes.utf8`/`append_bytes` |
| `tigr_sse` | v0.1.1 | `openai_client/_internal.tg` | `SseParser`/`SseEvent` to decode the streamed response into chunks |
| `tigr_json` | v0.4.5 | `openai_client/_internal.tg` | `tigr_json_value` (`sj_*`) to build the request JSON and parse responses/stream deltas |
| `tigr_tls` | v0.3.0 | `openai_client/_internal.tg` | `tls.ClientConfig`, `tls_net.tls_dial`/`TlsConn` for `https://` (TLS 1.3 handshake + record layer; `ClientSession` from `tigr_http.client` handles the HTTP/1.1 framing over the decrypted bytes) |
| `tigr_win32` | v0.2.2 | `openai_client/_internal.tg` | `win32.random.random_bytes` (TLS connection seed) and `win32.clock.unix_millis` (TLS `now_ms`); Windows-only, matches `verified_targets` |

`tigr_http.netclient` itself imports `tigr_net`, which is not installed
automatically when only `tigr_http` is requested (confirmed by running
`daomai install tigr_http` alone, then `daomai run`: it fails with `module
tigr_net not found` until `daomai install tigr_net` is run separately).
Consumers of this module must install `tigr_net` and `tigr_tls` (for
`https://`) themselves; they are not declared here because `openai_client`'s
own source never imports `tigr_net` directly, and `tigr_tls` pulls in its own
dependency tree (`tigr_aead`, `tigr_asn1`, `tigr_ed25519`, `tigr_hmac`,
`tigr_p256`, `tigr_p384`, `tigr_rsa`, `tigr_sha256`, `tigr_x25519`,
`tigr_x509`, `tigr_bytesutil`) via `daomai install tigr_tls`.

`send_chat_request` picks the transport by `Target.scheme`: `https://` goes
through `_send_https` (TLS handshake via `tls_net.tls_dial`, then
`ClientSession.start`/`feed` over the plaintext bytes `TlsConn` moves);
`http://` keeps the original `_send_http` path (`tigr_http.netclient`'s
blocking `ClientStream`). Both feed the same SSE parser and tool-call
accumulator, and go through a shared `_finish_stream` for the final
`ChatTurnResult`. `tls.ClientConfig.use_system_roots` is left at its default
(`True`), so TLS trust comes from the Windows `ROOT` certificate store; no
root CA is embedded here.

## Public surface

Frozen by `F:\APP_RE\docs\CORE_INTERFACE.md` (`app/core/api/chat_client.tg`,
`app/core/logic/message.tg`): `ChatSettings`, `ChatClient`, `ChatTurnResult`,
`Message`, `ToolSpec`, `ToolCall`. `openai_client/__init__.tg` re-exports
these from `openai_client/_internal.tg`, which holds the implementation.

One deviation from the interface doc: `ChatClient.send`'s `on_delta` is a
plain `Callable[[str], None]`, not nullable — Tigr's `Callable` type has no
null value (confirmed empirically: `Callable[[str], None] | None` is
rejected by the compiler with "needs a reference representation"). The
client always streams; pass a no-op callback to ignore it.
