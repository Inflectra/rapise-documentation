# Development Roadmap

!!! info "About"
    This roadmap outlines the functionality planned for future releases of Rapise. We are responsive to feedback, so the contents of each release are subject to change.

    Releases will also include low-level enhancements and bug fixes. We do not provide a public list of open bugs or enhancement requests at this time.
    
    If you have any feedback or suggestions regarding this roadmap, please email us at support@inflectra.com.


## Delivered in 2026

### [Version 9.0](9_0.md) (March 2026)

- AI-based self-healing for Web tests
- Inflectra.ai enabled during test case playback
- Upgrade to Node.js 22, Selenium 4.40 and Appium 8.0.1

### [Version 9.1](9_1.md) (September 2026)

- AiTranslator: translates manual test steps written in natural language into automated SmartActions
- AiTranslator and AiRobot available through Inflectra.ai
- Agentic chat with Rapise and Spira MCP servers
- In-place editing of AI commands and the RVL AI Assistant
- Test > Modernize command to run self-healing for all objects
- Installation over an existing version without uninstalling

### [Version 9.2](9_2.md) (December 2026)

- Oracle E-Business Suite: testing of Oracle Forms and OAF pages with the new EBS global object and DomOAF library
- AiTranslator: named variables, optional steps, step review and use of page objects and library global objects
- Rapise Help chat in the AI Dashboard and on the Start Page
- Rapise MCP server: creating and editing Page Objects, documentation search, and importing Spira test cases as AI scenarios or manual steps
- Spira MCP server ported to Node.js and included in the installer
- Spira integration switched from SOAP to the Spira REST API. The Spira Dashboard was upgraded and shows Test Set, Test Case and Test Run details.
- RVL Editor: popup cell editor, multi-line values, password masking and renaming objects in the cell
- Clean Up dialog to prune old reports and temporary files
- Embedded browser (CEF) upgraded to version 154, 64-bit Node.js

## 2027

We will continue our AI research and enhance Rapise with more AI-based features. These features will help in areas such as manual-to-automated test case conversion, augmented recording, and framework management.

We will also continue to work on deep integration between Rapise, Spira, and Git. The focus is on simplifying the process of building test frameworks and executing tests. As usual, we will keep our support for selected CRM/ERP systems up-to-date: the Microsoft Dynamics family of products, Salesforce, Oracle, and SAP.

## Backlog

### Smart Features (AI-based)

#### Enhance AiRobot

Use AiRobot to perform complex UI interactions when traditional automation is too complex or not possible.

#### AI-based Test Case Generation 

Generate test cases for a framework from requirements, a description of the application under test (AUT), and screenshots.

#### Smart Libraries

Generate a custom library for a specific UI control with AI, including recording support, documentation, and tests.

#### Context Management in AI Chats

Keep long agentic chats within budget by summarizing history and trimming large tool outputs, so they use fewer tokens.

### Object Repository Management

- **Remove unused objects**: An option to remove objects that are not used explicitly in RVL or JavaScript modules.

### Run Tests on Linux/macOS

- **Node.js-based mobile execution**: Run mobile tests on non-Windows hosts.

### UX Enhancements

- **Recorder Dialog 2.0**: Ability to fine-tune captured steps during recording.
- **Custom Start Page**: Allows a test framework or test to have a custom start page that can interact with the test (e.g., rebuild the test structure, display a graph, modify the test) and show application-specific information about the test.
- **Mobile**: Mirror the device screen during recording/playback.

### Integrations

- **Jenkins plugin**: A plugin to simplify running Rapise tests from Jenkins.
- **AI coding agents integration**: Run tests, read reports, and edit Page Objects from VS Code and other AI coding agents through the Rapise MCP server.
- **Azure Test Plans integration**: Linking to a test case in an Azure Test Plan.

### Features

- **FileCompare**: Adds a FileCompare UI to assist with adding file checkpoints during recording, updating checkpoints, and analyzing differences after execution for files (TXT, PDF, DOC, JSON, CSV) and text fields of runtime objects (e.g., Window text, Object Value).

### Technologies

- **Flutter on Mobile** framework support.
