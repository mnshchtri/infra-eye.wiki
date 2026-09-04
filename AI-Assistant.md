# AI Assistant (Netra)

नेत्र (Netra) is the AI DevSecOps/SRE copilot embedded in InfraEye — contextually aware of the specific server or cluster you're viewing, with access to recent metrics/logs before it answers.

## Configuring providers

Settings → AI Credentials lets each user configure their own personal API keys (Settings page, `AI_CREDENTIALS` tab):

- OpenRouter
- DeepSeek
- Anthropic (Claude)
- Google (Gemini)
- Mistral
- Local LLM — point at any self-hosted OpenAI-compatible endpoint (Ollama, LM Studio, llama.cpp server, vLLM); no API key needed

Keys are stored per-user (`json:"-"` tagged so they never leak through `/api/users` to other operators — only `PUT /api/auth/me` echoes a user's own keys back). A field can also be set server-wide via env vars as a fallback for all users.

## Provider selection logic (`askAI` in `backend/internal/handlers/ai.go`)

When no explicit provider is requested, the priority order is:

1. **Gemini** (`gemini-3.6-flash`) — if a Gemini key exists (user or global)
2. **DeepSeek** — if a DeepSeek key exists
3. **Claude** (`claude-3-5-sonnet-20240620`) — user key only
4. **Local LLM** — if a local endpoint is configured
5. **OpenRouter** (`deepseek/deepseek-chat` by default) — the catch-all fallback
6. **Mistral** (`mistral-small-latest`) — free/trial-tier compatible model
7. **OpenAI** — only if a server-wide key is set
8. Mock response if nothing is configured

A specific provider can be forced per-request (used by the model dropdown in the AI Assistant page).

> **Model notes**: `mistral-large-latest` was the original Mistral default but 403s on free/trial-tier keys ("This model is not available in your subscription tier") — `mistral-small-latest` works on every tier. `gemini-2.0-flash` was sunset by Google; the current default is `gemini-3.6-flash`.

## Error handling

Every provider function surfaces the real upstream error verbatim rather than a generic failure message — consistent with InfraEye's "expose, don't abstract" philosophy (see [[Architecture]]). Each API has its own error shape (OpenAI/Claude/OpenRouter use `{"error":{"message":...}}`; Mistral uses a bare `{"detail":"..."}`), so each `ask*` function checks the HTTP status code and that provider's actual error format before falling back to a raw-body dump.

## Multimodal support

Gemini and Mistral (via `pixtral-12b-2409`) support image attachments — the AI Assistant page lets you attach a screenshot alongside your question.

## Threads & history

Conversations are threaded (`ChatThread`/`ChatMessage` models); the last 10 messages in a thread are included as context on each new question.

See also: [[Architecture]] · [[Security]]
