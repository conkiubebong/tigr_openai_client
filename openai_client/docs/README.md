# openai_client docs

- [README.md](../../README.md) — install, quick start, HTTPS limitation.
- [MODULE_MAP.md](../../MODULE_MAP.md) — dependencies and frozen public API.

## Example: tool calls

```tigr
from openai_client import ChatSettings, ChatClient, Message, ToolSpec, ToolCall

def noop(text: str) -> None:
    pass

settings: ChatSettings = ChatSettings()
settings.base_url = "http://127.0.0.1:8080/v1"
settings.api_key = "sk-..."
settings.model = "some-model"
settings.tools_enabled = True

tools: list[ToolSpec] = [ToolSpec("run_tigr_script", "run a .tg script", "{\"type\":\"object\",\"properties\":{\"code\":{\"type\":\"string\"}},\"required\":[\"code\"]}")]

client: ChatClient = ChatClient(settings)
result = client.send([Message("user", "print 1+1 with a script", "", [])], tools, noop)
for call in result.tool_calls:
    print(call.name + " " + call.arguments_json)
```
