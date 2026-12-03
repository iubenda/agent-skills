# iubenda agent skills

The official [iubenda](https://www.iubenda.com) skills for Claude and other AI assistants.

Skills teach an AI assistant how to work with iubenda properly: which tools to use, in what order,
and what to check before changing anything. They work together with the iubenda MCP server, which
gives the assistant secure access to your iubenda account. Once both are set up, you can ask in plain
language, for example "add a cookie banner to my site" or "which laws does my privacy policy cover?",
and the assistant takes care of the rest.

## Available skills

| Skill | What it does | Try asking |
|---|---|---|
| [`iubenda`](skills/iubenda) | The main skill for everyday iubenda tasks: your sites, privacy and cookie policy, cookie banner, terms and conditions, site scans and plans. | "Scan my site and tell me what's missing from my privacy policy" |
| [`iubenda-xmas`](skills/iubenda-xmas) | 🎄 Seasonal. Turns your real cookie banner into a Christmas version and shows you a preview you can share. | "Give my cookie banner a Christmas look" |

## Getting started

You need an iubenda account. If you don't have one yet, sign up at [iubenda.com](https://www.iubenda.com).

### 1. Connect the iubenda MCP server

| Where you use AI | How to connect |
|---|---|
| **Claude** (web or desktop) | Open [iubenda in the Claude directory](https://claude.ai/directory/iubenda), click **Connect** and sign in with your iubenda account. |
| **ChatGPT** | Open [iubenda in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6a62159630d881919ab1101759de4943), connect it and sign in with your iubenda account. |
| **Claude Code** | Run `claude mcp add --transport http iubenda https://mcp-server.iubenda.com/mcp`, then type `/mcp` inside Claude Code to sign in. |
| **Other assistants** | Add `https://mcp-server.iubenda.com/mcp` as an HTTP MCP server, following your assistant's instructions. |

### 2. Add the skills

**The easy way: ask your assistant.** Whether you use Claude, ChatGPT or another assistant, it can
often install the skills for you. Paste this link and ask, for example:

> Install the iubenda skills from https://github.com/iubenda/agent-skills

If it can't do it on its own, it will usually walk you through the steps. You can also follow them
yourself below.

**Claude (web or desktop)**

1. Download this repository: click **Code → Download ZIP** at the top of this page, then unzip it.
2. Open the `skills` folder and compress the skill you want (for example `iubenda-xmas`) into its own
   ZIP file.
3. In Claude, go to **Settings → Capabilities → Skills**, choose **Upload skill** and select that ZIP.

**Claude Code**

Copy the skill folder into `~/.claude/skills/`:

```sh
git clone https://github.com/iubenda/agent-skills.git
cp -R agent-skills/skills/iubenda agent-skills/skills/iubenda-xmas ~/.claude/skills/
```

Then start a new session. You can call a skill directly with `/iubenda` or `/iubenda-xmas`, or just
describe what you need.

**Other assistants**

If your assistant supports the open skills format, run:

```sh
npx skills add iubenda/agent-skills
```

### 3. Ask away

Describe what you want in your own words. Before anything permanent, like deleting a site or
finalising your documents for the first time, the assistant asks you to confirm.

## Help

- Questions about iubenda features: [iubenda Help Center](https://www.iubenda.com/en/help/)
- Problems with a skill in this repository: [open an issue](https://github.com/iubenda/agent-skills/issues)
