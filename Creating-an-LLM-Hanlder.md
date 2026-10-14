# Creating LLM handlers

Read [Creating handlers](Creating-handlers) first. The generation contract lives in [src/handlers/llm/llm.py](https://github.com/qwersyk/Newelle/blob/master/src/handlers/llm/llm.py); concrete providers live beside it.

Examples below use imports for a user extension. In a built-in handler under `src/handlers/llm/`, use the corresponding package-relative imports and add the file to `src/meson.build`.

## Choosing a base class

- **OpenAI-compatible service:** Extend `OpenAIHandler`, or configure the built-in OpenAI provider with a custom endpoint. Newelle also lets users duplicate eligible providers; a separate handler is useful when the service needs different settings or request conversion.
- **gpt4free provider:** Extend `G4FHandler`, overriding its client construction and model list as needed.
- **Different protocol or local backend:** Extend `LLMHandler` and implement history conversion and generation.

## Generation contract

These are the base method signatures; override them without adding a window argument:

```python
from typing import Any, Callable

# Methods inside your LLMHandler subclass:
def generate_text(
    self,
    prompt: str,
    history: list[dict[str, str]] = [],
    system_prompt: list[str] = [],
) -> str:
    raise NotImplementedError


def generate_text_stream(
    self,
    prompt: str,
    history: list[dict[str, str]] = [],
    system_prompt: list[str] = [],
    on_update: Callable[[str], Any] = lambda _: None,
    extra_args: list = [],
) -> str:
    raise NotImplementedError
```

Treat the passed history and system prompts as input; do not mutate the default lists. The latest `prompt` is passed separately from prior history. Add it once when constructing a provider request.

`send_message(message, history, system_prompt)` and `send_message_stream(message, history, system_prompt, on_update, extra_args)` are inherited wrappers that prepare attached files and audio before calling generation. There is no base `set_history()` method; use the arguments supplied to each call.

The base `stream_enabled()` reads the `streaming` setting. If you implement streaming, declare that setting (or override `stream_enabled()`). Each streaming callback receives the **complete text generated so far**, followed by `extra_args`, rather than just the newest token:

```python
def publish_partial(on_update, full_text, extra_args):
    on_update(full_text, *extra_args)
```

Return the final complete text even when it has already been streamed. Callbacks do not automatically run on the GTK thread.

## Minimal handler example

This complete extension provides a local echo handler to demonstrate registration and both generation methods. Replace the generation bodies with your backend calls.

```python
from gettext import gettext as _

from .extensions import NewelleExtension
from .handlers import ExtraSettings, HandlerDescription
from .handlers.llm import LLMHandler


class EchoHandler(LLMHandler):
    key = "developer-echo"

    def get_extra_settings(self) -> list:
        return [
            ExtraSettings.ToggleSetting(
                "streaming", _("Message Streaming"),
                _("Gradually show the response"), True,
            ),
        ]

    def generate_text(self, prompt, history=None, system_prompt=None) -> str:
        return "Echo: " + prompt

    def generate_text_stream(
        self, prompt, history=None, system_prompt=None,
        on_update=lambda _: None, extra_args=None,
    ) -> str:
        text = self.generate_text(prompt, history, system_prompt)
        full_text = ""
        for character in text:
            full_text += character
            on_update(full_text, *(extra_args or []))
        return full_text


class EchoExtension(NewelleExtension):
    id = "developer-echo-extension"
    name = "Developer Echo"

    def get_llm_handlers(self) -> list[dict]:
        return [HandlerDescription(
            key=EchoHandler.key,
            title=_("Developer Echo"),
            description=_("Example local handler for developers"),
            handler_class=EchoHandler,
        )]
```

For a real backend, import optional SDKs inside generation or loading methods. Declare pip dependencies with `get_extra_requirements()` and override `is_installed()` if a distribution name differs from its module name. Do not require an uninstalled SDK at extension import time.

## Newelle history and media

Messages use Newelle's format, rather than the provider's `role`/`content` format:

```python
history = [
    {"User": "User", "Message": "Hello"},
    {"User": "Assistant", "Message": "Hi!"},
    {"User": "Console", "Message": "[Tool: example, ID: call-id]\nTool output"},
]
```

Preserve additional fields such as UUIDs and provider state when forwarding or copying history. Tool results and assistant tool calls must stay paired when the provider expects native tool calling.

For OpenAI-style request history, use the shared converter:

```python
from .utility import convert_history_openai

def convert_request_history(history, system_prompt):
    return convert_history_openai(
        history,
        system_prompt,
        vision_support=False,
        native_tool_calling=False,
    )
```

`native_tool_calling=False` is suitable for a backend that only accepts text. For native tool calling, inspect `OpenAIHandler`, `GeminiHandler`, and `OllamaHandler`: tools are extracted from the prompt with `extract_tools_from_prompts()`, and providers convert API tool-call responses back into Newelle's tool-call format. There is no base `supports_tool_calling()` hook; a settings toggle alone does not implement the conversion.

Media helpers are in `src/utility/media.py`, not the old `.extra` module:

```python
from .utility.media import extract_image

image_source, text = extract_image(message)
```

A user image message may contain a leading `image` code block with a local path or a `data:image/...;base64,...` URI. `extract_image()` returns `(image_source_or_None, remaining_text)`. The shared converter also supports attached files, audio, and video using its capability arguments; inspect its implementation for the current format instead of stripping a hard-coded PNG prefix.

Advertise capabilities according to the configured model and endpoint:

- `supports_vision()` for images.
- `supports_video_vision()` for videos.
- `supports_audio()` for audio input.
- `get_supported_files()` for file patterns, such as `"*.pdf"`.

These hooks describe what your generation implementation can actually send. Returning `True` alone does not implement media support.

## Response metadata and usage

Generation methods can return a plain string or `LLMResponse`, exported from `.handlers.llm`. `LLMResponse` subclasses `str` and carries metadata belonging to that individual response:

```python
from .handlers.llm import LLMResponse

response = LLMResponse(
    "Generated answer",
    response_metadata={"ProviderState": {"id": "response-id"}},
    usage={"input_tokens": 42, "output_tokens": 12},
)
```

Provider state must be JSON-safe. Use a provider-specific metadata key and handle it when converting subsequent history. Existing implementations, such as `OpenAIHandler`, demonstrate response state persistence.

Usage may contain `input_tokens`, `output_tokens`, `cache_read_tokens`, `cache_write_tokens`, and `reasoning_tokens`. Input totals include cached tokens; output totals include reasoning tokens when reported separately. Those breakdowns must not be added to the totals again. Omit unknown values; zero means a measured zero.

`LLMHandler.__init_subclass__()` wraps overridden generation methods for usage tracking, including extension handlers. Return usage with the **final** streaming result; streaming callbacks remain text-only. Keep metadata on each response rather than on shared handler state. Read metadata before applying string operations, which return ordinary strings.

## OpenAI-compatible handler settings

`OpenAIHandler.build_extra_settings()` builds provider settings using named capability flags. Avoid indexing `super().get_extra_settings()[3]`: the list is dynamic, so a fixed index does not reliably identify the streaming setting.

This example uses placeholder endpoint and model values that must be replaced for your service. It supplies defaults without overwriting saved settings on every construction:

```python
from .handlers.llm import OpenAIHandler


class ExampleAPIHandler(OpenAIHandler):
    key = "example-api"
    default_models = (("Example model", "example-model"),)

    def supports_vision(self) -> bool:
        return False

    def get_extra_settings(self) -> list:
        settings = self.build_extra_settings(
            provider_name="Example Provider",
            has_api_key=True,
            has_stream_settings=True,
            endpoint_change=True,
            allow_advanced_params=False,
            supports_automatic_models=True,
            privacy_notice_url=None,
            model_list_url=None,
            default_automatic_models=False,
            supports_tool_calling=False,
            has_tool_calling_option=False,
            has_audio_input_option=False,
        )
        for setting in settings:
            if setting["key"] == "endpoint":
                setting["default"] = "https://api.example.com/v1"
            elif setting["key"] == "model":
                setting["default"] = "example-model"
        return settings
```

Register it using a `HandlerDescription`, as in the echo extension above. For a service that supports native tools, media, custom headers, or the Responses API, keep or add the corresponding settings and request behavior. The canonical OpenAI handler's `get_extra_settings()` adds settings beyond those from `build_extra_settings()`.

## DuckDuckGo

For gpt4free-backed providers, inspect [G4FHandler](https://github.com/qwersyk/Newelle/blob/master/src/handlers/llm/g4f_handler.py). Its generation methods call `get_client()` each time; assigning `self.client` only in a subclass constructor is insufficient because the base replaces it. Override `get_client()` to select a provider, and retain the streaming setting when customizing settings. Provider identifiers and model availability belong to the installed g4f version.

## Ollama

Newelle already ships [OllamaHandler](https://github.com/qwersyk/Newelle/blob/master/src/handlers/llm/ollama_handler.py). Its current implementation uses HTTP requests, rather than requiring the `ollama` Python SDK. It includes model management, media conversion, and native tool calling. Reuse or subclass that implementation for Ollama-specific extensions instead of copying the older SDK tutorial.

## Optional model controls

`get_models_list()` returns `(display_name, model_id)` pairs; `get_selected_model()` reads the `model` setting by default. `load_model(model)` is a hook for loading a selected model.

For a reasoning-effort selector, override `get_thinking_modes()` to return **`(value, label)`** pairs, or return `None` to hide it. `get_thinking_mode()` and `set_thinking_mode(value)` persist the default selection under `thinking_mode`; map it into the backend request yourself.

`get_duplication_settings()` returns `ExtraSettings` descriptors for creating user copies of a provider, or `None` to opt out. A copied provider has its own key/settings. The canonical OpenAI provider opts in; inspect `HandlersManager` in `controller.py` for duplication behavior.
