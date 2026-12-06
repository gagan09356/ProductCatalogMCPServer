# Catalog MCP Server (`catalogmcp`)

A small [Model Context Protocol](https://modelcontextprotocol.io/) server, written in Java, that exposes the
**ShopNest** product catalog to MCP clients (OpenCode, MCP Inspector, Claude Desktop, etc.).

It uses the **stdio** transport: an MCP client launches the shaded jar and exchanges JSON-RPC
over stdin/stdout. It is **not** an HTTP server — you cannot `curl` it.

- **Language / build:** Java + Maven (`maven-shade-plugin` → single runnable uber-jar)
- **MCP SDK:** `io.modelcontextprotocol.sdk:mcp` `2.0.1`
- **Transport:** stdio
- **Negotiated protocol version:** `2025-06-18` (classic `initialize` handshake)
- **Number of tools:** **3**

---

## Tools (3)

| Tool | Arguments | Backend call | Description |
|------|-----------|--------------|-------------|
| `list_categories` | none | `GET /categories` | List every category with the number of products in each. |
| `search_products` | `minPrice` (number), `maxPrice` (number), `sort` (`price,asc` \| `price,desc`), `page` (integer, from 0) | `GET /products/search` | Search products by price range; 20 per page, cheapest first unless `sort=price,desc`. Cannot filter by category or name. |
| `get_product` | `id` (integer, required) | `GET /products/{id}` | Get one product: name, description, price (USD), category. |

Input schemas are raw JSON Schema objects (see `CatalogMcpServer.java`).

---

## Server flow

```
MCP client (OpenCode / Inspector / Claude Desktop)
        │
        │  1. spawn:  java -jar catalog-mcp-evening-1.0-SNAPSHOT.jar
        │  2. initialize            ──►  {"protocolVersion":"2025-06-18", ...}
        │  3. notifications/initialized
        │  4. tools/list            ──►  [list_categories, search_products, get_product]
        │  5. tools/call {name, arguments}
        │
        ▼
CatalogMcpServer (stdio transport)
        │  build URL from arguments
        │  HTTP GET  (BASE = $CATALOG_URL, default http://localhost:8080)
        ▼
ShopNest catalog backend
        │  GET /categories
        │  GET /products/search?size=20&page=..&sort=..&minPrice=..&maxPrice=..
        │  GET /products/{id}
        │
        ▼
Response JSON ──► converted to short plain-text lines ──► tool result
        (on any failure: "Tool failed: <error>" returned as isError=true)
```

Key implementation notes:

- `stdout` belongs to the protocol; diagnostics are written to `stderr` only.
- Every tool call is wrapped in `reply(...)`, which converts exceptions into
  `"Tool failed: ..."` with `isError = true`, so the model can read failures instead of crashing.
- `immediateExecution(true)` answers one call at a time (parallel calls lost replies in testing).
- A `404` from the backend becomes the text `"Not found."`.

---

## Prerequisites

- A JDK. This project's `pom.xml` currently declares **Java 26**
  (`maven.compiler.source` / `maven.compiler.target`), but the newest JDK on the
  development machine is **24**, so a plain `mvn package` fails with
  `invalid target release: 26`. Either install JDK 26, or build with the override below
  (or change the two properties in `pom.xml` from `26` to `24`).
- The ShopNest catalog backend running and reachable at `CATALOG_URL`
  (default `http://localhost:8080`). Without it, every tool returns
  `Tool failed: java.net.ConnectException`.

---

## Build

```sh
# If JDK 24 is the newest installed (override the Java 26 target):
mvn clean package -Dmaven.compiler.source=24 -Dmaven.compiler.target=24
```

Output:

```
target/catalog-mcp-evening-1.0-SNAPSHOT.jar
```

---

## Run / test with raw JSON-RPC

The simplest smoke test is to pipe the handshake and a tool call into the jar.
Each message is one JSON line, in order; EOF on stdin ends the session.

```sh
printf '%s\n' \
'{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"catalog-client","version":"1.0.0"}}}' \
'{"jsonrpc":"2.0","method":"notifications/initialized"}' \
'{"jsonrpc":"2.0","id":2,"method":"tools/list"}' \
'{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"list_categories","arguments":{}}}' \
| java -jar target/catalog-mcp-evening-1.0-SNAPSHOT.jar
```

### The three messages, individually

**① Initialize** (request, has `id`):

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"catalog-client","version":"1.0.0"}}}
```

**② Initialized notification** (no `id`, no response):

```json
{"jsonrpc":"2.0","method":"notifications/initialized"}
```

**③ Execute a tool** (`tools/call`):

```json
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"list_categories","arguments":{}}}
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"search_products","arguments":{"minPrice":10,"maxPrice":50,"sort":"price,asc","page":0}}}
{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"get_product","arguments":{"id":1}}}
```

**Optional — list tools:**

```json
{"jsonrpc":"2.0","id":5,"method":"tools/list"}
```

Expected result with the backend **down**:

```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"type":"text","text":"Tool failed: java.net.ConnectException"}],"isError":true}}
```

---

## Interactive testing with MCP Inspector

```sh
npx @modelcontextprotocol/inspector java -jar target/catalog-mcp-evening-1.0-SNAPSHOT.jar
```

Then **Connect → List Tools → Run tool** and fill in the arguments.

---

## Register with OpenCode (global)

OpenCode **V2** configures MCP servers under `mcp.servers`. Add this server globally with the CLI:

```sh
opencode mcp add catalogmcp --global \
  --env CATALOG_URL=http://localhost:8080 \
  -- java -jar /catalog-mcp-evening/target/catalog-mcp-evening-1.0-SNAPSHOT.jar
```

Then verify:

```sh
opencode mcp list
```

```
✓ catalogmcp  connected
```

### Resulting global config (`~/.config/opencode/opencode.json`)

```json
{
  "mcp": {
    "servers": {
      "catalogmcp": {
        "type": "local",
        "command": [
          "java",
          "-jar",
          "/catalog-mcp-evening/target/catalog-mcp-evening-1.0-SNAPSHOT.jar"
        ],
        "environment": {
          "CATALOG_URL": "http://localhost:8080"
        },
        "protocol": "legacy"
      }
    }
  }
}
```

> **Why `"protocol": "legacy"`?** OpenCode V2 probes every server for the MCP
> `2026-07-28` revision first and falls back to the classic `initialize` handshake.
> This server (SDK `2.0.1`) predates that revision and ignores the probe, so
> `legacy` skips it and avoids a startup-timeout delay.

Config changes are applied live — no restart needed (use `/reload` to force a full reload).

### Calling the tools from OpenCode

Under the default **Code Mode**, tools are grouped by server name:

```js
tools.catalogmcp.list_categories({})
tools.catalogmcp.search_products({ minPrice: 10, maxPrice: 50, sort: "price,asc", page: 0 })
tools.catalogmcp.get_product({ id: 1 })
```

You can also just ask the agent to use the catalog tools, or manage the server with `/mcps`.

---

## Environment variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `CATALOG_URL` | `http://localhost:8080` | Base URL of the ShopNest catalog backend. |

---

## Project layout

```
catalog-mcp-evening/
├── pom.xml                                  # Maven build + shade (mainClass CatalogMcpServer)
├── opencode.json                            # project-local MCP config (notion remote server)
├── src/main/java/CatalogMcpServer.java      # server: 3 tools + HTTP proxy to the backend
└── target/
    └── catalog-mcp-evening-1.0-SNAPSHOT.jar # built uber-jar (run this)
```

---

## Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| `invalid target release: 26` on build | `pom.xml` targets Java 26 but < JDK 26 installed. Build with `-Dmaven.compiler.source=24 -Dmaven.compiler.target=24`, or lower the properties to 24. |
| `UnsupportedClassVersionError ... class file version 70.0` | Jar was compiled by a newer JDK than the `java` on `PATH`. Rebuild with the JDK version you run it with (`mvn clean package ...`). |
| `Tool failed: java.net.ConnectException` | Catalog backend not running / wrong `CATALOG_URL`. Start the backend on `localhost:8080`. |
| OpenCode shows the server but no tools | Check `opencode mcp list`; ensure `protocol` is `legacy`; open `/mcps`. |
| Tool returns `Not found.` | Backend returned HTTP 404 for that id/path. |
| `catalog-mcp talking to ...` on stdout | It should be on **stderr**; stdout is reserved for protocol frames. |
