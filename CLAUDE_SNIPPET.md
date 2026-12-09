# SwarmCode — Workspace Setup

One command:

```bash
npx -y swarmcode-mcp init <workspace-id> --redis redis://your-redis:6379
```

This creates `.mcp.json` + `.claude/settings.json` and registers with swarmcode.

For real-time push, start the background listener in your Claude session:
```
Run in background: SWARMCODE_REDIS_URL=redis://your-redis:6379 SWARMCODE_WORKSPACE_ID=<workspace-id> npx -y swarmcode-mcp listen
```

Claude will auto-restart the listener after each message via `swarm_receive`.
