# Aviation demo

Concept demo by Khalid Naguib. Not an official app of any organisation.

- `website/` website assistant page
- `chat/` WhatsApp-style assistant page
- `worker/` Cloudflare Worker that calls the AI (root directory for Cloudflare: `worker`)

The API key is a Cloudflare Secret named `GEMINI_API_KEY`. It is never stored in this repository.

- `worker/pages/acr/` ACR demo pages, served by the worker at `/acr/`, `/acr/website/` and `/acr/chat/`
- `worker/pages/demo/` general demo for a made-up company, at `/demo/`, `/demo/website/` and `/demo/chat/`
- `worker/pages/dfs/` DFS Aviation Services demo pages, at `/dfs/`, `/dfs/website/` and `/dfs/chat/`
- `worker/pages/wujha/` Wujha Development real estate WhatsApp demo, at `/wujha/` and `/wujha/chat/`
- `worker/pages/adante/` Adanté Realty real estate WhatsApp demo, at `/adante/` and `/adante/chat/`
- `worker/pages/anvil/`, `worker/pages/touch/`, `worker/pages/sina/` Arabic guard-roster demos (Gangahoria v273 features, sample data, nothing saved), at `/anvil/`, `/touch/`, `/sina/`
