# Rapise MCP Server

## Overview

Rapise includes a server for the [Model Context Protocol](https://modelcontextprotocol.io/) (MCP). The server lets AI agents work with the testing framework that is open in Rapise. An agent can list, create and edit test cases, write AI scenarios, import test cases from Spira, run tests and read their reports, edit Page Objects and search the Rapise documentation.

The server is used by the [MCP Agent chat](agentic_mcp.md) in the AI Dashboard. Other AI clients that support MCP can connect to it too, for example Kiro, VS Code with GitHub Copilot, Claude Code and OpenAI Codex.

!!! note
    The MCP server was added in Rapise 8.6 as a preview. The tools on this page are those of Rapise 9.2.

## Enabling the Server

The server listens on `http://localhost:<port>/mcp`, where `<port>` is the **MCP Server Port** in [Rapise Settings](../Guide/options_dialog.md#mcp-server). The default port is 8275. Set the port to 0 to turn the server off.

You can also change the port in the MCP Agent chat: click **Settings** in the Rapise badge of the [MCP server status bar](agentic_mcp.md#mcp-server-status). A new port is used at once, you do not need to restart Rapise.

The tools work with the framework that is open in Rapise, so keep Rapise running with the framework open while an agent uses them. Only one Rapise window can use the port. If you open a second Rapise window, its MCP Agent chat uses the server of the first one.

## Security

Rapise accepts requests only from programs on the same computer. It refuses requests that come from web pages of other sites.

The server does not ask for a password. Any program on your computer can call its tools, and some tools change or delete files of the framework. Connect only AI clients you trust, and let the client ask you before it calls tools that change something (`write_file`, `delete_test_case`, `mass_delete_test_case`, `update_test_case_scenario`, `update_page_object`).

## Connecting AI Clients

All clients connect to the same address. The examples use the default port 8275; use your **MCP Server Port** instead if you changed it.

```
http://localhost:8275/mcp
```

Some clients connect to a local HTTP server directly. For a client that only starts local programs, use the `mcp-remote` bridge. It needs [Node.js](https://nodejs.org/), and `npx` downloads the bridge on first use.

### MCP Agent Chat in Rapise

The MCP Agent chat in the AI Dashboard connects to the server without any setup. See [Agentic Chat with MCP](agentic_mcp.md).

### Kiro

Add the server to `.kiro/settings/mcp.json` in your workspace, or to `~/.kiro/settings/mcp.json` for all workspaces:

```json
{
  "mcpServers": {
    "rapise": {
      "url": "http://localhost:8275/mcp"
    }
  }
}
```

To connect through the bridge instead, use `"command": "npx"` and `"args": ["mcp-remote", "http://localhost:8275/mcp", "--transport", "streamableHttp"]`.

The `autoApprove` list of the server sets which tools run without asking. See the [Kiro MCP documentation](https://kiro.dev/docs/mcp/configuration/).

### VS Code with GitHub Copilot

Add the server to `.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "rapise": {
      "type": "http",
      "url": "http://localhost:8275/mcp"
    }
  }
}
```

Then open the Copilot chat in agent mode. The Rapise tools are listed under the tools button of the chat.

### Claude Code

Run this command in a terminal:

```
claude mcp add --transport http rapise http://localhost:8275/mcp
```

Type `/mcp` in Claude Code to check that the server is connected.

### Claude Desktop

Claude Desktop starts local MCP servers as programs, so use the bridge. Open **Settings > Developer > Edit Config** and add the server to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "rapise": {
      "command": "npx",
      "args": ["mcp-remote", "http://localhost:8275/mcp", "--transport", "streamableHttp"]
    }
  }
}
```

Restart Claude Desktop after you save the file.

### OpenAI Codex

Run this command in a terminal:

```
codex mcp add rapise --url http://localhost:8275/mcp
```

The command adds the server to `~/.codex/config.toml`. You can also add it there yourself:

```toml
[mcp_servers.rapise]
url = "http://localhost:8275/mcp"
```

The Codex CLI and the Codex extension for VS Code use the same file. Type `/mcp` in Codex to check that the server is connected.

## Tools

A test case is passed to most tools by its id or by the path of its `.sstest` file. `list_test_cases` and `get_test_case` return both.

### Test Cases

| Tool | What it does |
| ---- | ------------ |
| `list_test_cases` | Lists the test cases of the framework. Filters: tags (`testcase` by default, `pageobject` for Page Objects), name pattern and group path (`**` all, `*` root only, `Group/*`, `Group/**`). Supports paging. |
| `get_test_case` | Returns one test case by id: name, group, path, tags and libraries. |
| `create_test_case` | Creates a test case in a group. RVL test cases are the default. For web tests, pass a browser profile such as `Selenium - Chrome`. Rebuilds the framework metadata afterwards, see [Framework Metadata](#framework-metadata). |
| `clone_test_case` | Copies a test case, usually a template, into the same group under a new name. |
| `import_test_case` | Adds a test case from an `.sstest` file into a group of the framework. |
| `move_test_case`, `mass_move_test_case` | Move one or several test cases to another group. The id and the name stay the same. |
| `rename_test_case` | Changes the display name (alias) of a test case. |
| `mass_update_test_case` | Adds and removes tags of several test cases. |
| `delete_test_case`, `mass_delete_test_case` | Delete test cases with all their files. This cannot be undone. |

### Scenarios

| Tool | What it does |
| ---- | ------------ |
| `get_test_case_scenario` | Returns the AI scenario of a test case: the revision comment, the definition (shared description) and the steps with their internal ids and external ids. |
| `update_test_case_scenario` | Writes the AI scenario from steps the agent supplies: from your text, a file or another tracker. It replaces the whole scenario or patches it: inserts steps before or after a step, deletes steps, appends to the comment and the definition. Each step has the step text, optional sample data and expected result, and an optional external id. A `${name}` placeholder in a step adds a variable. |
| `import_from_spira` | Imports one Spira test case into an existing Rapise test case as an AI scenario or as manual steps. See [Importing from Spira](#importing-from-spira). |

### Execution and Reports

| Tool | What it does |
| ---- | ------------ |
| `execute_test_cases` | Runs test cases by id, optionally with a configuration file, and returns the result and the path of the report (`.trp`). |
| `export_trp_to_html` | Converts a report to HTML with the `Summary`, `Details` or `DetailsImages` template, or with your own `.tpl` file. |
| `export_trp_as_tap` | Returns the TAP output of a report. |

### Files

| Tool | What it does |
| ---- | ------------ |
| `list_directory` | Lists files and folders of the framework, optionally recursively. |
| `read_file` | Reads a text file of the framework (up to 5 MB). |
| `write_file` | Creates or overwrites a file of the framework. |

The paths are relative to the framework folder. The tools refuse paths outside of it.

### Page Objects

| Tool | What it does |
| ---- | ------------ |
| `list_page_objects` | Lists the Page Objects (modules) with their actions and parameters. |
| `create_page_object` | Creates an RVL or JavaScript Page Object with a description and actions. |
| `update_page_object` | Renames a Page Object, changes its description, and adds, changes or removes actions and their parameters. |
| `invoke_page_object_action` | Runs one action, like **Invoke Action** in the Object Tree, and returns its result and the report path. |

### Documentation

| Tool | What it does |
| ---- | ------------ |
| `search_rapise_docs` | Searches the Rapise documentation by keywords. |
| `read_rapise_docs_section` | Reads a section or a whole page of the documentation, by the location that `search_rapise_docs` returns. |
| `get_rapise_docs` | Returns a complete guide for a topic: `index`, `web`, `mobile`, `rvl`, `global`, `framework`, `extending` or `full`. |

## Importing from Spira

`import_from_spira` downloads the steps of a Spira test case and writes them into a Rapise test case that already exists. Ask the agent, for example *import TC:20001 from Spira project 12 into a new test case "Login"*. The agent creates the test case with `create_test_case` and then calls `import_from_spira`. For a Spira folder, it does this for each test case of the folder.

- With `as = ai_scenario` (the default) each Spira step becomes an AI step. The tool does not overwrite a scenario that already has steps. The test case gets the tag `airecorder`.
- With `as = manual_steps` the steps are stored as manual steps and the test stays a manual test. The test case gets the tag `draft`.

If the framework is synchronized with the same Spira project, the tool also links the Rapise test case to the Spira test case. After **Sync with Spira**, the Rapise test case is the automation of the existing Spira test case, and no new Spira test case is created. If the Spira test case is already automated by something else, the tool warns you.

See [Importing Test Cases](import_test_cases.md) for the details and for the other ways to import test cases.

## Framework Metadata

The Spira Dashboard lists the test cases of the framework from its metadata (`Lib\LibFramework\Framework.json`), which also holds their tags. `create_test_case` and `import_from_spira` rebuild the metadata after each call, like **Rebuild Framework Metadata...** in the Files view. A rebuild takes a moment, so the agent passes `refreshMetadata = false` when the next call creates or imports another test case, and the metadata is rebuilt once at the end. This includes a single import into a new test case: `create_test_case` skips the rebuild and `import_from_spira` does it. The rebuild also runs when that last call fails.

If an agent stops in the middle of a batch, the dashboard may not show the new test cases. Right-click the framework in the Files view and choose **Rebuild Framework Metadata...**.

## Tips

- Rapise handles MCP requests one at a time. While a test runs, other tool calls wait for it to finish. If the client stops waiting, raise its timeout for tool calls.
- Tell the agent the names or ids of test cases, groups and Spira items. It then finds them faster and makes fewer wrong calls.
- Let the agent read the scenario with `get_test_case_scenario` before it changes it.

## See Also

- [Agentic Chat with MCP](agentic_mcp.md)
- [Importing Test Cases](import_test_cases.md)
- [Rapise Settings: MCP Server](../Guide/options_dialog.md#mcp-server)
- [AiTranslator](aitranslator.md)
