# AIEngine

AIEngine is a dependency-free JavaScript library for routing requests across multiple AI providers. It returns a consistent response format and includes an embeddable settings panel for web apps and browser extensions.

- **Six built-in providers:** Groq, OpenRouter, Gemini, OpenAI, Anthropic, and DeepSeek.
- **Configurable routing:** prioritize providers, rotate between them, fall back after failures, or force a specific provider.
- **JSON provider catalog:** add a compatible endpoint and its default model without writing an adapter.
- **Embeddable settings panel:** manage API keys, models, request limits, provider priority, and connection tests.

## Quick start

```js
import { createAIEngine } from './index.js';
import { mountAIOptions } from './options.js';

const engine = createAIEngine();
const panel = mountAIOptions(document.querySelector('#ai-options'), { engine });
await panel.ready;

// Authorize requests and save at least one enabled provider in the panel first.
const reply = await engine.ask({
  prompt: 'Summarize this passage in three points.',
  context: { passage: 'Passage to summarize' },
  system: 'Keep the answer concise.',
  // provider: 'gemini',  // Force this provider for this request
  // format: 'json',     // Also populates reply.data
  // signal: controller.signal
});

console.log(reply.text, reply.provider, reply.model);
```

From a local copy of the library, run `python -m http.server 8765 --bind 127.0.0.1` and open [the demo](http://127.0.0.1:8765/demo.html). It simulates provider responses and requires zero API keys. Run `npm test` with Node.js 22 or later to run the engine tests.

## Routing and limits

| Setting | Behavior |
| --- | --- |
| Linear | Start at the top of the provider list on every request and fall back in order. |
| Circular | Start after the first available provider from the previous request. Each engine instance reserves rotation positions sequentially. |
| Forced provider | Route only to the specified provider and keep the rotation position. Forcing OpenRouter selects the gateway. With `openrouter/free`, OpenRouter selects the underlying model. |
| Availability | Skip disabled providers, providers missing a required key, providers with a rejected key, providers in cooldown, and providers at their local request limit. Changing the key or model allows a blocked provider to be tested again. |
| Limits | A 429 pauses the provider according to `Retry-After` or recognized rate-limit headers, defaulting to one minute. Server errors trigger a short cooldown. An optional local daily cap counts attempts and connection tests per provider and resets at midnight UTC. |
| Cancellation | An abort `signal` cancels the request and stops fallback. `timeoutMs` applies to each attempt, including reading the response. |

`ask({ prompt, context, system, history, provider, format, maxOutputTokens, signal })` returns `{ text, provider, model, usage, finishReason, attempts }` and adds `data` for JSON responses. `context` accepts text or a JSON-serializable value. `history` accepts messages of the form `{ role: 'user' | 'assistant', content: '…' }`. The output budget may include reasoning tokens, depending on the model. Usage counters reflect the values reported by the provider.

A routing failure includes `error.code` and `error.attempts`. When a provider is forced, the error identifies `error.provider` and may also include `error.status` or `error.retryAt` as a timestamp in milliseconds. The engine parses JSON responses. Use application-level validation when a specific schema is required.

## Settings panel and theming

The panel inherits its container's font, text color, and light or dark color scheme. It lets users authorize AI requests, select the routing mode, reorder providers, enable or disable individual providers, change models, enter or clear API keys, set local daily request caps, and review per-provider status and usage. Connection tests send a short request using the provider's saved settings.

`panel.refresh()` reloads the state. `panel.destroy()` removes the panel.

```css
#ai-options {
  --ai-accent: #287b69;
  --ai-surface: #f5f8f6;
  --ai-card: #fff;
  --ai-radius: 12px;
}

#ai-options .ai-engine-options::part(heading) {
  font-size: 1.25rem;
}
```

Other CSS variables include `--ai-font`, `--ai-text`, `--ai-border`, `--ai-ready`, `--ai-control`, and `--ai-padding`. Pass `labels` to localize the panel or `stylesheet` to replace its CSS. If you use a bundler, serve `options.css` as an asset or pass its URL to `mountAIOptions`.

## Adding a provider

The six built-in providers are defined in `providers.json`. Add a new entry there, or load your own JSON and pass its contents to `createAIEngine({ providerCatalog })`. Use a unique, stable lowercase ID for each service. New providers appear at the end of the existing provider order. Enable them in the panel and enter a key if the service requires one.

```json
{
  "my-service": {
    "label": "My AI Service",
    "protocol": "chat-completions",
    "endpoint": "https://api.example.com/v1/chat/completions",
    "defaultModel": "my-model"
  }
}
```

| Field | Values and behavior |
| --- | --- |
| `protocol` | `chat-completions`, `openai-responses`, `gemini`, or `anthropic-messages` |
| `endpoint` | An HTTPS URL or an HTTP loopback URL. `{model}` can appear once in the URL path and is required for Gemini. |
| `auth` | Defaults to `{ "type": "bearer" }`. Use `{ "type": "header", "name": "x-api-key" }` for a dedicated header or `{ "type": "none" }` for a service without a key. |
| `keyUrl` | Optional HTTPS link to obtain an API key, displayed in the settings panel. |
| `tokenField` | `max_tokens` (default) or `max_completion_tokens` for chat-completion APIs. |
| `headers`, `body`, `modelOptions` | Static headers, additional request parameters, and per-model overrides. Per-model parameters take precedence over `body`. The engine supplies the messages and output limits. |

Keep API keys in application settings. Use trusted catalogs because the catalog determines where requests and keys are sent. Assign a new ID when switching to a different service or domain so settings for the previous service stay separate.

The built-in catalog uses ESM JSON imports with `with { type: 'json' }`. Serve it as `application/json` or bundle it for target browsers without JSON module support.

For a different protocol, pass an adapter through `createAIEngine({ providers: { id: adapter } })`. An adapter supplies `label`, `defaultModel`, optionally `keyUrl` and `requiresKey: false`, a `build(request, config)` method returning `{ url, headers, body }`, and a `read(payload)` method returning `{ text, model, usage, finishReason }`.

## Integration

- **Browser extensions.** Run a single shared engine instance in the background and declare the host permissions for the providers you use. The panel accepts an asynchronous facade exposing `getState()`, `updateSettings(patch)`, and `testProvider(id, options)`. Keep background storage single-writer and restrict access to settings and keys to trusted extension pages.
- **Web apps.** Run the engine on the server when the application owns the provider keys. The panel can use an authenticated HTTP facade. Direct browser requests depend on provider CORS rules. `anthropicBrowserAccess: true` includes the opt-in header for compatible Anthropic browser integrations. [Anthropic authentication docs](https://platform.claude.com/docs/en/manage-claude/authentication)
- **Storage.** Settings, keys, rotation position, and counters are in memory by default. Supply a store with asynchronous `load()` and `save(snapshot)` methods to persist them. The storage adapter receives API keys in the snapshot. `createWebExtensionStore(browser.storage.local, 'myApp.ai.v1')` writes the snapshot as supplied. Use an encrypted store if your integration requires encryption at rest. `getState()` and the panel expose only the `hasKey` indicator.
- **Transport.** Provide a Fetch-compatible function to customize transport or simulate requests in tests.

## Project status

AIEngine extracts shared functionality from ARCH3 and Not a translator. Integration into the original applications remains pending. App-specific features, including the ARCH3 consent and spending policies, OpenRouter OAuth, and existing backup flows, remain in their respective apps. AIEngine supports OpenRouter API keys. Tests simulate responses from all six providers.
