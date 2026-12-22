# AiTranslator

## Overview

AiTranslator is the semantic bridge between natural language and the Rapise automation framework. It transforms your plain-English test descriptions into executable sequences of SmartActions—intelligent, self-healing automation steps that adapt when your application changes.

Write tests the way you think about them:

```
"Navigate to the Library Information System"
"Login as borrower/borrower"  
"Search for 'War and Peace'"
"Verify the book appears in the results"
```

AiTranslator understands your intent and generates the automation code to make it happen.

## Key Features

- **Natural Language Input**: Describe test steps in plain English
- **SmartAction Output**: Generates self-healing automation that adapts to UI changes
- **Multi-Step Context**: Maintains context across test steps for coherent test execution
- **Module Awareness**: Leverages your Page Objects and Modules for accurate code generation
- **Object Repository Integration**: Uses learned objects from your repository
- **AI-Powered Locator Generation**: Improve XPath locators using AI analysis
- **[Variables](#variables)**: Store values read from the application and use them in later steps
- **[Optional Steps](#optional-steps)**: Perform an action only if its target is present
- **[Browser Tabs](#browser-tabs)**: Follow tabs that the application opens and closes
- **[Library Global Objects](#page-objects-and-library-global-objects)**: Use helpers such as `Sfdc`, `EBS` and `DomOAF`, which are provided by libraries

## Supported AI Providers

AiTranslator works with:

- **[Inflectra.ai](ai_dashboard.md#inflectraai)** - Recommended for seamless integration
- **Amazon Bedrock** - Anthropic Claude (including Sonnet 5.5), OpenAI GPT-6 (Luna, Terra, Sol), Qwen models
- **OpenAI** - All current OpenAI models, including GPT-6 (Luna, Terra, Sol)

## Automatic Invocation

!!! info "No Manual Setup Required"
    Rapise uses AiTranslator automatically. When you run an AI RVL statement in a test case tagged with `airecorder`, AiTranslator is invoked behind the scenes to translate your natural language steps into executable SmartActions.

Simply create a test with the `airecorder` tag and write your test steps in natural language using RVL AI statements. Rapise handles the rest:

1. Rapise detects the AI statement in your RVL
2. AiTranslator is invoked automatically with the appropriate context
3. Your natural language is translated into SmartActions
4. SmartActions execute with built-in self-healing

You don't need to call `AiTranslator.DoTestStep()` directly unless you're building advanced custom workflows.

## Variables

An AI step can save a value it reads from the application into a named variable. Later steps can use that value as a `{reference}`.

1. Declare the variable in the RVL sheet, as described in [RVL Variables](../RVL/Variables.md).
2. Tell AiTranslator in the step text to store the value in the variable.
3. Mention the variable in curly braces in later steps.

| Flow | Type | Object | Action | ParamName | ParamType | ParamValue |
| ---- | ---- | ------ | ------ | --------- | --------- | ---------- |
|      | Variable |    |        | `invoiceId` |         |            |
|      | AI   |        |        | Read the invoice number from the page header and store it in invoiceId | | |
|      | AI   |        |        | Search for invoice {invoiceId} | | |

The value is read the first time the step is translated. When the test runs from the cache, the step reads the value again, so the variable holds the current value rather than the one from the first run.

!!! note
    A variable that is an input parameter of the test cannot be used to store a value. Declare a separate variable.

## Optional Steps

Some actions are only needed when something is present, for example deleting a record that may be left over from a previous run. Write such a step as a condition on the presence of the target:

```
If a row with exactly that Name exists, click Delete
```

If the row is found, AiTranslator clicks **Delete**. If it is not found, the step is skipped and counted as passed. The check is made every time the test runs, not only during translation.

An optional step supports one interaction with one target. Conditions on values or status, or "else" branches, should be written with RVL [conditions](../RVL/Conditions.md) or a Page Object action.

## Verifying Values

AiTranslator chooses the verification from the wording of the step:

| Step wording | Verification |
| ------------ | ------------ |
| The title **is** `Dashboard` | `VerifyEquals`: the whole value of the element must equal the expected value. |
| The message **contains** `saved` | `VerifyContains`: the expected text must be a part of the value. |

Both comparisons ignore letter case. `VerifyEquals` also ignores leading, trailing and repeated spaces. See [SmartAction verification actions](../Guide/web_smart_action.md#supported-actions).

## Browser Tabs

When a step opens a new browser tab, AiTranslator switches to it and carries on from there. When the active tab is closed, it returns to the previous tab. The generated test records this as a `Navigator.DoSelectTab` call, so the test case follows the same tabs when it runs from the cache. AiRobot follows tabs in the same way.

Only one new tab per step is supported. If a step opens several tabs at once, or closes the last tab, the step fails.

## Page Objects and Library Global Objects

AiTranslator uses the Page Objects of your framework. It also uses the global objects that loaded libraries provide, for example `Sfdc` from the [DomSalesforce](../Libraries/ses_lib_salesforce.md) library, and `EBS` from the [DomOAF](../Libraries/ses_lib_domoaf.md) library. If a Page Object and a library global object have the same name, the Page Object is used.

## Library Instructions

A library can contain a file named `AiPrompt.txt` next to its main file. When the library is loaded, AiTranslator adds the text of this file to the instructions it sends to the AI. Use it to explain the specifics of a platform: how to log in, how to navigate, which actions to prefer. Libraries that provide it include [DomOAF](../Libraries/ses_lib_domoaf.md).

If you create your own [custom library](../Guide/tutorial_custom_library.md), put an `AiPrompt.txt` file in the library folder. Instructions for your whole project belong in `Shared\AIPrompt.txt`, see [Shared Instructions](ai_command.md#shared-instructions).
## How It Works

1. **You provide** natural language test steps in RVL
2. **AiTranslator analyzes** your framework's Page Objects, Modules, and Object Repository
3. **AI generates** SmartAction code that maps to your application
4. **SmartActions execute** with built-in self-healing capabilities

## AiTranslator vs Other AI Features

| Feature | Purpose | Token Usage | Best For |
|---------|---------|-------------|----------|
| **AiTranslator** | Convert natural language to SmartActions | During execution | Writing new tests in natural language |
| **[AI Command](ai_command.md)** | Convert test steps to JavaScript (one-time) | Generation only | Codifying manual test steps |
| **[AiRobot](airobot.md)** | Visual computer use automation | Continuous | Exploratory testing |
| **[AiTester](aitester.md)** | AI queries during execution | Per query | Assertions, data generation |

## Integration with SmartActions

AiTranslator generates [SmartActions](../Guide/web_smart_action.md)—test steps that combine object descriptions with action intent. SmartActions are:

- **Self-Healing**: Automatically find elements even when locators break
- **Readable**: Express intent in human-understandable terms
- **Maintainable**: Update descriptions instead of brittle locators

!!! tip "Applying Generated Objects"
    When AiTranslator generates SmartActions, it also creates the underlying objects needed for automation. These proposed objects are saved to a `.jspatch` file, and when new objects are generated, Rapise automatically opens the file in the JSON Patch Editor for review. See [Applying Patches with the JSON Patch Editor](../Guide/web_smart_action.md#applying-patches-with-the-json-patch-editor) to learn how to apply these additions to your object repository.

## Best Practices

1. **Write Clear Steps**: Be specific about what you want to happen
2. **Use Your Modules**: Reference Page Objects and Modules in your framework
3. **Provide Context**: Include relevant variables and data in the translator context
4. **Review Generated Code**: Verify the generated SmartActions match your intent
5. **Iterate**: Refine your natural language if the first result isn't perfect

## Token Usage

AiTranslator tracks token usage for monitoring and optimization:

- Statistics are saved to `AI/translator_stat.json`
- Review prompt history and token counts
- Optimize prompts to reduce token consumption

## API Reference

For the complete API reference including `DoConfigure`, `DoTestStep`, `DoLint`, `DoConfigureControlTypes`, and `DoObjectLocator`, see [AiTranslator API](../Libraries/AiTranslator.md).

## See Also

- [SmartActions](../Guide/web_smart_action.md)
- [Self-Healing](../Guide/web_self_healing.md)
- [AI Dashboard](ai_dashboard.md)
- [AI Command](ai_command.md)
- [AiTester](aitester.md)
- [AiRobot](airobot.md)
