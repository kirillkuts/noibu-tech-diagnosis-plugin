# Noibu Tech-Diagnosis Plugin (dev)

A standalone Claude Code plugin marketplace hosting the two-agent issue-solver system for
Noibu-monitored stores, plus the `tech-diagnosis` skill.

## What's inside

```
.claude-plugin/marketplace.json   # marketplace "noibu-dev" → plugin "noibu-tech-diagnosis"
src/
  .claude-plugin/plugin.json
  .mcp.json                       # Noibu MCP server (https://mcp.noibu.com/mcp)
  agents/
    tech-issue-finder.md          # finds the top 2 issues to work on
    tech-issue-solver.md          # diagnoses + fixes one issue
  skills/
    tech-diagnosis/               # the orchestrating skill (Conductor) + references
```

## Push this to a new repo

```bash
cd noibu-tech-diagnosis-plugin
git init
git add .
git commit -m "Initial commit: Noibu tech-diagnosis plugin"
gh repo create <your-account>/noibu-tech-diagnosis-plugin --private --source=. --push
```
(A **private** repo is fine — Claude Code cloud sessions inherit your GitHub auth.)

## Make it available everywhere (local + remote/cloud)

### Local Claude Code
```
/plugin marketplace add <your-account>/noibu-tech-diagnosis-plugin
/plugin install noibu-tech-diagnosis@noibu-dev
/reload-plugins
```

### Every cloud/remote environment, any repo (no per-repo commits)
User-installed plugins do **not** propagate to cloud sessions. Use **server-managed settings**
(requires Claude for Teams/Enterprise admin): `Admin Settings → Claude Code → Managed settings`:

```json
{
  "extraKnownMarketplaces": {
    "noibu-dev": { "source": { "source": "github", "repo": "<your-account>/noibu-tech-diagnosis-plugin" } }
  },
  "enabledPlugins": { "noibu-tech-diagnosis@noibu-dev": {} }
}
```

This auto-installs the plugin into every cloud session, for any repository.

## Verify
```
/agents     # tech-issue-finder, tech-issue-solver listed under noibu-tech-diagnosis
/tech-diagnosis
```
