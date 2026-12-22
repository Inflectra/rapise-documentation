# Test Files View

![Overview](./img/test_files_dialog_overview.png)

## Purpose

The **Test Files** dialog allows you to navigate and manage the test hierarchy, including the following:

*   Main JavaScript script files (`*.js`)
*   RVL Files (`*.rvl.xlsx`)
*   Report files (`*.trp`)
*   Images captured during execution using [Checkpoints](checkpoints.md)
*   REST web services (`*.rest`)
*   SOAP web services (`*.soap`)
*   Analog recording files (`*.arf`)
*   Excel spreadsheets (`*.xls` and `*.xlsx`)
*   Applications to launch (`*.exe` or `*.bat`)
*   Other data files (`*.txt`)

## How to Open

Navigate to `View > Show > Test Files`.

## Root Node

Framework root (for [framework](./Frameworks/frameworks.md) mode) or test root (for single test mode).

### Show Files and Folders

The root node features a special button that facilitates adding files from disk:

![Show Files Button](./img/test_files_dialog_show_files.png)

See [Adding Files from Test Folder](#adding-files-from-test-folder).

### Root Context Menu

![Root Menu](./img/test_files_dialog_context_root.png)

*   **Reload**: Refreshes objects and test cases.
*   ... Same as the context menu for [Folder Node](#folder-context-menu)
*   **Clean Up...**: Opens the [Clean Up](#clean-up) dialog to delete reports, logs and other temporary files.
*   **Rebuild Framework Metadata...**: Forces the regeneration of metadata for the entire framework.

## Filtering

The Test Files view has a built-in quick filter.

-   *Filter* - A quick filter to narrow down the files displayed in the Test Files view. Updates the tree while you type. You may use wildcards: `*.js` shows all `.js` files, `Common*` finds `Common.js` and `Common.rvl.xlsx`, and `*omm*` finds all entries that contain `omm`. To cancel filtering, remove everything from the input box or click the `X` (Clear filter) button.

## Folder Node

Shows the contents of a [Folder or Filter Group](#folders-and-filter-groups).

### Folder Context Menu

Right-click on a folder to see:

![Folder Menu](img/test_files_dialog_context_folder.png)

*   **Reload**: Refreshes group contents. Use for [filter groups](#folders-and-filter-groups) ('IsFilterGroup' is set to 'True' in group properties), e.g., for the Report group.
*   **Add File(s)**: Adds an existing file to the test.
*   **Create**
    *   **Text File**: Creates a `.txt` file and adds it to the test.
    *   **JavaScript File**: Creates a `.js` file and adds it to the test.
    *   **JSON File**: Creates a `.json` file and adds it to the test.
    *   **Spreadsheet**: Creates a new `.xlsx` or `.xls` file and adds it to the test.
    *   **File**: Asks for a name and extension, then creates an empty file.
    *   **WebAppProfile.json**: Adds a new `WebAppProfile.json` to this test project.
    *   **User Lib**: Creates a shared user library for this test and sub-tests.
*   **New Group**: Creates a logical grouping of files in the test. This does **not** add a folder to the file system.
*   **New Folder**: Creates a real folder in the test. This adds a folder to the file system.
*   **New Sub-Test**: Launches the Create Sub-Test dialog.
*   **Add All Files**: In [Show Files and Folders](#show-files-and-folders) mode, you may add all external files at once using this menu item.
*   **Remove from Test**: Removes the selected grouping from the test. This does **not** delete its included files from your hard disk.
*   **Remove All from Disk**: Removes all files within the selected grouping from your hard disk.
*   **Clean Up...**: Opens the [Clean Up](#clean-up) dialog (Rapise 9.2 and later).

## Clean Up

!!! note "Added in Rapise 9.2"

Test runs leave files behind: reports, logs, player scripts and so on. They take up disk space. The **Clean Up** dialog finds such files in the test folder and lets you delete the ones you do not need.

To open it, right-click the root node or a folder node in the Test Files view and select **Clean Up...**.

The dialog lists the files by category. Each category shows the number of files and their total size:

| Category | Files |
| -------- | ----- |
| Reports folders | Everything in the `Reports` folders |
| Other reports | `*.trp` files outside the `Reports` folders |
| Log files | `*.log` |
| Intermediate Files | Player files (`Play.cmd`, `Record.cmd`), SmartAction files (`actions.json`, `smartaction.json`), SmartAction patch files (`*.jspatch`), TAP files (`*.tap`) and local user settings (`*.sstest.user`) |
| Others not included into the test | Other files in the test folder that are not added to the test |

Select the files to delete with the check boxes. **Select All** and **Select None** work on the files that are currently shown. The status line shows the number and the total size of the selected files.

*   **Filter**: Type a wildcard (for example `*.trp;*/Reports/*`) or, if you select **Regex**, a regular expression, to show only the matching files. The pattern is matched against the path relative to the test folder. Separate several wildcards with `;`. The filter is applied after 4 characters.
*   **Grouping**: Right-click a category to show its files as they are on disk, grouped by extension, or grouped by name and extension.
*   **Delete**: Rapise asks you to confirm and then permanently deletes the selected files. This cannot be undone. Folders that become empty are removed. The test folder itself is never removed.

Files that Rapise needs, such as `.sstest` and `.metadata` files and the object repository files, are not listed.

## File Node

Shows all files actually added to the test or framework.

### Context Menu (File)

Right-click on a file to see:

![File Menu](./img/test_files_dialog_context_file.png)

*   **Open**: Opens the file in Rapise.
*   **Open as Spreadsheet**: Opens this file using the built-in [Spreadsheet editor](./spreadsheet_editor.md). Can be used to open `.rvl.xlsx` in the spreadsheet editor if, for example, you need to add columns.
*   **Open as Text**: Opens this file using the built-in [Text Editor](source_editor.md). Can be used to open `.csv` in the source editor if, for example, you need to add columns.
*   **Open Externally**: Opens the file using the associated program. For example, if Notepad is registered in Windows to open TXT files, a TXT file will be opened by Notepad.
*   **Reveal in Explorer**: Opens Windows File Explorer and displays this file within it.
*   **Remove from Test**: Removes the file from your test. This does **not** delete the file from your hard disk.
*   **Remove from Disk**: Removes the file from your test and hard disk.
*   **Create Data Object**: Only available for `.xls` and `.xlsx` files. Creates a Spreadsheet Data Object in the object tree.

## RVL Sheet

An `rvl.xlsx` file node automatically expands to show available sheets and their contents.

### Context Menu for RVL Sheet

![RVL Sheet Menu](./img/test_files_dialog_context_rvl_sheet.png)

*   **Play this Sheet**: Executes the given RVL sheet.

## Sub-Test Node

Sub-test nodes represent various types of sub-tests such as Test Cases, Page Objects, and other supplementary sub-tests.

### Context Menu for Sub-Test

Right-click on a sub-test to see:

![Sub-Test Menu](./img/test_files_dialog_context_subtest.png)

See [menu item descriptions](tests_and_sub_tests.md#sub-test-context-menu)

## Folders and Filter Groups

A **Group** is a virtual folder that may or may not have a physical representation on disk. **Filter groups** retrieve their contents from disk based on a specified path and wildcard. A **RealFolder** is an actual folder that has the same name as the group and whose path matches the group's **FilterPath**.

### Folder Properties

You can configure a filter group or real folder by editing the group properties:

![Folder Properties](./img/test_files_dialog_folder_properties.png)

*   **FilterPath**: The root path used to locate files based on the wildcard (only valid if **IsFilterGroup** is `True` or if it is a **RealFolder**).
*   **FilterWildcard**: The wildcard filter used to match files (only valid if **IsFilterGroup** is `True`).
*   **IsFilterGroup**: Set to `True` if the directory should display a list of files that match the **FilterWildcard** within the **FilterPath**, or if it is a **RealFolder**.
*   **Name**: The name of the group/folder.
*   **RealFolder**: Represents a physical folder that actually exists on the disk.

## Clean Up

Reports, logs and other generated files accumulate over time. They take disk space and slow down Rapise. Use the **Clean Up** dialog to find and delete them.

### How to Open

Right-click the root node in the Test Files view and select **Clean Up...**.

### What Is Shown

The dialog scans the test folder and lists the files that can be removed. Each file is shown in only one node, the first one below that matches it:

*   **Reports folders (Reports/\*\*)**: Everything inside any `Reports` folder.
*   **Other reports (\*.trp)**: Report files stored outside of `Reports` folders, for example next to the test.
*   **Log files (\*.log)**
*   **Intermediate Files**: A group of files generated while recording and playing back tests. It has the following sub-groups:
    *   **Player files (Play.cmd, Record.cmd)**
    *   **SmartAction files (actions.json, smartaction.json)**
    *   **SmartAction patch files (\*.jspatch)**
    *   **TAP files (\*.tap)**
    *   **Local user settings (\*.sstest.user)**: Per-user settings of the test, similar to `.user` files in Visual Studio.
*   **Others not included into the test**: Any other file that is not explicitly added to the test and does not match the nodes above.

The following are never shown:

*   `.sstest` and `.metadata` files, and the test script, objects, metadata and user functions files.
*   `Entries.json`, `Repository.json`, `LastConfig.json.user` and `ai.commands.json`.
*   The `AI` and `Lib` folders located directly in the test folder.
*   `node_modules`, `.git`, `.vscode`, `.kiro` and `.svn` folders.
*   Folders of sub-tests that are not loaded as a part of this test.

Each node shows the number of files and their total size.

### Selecting Files

*   Use the check boxes to select files. Checking a group or a node selects all files under it.
*   **Select All** and **Select None** apply to the files currently shown.
*   The status line shows the number and the total size of the selected files.

### Filtering

Type in the **Filter** box to narrow down the list. The tree is refreshed while you type, once the text is longer than 3 characters. Only the nodes that contain matching files are shown, and they are expanded.

*   A wildcard (default) is matched against the file name. If it contains `/` or `\`, it is matched against the path relative to the test folder. For example, `*.trp` or `*/Reports/*`.
*   A wildcard that does not end with `*` or `?` gets an implicit `*` at the end: `combodo` is the same as `combodo*`.
*   Separate several wildcards with `;`.
*   Check **Regex** to use a regular expression matched against the relative path.

### Regrouping

Right-click a node to change how its files are arranged:

*   **Group as is (by path)**: A flat list sorted by path. This is the default.
*   **Group by extension**: Sub-groups for each file extension.
*   **Group by name and extension**: Sub-groups for each file name, for example all `Play.cmd` files.

The setting of the **Intermediate Files** node applies to all its sub-groups. The choice is kept until the dialog is closed.

### Deleting Files

Click **Delete** to remove the selected files. After confirmation, the files are deleted permanently and are **not** moved to the Recycle Bin. Folders that become empty are removed as well. The Test Files view is reloaded afterwards.

!!! warning
    Deleted files cannot be restored. Review the selection before you confirm.

## Adding Files from Test Folder

![Filter Group](./img/test_files_dialog5.png)

1.  **Show files in folder**: This option enables a combined view where you can see both the files and folders inside the test folder, including both those already added to the test project and those not yet added.

2.  If a folder has not been added to the project, a `+` icon is displayed. Clicking on it adds a filter group for that folder.

3.  If a file has not been added to the project, a `+` icon is displayed. Clicking on it adds the file to the test project.

## See Also

*   [Data Driven Testing](data_driven_testing.md)
*   [KB 371](https://www.inflectra.com/support/knowledgebase/kb371.aspx) Sample Spira-Friendly Framework with Multiple RVLs and Common Library.
*   [KB 363](https://www.inflectra.com/Support/KnowledgeBase/KB363.aspx) How to define a profile for Web Application in Rapise.