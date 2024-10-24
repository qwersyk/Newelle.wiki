This page will explain how to create an handler for a certain LLM API/library.

First of all, read [Creating handlers](https://github.com/qwersyk/Newelle/wiki/Creating-handlers).

An LLM API can be in one of these three categories:
- [It uses APIs compatible with OpenAI](#it-uses-apis-compatible-with-openai)
- [The API is already implemented by gpt4free](#the-api-is-already-implemented-by-gpt4free)
- [It uses a totally different format](#it-uses-a-totally-different-format)
### It uses APIs compatible with OpenAI
You can recognize if a service falls into this category if:
- In the python examples, they use the `openai` library
- In the curl examples, they have endpoints ending in `/chat/completions`

In these cases, you can just extend the `OpenAIHandler` class and make minimal changes.

Generally, we **don't add handlers for specific services that user OpenAI compatible API** since you can easily use it with the `OpenAI` option in settings and just changing the URL. 

However, **we might consider adding it anyways if the API is good and free or very cheap.**
This is the example for `OperRouterHandler` or `GroqHandler`

If you are building an **extension**, you can add wathever you want and you can extend that class. 
### The API is already implemented by gpt4free
If the API is already implemented in [gpt4free](https://github.com/xtekky/gpt4free/blob/main/docs/providers-and-models.md) and it's working, you can consider creating an handler that extends `G4FHandler`.

### It uses a totally different format
Then you need to code some methods yourself.

# Examples
## Hyperbolic
We will now build an handler for [hyperbolic.xyz](https://hyperbolic.xyz).
From the documentation, we can clearly see that this handler uses OpenAI compatible APIs.
![image](https://github.com/user-attachments/assets/47fba0eb-a778-4a86-90b3-c41d4b2565c9)

1. So we create an handler that extends OpenAIHandler.
```python
class HyperbolicHandler(OpenAIHandler):
```

2. Now, we specify what is the API endpoint (the base_url parameter) in the constructor of the class:
```python
class HyperbolicHandler(OpenAIHandler):
    def __init__(self, settings, path):
        super().__init__(settings, path)
        self.set_setting("endpoint", "https://api.hyperbolic.xyz/v1")
```
If the API does not support parameters like temperature, max tokens etc, also add
```python
self.set_setting("advanced_params", False)
```
To disable them.
3. Then, we change the settings in order to specify the relevant parameters. 

**Note**: Always add the streaming setting in the OpenAIHandlers.
```python
    def get_extra_settings(self) -> list:
        plus = [
            {
                "key": "api",
                "title": _("API Key"),
                "description": _("API Key for Hyperbolic"),
                "type": "entry",
                "default": ""
            },
            {
                "key": "model",
                "title": _("Hyperbolic Model"),
                "description": _("Name of the Hyperbolic Model"),
                "type": "entry",
                "default": "meta-llama/Meta-Llama-3.1-70B-Instruct",
                "website": "https://app.hyperbolic.xyz/models",
            }, 
        ]
        plus += [super().get_extra_settings()[3]]
        return plus
```
Where `plus += [super().get_extra_settings()[3]]` adds the streaming setting.

Full code:
```python
class HyperbolicHandler(OpenAIHandler):
    key = "hyperbolic"

    def __init__(self, settings, path):
        super().__init__(settings, path)
        self.set_setting("endpoint", "https://api.hyperbolic.xyz/v1/")
        self.set_setting("advanced_params", False)

    def get_extra_settings(self) -> list:
        plus = [
            {
                "key": "api",
                "title": _("API Key"),
                "description": _("API Key for Hyperbolic"),
                "type": "entry",
                "default": ""
            },
            {
                "key": "model",
                "title": _("Hyperbolic Model"),
                "description": _("Name of the Hyperbolic Model"),
                "type": "entry",
                "default": "meta-llama/Meta-Llama-3.1-70B-Instruct",
                "website": "https://app.hyperbolic.xyz/models",
            }, 
        ]
        plus += [super().get_extra_settings()[3]]
        return plus
```