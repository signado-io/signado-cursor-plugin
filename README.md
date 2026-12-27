# Signado for Cursor

Signado is a lead generation tool for agencies, consultants and B2B teams that sell go-to-market, digital marketing or AI services. It watches the conversations in your market on LinkedIn and tells you who to contact and what to say.

This plugin connects Cursor to one or more of your Signado workspaces through Signado's hosted MCP server. Ask the agent to list warm leads with what each person said on LinkedIn, manage discovery sources, find emails, and save outreach messages to Campaigns.

## What's included

- **MCP server:** `signado` at `https://mcp.signado.io/mcp` (streamable HTTP, OAuth sign-in)

The plugin contains no rules, skills, agents, commands, hooks or scripts.

## Install

1. Add Signado to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` in one project:

```json
{
  "mcpServers": {
    "signado": {
      "type": "http",
      "url": "https://mcp.signado.io/mcp"
    }
  }
}
```

2. When Cursor asks you to authenticate, sign in with your Signado account and tick the workspaces to connect, up to 5.

No API key is needed.

## Tools

The server advertises 26 tools: `ping`, `list_workspaces`, `list_warm_leads`, `get_best_of_run`, `get_warm_lead_detail`, `export_leads`, `list_hiring_leads`, `preview_source`, `add_source`, `set_source_schedule`, `set_daily_budget`, `run_source_once`, `cancel_source_run`, `remove_source`, `find_email`, `create_campaign_with_messages`, `draft_message`, `list_campaigns`, `get_campaign_messages`, `replace_campaign_messages`, `check_campaign_launch`, `launch_campaign`, `pause_linkedin_sender`, `add_hiring_lead_person`, `list_templates` and `save_template`.

With several workspaces connected, name the one you mean in your question. Every answer names its workspace.

Reading leads is free, and so is saving the messages Cursor writes for you. Each person also gets a follow-up and a closing, unless you leave them out. Cursor can also launch a saved campaign from your LinkedIn account: you are asked first, every time. Paid tools use the credits of the workspace they run in and report the credits charged in every response.

## Requirements

A Signado account. New accounts start with a 7-day free trial of Lite, Starter or Growth. A card is required, and you can cancel anytime.

## Links

- Product: https://signado.io/mcp?utm_source=github&utm_medium=repo&utm_campaign=cursor-plugin
- Setup guide: https://signado.io/help/mcp/mcp-overview
- Troubleshooting: https://signado.io/help/mcp/mcp-connection-issues

## License

The files in this repository are MIT licensed. The Signado service itself is proprietary.
