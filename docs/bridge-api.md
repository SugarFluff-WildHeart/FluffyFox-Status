# Bridge API

Addons run inside an iframe. They call back into Dune Docker Console through the bridge helper in `web/dune-addon-bridge.js`.

Use it like this:

```js
const result = await window.DuneAddon.request("server.hardware.status");
```

## Available Actions

| Action | Required permission | Purpose |
| --- | --- | --- |
| `leadership.players.list` | `players:read` | Read player summary data exposed by the console. |
| `server.hardware.status` | `server:status` | Read-only host hardware telemetry. |
| `ops.health.containers` | `ops:read` | Read container health snapshots. |
| `addon.storage.get`, `.put`, `.list`, `.delete` | `files:addon-data` | Persistent JSON settings scoped to this addon. |
| `database.query` | `database:read` | Run read-only SQL. |
| `database.execute` | `database:write` | Run write SQL. The console creates a database backup first. |

Keep bridge calls small and explicit. Ask only for the permissions your addon actually uses. Addon pages run in a sandbox without browser storage or direct Console REST access. Use addon storage for persistent preferences and the bridge for supported data.

## Local Development

The real bridge exists only when your addon is opened inside Dune Docker Console.
If you open `web/index.html` directly in a browser, use mock data for local UI
work.

Example:

```js
async function getPlayers() {
  if (window.parent === window) {
    return [
      {
        name: "Local Test Player",
        level: 42,
        faction: "Atreides",
        guild: "Dev Guild",
        status: "Online",
        map: "Survival_1"
      }
    ];
  }

  const result = await window.DuneAddon.request("leadership.players.list");
  return result.players || result || [];
}
```

For testing real bridge calls before publishing, install the addon into your own
local Dune Docker Console instance. See [Local Development](local-development.md).
