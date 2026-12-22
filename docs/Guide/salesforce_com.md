# Salesforce.com

## Overview

**Salesforce.com** is a cloud-based Customer Relationship Management (CRM) and Sales Force Automation (SFA) platform delivered as a Software as a Service (SaaS) solution. It provides companies with an interface for case management and task management, and a system for automatically routing and escalating important events.

![salesforce\_dashboard](./img/salesforce_com1.png)

Rapise provides out-of-the-box support for testing Salesforce.com and includes [additional libraries](recording_library.md) to make testing even easier and more productive.

## Recording a Salesforce.com Test

**Salesforce.com** is completely web-based, and you use a web browser to access its user interface. Therefore, when recording a test using Rapise, you use the same web browser libraries that are used for other web tests:

-   Most of the Salesforce.com user interface will be tested using the **standard browser library** for your web browser of choice (the **Web** library used with your Selenium browser profile).
-   In addition, there are special controls inside Salesforce.com that Rapise has specialized support for. For that reason, you'll also see the DomSalesforce library added to your test alongside the browser library. This **DomSalesforce** library adds additional rules that identify certain Salesforce.com objects (e.g., the main Grid) to make testing easier.

When you record your first test, you'll see the following library selection code generated automatically by Rapise:

```javascript
g_load_libraries=["Web", "DomSalesforce"];
```

If the **DomSalesforce** library is not listed in your test, you will need to [manually add it](change_the_libraries_being_use.md) using the `Tools > Libraries` menu item.

## Tips for Interacting with Objects

Many of the screens in Salesforce.com use simple HTML form fields such as text boxes, drop-down lists, etc.:

![salesforce\_fields](./img/salesforce_com2.png)

Rapise will recognize these objects using the standard web browser HTML libraries.

***Salesforce.com Grid***
One of the most important UI elements inside Salesforce.com is the sortable, filterable grid:

![salesforce\_grid](./img/salesforce_com3.png)

The Salesforce.com Grid is used in many different screens inside Salesforce.com (e.g., leads, quotes, etc.), and it is very common to interact with it in test scripts.

When you record operations on such a grid, or simply learn the entire grid using ++ctrl+2++, you will learn the **SalesforceGrid** object.
In addition to the standard HTML object methods and properties, you can perform [the following special functions on the grid](../Libraries/DomSalesforceGrid.md):

-   **DoClickCell()** - Clicks the specified cell by specifying the x-index, y-index, and the type of click (left-click, right-click, etc.).
-   **DoClickText()** - Clicks a specific text inside the grid.
-   **GetCell** - Gets the text of the specified cell.
-   **GetColumnCount** - Gets the number of columns in the grid.
-   **GetColumnName** - Gets the caption of a column.
-   **GetRowCount** - Gets the number of rows in the grid.

## Sfdc Global Object

!!! note "Added in Rapise 9.2"

The **DomSalesforce** library includes the [Sfdc](../Libraries/Sfdc.md) global object. It has ready-made actions for the Salesforce Lightning Experience: logging in and out, opening applications and modules, selecting list views, filling in forms, working with related lists and verifying records. Because the actions find the controls by their labels, a test does not depend on the internal IDs of Salesforce elements, which change often.

```javascript
Sfdc.Login();
Sfdc.OpenApp("Sales");
Sfdc.NavigateModule("Accounts");
Sfdc.SearchTable("Acme");
Sfdc.Logout();
```

[Sfdc.Login](../Libraries/Sfdc.md#login) opens Salesforce in a browser and logs in, including the current Salesforce login page. If a user is already logged in, it logs out first. It reads the URL, user name and password from environment variables, test parameters or `Shared\Config.xlsx`. If a value is missing, Rapise asks for it and saves it in `Shared\Config.xlsx`. To log in as a specific user, pass the user name and password. If two-factor authentication is on, pass the OTP secret or configure it, and add the `OTP` public module. [Sfdc.Logout](../Libraries/Sfdc.md#logout) logs the user out.

`Sfdc.Launch` is the earlier name of `Sfdc.Login()` without parameters. Use `Sfdc.Login` in new tests.

[AiTranslator](../AI/aitranslator.md) uses the `Sfdc` actions when it translates AI commands for Salesforce pages.

## See Also

-   [Get the framework for testing Salesforce (GitHub)](https://github.com/Inflectra/rapise-sfdc)
-   [KB: Testing Visualforce components in Salesforce](https://www.inflectra.com/Support/KnowledgeBase/KB313.aspx)
-   [Webinar: Testing Salesforce.com with Rapise](https://youtu.be/Ge24OgI0VJ8)
-   [Webinar: Testing Salesforce Lightning with Rapise](https://youtu.be/2JBBMzYkil8)