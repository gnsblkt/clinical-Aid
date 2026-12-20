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


## FreeLLMAPI from Android (private laptop hosting)

This setup keeps FreeLLMAPI on the laptop. Android opens Clinical Aid over Tailscale; the Next.js API routes execute on the laptop and call FreeLLMAPI at loopback `127.0.0.1:31415`. The FreeLLMAPI port is never exposed to the tailnet or public internet.

### Laptop setup

1. Install and sign in to [Tailscale](https://tailscale.com/download) on the laptop.
2. Install dependencies and create a local environment file:
   ```bash
   npm install
   cp .env.example .env.local
   ```
3. In the laptop's `.env.local`, enable the local router:
   ```env
   FREELLMAPI_LOCAL_ENABLED=true
   ```
   Do not set this flag in Vercel or another public deployment.
4. Start FreeLLMAPI on the laptop and verify its local OpenAI-compatible endpoint is `http://127.0.0.1:31415/v1`.
5. Build and start Clinical Aid bound only to laptop loopback:
   ```bash
   npm run build
   npm run start:private
   ```
6. In a second terminal, publish only the Clinical Aid web port to your tailnet:
   ```bash
   tailscale serve --bg 3000
   tailscale serve status
   ```
   Tailscale Serve provides an HTTPS `*.ts.net` address accessible only to authorized devices in your tailnet. Do not use `tailscale funnel`.

### Android setup

1. Install [Tailscale for Android](https://play.google.com/store/apps/details?id=com.tailscale.ipn) and sign in to the same tailnet.
2. Open the HTTPS URL shown by `tailscale serve status` in Chrome.
3. In Clinical Aid → Settings, select **FreeLLMAPI (Local Router)**, enter the unified key, keep base URL `http://127.0.0.1:31415/v1`, discover models, select `auto` or a specific model, test, and save.
4. Send a test question. The browser talks to the laptop's Clinical Aid server; that server talks to FreeLLMAPI locally.

### Security and availability

- The app server listens on `127.0.0.1:3000`; Tailscale Serve is the only remote entry point. FreeLLMAPI remains on laptop loopback.
- The API routes use Node.js runtime for reliable local loopback access.
- FreeLLMAPI use is disabled unless the laptop's server environment explicitly sets `FREELLMAPI_LOCAL_ENABLED=true`; the endpoint is still restricted to loopback hosts.
- Keep Tailscale access limited to your own trusted devices. Never enable Funnel, router port-forwarding, or public reverse-proxy exposure for this setup.
- The laptop, FreeLLMAPI, Next.js server, and Tailscale must all be running for Android access. Sleep or shutdown makes the app unavailable.
- Provider keys and chat history use the existing browser-local storage model. Android has its own local settings/history; browser history from the laptop does not automatically synchronize to Android.
- This is a private single-user setup, not a multi-user production deployment. For shared users, add authentication, server-side per-user secrets, rate limits, and a database before opening access more broadly.

### Local development

For development on the laptop, use `npm run dev`. The FreeLLMAPI integration works with the same loopback endpoint. The private Android access instructions above use the production build and Tailscale Serve.

