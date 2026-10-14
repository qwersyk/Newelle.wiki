# Prompt variables

Newelle formats prompts dynamically. Simple replacements are uppercase placeholders:

| Variable | Value |
| --- | --- |
| `{DISTRO}` | Linux distribution |
| `{DE}` | Desktop environment from `XDG_CURRENT_DESKTOP` |
| `{DATE}` | Local date and time, formatted as `HH:MM YYYY-MM-DD` |
| `{USER}` | Username configured in Newelle |
| `{DISPLAY}` | `X11` or `Wayland` |
| `{DIR}` | Current working directory |
| `{TOOLS}` | Enabled tool definitions in a `<tools>` block, including lazy-tool descriptions |
| `{SKILLS}` | Enabled skills catalog |
| `{AGENTSMD}` | Contents of `AGENTS.md` in the current working directory, or an empty string |

The current mode affects tool and skill availability. The implementation is [src/utility/replacehelper.py](https://github.com/qwersyk/Newelle/blob/master/src/utility/replacehelper.py); the controller builds its formatter in `NewelleController._get_prompt_formatter()`.

## Random prompts

Use one alternative **per line**:

```text
{RANDOM:
[? 0.3] Prompt with a weight of 0.3
[? 0.7] Prompt with a weight of 0.7
}
```

Weights do not have to sum to one. A line without `[? weight]` is a separate alternative with weight `1`, rather than a continuation of the previous alternative. Put weighted lines at the beginning of the line without indentation. Use nonnegative weights with at least one positive weight.

```text
{RANDOM:
[? 3] First alternative, chosen with probability 3/6
[? 2] Second alternative, chosen with probability 2/6
[? 1] Third alternative, chosen with probability 1/6
}
```

## Conditional prompts

Each `[condition]` starts a prompt, which can continue on following lines. All prompts whose conditions are true are included; this is not a first-match-only selection:

```text
{COND:
[tts_on] Give concise responses. Your answer will be spoken aloud.
[not tts_on] Include a detailed explanation when helpful.
}
```

The supported condition syntax is:

```text
{COND:
[tts_on] Included when the variable is true
[not tts_on] Included when it is false
[tts_on and not auto_run] Both conditions must hold
[tts_on or automatic_stt] Either condition may hold
[message.contains("text")] Case-sensitive substring check
}
```

Conditions support truth checks, `not`, `and`, `or`, and `.contains("text")`. They are not Python expressions: equality comparisons, arbitrary function calls, and grouped expressions with parentheses are not supported. `and` binds more tightly than `or` in the formatter. Unknown variables resolve to `None` and are false in truth checks.

### Variables in conditions

| Variable | Meaning |
| --- | --- |
| `tts_on` | TTS is enabled |
| `virtualization_on` | Command virtualization is enabled and Newelle is running in Flatpak |
| `auto_run` | Automatic command execution is enabled |
| `websearch_on` | Web search is enabled |
| `rag_on` | Retrieval for attached documents is enabled |
| `local_folder` | Retrieval for the local documents folder is enabled |
| `automatic_stt` | Automatic speech recognition is enabled |
| `profile_name` | Current profile name |
| `external_browser` | Links are configured to open in an external browser |
| `call` | Current request is a call request |
| `skills_available` | At least one skill is enabled |
| `history` | Text of the history selected for context, with speaker labels |
| `message` | Current last-message text, with audio transcription handling |
| A registered tool name | Whether the tool is enabled for the current mode |
| Lowercase placeholder name, such as `distro`, `de`, or `dir` | The corresponding simple replacement value |

`local_folder` is the correct spelling; `loacal_folder` is not a recognized variable. Tool names take precedence over built-in condition variable names when they collide.

## Examples

Include extra instructions when the message contains a video link:

```text
{COND:
[message.contains("youtube") or message.contains("youtu.be")] Use the available transcript tool to get the video's content before summarizing it.
}
```

Include a literal package placeholder inside a conditional prompt:

```text
{COND:
[message.contains("arch") and message.contains("linux")] You can use `sudo pacman -S \{package\}` to install a package.
}
```

## Escaping and parser limits

Escape literal braces and brackets with `\{`, `\}`, `\[`, and `\]`. The formatter protects escapes first, processes random/conditional blocks, replaces simple variables, and finally restores the escaped characters.

Block parsing stops at the first unescaped closing brace. Keep `{DIR}` and other brace-based replacements **outside** random/conditional blocks, and avoid nested blocks. Escaped braces inside a block are literal text after formatting, rather than a second variable replacement pass. Unknown simple placeholders outside blocks remain unchanged.

## For extension developers

Prompts contributed by `get_additional_prompts()` use this formatter when the controller prepares them. Direct calls to an LLM handler do not automatically run Newelle's prompt formatting or extension hooks. For the descriptor format, see [Developing extensions](Developing-extensions#adding-custom-prompts).
