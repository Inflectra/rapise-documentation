# Importing Test Cases

## Overview

You can bring manual test cases from Spira or from other sources into a Rapise framework and automate them with AI. An imported test case gets one of two forms:

- **AI scenario.** Each manual step becomes an AI step of an RVL sheet. [AiTranslator](aitranslator.md) then turns the steps into automated actions. Use this form to automate the test.
- **Manual steps.** The steps are stored as classic manual steps (`ManualSteps.rmt`), and the test stays a manual test that you can [run manually](../Guide/manual_playback.md) in Rapise.

!!! note
    This page describes the process of Rapise 9.2. The [KB881](https://www.inflectra.com/Support/KnowledgeBase/KB881.aspx) article describes the earlier process.

## Choosing a Method

| Source | Method | Best for |
| ------ | ------ | -------- |
| Spira | Ask the [MCP Agent](agentic_mcp.md) chat in Rapise, or an external AI client connected to the [Rapise MCP server](rapise_mcp.md) | A few test cases, or a folder, in a conversation. |
| Spira | The `DoImportManualAI` action of the RapiseUtils public module | Large folders, and importing the same folders again after the test cases change in Spira. |
| Spira | **Convert to AI steps** in the [Manual Test Editor](../Guide/manual_test_editor.md) | A manual test that is already in the framework. |
| Text, files, other trackers | An AI agent with the Rapise MCP server (`create_test_case` and `update_test_case_scenario`) | Test cases from Jira, Azure DevOps, Excel, Word or plain text. |

## What the Import Creates

Rapise converts each Spira step into one AI step:

- The step description comes first.
- The sample data of the step follows on a line `Sample Data: ...`.
- The expected result follows on a line `Expected Result: ...`.
- Step custom properties, if the step has any, follow on a line `Step Custom Properties: ...`.
- A step that calls another test case becomes `Call test case '<name>' (TC<id>)`, with its parameters on a line `With parameters: ...`.

HTML formatting is removed, and line breaks stay. The description of the Spira test case becomes the description row at the top of the sheet. Each `${name}` placeholder in the steps becomes a variable of type `string` with the value `TBD`. Set the real values before you run the test.

For example, the Spira step

| Description | Expected Result | Sample Data |
| ----------- | --------------- | ----------- |
| Log in as `${username}` | The dashboard is shown | Password: `${password}` |

becomes this AI step, and the variables `username` and `password` are added above the steps:

```
Log in as ${username}
Sample Data: Password: ${password}
Expected Result: The dashboard is shown
```

The manual steps are also saved to `ManualSteps.rmt` in the test case folder.

## Importing from Spira with the MCP Agent

You need:

- A Spira connection in Rapise (**Settings > SpiraTest**).
- The Rapise MCP server switched on. See [Enabling the Server](rapise_mcp.md#enabling-the-server).
- An AI provider in the [AI Dashboard settings](ai_dashboard.md#settings).

Open the MCP Agent chat (on the [Start Page](../Guide/start_page.md#chatting-with-the-ai-agent), or as a new chat in the [AI Dashboard](ai_dashboard.md)) and ask for the import, for example:

```
Import TC:20001 from Spira project 12 into a new test case "Login"
```

```
Import all test cases of Spira folder 450 into the group "Imported/Checkout"
```

```
Import TC:20001 as manual steps
```

The agent creates a Rapise test case and calls `import_from_spira`, which downloads the steps from Spira and writes them. For a folder, the agent creates one Rapise test case for each Spira test case and imports them one at a time.

- An AI scenario is the default. Ask for manual steps to keep a manual test.
- The import does not overwrite an AI scenario that already has steps. Import into a new test case instead.
- The test case gets the tag `airecorder` (AI scenario) or `draft` (manual steps).

### Link to the Spira Test Case

If the framework is synchronized with Spira and the Spira test case is in the same Spira project, the import also links the Rapise test case to the Spira test case in `Lib\LibFramework\Spira.json`. After **Sync with Spira** in the [Spira Dashboard](../Guide/spira_dashboard_2.md#framework-view-rapise-80), the Rapise test case is the automation of the existing Spira test case, and Rapise does not create a new one.

The agent tells you when it could not register the link:

- The framework is not synchronized with Spira yet, or it is synchronized with another Spira project. **Sync with Spira** then creates a new Spira test case.
- The Rapise test case is already linked to another Spira test case, or the Spira test case is already linked to another Rapise test case. The existing link stays.

It also warns you when the Spira test case is already automated by another framework or script. **Sync with Spira** replaces that automation with this framework.

The same rules apply in external AI clients, because they use the same tool.

## Importing from Spira in Bulk with RapiseUtils

The RapiseUtils public module imports a whole Spira folder with its subfolders. The `DoImportManualAI` action needs Rapise 9.1 or later.

The framework must be synchronized with Spira first. Click **Sync with Spira** in the Spira Dashboard if you have not done it yet.

### Installing RapiseUtils

In the Object Tree, right-click **Modules / Pages** and choose **Import Public Module > RapiseUtils**.

### Running the Import

1. Expand the **RapiseUtils** module in the Object Tree.
2. Right-click **DoImportManualAI** and choose **Invoke Action**.
3. In the **Select Test Case Folder** dialog, choose the Spira project and the test case folder, and click **Load Folder**.

You can also call the action with parameters, for example from a test case:

```javascript
RapiseUtils.DoImportManualAI(12, 450, true);
```

| Parameter | Description |
| --------- | ----------- |
| `projectId` | Spira project id. |
| `testCaseFolderId` | Spira test case folder id. Without it, the **Select Test Case Folder** dialog asks for the project and the folder. |
| `convertChanged` | `true` (default) converts the test cases that changed in Spira to AI scenarios again. `false` converts only new test cases and updates only the manual steps of the changed ones. |

`DoImportManual` (without `AI`) takes the same project and folder and imports manual steps only.

### What the Import Does

- It creates one Rapise test case for each Spira test case, in groups that follow the Spira folders. When you import the test case folder of the framework itself, its name is not added as a group.
- Characters that are not allowed in file names (`\ / : * ? " < > |`) become `_`. A test case without a name is imported as `TC<id>`.
- It links each Rapise test case to its Spira test case in `Spira.json`.
- It tags the test case `airecorder` when the AI scenario was created, otherwise `draft`.
- It writes the loaded folder tree to `ManualExport.json` in the framework folder, and the number of imported, created and converted test cases to the report.

### Importing Again

Run the action again after the test cases change in Spira. The import compares the last update date of each Spira test case with `ManualSteps.rmt`:

- Unchanged test cases are kept as they are.
- Changed test cases get their manual steps again. With `convertChanged` set to `true`, their AI scenario is created again too.
- New Spira test cases are added.

!!! warning
    When a changed test case is converted again, its AI scenario is replaced, and the edits you made to its steps in Rapise are lost. Pass `false` as `convertChanged` to keep the scenarios of test cases you have already worked on.

The import skips a Spira test case that is already automated but not found in the framework. In a Git framework it imports the test case anyway and assumes that its automation is in the same repository.

### After the Import

- **Git framework:** add the new files to Git, commit and push. Then click **Sync with Spira**, and commit and push again.
- **Framework stored in Spira:** click **Sync with Spira** once.

## Converting a Single Manual Test

To convert a manual test that is already in the framework, open its manual steps in the [Manual Test Editor](../Guide/manual_test_editor.md) and click **Convert to AI steps**. Rapise opens the RVL sheet with the AI steps.

## Importing from Other Sources

The Rapise MCP server does not read Jira, Azure DevOps or files on its own. An AI agent reads the source and writes the steps into Rapise with `create_test_case` and `update_test_case_scenario`. This works best in an external AI client such as Kiro, VS Code with GitHub Copilot, Claude Code or OpenAI Codex, which can also connect to an MCP server of your tracker or read files of your workspace. See [Connecting AI Clients](rapise_mcp.md#connecting-ai-clients).

Example requests:

```
Read the test cases in docs/checkout-tests.xlsx and create a Rapise test case for each row
in the group "Checkout". Put the test data into sample data and the check into expected result.
```

```
Take the steps of Jira issue SHOP-123 and write them as the AI scenario of the Rapise test case "Refund".
```

The agent writes each step with three parts, as the Spira import does: what to do, the sample data and the expected result. Rapise adds the `Sample Data:` and `Expected Result:` lines and a variable for each `${name}` placeholder. The agent can store the id of the source item, for example the Azure DevOps work item, as the external id of a step.

To create AI steps from a short description in the AI Dashboard, you can also use the [Test Scenario from Text](ai_dashboard.md#test-scenario-from-text) chat.

## Next Steps

- Translate the AI steps with [AiTranslator](aitranslator.md) and review the result.
- Set the values of the variables that the import created.
- Run the test and fix the steps that fail.

## See Also

- [Rapise MCP Server](rapise_mcp.md)
- [Agentic Chat with MCP](agentic_mcp.md)
- [AiTranslator](aitranslator.md)
- [Manual Test Editor](../Guide/manual_test_editor.md)
- [SpiraTest Integration](../Guide/spiratest_integration.md)
