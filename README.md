# Aviation demo

Concept demo by Khalid Naguib. Not an official app of any organisation.

- `website/` website assistant page
- `chat/` WhatsApp-style assistant page
- `worker/` Cloudflare Worker that calls the AI (root directory for Cloudflare: `worker`)

The API key is a Cloudflare Secret named `GEMINI_API_KEY`. It is never stored in this repository.

- `worker/pages/acr/` ACR demo pages, served by the worker at `/acr/`, `/acr/website/` and `/acr/chat/`
