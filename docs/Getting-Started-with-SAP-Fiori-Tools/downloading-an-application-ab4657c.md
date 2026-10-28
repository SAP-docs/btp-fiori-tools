<!-- loioab4657ca9bd84cd6869a750a1d94b5bd -->

# Downloading an Application

You can download SAP Fiori applications from the SAPUI5 ABAP repository and migrate them to be compatible with SAP Fiori tools. This is supported for systems using SAP S/4HANA, SAP S/4HANA Public Cloud Edition, and SAP S/4HANA Private Cloud Edition.

> ### Note:  
> The application code is normally minified before deployment, and so the resulting code that is downloaded is also the minified version. We recommend that you only use this procedure if the application code is not already available under source control.
> 
> The `-dbg.js` file, such as `(Component-dbg.js)`, contains the original un-minified code. You can copy its contents into the corresponding `.js` file, for example, *Component-dbg.js* \> *Component.js* for more human readable code.
> 
> Remove `-dbg.js`, `-preload.js` and `.js.map` before running UI5 CLI build, otherwise they are recreated in the `dist` folder.



## Downloading an SAP Fiori Application

You can download an SAP Fiori application for `SAP_UI` version 754 and above. For lower `SAP_UI` versions, see the [Importing an SAP Fiori Application](downloading-an-application-ab4657c.md#loioab4657ca9bd84cd6869a750a1d94b5bd__import_sap_fiori_application) section. To do so, perform the following steps:

-   Open an empty folder or workspace.
-   Open the Command Palette \([CMD/CTRL\] + [Shift\] + [P\] \) and run the `Fiori: Download App from SAPUI5 ABAP Repository` command.
-   Select the *System* you want to download the application from. The system must be added in the Connection Manager for SAP Systems and if you haven't saved your credentials, you must provide a *Username* and *Password*. All systems except for those with the *Service URL Endpoint* connection type are supported. For more information, see [Managing SAP System Connections](../Project-Functions/managing-sap-system-connections-78a82b6.md).
-   Select the *Application*.
-   Select a folder as the *Project Folder Path*.

    > ### Note:  
    > Ensure the *Project Folder Path* is a folder in your workspace for the migration to work correctly.

-   Click *Finish*. Your SAP Fiori application has been downloaded and the *SAP Fiori Migration Tool* opens.



### Migrating an SAP Fiori Application After Downloading an Application

After downloading an SAP Fiori application from the SAPUI5 ABAP repository, you must migrate the project to be compatible with SAP Fiori tools.

To do so, perform the following:

-   Select the app you downloaded.
-   Configure the migration settings. For more information, see [Migration](migration-70d41f3.md).
-   Click *Start Migration*.

Your application is now compatible with SAP Fiori tools.



<a name="loioab4657ca9bd84cd6869a750a1d94b5bd__import_sap_fiori_application"/>

## Importing an SAP Fiori Application

You can manually import an existing SAP Fiori application from the SAPUI5 ABAP repository to SAP Business Application Studio or Visual Studio Code \(VS Code\).



### Prerequisites

Before importing an application, in your workspace in either SAP Business Application Studio or VS Code, create new folders with the following names:


<table>
<tr>
<th valign="top">

Name

</th>
<th valign="top">

Description

</th>
</tr>
<tr>
<td valign="top">

`restore-from-exported`

</td>
<td valign="top">

This folder contains the restored app.

</td>
</tr>
<tr>
<td valign="top">

`restore-from-exported/webapp`

</td>
<td valign="top">

This folder will contain the content of the downloaded `zip`/`tgz`.

</td>
</tr>
</table>



### Manually Importing an SAP Fiori Application

To import SAP Fiori apps from the SAPUI5 ABAP repository, perform the following steps:

1.  Login to your SAPUI5 ABAP back-end system and navigate to the transaction `SE80`.
2.  Run the report `/UI5/UI5_REPOSITORY_LOAD`.
3.  Provide the name of the SAPUI5 application and click *Download*.
4.  Choose an empty folder for the download target.
5.  From the resulting view, download the files as a `.zip` file using the button *Click here to Download* at the end of the page.
6.  Extract the `.zip` file into the folder `restore-from-exported/webapp`.
    -   Verify that the `manifest.json` is located at `restore-from-exported/webapp/manifest.json`.

7.  Create a `package.json` in the folder `restore-from-exported`. The `name` value should match the application name in `manifest.json`.

    ```
    {
       "name": "sap.fe.demo.awesomeapp",
    }
    ```

    You can see the original application name and namespace in the `manifest.json` file. For example:

    ```
    {
       "sap.app": {
          "id": "sap.fe.demo.awesomeapp",
          ..
    }
    ```




### Migrating an SAP Fiori Application After Importing an Application

After importing an SAP Fiori application, you must migrate the project to be compatible with SAP Fiori tools. To do so, perform the following:

1.  In SAP Business Application Studio or VS Code workspace, start the migration command `Fiori: Migrate Project for use in Fiori tools` if not already prompted to do so.
2.  The project should be found in `restore-from-exported` and listed for migration.
3.  Choose the appropriate options and migrate the project.

The project is now compatible with SAP Fiori tools.

