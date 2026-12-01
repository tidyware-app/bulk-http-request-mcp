# Bulk HTTP Request (MCP)

<!-- mcp-name: io.github.tidyware-app/bulk-http-request-mcp -->

Let your agent send many HTTP requests at once (GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS, with headers, query and JSON or text body) and get one compact JSON row per request: status code, timing, headers and the parsed JSON or text body. Runs as the Apify Actor [henrycrawl/http-request-api](https://apify.com/henrycrawl/http-request-api), from Apify's cloud, with optional Apify Proxy.

## Connect

MCP endpoint (streamable HTTP), served by Apify's official MCP server:

```
https://mcp.apify.com?tools=henrycrawl/http-request-api
```

Sign in with OAuth when your client asks, or send your Apify API token as `Authorization: Bearer <token>` (from console.apify.com/settings/integrations). Example client config:

```json
{
  "mcpServers": {
    "http-request-api": {
      "url": "https://mcp.apify.com?tools=henrycrawl/http-request-api",
      "headers": { "Authorization": "Bearer <APIFY_TOKEN>" }
    }
  }
}
```

The server exposes the tool `henrycrawl--http-request-api` (runs the Actor and returns a run summary) plus Apify helper tools such as `get-dataset-items` to read the rows.

## Real example

Called through the MCP endpoint above on 1 Dec 2026 with:

```json
{ "requests": [{ "url": "https://postman-echo.com/post", "method": "POST", "json": { "order": 42 } }], "maxResults": 1 }
```

The run finished in under 3 s. The row (some fields omitted):

```json
{
  "index": 0,
  "method": "POST",
  "url": "https://postman-echo.com/post",
  "statusCode": 200,
  "ok": true,
  "contentType": "application/json; charset=utf-8",
  "elapsedMs": 103,
  "attempts": 1,
  "bodyBytes": 394,
  "status": "OK",
  "json": { "data": { "order": 42 }, "url": "https://postman-echo.com/post" }
}
```

## Safety

- Private, loopback, link-local and other non-public addresses are blocked, including after redirects (`BLOCKED_TARGET`). With `useApifyProxy` the check uses public DNS; the proxy itself resolves the host.
- Your headers (for example `Authorization`) are dropped when a redirect goes to another host, unless you turn on `forwardHeadersOnRedirect`.
- POST and PATCH are not retried after a timeout or 5xx, so orders are not sent twice (unless you set `retryNonIdempotent`).
- Response bodies are read up to `maxBodyKb` (max 2,000 KB) and marked `truncated`.

## Price

$1 per 1,000 requests that get an HTTP response, any status code including 4xx/5xx (pay per event, billed by Apify to your Apify account). Network errors, timeouts and blocked targets are not charged. Calling with empty input runs a small paid demo (11 requests); always pass `requests` or `urls`.

Not affiliated with Apify beyond being published on Apify Store.
