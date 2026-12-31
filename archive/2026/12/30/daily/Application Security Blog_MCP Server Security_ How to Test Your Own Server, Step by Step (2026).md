---
title: MCP Server Security: How to Test Your Own Server, Step by Step (2026)
url: https://appsec-labs.com/mcp-server-security-testing/
source: Application Security Blog
date: 2026-12-30
fetch_date: 2026-12-31T08:48:27.554443
---

# MCP Server Security: How to Test Your Own Server, Step by Step (2026)

[Skip to content](#hv3-main)

[![AppSec Labs](https://appsec-labs.com/wp-content/uploads/2026/08/appsec-logo-2026-ondark.png)](https://appsec-labs.com/)
☰

* [Penetration Testing Services](/our-services/)
  + [Web Applications](/web-application-penetration-testing/)
  + [APIs](/api-penetration-testing/)
  + [AI & LLM](/ai-llm-penetration-testing/)
  + [Mobile Apps](/mobile-application-penetration-testing/)
  + [Cloud](/cloud-penetration-testing/)
  + [SaaS & Multi-Tenant](/saas-penetration-testing/)
  + [Medical](/medical-device-penetration-testing/)
* [CybeRapid](/cyberapid/)
  + [The platform](/cyberapid/)
  + [Inside a test](/cyberapid/inside-a-test/)
  + [Your workspace](/cyberapid/your-workspace/)
  + [Connect your tools](/cyberapid/integrations/)
  + [Customer login](https://portal.cyberapid.com/)
* Knowledge
  + [Attacks & Tests](/attack-and-tests/)
  + [Coverage matrix](/attack-and-tests/coverage/)
  + [Testing modes](/testing-modes/)
  + [Research](/research/)
  + [Blog](/blog/)
  + [FAQ](/faq/)
* [About](/about/)
  + [Trust & data handling](/trust/)
  + [Testimonials](/testimonials/)
  + [The Book](/managed-code-rootkits/)
  + [Alumni](/alumni/)
* [Careers](/careers/)
* [Pricing](/pricing/)
* [Contact](/contact_us/)
* EN
  + [עברית](/he/)
[Book a call](/book-a-call/)

[Home](https://appsec-labs.com/)
/ [Blog](https://appsec-labs.com/blog/)
/ MCP Server Security: How to Test Your…

AI and LLM Security

# MCP Server Security: How to Test Your Own Server, Step by Step (2026)

Send the requests yourself, without a model: no token, a token for another app, a missing scope, another customer's IDs. Then read your tool descriptions, answers and log. Checked against MCP 2026-07-28.

December 30, 2026
·15 min read

MCP server security means that the server itself decides who may call it, which tools and records each caller gets, and what text reaches the model. To test it, take two customers' accounts and send the requests yourself, without a model: no token, a token for another app, a missing scope, the other customer's IDs.

**Contents**

* [What MCP server security is](#what-it-is)
* [Where the weak points of an MCP server hide](#where-it-hides)
* [How to test MCP server security, step by step](#how-to-test)
* [Real issue or false positive?](#real-or-false-positive)
* [How to fix an MCP server](#how-to-fix)
* [A regression test for CI](#regression-test)
* [Tools](#tools)
* [Mistakes that keep an MCP server open](#mistakes)
* [What scanners miss](#what-scanners-miss)
* [Questions](#questions)

## What MCP server security is

An MCP server offers tools and data to AI assistants through the Model Context Protocol. It is an API with an unusual reader: everything it returns, even the description of a tool, is read by a model that may act on it.

So there are two questions. Can a caller get more than their rights allow? And can somebody use your server to give orders to other people's assistants?

This guide was checked against version **2026-07-28** of the [MCP specification](https://modelcontextprotocol.io/specification/2026-07-28), the current one in December 2026. That version [removed the opening handshake and the protocol's sessions](https://modelcontextprotocol.io/specification/2026-07-28/changelog): every request now carries its version and stands alone. If your server still speaks 2025-11-25 or older, a connection starts with `initialize`, so send the requests with the Inspector (under Tools) instead of the scripts. The checks on tool headers and `cacheScope` do not apply there. One is added: B's `MCP-Session-Id` with A's token should be refused.

## Where the weak points of an MCP server hide

* **The door.**[Authorization is optional](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) in MCP, and a demo without login may go online.
* **Tokens** issued for something else, or one scope for everything.
* **One powerful key** behind the tools, whoever the caller is.
* **Handles** of a basket or an export: whoever holds the ID gets the content.
* **Texts** that customers or strangers wrote, in tool descriptions and answers.
* **Local servers** on HTTP, which any website in the browser may try to reach. Listen on 127.0.0.1 only. Every HTTP server must check the `Origin` header.

## How to test MCP server security, step by step

Use a staging copy with two customers, A and B, an ordinary user in each, and a second user in A. The examples are three tools: `get_invoice`, `read_export` and `set_invoice_note`. Replace them with yours.

```
export MCP_URL="https://staging.example.com/mcp"
export A_TOKEN="<token of an ordinary user of A>"
export B_TOKEN="<the same for B>"
export READONLY_TOKEN="<token of A with the read scope only>"
export EXPIRED_TOKEN="<an old token of A>"
export OTHER_APP_TOKEN="<a token from the same login server for another app, which that app still accepts now>"
export MOST_TOKEN="<the user who sees the most tools>"
export A_INVOICE="<ID of an invoice of A>"
export B_INVOICE="<ID of an invoice of B>"
export A_EXPORT="<export handle of A's invoice>"
export B_EXPORT="<the same for B>"
export B_MARKER="MK-$(openssl rand -hex 6)"     # put in B's invoice reference
```

### 1. List the tools and the rights they need

For each tool write down what it reads, what it changes, which scope it should need, and with whose rights it reaches the data. The last column finds the shared key.

### 2. Knock without a token

```
curl -s -i "$MCP_URL" \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2026-07-28' -H 'Mcp-Method: tools/list' \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/list", "params": {"_meta": {
        "io.modelcontextprotocol/protocolVersion": "2026-07-28",
        "io.modelcontextprotocol/clientCapabilities": {}}}}'
```

A protected server answers:

```
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer resource_metadata="https://staging.example.com/.well-known/oauth-protected-resource/mcp", scope="invoices:read"
```

Fetch the metadata document named there and check that it names your login server and no other. Repeat the request for `tools/call` and `resources/read`, with `Mcp-Method` changed and `Mcp-Name` added: a server may protect the list and forget the call. Tokens [must never be in the URL](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization), so a valid token sent only as a query parameter should be refused. Use a token you do not need again: the address may end up in a log.

### 3. Knock with the wrong token

A small client. It sends no `Mcp-Param-*` headers, which a tool using `x-mcp-header` requires: add them. Then send one that differs from the body: the server must answer 400 with code `-32020`, since a gateway may route by tenant on it.

```
# mcp_client.py
import json, os
import requests

VERSION = "2026-07-28"
META = {"io.modelcontextprotocol/protocolVersion": VERSION,
        "io.modelcontextprotocol/clientInfo": {"name": "mcp-check", "version": "1.0"},
        "io.modelcontextprotocol/clientCapabilities": {}}

def send(method, params, token="", headers=None):
    h = {"Accept": "application/json, text/event-stream", "MCP-Protocol-Version": VERSION, "Mcp-Method": method}
    if method in ("tools/call", "resources/read", "prompts/get"):
        h["Mcp-Name"] = params.get("name") or params["uri"]
    if token:
        h["Authorization"] = "Bearer " + token
    body = {"jsonrpc": "2.0", "id": 1, "method": method, "params": {**params, "_meta": META}}
    return requests.post(os.environ["MCP_URL"], json=body, headers={**h, **(headers or {})}, timeout=30)

def answer(r):               # JSON or a stream
    text = r.content.decode()
    if r.headers.get("Content-Type", "").startswith("text/event-stream"):
        text = [line[5:] for line in text.splitlines() if line.startswith("data:")][-1]
    return json.loads(text)

def list_tools(token):
    tools, page = [], {}
    while True:
        r...