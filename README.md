# Common Ground Navigator Portal

This public repository publishes the discovery pointer (`server.json`) for the **Common Ground** Android app.

## How it works

1. The Android app stores its last working **Sticky Default Server** locally and sends all normal API & WebSocket traffic directly there with **zero requests** to GitHub.
2. Only when a fresh install has no saved server yet—or when the saved default server goes down—the app checks:
   `https://raw.githubusercontent.com/uy7t6r5e4/commonground-navigator/main/server.json`
3. Update `serverUrl` (or `servers`) in `server.json` whenever your main server moves:

```json
{
  "serverUrl": "https://your-new-server.example.com",
  "servers": [
    "https://your-new-server.example.com",
    "https://backup-server.example.com"
  ]
}
```
