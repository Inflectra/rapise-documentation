# AiReviewer

!!! note "Added in Rapise 9.2"

AiReviewer makes the AI steps of an RVL sheet easier to automate before you run them. It reviews the steps, suggests fixes for the ones that translate poorly, and applies the fixes you accept to the sheet in one click. Your checks are never weakened.

## Why Review AI Steps

When a test runs, [AiTranslator](aitranslator.md) turns each AI step into automation code. It translates one step at a time, sees only the application as it is at that moment, and works best when a step is one action or one check. Steps that are clear to a person can still translate poorly:

- **Compound steps.** `Create a book with the Name "Complete Test Book", the Author "Charles Dickens" and the Genre "Fiction"` hides several actions: open the book form, fill in each field, select the values from the dropdowns and save.
- **Vague checks.** `Verify the book still appears` or `Verify the total is correct` does not say where to look or which value to expect. A test with such checks can pass without proving anything.
- **Values that are never verified.** `Note the order number` neither checks the value nor keeps it for a later step.

Such steps lead to failed translations and to tests that pass but do not verify what they should. AiReviewer finds them and proposes a rewrite for each one. You get fewer failed translations and fewer tests that pass without proving anything.

## What AiReviewer Changes

AiReviewer only suggests. Nothing in the sheet changes until you accept a suggestion and apply it.

- It edits only the AI steps. The other rows (actions, variables, loops and so on) are context that it reads but never changes.
- It keeps what the test verifies. It does not drop or weaken a check, and it keeps parameters as `{placeholders}`.
- It bases its suggestions on the steps and on the [AUT.md](#autmd) file of the framework, which describes the application under test. When a suggestion relies on a fact that `AUT.md` does not state, the suggestion lists it as an assumption.

## How to Review a Sheet

1. Open the RVL sheet that you want to review.
2. Start AiReviewer in one of these ways:

    - In the [AI Panel](ai_dashboard.md#ai-panel), click <span class="nocolor">:heroicons-outline-arrow-uturn-up:</span> to open the Workflow selection page, then click **RVL AiReviewer**.

        ![RVL AiReviewer in the AI Panel](./img/ai_reviewer_panel_workflows.png){width="600px"}

    - In the [AI Dashboard](ai_dashboard.md#chats), create a new chat and select **RVL AiReviewer**. The New Sessions dialog lists it with the other assistants.

        ![RVL AiReviewer in the New Sessions dialog](./img/ai_reviewer_new_session.png){width="480px"}

3. Type a request and send it. `Review the scenario` reviews the whole sheet. You can also ask for a specific edit, for example `Make the checks after saving more specific`, or ask a question about the steps.

    ![Enter a request in the AI Panel](./img/ai_reviewer_enter_prompt.png){width="1123px"}

4. Read the answer. It explains what the reviewer found and shows one card for each suggestion. In this example, the reviewer finds the scenario well written and suggests one change. The step `Click "Show" action link for "Complete Test Book"` has to find the new book in a table that may be long or hold copies from earlier runs. The suggestion filters the table by the book name first and then clicks **Show** in the first row. It lists two assumptions: that the Book Manager page has a filter for the table, and that filtering leaves the book in the first row.

    ![Suggestions](./img/ai_reviewer_suggestions.png){width="600px"}

5. Click **Accept** or **Reject** on each card, or use **Accept all** or **Reject all**. An accepted card gets a green border, and the apply button shows how many suggestions you accepted. If an assumption on an accepted card is true, for example the Book Manager page does have a filter, tick **Add to AUT.md** next to it. Rapise then adds the fact to [AUT.md](#autmd), so later reviews know it.

    ![Accepted suggestion](./img/ai_reviewer_suggestion_accepted.png){width="600px"}

6. Click **Apply N accepted**. Rapise writes the accepted suggestions to the sheet and shows how many AI steps will be translated again. In the example, row 15 now filters the table, and the new row 16 clicks **Show**. The changed rows are marked with a pencil, and the panel shows **Applied.** The sheet is not saved until you save it.

    ![Applied suggestion](./img/ai_reviewer_suggestion_applied.png){width="1123px"}

To change the suggestions before you apply them, continue the chat, for example `Keep the original step and insert the filter step before it`. The reviewer returns the revised set of suggestions.

## AUT.md

`AUT.md` is a Markdown file with facts about the application under test (AUT). AiReviewer reads it to know the pages and controls of the application, how they behave and which workflows are standard. The more `AUT.md` states, the fewer assumptions the suggestions need.

**Location.** Rapise reads `Shared/AUT.md` in the framework folder, or `AI/AUT.md` when `Shared` has no such file. The file is optional. Without it, AiReviewer works from the steps alone and lists more assumptions.

**Content.** Write short bullets, one section per page or area of the application. AiReviewer looks for two sections by name:

- `## Standard workflows`: workflows that may stay one step, such as logging in. AiReviewer does not suggest splitting a workflow that is listed here. A compound step that is not listed may get an `atomic-step` suggestion. In the example above, the reviewer kept `Log in as librarian/librarian` and noted that adding it to this section would confirm it.
- `## Learned`: facts that you confirmed in a review. When you tick **Add to AUT.md** next to an assumption and apply the suggestion, Rapise adds the assumption to this section as a bullet. It creates the section, and `Shared/AUT.md` itself, when they do not exist yet. A fact that is already in the file is not added again.

An example for the Library Information System (illustrative):

```markdown
# Library Information System

## Login page
- The login form has the fields Username and Password and the Log In button.

## Books
- The Book Manager page lists the books in a table with the columns Name, Author and Genre.
- The "Create New Book" link opens the book form. "Save Book" returns to the Book Manager page.
- Each row of the book table has the action links Show, Edit and Delete.

## Standard workflows
- Log in as <user>/<password>: enter the user name and the password, then click Log In.

## Learned
- The Book Manager page has a search or filter field for the book table
- Filtering by name leaves the matching book in the first row
```

From time to time, move the bullets of `## Learned` into the sections they belong to.

**Size limit.** Rapise sends `AUT.md` to the AI whole and never cuts it. A file larger than 40 KB stops the review with the message `AUT.md is too large`. Shorten the file, for example by merging duplicate facts. To change the limit, set the `aiReviewerAutMaxKb` option (in KB) in the AI [options.json](ai_dashboard.md#framework-folders) file, or set the environment variable `RAPISE_AI_AI_REVIEWER_AUT_MAX_KB`.

**Source control.** Commit `AUT.md` with the framework, like `AIPrompt.txt`.

## Reference

### Suggestion Cards

Each card has:

- One or more rule tags (see [Rules](#rules)).
- The edits as a table of rows: a reworded step (the new text above the old text, which is struck through), an inserted step (`+`), or a deleted step (`✕`).
- The reason for the suggestion.
- Assumptions about the application under test, if any.
- The suggestions it depends on, shown as `needs S1`. Accepting a suggestion also accepts the suggestions it needs. Rejecting a suggestion also rejects the suggestions that need it.

Under the cards, the panel shows how many reworded steps already have a cached translation. These steps are translated again the next time the sheet runs.

### Rules

| Rule | What the suggestion does |
| ---- | ------------------------ |
| `atomic-step` | Splits a step that has several actions or checks. A standard workflow, such as logging in, can stay one step when `AUT.md` lists it under "Standard workflows" or it is a page object action. |
| `use-aut-affordance` | Uses a filter, search or sort of the application instead of scanning a list or table. |
| `make-observable` | Turns "note", "remember" or "observe" into a verification or a captured value. |
| `restore-state` | Sets the filter, selection or tab again after navigation, when the next check depends on it. |
| `make-specific` | Makes a verification name a location or a value instead of "still appears" or "is correct". |
| `positive-absence` | Rewrites "does not appear" as an observable state, for example filter by the value and verify that the table is empty. |
| `clarify` | Resolves an ambiguous reference to a button, row or page. |
| `fix-typo` | Fixes a spelling or grammar error that could mislead the translator. |
| `user-request` | An edit that you asked for and that fits no other rule. |

### Edit Types

- **Reword** changes the text of a step.
- **Insert** adds a step before or after another step.
- **Delete** removes a step.
- **Capture** stores a value in a variable. The reworded or inserted step returns a value, and the variable name is shown as `→ variable name` next to it. Rapise adds the Variable row. A variable created this way is not a parameter, so later steps cannot use it as a `{placeholder}`.

### What the Review Reads

- The AI steps of the active sheet, which it may edit, and the other rows as read-only context.
- The parameters of the sheet. A suggestion keeps every placeholder such as `{username}`, does not add new ones and does not write parameter values into the text.
- The [AUT.md](#autmd) file of the framework. If it is larger than the [size limit](#autmd), the review stops and asks you to shorten it.
- The [AIPrompt.txt](ai_command.md#shared-instructions) file of the framework (`Shared/AIPrompt.txt`, or `AI/AIPrompt.txt` when `Shared` has none), with the instructions for your project.
- A session that you open from an AI step, for example one whose translation failed, reviews that step first.

### Checks Before Applying

- A suggestion that is not valid is not shown, and neither are the suggestions that depend on it. The card list ends with the line `Not shown (invalid)` and the reasons.
- Rapise applies the accepted suggestions together or not at all.
- If the sheet changed after the review, Rapise does not apply the suggestions and asks you to review again. The same happens when another sheet is active.
