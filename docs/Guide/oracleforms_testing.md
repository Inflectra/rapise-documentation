# Oracle Forms Support

## Overview

Rapise [Oracle Forms Library](../Libraries/ses_lib_oracleforms.md) enables recording, learning, and playback of various [Oracle Forms](https://www.oracle.com/application-development/technologies/forms/forms.html) controls.

![Oracle Forms Test Screen](./img/of_test.png)

Oracle E-Business Suite (EBS) combines two kinds of user interface: Oracle Forms windows, which are Java applications, and Oracle Application Framework (OAF) pages, which run in a web browser. Rapise supports both. This topic describes how to prepare Oracle Forms for testing, and then how to [test OAF pages](#testing-oracle-application-framework-oaf-pages).

## Supported Oracle Forms Versions

Rapise supports **Oracle Forms** versions 10 and higher.

## Supported Java Versions

Integration works with Java versions 5 and higher. If you launch Oracle Forms from a browser using `.jnlp` files, this requires Java Web Start. In most cases, this means you are using the legacy JRE 1.8, as Java Web Start was removed from Java 11 and later versions.

## What Needs to be Configured

To enable Rapise integration with Oracle Forms, configuration changes are required in two places:

1. **Client-side (Java environment)**: The Java Control Panel or environment variables must be configured to load the Rapise Java Bridge agent. This is covered in the [Preparing Java Environment](#preparing-java-environment) section below.

2. **Server-side (EBS/Oracle Forms)**: The Oracle Forms application URL must include the `record=names` parameter. This can be configured at the system level by an EBS administrator or in individual `.jnlp` files. See the [Launching Oracle Forms Application](#launching-oracle-forms-application) section for details.

## Preparing Java Environment

There are two ways of configuring Java environment: through Java Control Panel and through Command Line options.

### 1. Java Control Panel

Run Java Control Panel:

![Run Java CP](img/oracleforms_testing_java_control_panel.png)

Go to *Java* > *View* > *Runtime Parameters*

![Runtime Parameters](img/oracleforms_testing_javacp_runtime_parameters.png)

*Runtime Parameters* value to:

```cmd
-Dsun.java2d.dpiaware=true -Dsun.java2d.uiScale=1.0 -javaagent:C:\PROGRA~2\Inflectra\Rapise\Extensions\JavaWrapper\Agents\PreMainAgent.jar
-Djava.security.policy=C:\PROGRA~2\Inflectra\Rapise\Extensions\JavaWrapper\Agents\file.policy -Djavax.accessibility.assistive_technologies=com.smartesoft.smartestudio.accessibility.AccessBridge
```

### 2. _JAVA_OPTIONS or JAVA_TOOL_OPTIONS

You can also configure the Java environment by setting environment variables. There are two options:

- **`_JAVA_OPTIONS`**: This is an unofficial Oracle JVM variable that is processed early during JVM initialization. It prints a message to the console when used (e.g., `Picked up _JAVA_OPTIONS: ...`).

- **`JAVA_TOOL_OPTIONS`**: This is a standard JVMTI variable supported by all compliant JVMs. Use this if you need cross-platform compatibility, if `_JAVA_OPTIONS` conflicts with other software, or if the console output from `_JAVA_OPTIONS` is undesirable.

> **Note:** If both variables are set, `JAVA_TOOL_OPTIONS` is processed first, then `_JAVA_OPTIONS`. In most Oracle Forms scenarios, `_JAVA_OPTIONS` works well, but switch to `JAVA_TOOL_OPTIONS` if you encounter issues.

You need to set one of these environment variables with the following value:

```cmd
-Dsun.java2d.dpiaware=true -Dsun.java2d.uiScale=1.0 -javaagent:C:\PROGRA~2\Inflectra\Rapise\Extensions\JavaWrapper\Agents\PreMainAgent.jar
-Djava.security.policy=C:\PROGRA~2\Inflectra\Rapise\Extensions\JavaWrapper\Agents\file.policy -Djavax.accessibility.assistive_technologies=com.smartesoft.smartestudio.accessibility.AccessBridge
```

![_JAVA_OPTIONS](./img/of_java_options.png)

It can be set through system or user environment variables. Alternatively, if your application is launched from a .bat file, you can set `_JAVA_OPTIONS` there:

```cmd
...
set _JAVA_OPTIONS=-Dsun.java2d.dpiaware=true -Dsun.java2d.uiScale=1.0 -javaagent:C:\PROGRA~2\Inflectra\Rapise\Extensions\JavaWrapper\Agents\PreMainAgent.jar
-Djava.security.policy=C:\PROGRA~2\Inflectra\Rapise\Extensions\JavaWrapper\Agents\file.policy -Djavax.accessibility.assistive_technologies=com.smartesoft.smartestudio.accessibility.AccessBridge
...
rem <launch of the application.jar>
```

Setting `_JAVA_OPTIONS` globally may affect other software or tools. Therefore, if you encounter any problems, you can remove this variable or rename it to another name.

## Launching Oracle Forms Application

There are two major ways your application can be started: using **Internet Explorer** or **Java Web Start** (`.jnlp` file).

### Configure EBS as Administrator

Login as *SYSADMIN*.

#### Step 1: Open the System Profile Window

1. On the left menu, under **System Administrator**, look inside the **Profile** folder.
2. Click on **`System`**.

*(This will download/launch the Forms window).*

![System Profile](img/oracleforms_testing_system_profile.png)

---

#### Step 2: Search for the User and Profile

In the **Find System Profile Values** popup window:

1. Check the **User** checkbox and type the target **User Name**.
2. In the **Profile** field, enter:

   ```text
   ICX: Forms Launcher%
   ```

   ![Search Profile](img/oracleforms_testing_profile_search.png)
3. Click the **Find** button.

---

#### Step 3: Add `&record=names` to the User Level

In the **System Profile Values** table:

1. Look at the existing URL under the **Site** column (e.g., `http://hostname:port/forms/frmservlet`).
2. Copy that exact URL and paste it into the **User** column.
3. Append `record=names` to the end:

   ![Url Parameter](img/oracleforms_testing_system_site_url.png)

   * If the Site URL has no `?`, add:

     ```text
     ?record=names
     ```

   * If the Site URL already contains a `?`, add:

     ```text
     &record=names
     ```

4. Click the **Disk/Save icon** in the top toolbar (or press `Ctrl + S`).

---

#### ⚠️ Note (If the User field is greyed out / read-only):

If the system does not let you edit the User column:

1. Go back to your menu and click **`Define Profile Options`** (located right under System Administrator).
2. Query `ICX_FORMS_LAUNCHER`.
3. Under the **User Access** section, ensure the **User** checkboxes for **Visible** and **Updatable** are checked, then click **Save**.
4. Return to **Profile > System** and set the URL.

### Configure Individual Forms or .jnlp files

In either case, you need to make sure that the application URL contains the following parameters:

#### From Internet Explorer

You need to append the following parameter to the URL:
`...&record=names`

For **Internet Explorer**, this means the URL must contain this part:

![URL IE](./img/of_ie_url.png)

#### From Java Web Start .jnlp File

`...&record=names`

![URL JNLP](./img/of_jnlp_url.png)

## Global Object

Rapise [Oracle Forms Library](../Libraries/ses_lib_oracleforms.md) includes the [OracleForms](../Libraries/OracleForms.md) global object. It is mostly used to deal with the main menu, notifications, and status bar.

## Controls Recognized in Oracle Forms

When you record in an Oracle Forms window, Rapise recognizes the following Oracle Forms controls and records actions on them:

- **Tables.** [OracleFormsTable](../Libraries/OracleFormsTable.md) records actions on cells, including check boxes in cells.
- **Lists of values (LOV) and trees.** [OracleFormsVTList](../Libraries/OracleFormsVTList.md).
- **Menus.** The main menu bar ([OracleFormsMenuBar](../Libraries/OracleFormsMenuBar.md)). Menu items are also available through the [OracleForms](../Libraries/OracleForms.md) global object.

## Testing Oracle Application Framework (OAF) Pages

Oracle Application Framework pages are the web part of Oracle E-Business Suite: the login page, the Navigator page with its responsibilities, dashboards, search pages and so on. They are tested like any other web application, with a few additions that handle the specifics of OAF.

### Libraries

Record OAF pages with a Selenium browser profile. When Rapise sees `OA_HTML` or `OA.jsp` in the browser URL, it offers the **DomOAF** library next to the **Web** library:

```javascript
g_load_libraries=["Web", "DomOAF"];
```

If the **DomOAF** library is not listed in your test, [add it manually](change_the_libraries_being_use.md) with the `Tools > Libraries` menu item. The [DomOAF library](../Libraries/ses_lib_domoaf.md) provides:

- The [EBS](../Libraries/EBS.md) global object, for login, logout, navigation and for filling in fields.
- Recognition and recording of three OAF controls: [DomOafTable](../Libraries/DomOafTable.md), [DomOafNavTree](../Libraries/DomOafNavTree.md) and [DomOafDatePicker](../Libraries/DomOafDatePicker.md).

If your test also opens Oracle Forms windows, add the **OracleForms** library as well.

### Connection Settings

The `EBS.DoLogin` action reads the URL, user name, password and language of your EBS instance from these places, in this order:

1. The action parameters.
2. The library parameters of the **DOM OAF** library: `EBS URL`, `EBS User Name`, `EBS Password` and `EBS Language`.
3. The environment variables `EBS_URL`, `EBS_USERNAME`, `EBS_PASSWORD` and `EBS_LANGUAGE`.
4. The test parameters and `Shared\Config.xlsx` (keys `EbsUrl`, `EbsUserName`, `EbsPassword` and `EbsLanguage`).

If the URL, user name or password is still unknown, Rapise asks for it and saves the answer in `Shared\Config.xlsx`. The language is never prompted for. Credentials are typed without being written to the report.

The URL can be a bare host such as `apps.example.com:8000`, a context root, an `OA_HTML` path or a full page URL. Anything shorter than a page is completed to the login page `/OA_HTML/AppsLogin`.

### Recording

Record the test in the usual way. Rapise records actions on the OAF controls as follows:

| **Control** | **What is recorded** |
| ----------- | -------------------- |
| Table | Row selection (the radio button in the first column), clicks on cells and on text inside cells. Rows and columns are identified by their visible content. |
| Navigation tree | Clicks on tree nodes, recorded as the node path, and expanding or collapsing nodes. |
| Date picker | Opening the calendar, selecting a day, and typing a date. |

Other fields, lists and buttons are recorded as ordinary web objects. For OAF pages you can use the actions of the [EBS](../Libraries/EBS.md) object instead. They find fields by their title or label rather than by an internal element ID:

```javascript
EBS.DoLogin();
EBS.DoNavigate("Customer Relationship Management;Dashboard");
EBS.DoSetField("Customer", "Vision Operations");
EBS.DoClickButton("Go");
EBS.DoLogout();
```

`EBS.DoNavigate` starts from the Navigator page and follows the labels of the nodes, separated by semicolons. Include the responsibility and every parent node. The EBS actions wait for the page to load. After other actions that cause a server round trip, call `EBS.Sync()` to wait until the OAF page has finished loading.

### Opening Oracle Forms from OAF Pages

Some EBS functions open an Oracle Forms window. The browser downloads a Java Web Start (`.jnlp`) file, and the window that opens from it is a Java application, not a web page. `EBS.DoRunJWS` launches the downloaded file (pass its path) and waits for the Forms window. From then on, drive the window with the [OracleForms](../Libraries/OracleForms.md) object, and the EBS actions apply again to the browser. Prepare the Java environment first, as described [above](#preparing-java-environment).

### AI Support

[AiTranslator](../AI/aitranslator.md) uses the `EBS` object and the OAF controls when it translates AI commands for OAF pages. A [page object](Frameworks/pageobjects.md) with the same name takes priority over a library global object.
