# Agent Quickstart

A 5-minute setup guide for connecting AI coding agents and chat assistants (Claude, Claude Code, ChatGPT, Cursor, VS Code with GitHub Copilot) to the Upstox API and account data.

## Who This Is For

Developers who want an AI agent to read from and reason about their Upstox account and the Upstox API:

- Building with AI agents grounded in current Upstox API knowledge
- Conversational account access to holdings, orders, positions, and funds
- Automating research or trading workflows that follow Upstox conventions

For programmatic access without AI agents, start with [Authentication](02-authentication.md) and the official [SDKs](05-sdk.md) instead.

## Prerequisites

- Active, non-dormant Upstox trading account
- A supported AI client: Claude Desktop, Claude web, Claude Code, ChatGPT Developer mode, Cursor, or VS Code with GitHub Copilot
- Node.js (optional — only needed for the local `npx` bridge; Claude Desktop and Claude Code connect natively)
- Basic familiarity with the Upstox API

## 5-Minute Quickstart

### Step 1 — Connect the MCP Server

Add the hosted Upstox MCP server to your AI client for account data access.

**Endpoint:** `https://mcp.upstox.com/mcp`

**Example `mcp-remote` bridge configuration:**

```json
{
  "mcpServers": {
    "Upstox MCP": {
      "command": "npx",
      "args": ["mcp-remote", "https://mcp.upstox.com/mcp"]
    }
  }
}
```

- **Capabilities:** Read-only access to holdings, orders, positions, mutual funds, funds, and profile data.
- **Authorization:** Browser-based OAuth consent on first tool use; daily re-authorization is required.

See [MCP Integration](06-mcp-integration.md) for per-client setup instructions (Claude Desktop, ChatGPT, Cursor, VS Code).

### Step 2 — Feed the Docs to Your Agent

Fetch the `llms.txt` index so the agent has an up-to-date map of the Upstox API documentation.

**URL:** `https://upstox.com/developer/api-documentation/llms.txt`

**cURL:**

```bash
curl -s https://upstox.com/developer/api-documentation/llms.txt -o upstox-llms.txt
```

**Python:**

```python
import requests

url = "https://upstox.com/developer/api-documentation/llms.txt"
response = requests.get(url)
response.raise_for_status()
with open("upstox-llms.txt", "w", encoding="utf-8") as file:
    file.write(response.text)
```

**Node.js:**

```javascript
import { writeFile } from "node:fs/promises";

const url = "https://upstox.com/developer/api-documentation/llms.txt";
const response = await fetch(url);
if (!response.ok) {
  throw new Error(`Failed to fetch llms.txt: ${response.status}`);
}
await writeFile("upstox-llms.txt", await response.text());
```

**Java:**

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.nio.file.Files;
import java.nio.file.Path;

HttpClient client = HttpClient.newHttpClient();
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://upstox.com/developer/api-documentation/llms.txt"))
    .GET()
    .build();
HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
Files.writeString(Path.of("upstox-llms.txt"), response.body());
```

**PHP:**

```php
<?php
$url = "https://upstox.com/developer/api-documentation/llms.txt";
$contents = file_get_contents($url);
if ($contents === false) {
    throw new RuntimeException("Failed to fetch llms.txt.");
}
file_put_contents("upstox-llms.txt", $contents);
```

### Step 3 — Drop in Rules Files

- A ready-made agent skill is available for order placement and management (`upstox-skill` package), including a `SKILL.md` rules file and official SDK integration for trade execution and data streaming.
- Rules files enforce Upstox conventions and trading workflow compliance so the agent follows expected patterns rather than improvising request shapes.

## Safety & Guardrails

1. **Read-only default** — The MCP server provides read-only access only; the agent cannot place orders, modify positions, or move funds through it.
2. **Daily re-authorization** — Connections expire daily; a fresh OAuth consent is required.
3. **Verification requirement** — Treat AI output as research support and cross-check figures on the platform before trading.
4. **Least privilege** — Grant only the access you need, and review rules files for confirmation prompts on state-changing actions.

## Related Pages

- [Authentication](02-authentication.md)
- [SDK](05-sdk.md)
- [MCP Integration](06-mcp-integration.md)
