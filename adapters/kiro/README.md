# Kiro CLI adapter

Install into a project:

```sh
mkdir -p .kiro/agents
cp adapters/kiro/architect.json .kiro/agents/architect.json
```

The `file://` paths in the JSON are relative to the agent file. Adjust them if you copy `prompts/` and `templates/` somewhere else.

Run: `kiro-cli chat --agent architect`

Permissions: reads are pre-approved. Writes are limited to `docs/architecture/**`. Web search and fetch ask for approval each time. Nothing is sent anywhere except through those two tools.
