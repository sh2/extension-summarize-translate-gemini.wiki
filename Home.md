Welcome to the extension-summarize-translate-gemini wiki!

## FAQ

### What is Auto-fallback?

The Gemini API Free Tier has strict [rate limits](https://ai.google.dev/gemini-api/docs/rate-limits), and the Gemini API occasionally returns HTTP 503 while a model is experiencing a temporary demand spike. The Auto-fallback feature automatically handles these responses without asking you to run the action again.

When you select **"Gemini 4 Hydrogen with Gemma Fallback"** in the options, the extension switches to the next model when the current model returns HTTP 429 (rate limit) or HTTP 503 (high demand). It tries models in this priority order:

1. Gemini 4 Hydrogen (Thinking Low)
2. Gemini 3.5 Flash-Lite (Thinking Minimal)
3. Gemma 4 31B (Thinking Minimal)

Gemma models have more relaxed rate limits, so they serve as the final fallback option to ensure the extension remains functional even under heavy usage.

If you select a single model instead, there is no other model to switch to, so the extension retries the same model twice on HTTP 503, waiting 5 seconds and then 10 seconds. If the retries fail, the error is reported as usual.

### How do I set up an OpenAI-compatible Base URL?

Enter the API root URL in `Base URL`. In most cases, this is the URL ending in `.../v1`.
Do not enter a specific endpoint such as `/chat/completions`, because the extension appends the endpoint path automatically.

Confirmed examples:

| Service | Base URL |
| --- | --- |
| OpenAI | `https://api.openai.com/v1` |
| Azure OpenAI | `https://YOUR-RESOURCE-NAME.openai.azure.com/openai/v1` |
| OpenRouter | `https://openrouter.ai/api/v1` |
| OpenCode Go | `https://opencode.ai/zen/go/v1` |
| Ollama | `http://YOUR-HOST:11434/v1` |

After you enter a `Base URL` and click `Save`, the browser may ask you to grant the extension permission to access that API origin.
This is expected. You enter a normal `Base URL` such as `https://api.openai.com/v1`, and the extension requests permission only for that API origin.

![Permission request](https://github.com/user-attachments/assets/bd461ac6-74fb-47f6-a2c1-0c028efbd5c5)

If you import settings from a file or restore them from cloud sync, the `Base URL` may be filled in without showing the permission dialog.
If that API origin has not yet been approved in your browser, click `Save` once to request permission.

Even when the `Base URL` is correct, a service may still not work if its API is not fully OpenAI-compatible or if it blocks cross-origin requests from browser extensions.

#### Note on Ollama

Ollama binds to `127.0.0.1:11434` by default. If the server runs on a different host or port, set the `OLLAMA_HOST` environment variable (e.g. `OLLAMA_HOST="0.0.0.0:11434"`).

Browser extensions have their own origin scheme (e.g. `chrome-extension://...`), so requests to Ollama are cross-origin even on the same machine. By default, Ollama only allows requests from `127.0.0.1` and `0.0.0.0`. Set `OLLAMA_ORIGINS` to include the extension origins (e.g. `OLLAMA_ORIGINS="chrome-extension://*,moz-extension://*"`).

See the [Ollama FAQ](https://docs.ollama.com/faq) for more details.

### What are Reasoning effort and Thinking type?

When the API provider is set to OpenAI-compatible, the options page shows two additional settings that control reasoning behavior. If either setting is left as `Unspecified`, the extension omits that parameter and lets the API use its default behavior.

| Setting | API parameter | Values |
| --- | --- | --- |
| Reasoning effort | `reasoning_effort` | `max`, `xhigh`, `high`, `medium`, `low`, `minimal`, `none` |
| Thinking type | `thinking.type` | `enabled`, `disabled` |

`thinking.type` is sent as a nested object: `"thinking": { "type": "..." }`.

#### Model compatibility

Support depends on the model.

| Model | `reasoning_effort` | `thinking.type` | Notes |
| --- | --- | --- | --- |
| OpenAI GPT‑6 | Supported | Not supported — returns an error | Accepted: `low`, `medium`, `high`, `xhigh`, `max`, plus `none` except on Astra and Sol models (e.g., GPT‑6.3 Astra, GPT‑6.2 Sol). |
| DeepSeek V4.1 Flash | Supported | Supported | If `thinking.type` is set to `disabled`, thinking stays disabled even when `reasoning_effort` is also set. |

If you choose an unsupported combination, the API may return an error. In that case, set the unsupported option back to `Unspecified` and save again.

#### Suggested starting points

Lightweight models with minimal reasoning give good quality for summarization and translation while responding noticeably faster. Try these first:

| Provider | Model ID | `reasoning_effort` | `thinking.type` |
| --- | --- | --- | --- |
| OpenAI | `gpt-6-luna` | `none` | Unspecified |
| DeepSeek | `deepseek-flash` | Unspecified | `disabled` |

### How do I set the output language for Custom actions?

Write `{{languageName}}` in a custom prompt. When the action runs, the placeholder is replaced with the language currently selected in the popup's **Language** menu, which defaults to your saved **Language for Summarization and Translation** setting.

For example, the custom prompt `Explain the text and reply in {{languageName}}.` is sent as `Explain the text and reply in Japanese.` when Japanese is selected.

- The placeholder is case-sensitive and must be written exactly as `{{languageName}}`. `{{LanguageName}}` and `{{ languageName }}` (with spaces) are left as they are.
- Every occurrence is replaced.
- Unknown placeholders such as `{{foo}}` are left as they are.
- Escaping is not supported. To send `{{languageName}}` as literal text, use the full-width form `｛｛languageName｝｝` instead.
- Only saved custom prompts are expanded. The page content, the selected text, and API responses are never modified.
- If **User-specified language** is selected and left empty, no language name is available, so `{{languageName}}` is sent unchanged.

Custom prompts without the placeholder work exactly as before.

### Why don't pop-up windows appear from the context menus in Firefox?

To open a popup from the context menu in Firefox, set `extensions.openPopupWithoutUserGesture.enabled` to true in `about:config`.

![Firefox Preferences](https://github.com/user-attachments/assets/30adf54c-14f5-4636-9391-e56fbe04ff0c)

This issue was tracked as Firefox [Bug 1799344](https://bugzilla.mozilla.org/show_bug.cgi?id=1799344) and was fixed in Firefox 149.

