For end-users and especially report designers, the product aims to be self-documented as a description is displayed for each field edited.

Quick start guides for building reports are available at the Seal Report Web site.

Use the Seal Report Forum to get free support, information and hints on the product.

Code samples for report executions and web interfaces can be found in the TestAndSamples project of the solution.

Overview

Seal Overview
![](https://camo.githubusercontent.com/23aea83789ccacb1668804d7eaf399c5a45acb7d/687474703a2f2f7365616c7265706f72742e6f72672f496d616765732f6f766572766965775365616c2e706e67)
Main Entities: Repository and Reports

The Seal Repository stores all the entities managed by Seal Report: Data Sources, Devices, and Reports.
In addition, the repository contains extra folders for the Settings (configuration and dictionary for translations), the Views (used to render report result), the Security (configuration and providers) and the Themes (used for choosing basic colors).
The repository root folder is located in "C:\ProgramData\Seal Report Repository".

A report is composed of Data Sources, Models, Views and optional Tasks, Outputs and Schedules. The report may also reference Views Templates and Themes located in the repository.

Data Sources contain the descriptions of database connections, tables, joins and columns.
Models define how to generate the ResultSet (Data Table) and Series from a single SQL Statement.
The Views are used to generate a HTML document from the Models using Razor parsing and rendering.
Output and Schedule can be defined to automate report generation (e.g. Sending an Email every morning).
Tasks may be defined to perform SQL or Script tasks.
Product Components

Seal Report is composed of the Server Manager application, the Report Designer application, the Web Report Server and the Task Scheduler.

The Server Manager application edits repository Data Sources, Devices and is used to perform administrative tasks (checking sources and reports, publishing web site).
The Report Designer application edits and executes reports.
The Web Report Server (a MVC4 Web application published on IIS) allows the end-users to edit and execute the reports published from the Web.
The Task Scheduler (a console application) is invoked by the Windows Task Scheduler to schedule report execution on a Device (folder or email).
Repository Folders

Assemblies: additional DLL (*.dll) that can be referenced in all Razor scripts.
Databases: dedicated folder for local database files.
Devices: the device configurations (*.scfx) used by the report output.
Logs: the daily log files (*.txt).
Reports: the reports (*.srex), files and sub-folders published by the Web Report Server.
Security: the security defined for the Web Report Server (Security.xml) and a sub-folder containing the security providers (*.cshtml) available.
Settings: the Server configuration (Configuration.xml) and the translation files (*.csv).
Sources: the data source files (*.scfx) available for the reports.
SpecialFolders: dedicated folder to store the personal folders managed by the Web Report Server.
SubReports: the sub-reports (*.srex) referenced by an element in a data source.
Themes: the report theme configurations (*.cshtml).
Views: the view templates (*.cshtml) used by the report views with their configuration and their related JavaScript, CSS and image files.
Seal Web Interface

The Web Report Server offers a simple interface to ease the integration of Seal Report into existing Web sites.
Check the API Description and Samples at http://demo.sealreport.org/WebInterfaceAPI.html

##Report Execution Steps

####Step 1: Execute Report Tasks Tasks are executed sequentially (SQL or C# Script) from the first to the last.

####Step 2: Build Models Models are executed in parallel (one model per thread).
For each model:

Fill the model result table (DataTable)
If SQL Source: Build SQL and query the database
If No SQL Source: Build table definition using table source 'Definition Script' and load it using either the table source 'Default Load Script' or the model 'Load Script'
Build the model pages: Create the pages (ResultPage) containing the page table (ResultTable) and data table (ResultTable)
Create the model Summary Table (ResultTable)
Process the totals in the result tables
Handle the 'Cell Script' for each cell (ResultCell) in the Data tables and then in the Summary table.
Calculate the series (this involves calls to 'Cell Script' if any)
Perform final sort.
Execute any 'Final Script' defined in the models.
####Step 3: Render Views Recursively render report views from the first Report View to generate the result.

####Step 4: Process Output If any, process the output defined for the execution

Check if the 'Pre Execution Script' returns '0' or option to cancel if no records
Execute the output on the selected Device
Execute the 'Post Execution Script'
Report Model Class Diagram
![](https://camo.githubusercontent.com/81e4ce58bebdbe9e91a24b660b6d54de317d8a74/687474703a2f2f7365616c7265706f72742e6f72672f496d616765732f7365616c436c6173734469616772616d2e706e67)
 
Report Result Class Diagram

![](https://camo.githubusercontent.com/c46bdf2556c9fb33853d894f9c066bd3fc4d1fa3/687474703a2f2f7365616c7265706f72742e6f72672f496d616765732f726573756c74436c6173734469616772616d2e706e67)

Repository and Security Class Diagram

![](https://camo.githubusercontent.com/94ab79cf6288b59acfafcc4398bc798545dd11a0/687474703a2f2f7365616c7265706f72742e6f72672f496d616765732f7265706f7369746f7279436c6173734469616772616d2e706e67)