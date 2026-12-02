# Hooklistener

This extension connects the hosted Hooklistener MCP server (`hooklistener`). Sign in with `/mcp auth hooklistener`; a free account works.

Use it when the task involves something arriving from outside: a webhook from Stripe, GitHub or another provider, an email your app sends, or a WebSocket, Socket.IO, MQTT or SSE client.

- To receive a webhook, create an endpoint and give its URL to the sender. Then wait for the request instead of polling, and read its headers and body.
- To test a local handler, replay a captured request to localhost through a tunnel rather than asking the provider to send it again.
- To check an email, create an inbox, trigger the send, and wait for the message.
- Prefer the read-only tools first. Tools that delete or send are marked as such; confirm with the user before using them.

Documentation: https://www.hooklistener.com/mcp
