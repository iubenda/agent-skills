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
| [`iubenda`](plugins/iubenda/skills/iubenda) | The main skill for everyday iubenda tasks: your sites, privacy and cookie policy, cookie banner, terms and conditions, site scans and plans. Comes as a Claude Code plugin with the iubenda MCP server. | "Scan my site and tell me what's missing from my privacy policy" |
| [`iubenda-code`](plugins/iubenda-code/skills/iubenda-code) | For developers. Checks a code repository or a merge request for trackers and third-party services, compares them with your privacy and cookie policy, fixes the code and matches the cookie banner to your design. Changes to your iubenda account go through the `iubenda` skill. Comes as a Claude Code plugin that installs `iubenda` too. | "/iubenda-code review main" |
| [`iubenda-xmas`](skills/iubenda-xmas) | 🎄 Seasonal, removed when the campaign ends. Turns your real cookie banner into a Christmas version and shows you a preview you can share. | "Give my cookie banner a Christmas look" |

Every skill needs an iubenda account and the iubenda MCP server. If you don't have an account yet,
sign up at [iubenda.com](https://www.iubenda.com).

## Claude Code

Add this repository as a plugin marketplace, then install the `iubenda` plugin:

```sh
/plugin marketplace add iubenda/agent-skills
/plugin install iubenda@iubenda
```

The plugin also connects the iubenda MCP server. Type `/mcp` and sign in with your iubenda account.

For work in a code repository, install `iubenda-code`. It installs the `iubenda` plugin too, so this one
command is enough:

```sh
/plugin install iubenda-code@iubenda
```

Then, inside the repository:

| Command | What it does |
|---|---|
| `/iubenda-code setup` | Links the repository to its iubenda site, reports what's missing, fixes the code you pick and hands the account changes to the `iubenda` skill |
| `/iubenda-code review` | Checks your changes against the default branch (or `review <branch>`, `review <MR or PR>`) before you merge |
| `/iubenda-code style` | Matches the cookie banner to your site's design, with a local preview |

Changes to your iubenda account apply to the live site right away. Each one is shown and confirmed first.

Seasonal skills like `iubenda-xmas` aren't part of the plugin. Add them with `npx skills` or by hand,
as described below.

If you also connected iubenda from the Claude directory, you may see the iubenda tools twice. Keep
one of the two connections.

## Other assistants

### 1. Connect the iubenda MCP server

| Where you use AI | How to connect |
|---|---|
| **Claude** (web or desktop) | Open [iubenda in the Claude directory](https://claude.ai/directory/iubenda), click **Connect** and sign in with your iubenda account. |
| **ChatGPT** | Open [iubenda in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6a62159630d881919ab1101759de4943), connect it and sign in with your iubenda account. |
| **Claude Code without the plugin** | Run `claude mcp add --transport http iubenda https://mcp-server.iubenda.com/mcp`, then type `/mcp` inside Claude Code to sign in. |
| **Other assistants** | Add `https://mcp-server.iubenda.com/mcp` as an HTTP MCP server, following your assistant's instructions. |

### 2. Add the skills

**The easy way: ask your assistant.** It can often install the skills for you. Paste this link and
ask, for example:

> Install the iubenda skills from https://github.com/iubenda/agent-skills

**Codex, Cursor, Copilot and other assistants** that support the open skills format:

```sh
npx skills add iubenda/agent-skills
```

To add only one skill, name it:

```sh
npx skills add iubenda/agent-skills --skill iubenda-xmas
```

**Claude (web or desktop)**

1. Download this repository: click **Code → Download ZIP** at the top of this page, then unzip it.
2. Find the skill's folder (`plugins/iubenda/skills/iubenda` or `skills/iubenda-xmas`) and compress it
   into its own ZIP file.
3. In Claude, go to **Settings → Capabilities → Skills**, choose **Upload skill** and select that ZIP.

**By hand**

Copy a skill's folder into your assistant's skills folder, for example `~/.claude/skills/`:

```sh
git clone https://github.com/iubenda/agent-skills.git
cp -R agent-skills/plugins/iubenda/skills/iubenda ~/.claude/skills/
```

`iubenda-code` needs the `iubenda` skill as well: copy `agent-skills/plugins/iubenda-code/skills/iubenda-code`
next to it.

## Ask away

Describe what you want in your own words. Before anything permanent, like deleting a site or
finalising your documents for the first time, the assistant asks you to confirm.

## Help

- Questions about iubenda features: [iubenda Help Center](https://www.iubenda.com/en/help/)
- Problems with a skill in this repository: [open an issue](https://github.com/iubenda/agent-skills/issues)
