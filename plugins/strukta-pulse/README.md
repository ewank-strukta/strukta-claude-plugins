# Strukta Pulse

Ask Claude about Strukta's steel lintel call-offs: find a project by reference, customer or site, see its current schedules, plots and lintel lines, check which documents are held for review and why, follow folder batch runs, and look up NetSuite item codes.

## Who can use it

Strukta staff only. When you connect it, you sign in with your Strukta Microsoft account; access needs the **Pulse.Read** role, which Strukta IT assigns. Prices are shown only to people with the **Pulse.Prices** role. Everyone else is refused at sign-in.

## What it contains

- A connector to the Strukta Pulse MCP server (`https://strukta-pulse-mcp.uksouth.cloudapp.azure.com/mcp`). All its tools are read-only.
- The `pulse-call-offs` skill, which tells Claude how call-offs, units, held documents and prices work.

## Install

In Claude (web, desktop or Cowork): **Customize → Plugins**, add the marketplace `ewank-strukta/strukta-claude-plugins`, install **strukta-pulse**, then connect its connector and sign in.

Questions or access requests: Strukta IT.
