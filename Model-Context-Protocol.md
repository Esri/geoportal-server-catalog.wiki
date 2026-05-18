## Introduction

As of version 3.1.0, Geoportal Server supports the Model Context Protocol (MCP) to interact with the STAC API from agentic systems.

The Geoportal Server STAC MAP endpoint is accessible at /geoportal/mcp and follows MCP HTTP rules:

- Single endpoint: `/geoportal/mcp`
- Uses JSON-RPC 2.0: `{ "jsonrpc": "2.0", "method": "...", "params": {...} }`
- Requires headers: `Accept: application/json, text/event-stream`

## Mental model
```
           +-------------------------+
           |   AI Client (Copilot)   |
           +--  --------+--  --------+
                        |
                 MCP (JSON-RPC)
                        |
             https://.../geoportal/mcp
                        |
           +------------v------------+
           |     MCP Server Layer    |
           |    (tool definitions)   |
           +----------+----------+
                      |
              Geoportal STAC API
                      |
           +----------v--------------+
           | Geoportal Catalog       |
           | /collections            |
           | /collections/.../items  |
           | /search                 |
           +-------------------------+
```

## Examples

### Initialize Request

```
import requests
import json

url = "https://gpt.geocloud.com/geoportal/mcp"

payload = json.dumps({
  "summary": "Initialize",
  "value": {
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2024-11-05",
      "clientInfo": {
        "name": "example-client",
        "version": "0.1.0"
      },
      "capabilities": {}
    }
  }
})
headers = {
  'Content-Type': 'application/json'
}

response = requests.request("GET", url, headers=headers, data=payload)

print(response.text)
```

### List available tools

```
import requests
import json

url = "https://gpt.geocloud.com/geoportal/mcp"

payload = json.dumps({
  "jsonrpc": "2.0",
  "id": 10,
  "method": "tools/list",
  "params": {}
})
headers = {
  'Content-Type': 'application/json'
}

response = requests.request("POST", url, headers=headers, data=payload)

print(response.text)
```

### Get a collection

```
import requests
import json

url = "https://gpt.geocloud.com/geoportal/mcp"

payload = json.dumps({
  "jsonrpc": "2.0",
  "id": 11,
  "method": "tools/call",
  "params": {
    "name": "stac_get_collection",
    "arguments": {
      "collectionId": "sentinel-2-l2a"
    }
  }
})
headers = {
  'Content-Type': 'application/json'
}

response = requests.request("POST", url, headers=headers, data=payload)

print(response.text)
```

### Search for items
```
import requests
import json

url = "https://gpt.geocloud.com/geoportal/mcp"

payload = json.dumps({
  "jsonrpc": "2.0",
  "id": 12,
  "method": "tools/call",
  "params": {
    "name": "stac_search",
    "arguments": {
      "xbbox": "-0,-90,180,90",
      "xdatetime": "2025-01-01T00:00:00Z/2025-12-31T23:59:59Z",
      "xlimit": 2,
      "collections": [
        "sentinel-2-l2a"
      ]
    }
  }
})
headers = {
  'Content-Type': 'application/json'
}

response = requests.request("POST", url, headers=headers, data=payload)

print(response.text)
```

