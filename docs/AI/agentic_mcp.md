# Agentic Chat with MCP

## Overview

Rapise 9.1 introduces an agentic chat interface that connects to Model Context Protocol (MCP) servers, enabling AI-assisted test automation through natural conversation. Ask questions, request actions, and let the AI agent work with your testing tools directly.

The agentic chat supports both the **Rapise MCP server** (for test framework operations) and the **Spira MCP server** (for test management operations), allowing seamless interaction between your tests and your test management system.

## What is MCP?

The [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) is an open standard that allows AI models to interact with external tools and data sources. MCP servers expose "tools" that the AI can call to perform actions or retrieve information.

## Key Features

- **Natural Language Interface**: Ask questions and give commands in plain English
- **Tool Orchestration**: AI automatically selects and chains tools to accomplish tasks
- **Plan Preview**: Review proposed tool calls before execution
- **Streaming Responses**: See AI responses and tool results in real-time
- **Session History**: Continue conversations across multiple turns

## Supported MCP Servers

### Rapise MCP Server

Provides tools for interacting with your Rapise testing framework:

- List and search test cases
- Read test case content (RVL, JavaScript)
- Execute tests
- Access object repositories
- Work with Page Objects and Modules
- Create and edit Page Objects: add, change or remove actions and their parameters, and run a Page Object action
- Search the Rapise documentation and read its sections (Rapise 9.2 and later)
- Import Spira test cases into Rapise test cases (Rapise 9.2 and later)

The Rapise MCP server also runs outside the AI Dashboard. External AI clients that support MCP can connect to it at `http://localhost:<port>/mcp`, where `<port>` is the **MCP Server Port** in [Rapise Settings](../Guide/options_dialog.md#mcp-server). Rapise accepts requests only from local programs. Requests that come from web pages of other sites are refused.

### Spira MCP Server

Provides tools for test management operations:

- Query test cases and test sets
- Access requirements and releases
- Work with test runs and results
- Manage automation hosts

The Spira MCP server is included in Rapise and runs on the Node.js that comes with Rapise (Rapise 9.2 and later). You do not need to install anything else. It uses the Spira connection of Rapise. If your `mcp-servers.json` still starts the earlier Python-based Spira server, Rapise switches it to the new one.

## Rapise Help Chat

!!! note "Added in Rapise 9.2"

**Rapise Help** is a chat that answers questions about using Rapise. It searches the Rapise documentation, reads the relevant sections and answers from them, with links to the documentation pages. It does not change anything in your framework. If you ask it to do a task, it directs you to the MCP Agent chat.

Open it in one of these ways:

- Type a question in the search box of the [Start Page](../Guide/start_page.md#ask-ai) and click **Ask AI**.
- In the [AI Dashboard](ai_dashboard.md), create a new chat and select **Rapise Help** as the workflow.

Rapise Help needs an AI provider and the Rapise MCP server, so set the **MCP Server Port** in [Rapise Settings](../Guide/options_dialog.md#mcp-server). The documentation tools of this chat run without asking for approval.

## Getting Started

### 1. Configure AI Provider

Ensure you have an AI provider configured in [AI Dashboard Settings](ai_dashboard.md#settings). The agentic chat works with:

- Inflectra.ai
- Amazon Bedrock (Anthropic Claude, Amazon Nova, Qwen and OpenAI models)
- OpenAI
- Azure OpenAI

### 2. Open Agentic Chat

1. Open the **AI Dashboard** (View > AI Dashboard)
2. Go to the **Chats** page
3. Create a new chat and select **MCP Agent** as the workflow

### 3. Start Chatting

Type your request in natural language:

```
"Show me all test cases in the Login module"
```

```
"Create a new test case that verifies the checkout process"
```

```
"What test cases failed in the last test run?"
```

## MCP Server Status

!!! note "Added in Rapise 9.2"

The MCP Agent chat shows a status bar with one badge for each MCP server: Rapise and SpiraTest. A badge shows the state of the connection:

| Status | Meaning |
| ------ | ------- |
| Checking… | The dashboard is checking whether the server is ready. |
| Available | The agent can connect to the server and use its enabled tools. |
| Off | The **MCP Server Port** of Rapise is set to 0. |
| Port ... in use | Another program uses the configured port. Choose a different port. |
| Other window | The Rapise tools in this chat run in another open Rapise window. |
| Unavailable | The server needs setup, is switched off in the dashboard, has no enabled tools, or cannot be reached. |

The question mark next to **MCP servers** opens a short help topic about these settings.

**Changing the Rapise MCP port.** Click **Settings** in the Rapise badge, enter a port between 0 and 65535 and click **Apply**. The new port is used at once, you do not need to restart Rapise. The default port is 8275, and 0 turns the Rapise MCP server off. You can also change the port in [Rapise Settings](../Guide/options_dialog.md#mcp-server).

## Importing Spira Test Cases

Ask the MCP Agent to import a Spira test case into a Rapise test case, for example *import TC:20001 from Spira project 12 into the new test case "Login"*. Rapise downloads the steps from Spira and writes them in one of two forms:

- **AI scenario** (the default). Each Spira step becomes an AI step in the scenario of the test case. The sample data and the expected result of the step are added as `Sample Data:` and `Expected Result:` lines. Each `${name}` placeholder becomes a variable. See [AiTranslator](aitranslator.md).
- **Manual steps**. The steps are stored as classic manual steps, and the test stays a manual test. Ask for this explicitly, for example *import it as manual steps*.

The import does not overwrite an AI scenario that already has steps. Import into a new test case instead. To import a whole Spira folder, the agent creates one Rapise test case for each Spira test case and imports them one at a time.

## How It Works

1. **You send a message** describing what you want to do
2. **The AI analyzes** your request and determines which tools to use
3. **A plan is created** showing the proposed tool calls
4. **You can approve or reject** the plan (if plan preview is enabled)
5. **Tools execute** and results are returned to the AI
6. **The AI responds** with a summary or asks follow-up questions

## Configuration Options

The MCP agent workflow supports several configuration options:

| Option | Description | Default |
|--------|-------------|---------|
| `servers` | Which MCP servers the agent uses; `["*"]` means all enabled servers | `["*"]` |
| `plan_preview` | Show plan before execution | `true` |
| `stop_on_error` | Stop if a tool fails | `true` |
| `max_tool_calls_per_turn` | Limit tool calls per message | `100` |
| `turn_timeout_ms` | Maximum time per turn | `600000` (10 min) |
| `tool_call_timeout_ms` | Timeout per tool call | `60000` (1 min) |

## Example Conversations

### Exploring Test Cases

**You**: "What test cases do we have for user authentication?"

**Agent**: I'll search for authentication-related test cases.
*[Calls list_test_cases tool with search filter]*

Found 5 test cases related to user authentication:
1. TC001 - Login with valid credentials
2. TC002 - Login with invalid password
3. TC003 - Password reset flow
4. TC004 - Two-factor authentication
5. TC005 - Session timeout handling

### Creating Tests

**You**: "Create a test case that verifies users can add items to their shopping cart"

**Agent**: I'll create a new test case for the shopping cart functionality.
*[Calls create_test_case tool]*

Created test case "Add Items to Shopping Cart" with the following steps:
1. Navigate to product catalog
2. Select a product
3. Click "Add to Cart"
4. Verify cart count increases
5. Open cart and verify item appears

### Analyzing Results

**You**: "Why did the checkout tests fail yesterday?"

**Agent**: Let me look at the recent test runs for checkout tests.
*[Calls get_test_runs and get_test_case_details tools]*

The checkout tests failed due to:
- TC045: Timeout waiting for payment gateway response
- TC046: Element not found - the "Confirm Order" button locator needs updating

## Tool Approval Policies

Each MCP tool has an approval policy:

- **auto**: Execute immediately without asking
- **ask**: Show in plan preview, wait for approval
- **deny**: Never allow execution

Configure policies based on the risk level of each operation. In the AI Dashboard, open **Settings** and the **MCP** tab, expand a server and choose `auto`, `ask` or `deny` for each tool in the **Approval** column. The switch next to a server turns it on or off. **Always Approve** in a plan preview sets the tools of that plan to `auto`.

The policies are saved in `mcp-servers.json` (`autoApprove` and `disabledTools` lists of each server): `C:\ProgramData\Inflectra\Rapise\AI\mcp-servers.json`, or `AI\mcp-servers.json` in the framework when the server is defined there.

## Best Practices

1. **Be Specific**: Clear requests lead to better tool selection
2. **Review Plans**: Use plan preview for operations that modify data
3. **Set Timeouts**: Configure appropriate timeouts for your environment
4. **Use Context**: Reference specific test cases, modules, or releases by name
5. **Iterate**: If the first attempt isn't right, provide feedback and try again

## Troubleshooting

### "No MCP tools available"

- Check that MCP servers are configured and running, and look at the [status badges](#mcp-server-status) of the chat
- In AI Dashboard **Settings** > **MCP**, check that the server is switched on and shows its number of tools (click the server to connect)
- The Rapise MCP server needs the **MCP Server Port** set in [Rapise Settings](../Guide/options_dialog.md#mcp-server)
- Ensure the AI provider is properly configured

### Tool calls timing out

- Increase `tool_call_timeout_ms` for slow operations
- Check network connectivity to Spira or other external services
- Verify Rapise is not blocked by other operations

### Unexpected tool behavior

- Review the plan preview before approving
- Check tool documentation for expected parameters
- Provide more context in your request

## See Also

- [AI Dashboard](ai_dashboard.md)
- [Spira Integration](../Guide/spiratest_integration.md)
- [AiTranslator](aitranslator.md)
- [AI Command](ai_command.md)
