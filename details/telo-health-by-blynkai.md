## Overview

Telo Health by BlynkAI connects synced Apple Health data to compatible AI assistants through a hosted, read-only MCP server. Users can query sleep, activity, workouts, Telo scores, and Health Log entries after pairing their iPhone app.

## Connection

- Transport: Streamable HTTP
- Endpoint: https://api.incubator.blynkai.app/v1/health/mcp
- Authorization: OAuth using a pairing code generated in Telo. Users can revoke access in the app.
- [Connection guide and supported data](https://telo.blynkai.app/apple-health-mcp/)
