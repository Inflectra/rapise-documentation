# AI in Rapise

## Overview

AI capabilities have been integrated directly into Rapise, allowing users to harness the power of AI without needing to switch between applications. Everything can be managed within Rapise itself. Additionally, the AI in Rapise is well-versed in Rapise's Global Object API, the currently open testing framework, its modules, and object repositories. This knowledge enables the generation of precise, specialized responses. In its initial release, Rapise's AI features include RVL and JavaScript code generation, along with data generation capabilities. Rapise 8.2 supported OpenAI and Azure OpenAI models; later versions added [Amazon Bedrock](#amazon-bedrock) (8.3), [Google](#google) (8.4) and [Inflectra.ai](#inflectraai) (8.6). Multimodal models that accept image input are supported. The AI workflow in Rapise also supports incremental improvements in code generation quality by allowing users to save positive and negative examples for use in subsequent prompts.

A key feature of Rapise 8.2 is the [AI Command](ai_command.md), which translates human-readable test step descriptions into executable code using AI. Once code is generated for an AI Command, it can be executed independently of AI. If the AI Command text is modified, the code is regenerated accordingly. When generating code for an AI Command, Rapise considers available Global Objects, as well as Modules/Page Objects and objects from the Object Repository associated with the test case containing the AI Command (including objects linked with the [Repository command](../RVL/Repository.md)).

When using [AI Commands](ai_command.md), the recommended workflow for test creation is as follows: First, define Page Objects with high-level actions (e.g., Login, Logout, OpenModule, AddRecord, UpdateRecord, DeleteRecord). Then, learn and add test case-specific objects to the Object Repository; finally, write your test case using AI Commands. The AI will translate these commands into executable JavaScript, which you can then review and edit. Once all commands are translated into code, the test case is ready for execution.

Rapise provides two primary interfaces for interacting with AI:

- The **[AI Dashboard](#ai-dashboard)** allows you to configure AI options, chat with the AI, and view your chat history.

- The **[AI Panel](#ai-panel)** is linked to the active RVL document and is used to translate [AI Commands](ai_command.md) into executable JavaScript code.

## AI Dashboard

### How to Open

To open the AI Dashboard, go to the main menu and select `View > AI Dashboard`.

The dashboard comprises three pages:

=== "Screenshot"
    ![Dashboard Tabs](./img/ai_dashboard_tabs.png){width="436px"}
=== "Transcript"
    AI Dashboard tabs: Settings, Chats, Snapshots.

- **Settings**: Configure your AI API key, select the default model, and set framework-specific options here.
- **Chats**: This page displays the history of AI chats. You can open any chat and continue interacting with the AI.
- **Snapshots**: Starred chats will appear on this page.

### Settings

Choose the AI provider: [Inflectra.ai](#inflectraai), [Amazon Bedrock](#amazon-bedrock), [Azure](#azure), [OpenAI](#openai) or [Google](#google). The fields each provider needs are described below. For example, to use OpenAI models, you only need an [OpenAI API Key](https://help.openai.com/en/articles/4936850-where-do-i-find-my-openai-api-key). For [Azure OpenAI](https://learn.microsoft.com/en-us/azure/api-management/api-management-authenticate-authorize-azure-openai#authenticate-with-api-key), you also need to specify the endpoint URL.

=== "Screenshot"
    ![Dashboard Settings](./img/ai_dashboard_settings.png){width="900px"}
=== "Transcript"
    **Options Tab**

    - *Scope*: `global` | `local` (Selected: **local**)

    **Default Model**

    - *Provider*: `Inflectra.ai` | `Amazon Bedrock` | `Azure` | `OpenAI` | Google (Selected: **Inflectra.ai**)
    - *Label*: The Embedded Generative AI Engine for Scalable, Secure Software Delivery
    - *Proxy*: `http://localhost:8000`

    **Test Model**: [Button]

You can create options that are local to the current testing framework. Simply click the `local[create]` button. If local options exist, Rapise will prioritize them over global ones. To delete local options, click `... > Delete Local`.

!!! note
    You can press ++shift+ctrl+q++ in the AI Dashboard to reveal additional and experimental settings.

#### Inflectra.ai

Rapise 8.6 introduces support for [Inflectra.ai](https://inflectra.ai). This integration enables users with an active Spira and Inflectra.ai account to generate [data, test scenarios](#chats), and [code](ai_command.md) directly within Rapise. It simplifies the workflow by eliminating the need for separate accounts with external AI providers.

Configuration is seamless. If [Inflectra.ai is enabled](https://spiradoc.inflectra.com/Spira-User-Manual/Inflectra-Ai-In-Spira/) in [your connected Spira instance](../Guide/spiratest_integration.md#connecting-to-spiratest), it automatically becomes available in Rapise — no additional setup is required.

<img src="/Guide/img/inflectra_ai.png" width="200"/>

##### Rapise 9.1 Enhancements

Rapise 9.1 expands Inflectra.ai support to include:

- **[AiTranslator](aitranslator.md)**: Translate natural language test descriptions into executable SmartActions using Inflectra.ai as your AI provider
- **[AiRobot](airobot.md)**: Run AI-powered exploratory testing through Inflectra.ai

This means you can leverage all of Rapise's advanced AI testing features without configuring separate AI provider accounts—just connect to your Spira instance with Inflectra.ai enabled.

#### Amazon Bedrock

Rapise 8.3 adds support for [Amazon Bedrock](https://aws.amazon.com/bedrock). To configure an Amazon Bedrock connection, specify the AWS Region, AWS Access Key, and AWS Secret Access Key.

You will also need to provide a `Model ID`. Here are a few examples:

##### Anthropic

```
arn:aws:bedrock:us-east-1:ACCOUNT_ID:inference-profile/us.anthropic.claude-3-5-sonnet-20241022-v2:0
```

Rapise 9.2 adds support for Claude Sonnet 5.5. For example, use the global inference profile:

```
global.anthropic.claude-sonnet-5-5
```

##### OpenAI GPT-6

Rapise 9.2 adds support for the OpenAI GPT-6 models (Luna, Terra and Sol) on Amazon Bedrock. For example:

```
global.openai.gpt-6-luna
global.openai.gpt-6.1-terra
```

You can set the reasoning effort of a model by adding `?effort=` and a level to the Model ID, for example `global.openai.gpt-6-luna?effort=high`.

##### Nova

```
amazon.nova-pro-v1:0
```

See also [Supported foundation models in Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/models-supported.html).

#### Azure

If you have an Azure deployment with OpenAI models, we've got you covered. Just specify the deployment URL, model name, and the API key. The deployment URL looks like

```
https://your-deployment-name.openai.azure.com/
```

#### OpenAI

Dealing directly with OpenAI models is easy. You do not need to provide any URLs; just specify an API key and a model name.

Rapise 9.2 supports the GPT-6 models: `gpt-6-luna`, `gpt-6.1-terra` and `gpt-6.2-sol`. As with Amazon Bedrock, you can add `?effort=` and a level to the model name to set the reasoning effort, for example `gpt-6-luna?effort=high`.

#### Google

Rapise 8.4 adds support for Gemini models. You can find available model IDs at [https://aistudio.google.com](https://aistudio.google.com). We've achieved good results with `gemini-2.0-flash` and `gemini-2.0-pro-exp-02-05`.

#### Model ID Dropdown

!!! note "Added in Rapise 9.1"

The Model ID field is now a dropdown that makes it easier to switch between models. The dropdown offers:

- **Previously used models**: Models you have successfully tested are remembered and appear in the dropdown for quick selection
- **Configured models**: Models set up in the AI Dashboard settings are also included

This eliminates the need to remember and type long model identifiers (like `us.anthropic.claude-sonnet-4-5-20250929-v1:0`) when switching between models. Simply click the Model ID field and select from the list of available options.

#### Models Included with Rapise

!!! note "Updated in Rapise 9.2"

The Model ID dropdown offers the following models out of the box:

| Provider | Models |
| -------- | ------ |
| Amazon Bedrock | Claude Haiku 5.5, Claude Sonnet 5.5, Claude Opus 5.5, Qwen3-VL-235B |
| OpenAI | GPT-6 Luna, GPT-6.1 Terra, GPT-6.2 Sol, GPT-6.2 Astra |
| Google | Gemini 3.5 Flash-Lite, Gemini 3.8 Flash, Gemini 4 Hydrogen |

The models in the GPT-6 family differ in cost and capability: Luna is the cheapest and fastest, Terra is a fast mid tier, and Sol balances intelligence and cost for everyday work. Astra is the flagship model for complex reasoning.

Models that were retired by their vendors are no longer in the list: `gpt-4o`, `gpt-4o-mini`, `gpt-5.4`, `gpt-5.4-mini`, `gpt-5.5`, `claude-sonnet-4-5`, `amazon-nova-pro`, `gemini-2.5-pro`, `gemini-3.1-pro` and `gemini-3.5-flash`. If your options use one of them, select a model from the new list.

[AiTranslator](aitranslator.md) and [AiRobot](airobot.md) work with the GPT-6 models and with Claude Sonnet 5.5.

#### Proxy

If you are behind a proxy, specify its URL in the `Proxy` field. The proxy is used for:

- All AI provider connections (OpenAI, Azure, Amazon Bedrock, Inflectra.ai, Google)
- Spira connections from AI Dashboard (added in Rapise 9.1)

### Chats

On the Chats page, you can select a previous chat and continue interacting with the AI. You can also start a new chat. When creating a new chat, you’ll be prompted to select a workflow. Supported workflows include:

#### AI Chat

This is a general-purpose chat with an AI model. You can ask questions and receive answers. You can also enhance prompts by adding screenshots and files.

=== "Screenshot"
    ![AI Chat](./img/ai_workflow_ai_chat.png){width="1123px"}
=== "Transcript"
    **USER**: What are main features of a good UI testing framework?

    **AI**: A good UI testing framework should have several key features to ensure it is effective, efficient, and user-friendly. Here are the main features to consider:

    1. **Cross-Browser Compatibility**: The framework should support testing across multiple browsers (e.g., Chrome, Firefox, Safari, Edge) to ensure consistent behavior of the application.

    2. **Cross-Platform Support**: It should be able to test applications on various platforms (e.g., web, mobile, desktop) to accommodate different user environments.

    3. **Ease of Use**: The framework should have a user-friendly interface and clear documentation, making it easy for testers and developers to write and maintain tests.

**Stopping a Request**

While the AI is working on a reply, the **Send** button in the AI Chat and [MCP Agent](#mcp-agent) chats turns into a **Stop** button. Click it to cancel the request. The chat then shows the message *Cancelled by user*, and you can send a new message.

**Applying Code from a Reply**

When a reply contains code blocks, each block has its own **Apply** button next to the **Copy** button. If a reply has several blocks, you can apply them one by one.

#### AI Command

This chat type is typically generated by Rapise when processing an [AI Command](ai_command.md). The result of prompt processing is JavaScript code. In this chat, you can edit the generated code, copy it to a JavaScript file, or convert it to RVL and apply it to the active RVL sheet.

=== "Screenshot"
    ![AI Command](./img/ai_workflow_ai_command.png){width="1123px"}
=== "Transcript"
    **USER**: Open browser at https://libraryinformationsystem.org

    **AI**: 

    ```javascript
    Navigator.Open("https://libraryinformationsystem.org")
    ```

#### Generate Data List

Generates a list of data values that can be directly inserted into an RVL sheet from the chat.

1. Prompt the AI to generate a list of values. For example: `Generate 10 fake company names`.

    === "Screenshot"
        ![Generate List](./img/ai_workflow_generate_list.png){width="1123px"}
    === "Transcript"
        **USER**: Generate 10 fake company names

        **AI**: 
        ```
        Companies
        InnovaTech  
        EcoSphere  
        NexGen Solutions  
        Quantum Dynamics  
        AeroFusion  
        CrestWave  
        PixelForge  
        VitaNova  
        Stratosphere Innovations  
        BluePeak Industries  
        ```

2. Open the RVL file and sheet where you want to insert the result.
3. Return to the AI Dashboard and click Apply <span class="nocolor">:heroicons-outline-arrow-up-on-square:</span>. You can also edit <span class="nocolor">:heroicons-outline-pencil-square:</span> values before inserting them into the RVL.

    ![Apply List](./img/ai_workflow_generate_list_apply.png){width="689px"}

4. The list will be inserted into the RVL.

    === "Screenshot"
        ![List Result](./img/ai_workflow_generate_list_result.png){width="431px"}
    === "Transcribe"
        | Flow | Type                     | Object    | Action | ParamName | ParamType | ParamValue |
        | ---- | ------------------------ | --------- | ------ | --------- | --------- | ---------- |
        | Map  | Rows                     | Companies |        |           |           |            |
        |      | Companies                |           |        |           |           |            |
        |      | Innovatech               |           |        |           |           |            |
        |      | EcoSphere                |           |        |           |           |            |
        |      | NexGen Solutions         |           |        |           |           |            |
        |      | Quantum Dynamics         |           |        |           |           |            |
        |      | AeroFusion               |           |        |           |           |            |
        |      | CrestWave                |           |        |           |           |            |
        |      | PixelForge               |           |        |           |           |            |
        |      | VitaNova                 |           |        |           |           |            |
        |      | Stratosphere Innovations |           |        |           |           |            |
        |      | BluePeak Industries      |           |        |           |           |            |
        | End  |                          |           |        |           |           |            |

#### Generate Data Table

Generates a table with columns and rows. The result can be directly inserted into an RVL sheet as a Map. The workflow is similar to generating a Data List.

1. Prompt the AI to generate a table of values. For example: `Generate a table with 10 records and columns: Zip, City, Street Address`.

    === "Screenshot"
        ![Generate Table](./img/ai_workflow_generate_table.png){width="1102px"}
    === "Transcribe"
        **USER**: Generate a table with 10 records and columns: Zip, City, Street Address

        **AI**: 
        ```json
        {  
        "data": [  
            {  
            "Zip": "10001",  
            "City": "New York",  
            "Street Address": "123 Main St"  
            },  
            {  
            "Zip": "20001",  
            "City": "Washington",  
            "Street Address": "456 Elm St"  
            },  
            {  
            "Zip": "30301",  
            "City": "Atlanta",  
            "Street Address": "789 Pine St"  
            },  
            {  
            "Zip": "60601",  
            "City": "Chicago",  
            "Street Address": "101 Maple St"  
            },  
            {  
            "Zip": "70112",  
            "City": "New Orleans",  
            "Street Address": "202 Oak St"  
            },  
            {  
            "Zip": "94105",  
            "City": "San Francisco",  
            "Street Address": "303 Cedar St"  
            },  
            {  
            "Zip": "33101",  
            "City": "Miami",  
            "Street Address": "404 Birch St"  
            },  
            {  
            "Zip": "80202",  
            "City": "Denver",  
            "Street Address": "505 Walnut St"  
            },  
            {  
            "Zip": "98101",  
            "City": "Seattle",  
            "Street Address": "606 Spruce St"  
            },  
            {  
            "Zip": "85001",  
            "City": "Phoenix",  
            "Street Address": "707 Palm St"  
            }  
        ]  
        }  
        ```

2. Apply the AI response to get the result.

    === "Screenshot"
        ![Table Result](./img/ai_workflow_generate_table_result.png){width="546px"}
    === "Transcribe"
        | Flow | Type    | Object        | Action             | ParamName | ParamType | ParamValue |
        | ---- | ------- | ------------- | ------------------ | --------- | --------- | ---------- |
        | Map  | Rows    | TBD           |                    |           |           |            |
        |      | **Zip** | **City**      | **Street Address** |           |           |            |
        |      | 10001   | New York      | 123 Main St        |           |           |            |
        |      | 20001   | Washington    | 456 Elm St         |           |           |            |
        |      | 30301   | Atlanta       | 789 Pine St        |           |           |            |
        |      | 60601   | Chicago       | 101 Maple St       |           |           |            |
        |      | 70112   | New Orleans   | 202 Oak St         |           |           |            |
        |      | 94105   | San Francisco | 303 Cedar St       |           |           |            |
        |      | 33101   | Miami         | 404 Birch St       |           |           |            |
        |      | 80202   | Denver        | 505 Walnut St      |           |           |            |
        |      | 98101   | Seattle       | 606 Spruce St      |           |           |            |
        |      | 85001   | Phoenix       | 707 Palm St        |           |           |            |
        | End  |         |               |                    |           |           |            |

#### Generate More Rows

Use this to generate additional data for an existing table.

1. Select a row in the current RVL table.

    === "Screenshot"
        ![Select Row](./img/ai_workflow_generate_more_select.png){width="564px"}
    === "Transcribe"
        | Flow | Type    | Object        | Action             | ParamName | ParamType | ParamValue |
        | ---- | ------- | ------------- | ------------------ | --------- | --------- | ---------- |
        | Map  | Rows    | TBD           |                    |           |           |            |
        |      | **Zip** | **City**      | **Street Address** |           |           |            |
        |      | 10001   | New York      | 123 Main St        |           |           |            |
        |      | 20001   | Washington    | 456 Elm St         |           |           |            |
        |      | 30301   | Atlanta       | 789 Pine St        |           |           |            |
        |      | 60601   | Chicago       | 101 Maple St       |           |           |            |
        |      | 70112   | New Orleans   | 202 Oak St         |           |           |            |
        |      | 94105   | San Francisco | 303 Cedar St       |           |           |            |
        |      | 33101   | Miami         | 404 Birch St       |           |           |            |
        |      | 80202   | Denver        | 505 Walnut St      |           |           |            |
        |      | 98101   | Seattle       | 606 Spruce St      |           |           |            |
        |      | 85001   | Phoenix       | 707 Palm St        |           |           |            |
        | End  |         |               |                    |           |           |            |

2. In the AI Dashboard, create a "Generate More Rows" chat and send a prompt to the AI. For example: `Generate 10 more records with cities from countries other than USA`.

    === "Screenshot"
        ![Generate Rows](./img/ai_workflow_generate_more_prompt.png){width="1101px"}
    === "Transcribe"
        **USER**: Generate 10 more records with cities from countries other than USA

        **AI**: 
        ```json
        {  
        "data": [  
            {  
            "Zip": "10115",  
            "City": "Berlin",  
            "Street Address": "Friedrichstraße 123"  
            },  
            {  
            "Zip": "M5A 1A1",  
            "City": "Toronto",  
            "Street Address": "Queen St E 456"  
            },  
            {  
            "Zip": "SW1A 1AA",  
            "City": "London",  
            "Street Address": "Buckingham Palace Road 1"  
            },  
            {  
            "Zip": "1000",  
            "City": "Brussels",  
            "Street Address": "Rue de la Loi 10"  
            },  
            {  
            "Zip": "1010",  
            "City": "Vienna",  
            "Street Address": "Karntnerring 5"  
            },  
            {  
            "Zip": "1100",  
            "City": "Athens",  
            "Street Address": "Syntagma Square 2"  
            },  
            {  
            "Zip": "75001",  
            "City": "Paris",  
            "Street Address": "Rue de Rivoli 20"  
            },  
            {  
            "Zip": "2000",  
            "City": "Copenhagen",  
            "Street Address": "Købmagergade 30"  
            },  
            {  
            "Zip": "1010",  
            "City": "Amsterdam",  
            "Street Address": "Damstraat 1"  
            },  
            {  
            "Zip": "1010",  
            "City": "Madrid",  
            "Street Address": "Gran Vía 45"  
            }  
        ]  
        }  
        ```    

3. Apply the generated values to see the result.

    === "Screenshot"
        ![Rows Result](./img/ai_workflow_generate_more_result.png){width="565px"}
    === "Transcribe"
        | Flow | Type     | Object        | Action              | ParamName | ParamType | ParamValue |
        | ---- | -------- | ------------- | ------------------- | --------- | --------- | ---------- |
        | Map  | Rows     | TBD           |                     |           |           |            |
        |      | **Zip**  | **City**      | **Street Address**  |           |           |            |
        |      | 10001    | New York      | 123 Main St         |           |           |            |
        |      | 20001    | Washington    | 456 Elm St          |           |           |            |
        |      | 30301    | Atlanta       | 789 Pine St         |           |           |            |
        |      | 60601    | Chicago       | 101 Maple St        |           |           |            |
        |      | 70112    | New Orleans   | 202 Oak St          |           |           |            |
        |      | 94105    | San Francisco | 303 Cedar St        |           |           |            |
        |      | 33101    | Miami         | 404 Birch St        |           |           |            |
        |      | 80202    | Denver        | 505 Walnut St       |           |           |            |
        |      | 98101    | Seattle       | 606 Spruce St       |           |           |            |
        |      | 85001    | Phoenix       | 707 Palm St         |           |           |            |
        |      | 10115    | Berlin        | Friedrichstraße 123 |           |           |            |
        |      | M5A 1A1  | Toronto       | Queen St E 456      |           |           |            |
        |      | SW1A 1AA | London        | Buckingham Palace R |           |           |            |
        |      | 1000     | Brussels      | Rue de la Loi 10    |           |           |            |
        |      | 1010     | Vienna        | Karntnerring 5      |           |           |            |
        |      | 1100     | Athens        | Syntagma Square 2   |           |           |            |
        |      | 75001    | Paris         | Rue de Rivoli 20    |           |           |            |
        |      | 2000     | Copenhagen    | Købmagergade 30     |           |           |            |
        |      | 1010     | Amsterdam     | Damstraat 1         |           |           |            |
        |      | 1010     | Madrid        | Gran Vía 45         |           |           |            |
        | End  |          |               |                     |           |           |            |

#### Test Scenario from Text

Generates a sequence of AI Commands based on a text prompt.

1. Provide a high-level description of the scenario you want to implement. For example: `Generate an end-to-end scenario to create and delete a book in a web-based Library Information System`. A step-by-step scenario will be generated.

    === "Screenshot"
        ![Scenario from Text](./img/ai_workflow_ai_scenario_from_text.png){width="1102px"}
    === "Transcribe"
        **USER**: Generate an end-to-end scenario to create and delete a book in a web based Library Information System  

        **AI**:
        ```markdown
        1. Open the web browser and navigate to the Library Information System URL {library_url}.  
        2. Click on the "Login" button.  
        3. Enter the username {username} in the username field.  
        4. Enter the password {password} in the password field.  
        5. Click on the "Submit" button to log in.  
        6. Once logged in, navigate to the "Books" section of the system.  
        7. Click on the "Add New Book" button.  
        8. Fill in the book title {book_title} in the title field.  
        9. Fill in the author name {author_name} in the author field.  
        10. Fill in the ISBN number {isbn_number} in the ISBN field.  
        11. Select the genre {genre} from the dropdown menu.  
        12. Click on the "Save" button to create the book entry.  
        13. Verify that the book {book_title} appears in the list of books.  
        14. Locate the newly created book {book_title} in the list.  
        15. Click on the "Delete" button next to the book {book_title}.  
        16. Confirm the deletion in the pop-up dialog.  
        17. Verify that the book {book_title} no longer appears in the list of books.  
        18. Log out of the Library Information System.
        ```                   

2. Select an RVL sheet for insertion, then return to the AI Dashboard and click the Apply icon. A sequence of AI commands will be inserted into the RVL sheet.

    === "Screenshot"
        ![Scenario from Text Result](./img/ai_workflow_ai_scenario_from_text_result.png){width="970px"}
    === "Transcribe"
        <table>
          <thead>
            <tr>
              <th style="min-width: 0 !important">Flow</th>
              <th>Type</th>
              <th>Object</th>
              <th>Action</th>
              <th>ParamName</th>
              <th>ParamType</th>
              <th>ParamValue</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Open the web browser and navigate to the Library Information System URL</td>
              <td></td>
            </tr>
            <tr>
              <td></td>
              <td>Param</td>
              <td></td>
              <td></td>
              <td>library_url</td>
              <td>string</td>
              <td>library_url</td>
            </tr>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Click on the "Login" button.</td>
              <td></td>
            </tr>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Enter the username {username} in the username field.</td>
              <td></td>
            </tr>
            <tr>
              <td></td>
              <td>Param</td>
              <td></td>
              <td></td>
              <td>username</td>
              <td>string</td>
              <td>username</td>
            </tr>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Enter the password {password} in the password field.</td>
              <td></td>
            </tr>
            <tr>
              <td></td>
              <td>Param</td>
              <td></td>
              <td></td>
              <td>password</td>
              <td>string</td>
              <td>password</td>
            </tr>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Click on the "Submit" button to log in.</td>
              <td></td>
            </tr>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Once logged in, navigate to the "Books" section of the system.</td>
              <td></td>
            </tr>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Click on the "Add New Book" button.</td>
              <td></td>
            </tr>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Fill in the book title {book_title} in the title field.</td>
              <td></td>
            </tr>
            <tr>
              <td></td>
              <td>Param</td>
              <td></td>
              <td></td>
              <td>book_title</td>
              <td>string</td>
              <td>book_title</td>
            </tr>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Fill in the author name {author_name} in the author field.</td>
              <td></td>
            </tr>
            <tr>
              <td></td>
              <td>Param</td>
              <td></td>
              <td></td>
              <td>author_name</td>
              <td>string</td>
              <td>author_name</td>
            </tr>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Fill in the ISBN number {isbn_number} in the ISBN field.</td>
              <td></td>
            </tr>
            <tr>
              <td></td>
              <td>Param</td>
              <td></td>
              <td></td>
              <td>isbn_number</td>
              <td>string</td>
              <td>isbn_number</td>
            </tr>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Select the genre {genre} from the dropdown menu.</td>
              <td></td>
            </tr>
            <tr>
              <td></td>
              <td>Param</td>
              <td></td>
              <td></td>
              <td>genre</td>
              <td>string</td>
              <td>genre</td>
            </tr>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Click on the "Save" button to create the book entry.</td>
              <td></td>
            </tr>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Verify that the book {book_title} appears in the list of books.</td>
              <td></td>
            </tr>
            <tr>
              <td></td>
              <td>Param</td>
              <td></td>
              <td></td>
              <td>book_title</td>
              <td>string</td>
              <td>book_title</td>
            </tr>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Locate the newly created book {book_title} in the list.</td>
              <td></td>
            </tr>
            <tr>
              <td></td>
              <td>Param</td>
              <td></td>
              <td></td>
              <td>book_title</td>
              <td>string</td>
              <td>book_title</td>
            </tr>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Click on the "Delete" button next to the book {book_title}.</td>
              <td></td>
            </tr>
            <tr>
              <td></td>
              <td>Param</td>
              <td></td>
              <td></td>
              <td>book_title</td>
              <td>string</td>
              <td>book_title</td>
            </tr>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Confirm the deletion in the pop-up dialog.</td>
              <td></td>
            </tr>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Verify that the book {book_title} no longer appears in the list of books.</td>
              <td></td>
            </tr>
            <tr>
              <td></td>
              <td>Param</td>
              <td></td>
              <td></td>
              <td>book_title</td>
              <td>string</td>
              <td>book_title</td>
            </tr>
            <tr>
              <td></td>
              <td>AI</td>
              <td colspan="4">Log out of the Library Information System.</td>
              <td></td>
            </tr>
          </tbody>
        </table>

#### Test Scenario from Image

Generates a sequence of AI Commands from an image and a text prompt.

1. In the AUT, navigate to the screen or page you want to use.

    === "Screenshot"
        ![Scenario from Image - AUT](./img/ai_workflow_ai_scenario_from_image_form.png){width="600px"}
    === "Transcribe"
        **Library Information System**  
        Logged in as Librarian, **Logout**

        ---

        **Create New Book**

        **Name**  
        _Enter book name_ (text input)

        **Author**  
        _A.A. Milne_ (dropdown selection)

        **Genre**  
        _Adventure_ (dropdown selection)

        **Out of Print**  
        [ ] (checkbox)

        _10/07/2020_ (date picker)

        [Save Book] (button)
  

2. In the AI Dashboard, create a "Test Scenario from Image" chat and provide the image along with a text prompt. For example: `Fill the form`.

    === "Screenshot"
        ![Scenario from Image - Prompt](./img/ai_workflow_ai_scenario_from_image_prompt.png){width="1242px"}
    === "Transcribe"
        **USER**: Fill the form (screenshot of the form is attached)

        **AI**:
        ```markdown  
        1. Enter {book_name} in the "Name" field.  
        2. Select {author_name} from the "Author" dropdown.  
        3. Select {genre} from the "Genre" dropdown.  
        4. Check the "Out of Print" checkbox if {out_of_print} is true.  
        5. Enter {date} in the date field.  
        6. Click the "Save Book" button. 
        ``` 

3. Select an RVL sheet for insertion, then return to the AI Dashboard and click the Apply icon. A sequence of AI commands will be inserted into the RVL sheet.

    === "Screenshot"
        ![Scenario from Image - Result](./img/ai_workflow_ai_scenario_from_image_result.png){width="986px"}
    === "Transcribe"
        <table>
          <tr>
            <th style="min-width: 0 !important">Flow</th>
            <th>Type</th>
            <th>Object</th>
            <th>Action</th>
            <th>ParamName</th>
            <th>ParamType</th>
            <th>ParamValue</th>
          </tr>
          <tr>
            <td></td>
            <td>AI</td>
            <td colspan="4">Enter {book_name} in the "Name" field.</td>
            <td></td>
          </tr>
          <tr>
            <td></td>
            <td>Param</td>
            <td></td>
            <td></td>
            <td>book_name</td>
            <td>string</td>
            <td>book_name</td>
          </tr>
          <tr>
            <td></td>
            <td>AI</td>
            <td colspan="4">Select {author_name} from the "Author" dropdown.</td>
            <td></td>
          </tr>
          <tr>
            <td></td>
            <td>Param</td>
            <td></td>
            <td></td>
            <td>author_name</td>
            <td>string</td>
            <td>author_name</td>
          </tr>
          <tr>
            <td></td>
            <td>AI</td>
            <td colspan="4">Select {genre} from the "Genre" dropdown.</td>
            <td></td>
          </tr>
          <tr>
            <td></td>
            <td>Param</td>
            <td></td>
            <td></td>
            <td>genre</td>
            <td>string</td>
            <td>genre</td>
          </tr>
          <tr>
            <td></td>
            <td>AI</td>
            <td colspan="4">Check the "Out of Print" checkbox if {out_of_print} is true.</td>
            <td></td>
          </tr>
          <tr>
            <td></td>
            <td>Param</td>
            <td></td>
            <td></td>
            <td>out_of_print</td>
            <td>string</td>
            <td>out_of_print</td>
          </tr>
          <tr>
            <td></td>
            <td>AI</td>
            <td colspan="4">Enter {date} in the date field.</td>
            <td></td>
          </tr>
          <tr>
            <td></td>
            <td>Param</td>
            <td></td>
            <td></td>
            <td>date</td>
            <td>string</td>
            <td>date</td>
          </tr>
          <tr>
            <td></td>
            <td>AI</td>
            <td colspan="4">Click the "Save Book" button.</td>
            <td></td>
          </tr>
        </table>

#### AI Code Assistant

With Rapise 8.6 and later, you can generate JavaScript code using AI while editing `.js` files. This chat type differs from the AI Command chat, which is designed to translate manual test steps into executable code. The `AI Code Assistant` is targeted toward test developers who need to implement functions in their framework — for example, creating actions for a JavaScript-based module.

**How to Open**

- Open the `.js` file you want to edit.
- Click the **AI** icon on the main toolbar to open the **AI Panel**. You may dock it to the right for convenience.
  
    ![AI Toolbar Button](./img/ai_panel_toolbar_button.png){width=480}

- The **AI Panel** will automatically start the `AI Code Assistant` chat.

![AI Code Assistant Chat, Empty](./img/ai_code_assistant_open_chat.png)

Alternatively, if the AI Panel is already open, select `AI Code Assistant` from the list of available chat types.

![AI Panel Workflows](./img/ai_panel_workflows.png){width="400px"}

**How to Use**

In the chat panel, write a prompt describing the function or code you want to generate. The assistant automatically includes the content and current cursor position of the active `.js` file in its context. You can also reference other files in your framework by using the `@<file name>` syntax in your prompt.

![Include File](./img/ai_code_assistant_include_file.png){width="500px"}

Once the code is generated, click the **Apply** button to insert it into your active `.js` file.

**Example**

Suppose we need to add an action to an `AppHelper` module that clicks a button based on its displayed text.

- Open the `AppHelper.js` file.
- Start the `AI Code Assistant` chat.
- Write the following prompt:


```
Generate an action that given a button name will click it.
```

The AI will generate a function similar to this:

```javascript
/**  
 * Clicks a button by its name.  
 * @param {String} buttonName The name of the button to click.  
 */  
function AppHelper_ClickButtonByName(/**string*/buttonName) {  
    // Find the button element using its name  
    const buttonElement = Navigator.SeSFind(`//button[text()='${buttonName}']`);  
  
    // Check if the button element was found  
    if (buttonElement) {  
        // Click the button  
        buttonElement.DoClick();  
    } else {  
        // Log an error if the button was not found  
        Tester.Message(`Button with name "${buttonName}" not found.`);  
    }  
}  
```

Click the `Apply` button to insert the generated function into the `AppHelper.js` file.

![AI Code Assistant, Code Generated](./img/ai_code_assistant_generated_code.png)

The code will be inserted into the `AppHelper.js` file at the cursor's position. The final result will look like this:

![AI Code Assistant, Code Inserted](./img/ai_code_assistant_code_inserted.png)

##### Tips for Refining Code

- **Edit before applying:** You can edit the generated code directly in the AI Panel before inserting it into your file.

    ![Edit Code](./img/ai_code_assistant_edit_code.png){width="400px"}

- **Iterate with prompts:** If the first result isn't perfect, continue the chat with follow-up prompts to refine the code.
- **Use selected code as context:** Select code in the editor before writing a prompt. This allows you to ask the AI to perform actions on a specific block of code, such as `Refactor the selected code` or `Add comments to this function`.

#### AiReviewer

Rapise 9.2 and later. Makes the AI steps of an RVL sheet easier to automate before you run them. The **RVL AiReviewer** workflow suggests fixes for steps that translate poorly, such as compound steps and vague checks, and applies the fixes you accept to the sheet. See [AiReviewer](ai_reviewer.md).

#### MCP Agent

Rapise 9.1 and later. An AI agent that works by calling the tools of MCP servers: the Rapise MCP server (test cases, test runs, object repositories, Page Objects) and the Spira MCP server (test cases, test sets, requirements, releases, test runs). It shows its plan before it calls tools that need approval. See [Agentic Chat with MCP](agentic_mcp.md).

#### Rapise Help

Rapise 9.2 and later. A chat that answers questions about Rapise from the Rapise documentation. It searches and reads the documentation with the tools of the Rapise MCP server and links to the pages it used. You can also open it with **Ask AI** on the [Start Page](../Guide/start_page.md#ask-ai). See [Rapise Help Chat](agentic_mcp.md#rapise-help-chat).

### Deleting Chats

Hover over the top-right corner of a chat in the Chats list to reveal the `...` icon. The menu contains:

- **Delete**: deletes this chat.
- **Delete this and older**: deletes this chat and all chats older than it. Rapise asks you to confirm and shows how many chats will be deleted. This cannot be undone.

### Snapshots

On this page, you can find starred chats. To add a chat to Snapshots, locate it in history and hover your mouse pointer over its top-right corner to reveal the `...` icon:

![Session Menu](./img/ai_dashboard_session_menu.png){width="249px"}

Click the icon to expand the pop-up menu and select `Snapshot`.

![Make Snapshot](./img/ai_dashboard_session_make_snapshot.png){width="246px"}

If you no longer need a chat on the Snapshots page, you can remove it.

![Delete Snapshot](./img/ai_dashboard_snapshots.png){width="386px"}

## AI Panel

The AI panel is used to work with [AI Commands](ai_command.md). 

### How to Open

To open the panel, double-click the line number of an AI Command or click the `Show AI Panel` button that appears when you hover your mouse over the corresponding cell.

![AI Panel](./img/ai_panel_open.png){width="1133px"}

It's also possible to work with multiple AI Commands simultaneously. Simply select a range of commands and click `Show AI Panel`.

![AI Panel Multiple Commands](./img/ai_panel_multiple_commands.png){width="1135px"}

There is also a toolbar button that shows all AI Commands on the active RVL sheet.

![AI Panel Show All Commands](./img/ai_panel_open_from_toolbar.png){width="530px"}

### RVL AI Assistant

!!! note "Added in Rapise 9.1"

The RVL AI Assistant allows you to modify RVL sheets using natural language prompts. Instead of manually editing rows, you can describe the changes you want, and the AI generates an RVL patch that you can review and apply.

**How to access:**

Click the sparkles icon (:material-creation-outline:) next to the test case title in the AI Panel header. This opens the RVL AI Assistant chat interface.

**How to use:**

1. Open the AI Panel for your RVL sheet
2. Click the sparkles icon next to the test case name to open the RVL AI Assistant
3. Type a prompt describing the modification you want to make (e.g., "Parameterize entering username and password")
4. Submit the prompt—the AI analyzes the current RVL content and generates a patch
5. Review the proposed changes displayed as a table showing affected rows and their modifications
6. Optionally edit the patch before applying
7. Click **Apply** to update the RVL sheet with the changes

**Example prompts:**

- "Parameterize entering username and password"
- "Add a verification step after login"
- "Convert hardcoded values to variables"

**Features:**

- The assistant shows a visual diff of proposed changes with row numbers and modification indicators
- You can continue the conversation to refine the patch
- Prompt history (last 10) is available for quick reuse
- Token usage is displayed for monitoring AI consumption
- The patch can be edited before applying to make manual adjustments

The RVL AI Assistant is particularly useful for refactoring existing test cases, adding parameterization, or making structural changes that would otherwise require editing multiple rows manually.

### Command Menu

You can perform various actions with each command.

![Command Menu](./img/ai_panel_command_menu.png){width="179px"}

- :fontawesome-inflectra-generate: - generate or regenerate code for the command.
- :material-creation-outline: - edit the generated code using AI (added in Rapise 9.1). See [In-Place AI Editing](#in-place-ai-editing) below.
- <span class="nocolor">:heroicons-outline-play:</span> - run the code for this command.
- <span class="nocolor">:heroicons-outline-document-duplicate:</span> - copy the command ID to the clipboard.
- <span class="nocolor">:heroicons-outline-chat-bubble-left-right:</span> - open the corresponding chat session in the AI Dashboard.
- <span class="nocolor">:heroicons-outline-hand-thumb-up:</span> - like the result of code generation. This will be used as a [positive example](ai_command.md#tuning-with-positive-and-negative-examples) in subsequent AI Command prompts.
- <span class="nocolor">:heroicons-outline-hand-thumb-down:</span> - dislike the result of code generation. This will be used as a [negative example](ai_command.md#tuning-with-positive-and-negative-examples) in subsequent AI Command prompts.

### In-Place AI Editing

!!! note "Added in Rapise 9.1"

You can refine generated code directly in the AI Panel without opening a separate chat. Each command displays a sparkles icon (:material-creation-outline:) that enables in-place editing with AI assistance.

**How to use:**

1. Click the sparkles icon (:material-creation-outline:) next to any command with generated code
2. An input field appears below the command where you can type your modification request
3. Enter instructions describing how to change the code (e.g., "Use object ID: Login_Username" or "Add error handling")
4. Press Enter or click the play button to submit
5. The AI regenerates the code based on your instructions
6. A confirmation message appears when the code is updated

**Example use cases:**

- Specify which object from the repository to use: `Use object ID: Login_Username`
- Change the action type: `Use DoSetText instead of DoClick`
- Add additional steps: `Also verify the field is visible before clicking`
- Fix issues with generated code: `The element name should be Submit_Button`

This feature streamlines the iterative refinement process—you can quickly adjust generated code without leaving the AI Panel or starting a new chat session.

### Object Navigation

!!! note "Added in Rapise 9.1"

When SmartAction commands reference objects from your repository, the AI Panel displays the object IDs at the bottom of each command. You can click on an object ID to navigate directly to that object in the Object Tree, making it easy to inspect or modify the object's properties and locators.

### Panel Menu

The panel also includes a top-level menu.

![Top Level Menu](./img/ai_panel_menu.png){width="58px"}
![More Menu Items](./img/ai_panel_menu_more_items.png){width="128px"}

- :fontawesome-inflectra-generateall: - generate or regenerate code for all the commands opened in the AI Panel.
- <span class="nocolor">:heroicons-outline-forward:</span> - run all the commands opened in the AI Panel sequentially.
- <span class="nocolor">:heroicons-outline-window:</span> - undock the panel.
- <span class="nocolor">:heroicons-outline-arrow-right:</span> - dock the panel to the right.
- <span class="nocolor">:heroicons-outline-arrow-down:</span> - dock the panel to the bottom.
- <span class="nocolor">:heroicons-outline-eye-slash:</span> - hide the panel.
- <span class="nocolor">:heroicons-outline-arrow-uturn-up:</span> - open the Workflow selection page.

The Workflow selection page shows a tile with a short description for each workflow. In the **New Sessions** dialog of the AI Dashboard, the workflows are in groups. **Assistants** contains AI Code Assistant, RVL AI Assistant and [RVL AiReviewer](ai_reviewer.md). **Data & Scenario Generation** contains the data and test scenario workflows. Rapise 9.2 and later.

## Framework Folders

When you work with AI in Rapise, it creates a set of folders in the root framework directory.

- Root Framework Folder
    - **AI** - root folder for AI-related files.
        - **commands** - cache for AI Commands, containing generated JavaScript code. Used by Rapise 8.2. **[Deprecated]** since 8.3, which keeps the code in `ai.commands.json` files instead. Rapise still loads code from this folder, so keep it if the framework has tests created with Rapise 8.2.
        - **messages** - archive of AI chat messages.
        - **sessions** - high-level information about AI chat sessions (name, ID, timestamp).
        - **options.json** - local [options](#settings) that override the global ones stored in `C:\ProgramData\Inflectra\Rapise\AI\options.json`. 
        - **screenshot.base64** - last screenshot taken in [Chats](#chats).
        - **AIExamples.txt** - the list of liked/disliked [examples](ai_command.md#tuning-with-positive-and-negative-examples) of generated code.
        - **AIPrompt.txt** - [text to add to each AI prompt](ai_command.md#shared-instructions) for AI Command processing.
        - **AUT.md** - facts about the application under test for [AiReviewer](ai_reviewer.md#autmd) (Rapise 9.2 and later). Rapise reads `Shared/AUT.md` first, then `AI/AUT.md`.
        - **ai.commands.json** - Since Rapise 8.3 command cache is split per Test Case/Page Object folders. For each RVL file that contains AI commands, an `ai.commands.json` is created in the same folder as the RVL file.

### Source Control

When you put a framework under source control, it is important to add:

  - `options.json`
  - `AIExamples.txt`
  - `AIPrompt.txt`
  - `AUT.md`
  - `commands` folder with all the files in it. **[Deprecated]**
  - `ai.commands.json` files  

The following folders are optional (this is just an archive of AI chats):

  - `messages`
  - `sessions`
  

### Rapise 8.3 AI Command Cache Changes

If you have AI tests created with Rapise 8.2, all code generated for AI commands will still be successfully loaded from the `AI\commands` folder. If you regenerate code for a command or generate code for a new command, it will be placed into the corresponding `ai.commands.json` file located in the same folder as the RVL file.