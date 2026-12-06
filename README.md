# Project LEUC plugin for Claude Code

Lets Claude list your Blender add-ons on [Project LEUC](https://projectleuc.com),
publish versions with changelogs, and answer bug reports, through the Project
LEUC MCP server. Full setup: https://projectleuc.com/docs/claude

## Install

1. Create a personal access token at https://projectleuc.com/dashboard/settings.
2. In Claude Code:

   ```
   /plugin marketplace add rantools/projectleuc-claude-plugin
   /plugin install projectleuc@projectleuc
   ```

   Claude Code asks for the token when the plugin is enabled and keeps it in
   your system keychain. To change it later, open `/plugin`, pick
   `projectleuc` and edit its settings.
3. Run `/mcp` to check that `projectleuc` is connected.

## Use

In your add-on's repository, run `/projectleuc:release`. It bumps the version
in `bl_info` and `blender_manifest.toml`, drafts a changelog from your commits
for you to edit, and publishes only after you say yes.

You can also just ask, for example "what bug reports are open on my add-on?".

## Tools

| Tool | Does |
| --- | --- |
| `list_addons` | Your add-ons and their current versions |
| `get_addon` | Channels, latest version per channel, recent changelogs |
| `publish_version` | Publishes a version to your users (asks first) |
| `list_bug_reports` | Open reports and threads, without reporter contact details |
| `reply_to_report` | Replies to a reporter (asks first) |
| `set_report_status` | Changes a report's status (asks first) |
