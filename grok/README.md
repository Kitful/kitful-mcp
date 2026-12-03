# Kitful for Grok Build

Kitful writes SEO articles in your site's voice, publishes them to WordPress, Shopify, Ghost, Framer, a headless blog or a webhook, and answers questions about your Google Search Console data.

This plugin adds one hosted MCP server. It ships no skills, commands, hooks or scripts, and runs nothing on your machine.

## Network and credentials

- Endpoint: `https://kitful.ai/mcp` (Streamable HTTP). It is the only host the plugin talks to.
- Sign-in: OAuth 2.1 with dynamic client registration and PKCE. You sign in to Kitful in the browser and approve access; no API key or environment variable is needed.
- Cost: a new account is free and starts with 30 credits. Starting an article costs 20 credits and publishing one needs the article id repeated, so the assistant asks before either.

## Links

- Setup and tools: https://kitful.ai/docs/integrations/mcp
- Kitful: https://kitful.ai/mcp-server
- Support: hi@kitful.ai
