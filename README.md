# Clinical Aid — Study AI Chat

Standalone AI chat workspace, independent from Clinical Companion.

## Stack

- Next.js App Router
- TypeScript
- Tailwind CSS
- shadcn/ui (planned)
- Provider adapters for OpenAI-compatible APIs and native provider APIs

## Security

- Never commit API keys, `.env` files, access tokens, or credentials.
- Provider secrets must be accessed only by server-side routes/actions.
- Client-side BYOK values should be treated as sensitive and never logged or persisted without explicit user consent.
- Configure secrets in the deployment provider's environment settings.

## Local development

```bash
npm install
npm run dev
```

## Roadmap

- [ ] Chat UI and responsive layout
- [ ] Streaming AI responses
- [ ] Provider/model configuration
- [ ] Conversation persistence
- [ ] Gems/custom system prompts
- [ ] Markdown, code, tables, and export
- [ ] Authentication, usage limits, and deployment hardening

This project is separate from Clinical Companion; do not import, modify, or deploy that application from this repository.


## Local FreeLLMAPI integration

Clinical Aid can use the FreeLLMAPI desktop router during local development.

1. Start FreeLLMAPI on the same computer as the Next.js app.
2. Confirm its OpenAI-compatible endpoint is reachable at `http://127.0.0.1:31415/v1` (desktop default; use the URL shown by your installation if its port differs).
3. In Clinical Aid, open **Settings → Provider**, select **FreeLLMAPI (Local Router)**, paste the unified key from FreeLLMAPI → Keys, then choose **Discover available models**.
4. Keep model `auto` for FreeLLMAPI's configured fallback chain, or choose an explicit model ID. Router strategies such as `auto:smart`, `auto:fast`, and `auto:reliable` can also be entered as model IDs.
5. Test the model and save settings. Chat requests stream through the existing server-side API route; model discovery reads `GET /v1/models`.

**Local-only security boundary:** the FreeLLMAPI provider is deliberately restricted to loopback URLs and is rejected in production builds. Do not expose the desktop router or its unified key to the public internet. The unified key is stored in this browser's localStorage, consistent with the existing browser-based BYOK settings; use this only on a trusted local device. Conversation history remains browser-local.

FreeLLMAPI provides the fallback chain itself when model `auto` is selected. Explicit model IDs pin a model and therefore do not use the automatic fallback chain.
