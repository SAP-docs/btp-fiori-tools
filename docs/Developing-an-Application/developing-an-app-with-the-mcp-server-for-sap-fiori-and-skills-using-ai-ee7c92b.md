<!-- loioee7c92b4373b4011a39f654db4505513 -->

# Developing an App with the MCP Server for SAP Fiori and Skills Using AI

You can use the Model Context Protocol \(MCP\) server for SAP Fiori and a collection of skills to generate and modify SAP Fiori elements applications using natural language.



## What's the MCP Server for SAP Fiori?

The MCP server for SAP Fiori empowers AI coding assistants to perform the following actions based on your prompt:

-   Search across the documentation for SAPUI5, SAP Fiori elements, SAP Fiori tools, and OPA5 to answer your queries
-   Generate SAP Fiori elements applications for CAP and standalone projects, for example based on OData services from an ABAP back end
-   Discover existing SAP Fiori applications and SAP systems that you can modify and use
-   Modify SAP Fiori applications with the following changes:
    -   Adapt manifest properties
    -   Add and delete pages
    -   Add and modify controller extensions

-   Download and save EDMX metadata from an SAP system to use an OData service's data model when developing an application



### Configuring the MCP Server for SAP Fiori

You can use the MCP server for SAP Fiori automatically with GitHub Copilot in VS Code because the MCP server is included in the SAP Fiori Tools - Application Modeler extension.

In SAP Business Application Studio, the MCP server for SAP Fiori, CAP, and UI5 are pre-installed in SAP Fiori dev spaces.

For more information about how to use this MCP server outside of these IDEs or with other AI coding assistants, see [@sap-ux/fiori-mcp-server - Setup](https://www.npmjs.com/package/@sap-ux/fiori-mcp-server#setup).



### Setting a Specific Version and Disabling the Built-In MCP Server for SAP Fiori in VS Code

You can set a specific version ahead of the automatic update and disable the built-in MCP server from the SAP Fiori Tools - Application Modeler extension in the settings of VS Code. To do so, proceed as follows:

-   Open the Command Palette using [CTRL\]/[CMD\][Shift\] + [P\]  and run *Preferences: Open User Settings*.
-   Search for `MCP for SAP`.
-   Set a specific version number in *Sap* \> *Ux* \> *Fiori Tools* \> *Mcp Server: Version*.
-   Disable the setting *Sap* \> *Ux* \> *Fiori Tools* \> *Mcp Server: Enable*.



## What Are SAP Fiori Skills?

Skills are reusable instruction sets that provide domain-specific guidance for AI assistants. Skills for SAP Fiori development provide task-specific guidance for activities such as generating applications, implementing features, creating OPA5 tests, and running ESLint checks.

To invoke a skill, following the format your AI coding assistant uses, for example in GitHub Copilot or Claude Code, type [/\] followed by the skill name, that is, `/sap-fiori-app-development` or `/sap-fiori-analytical-chart`.

The following skills are available:


<table>
<tr>
<th valign="top">

Skill

</th>
<th valign="top">

Description

</th>
<th valign="top">

Supported In

</th>
</tr>
<tr>
<td valign="top">

`sap-fiori-app-development` 

</td>
<td valign="top">

Guides the creation and modification of SAP Fiori elements applications

</td>
<td valign="top">

CAP and standalone projects

</td>
</tr>
<tr>
<td valign="top">

`sap-fiori-analytical-chart` 

</td>
<td valign="top">

Adds an analytical chart and table to a list report page

</td>
<td valign="top">

CAP and ABAP RAP applications using OData V4

</td>
</tr>
<tr>
<td valign="top">

`sap-fiori-add-visual-filter` 

</td>
<td valign="top">

Adds chart-based visual filters to the filter bar or value help

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`sap-fiori-tree-table` 

</td>
<td valign="top">

Adds a hierarchical tree table for parent-child data

</td>
<td valign="top">

CAP and ABAP RAP applications using OData V4

</td>
</tr>
<tr>
<td valign="top">

`sap-fiori-create-cli` 

</td>
<td valign="top">

Automates the `@sap-ux/create` CLI for generating, converting, and managing SAP Fiori projects

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`sap-fiori-eslint-plugin` 

</td>
<td valign="top">

Configures, migrates, and runs ESLint checks with `@sap-ux/eslint-plugin-fiori-tools`

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`sap-fiori-opa5-test-development` 

</td>
<td valign="top">

Writes and fixes OPA5 integration tests for SAP Fiori elements applications

</td>
<td valign="top">

SAP Fiori elements apps using OData V2 or OData V4

</td>
</tr>
</table>



### Installing SAP Fiori Skills

You can install SAP Fiori skills in the following ways depending on your IDE:

-   To install SAP Fiori skills in Visual Studio Code for GitHub Copilot, open the *Command Palette* using [CTRL\]/[CMD\] [Shift\] + [P\]  and run *Chat: Plugins*. Then, search for and install the `sap-ux-fiori-tools` plugin.

    > ### Note:  
    > This plugin also installs the MCP server for SAP Fiori so you must disable the built-in MCP server for SAP Fiori provided by Application Modeler to prevent conflicts. To do so, see the [Setting a Specific Version and Disabling the MCP Server for SAP Fiori](developing-an-app-with-the-mcp-server-for-sap-fiori-and-skills-using-ai-ee7c92b.md#loioee7c92b4373b4011a39f654db4505513__disabling_mcp_server_sap_fiori) section in this topic.

-   To install SAP Fiori skills in SAP Business Application Studio, open the terminal, run `npx -y skills add https://github.com/SAP/open-ux-tools/tree/main/plugins-coding-agents/fiori/skills --skill` and select *Project* as the scope.

    This command creates an `agents/skills` folder with a subfolder per skill, together with a `skills-lock.json` file to track the skills and versions installed.


For more information about how to install SAP Fiori skills and the MCP server for SAP Fiori together as a plugin with other AI coding assistants, see [SAP Fiori Tools Plugin for Coding Agents](https://github.com/SAP/open-ux-tools/blob/main/plugins-coding-agents/fiori/README.md).



## How to Use the MCP Server for SAP Fiori and Skills?

You can use the MCP server for SAP Fiori and skills in the following ways, depending on your IDE:

-   To use the MCP Server for SAP Fiori and skills in VS Code, open the *Chat* view. For more information, see [Use Chat in VS Code](https://code.visualstudio.com/docs/chat/chat-overview).

-   To use the MCP Server for SAP Fiori and skills in SAP Business Application Studio, open the chat menu and select *Open Chat*. For more information, see [AI Chat](https://help.sap.com/docs/bas/sap-business-application-studio/ai-chat?version=Cloud).

-   To use this MCP server outside of these IDEs or with other AI coding assistants, see [@sap-ux/fiori-mcp-server - Setup](https://www.npmjs.com/package/@sap-ux/fiori-mcp-server#setup).




### Developing an App Using the MCP Server for SAP Fiori and Skills

For more information about developing an app using the MCP server for SAP Fiori and skills, see the following tutorials:

**CAP**

-   [Build a SAP Fiori Elements App using AI in VS Code](https://github.com/SAP-samples/fiori-mcp-server-hands-on/tree/tutorial-vscode)
-   [Build a SAP Fiori Elements App using AI in SAP Business Application Studio](https://github.com/SAP-samples/fiori-mcp-server-hands-on/tree/tutorial-sbas)

**ABAP RAP**

-   [Build a Full-Stack SAP Fiori Elements App on an ABAP Service with AI in VS Code](https://github.com/SAP-samples/fiori-abap-fullstack-ai-tutorial)
-   [Create an SAP Fiori Application from an External OData Service in SAP Business Application Studio](https://help.sap.com/docs/bas/sap-business-application-studio/development-scenarios-with-ai-chat?version=Cloud#create-an-sap-fiori-application-from-an-external-odata-service)

