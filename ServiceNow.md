Get a personal instance: This is free instance of servicenow only for development purpose.
The portal consist of banner, sidebar, and content section. 
Banner: Global menu and global setting. Like accessibility, theme, developer.
sidebar: Consist of application and and module inside application.
Content : Place to load application.

Two common view list and form but many other views are also available.

List : A list is a content page displaying zero or more records from the same table

Form: Forms are for displaying values with field. Forms may contain sections which can be controlled by scripting. Sections appear at the bottom of the page with tabs. Form can views. A view is different appearance of same data. ServiceNow has a special view called the Self Service view. Self Service users do not require a ServiceNow license in order to see a record's form. Annotations have dark text on a colored background. Individual users can toggle annotations on and off.

Guided App Creator and Studio are ServiceNow’s development environments for creating and modifying applications.

Applications created in Guided App Creator or Studio are known as scoped applications. Scope uniquely identifies an application and its components. Application components are referred to as application files. Using scope prevents naming conflicts between application files from different applications. Scope also restricts or grants access to application files by other applications.

## NeedIt Application

ServiceNow's powerful platform allows developers to create cloud-native applications to rapidly add value to their organization.

## Target the Right Applications
ServiceNow is ideal for building business applications that:

* Replace processes managed in spreadsheets and email
* Modernize and improve departmental applications built on legacy platforms
* Automate processes, particularly those with a request-fulfill pattern

### At a minimum, plan the following:

* Business Logic
* User Interface (UI)
* Data Model

### Some Key requirements
Service Requests for Human Resources, Facilities, Legal, and other departments have been managed by email, spreadsheets, and personal contact making them hard to track and report on

### Desired Outcomes

* A single location where employees can submit Service Requests for the Human Resources, Legal, Facilities, and other departments.
* Accurate and timely completion of all tasks necessary to fulfill Service Requests; fewer missed deadlines.
* Retire the spreadsheets currently used to manage requests.
* Improve requestor satisfaction with process and request fulfillment.
* Automation of as many steps as possible.

> Scope uniquely identifies every application file, not just within a single ServiceNow instance, but in every instance around the world
* Scope protects an application, its files, and its data from conflicts with other applications.
* Scope determines which parts of an application are available for use by other applications in ServiceNow.
* Scope allows developers to configure which parts of their application can be acted on by other applications.
* Scope prevents work done in the main ServiceNow browser window (not in Studio) from becoming part of an application's files.

### How is Scope Set?

The scope value is set automatically by ServiceNow, whenever an application is created in Studio. The scope is constructed by concatenating 3 values:

* x_
* <value from the glide.appcreator.company.code system property>_
* <first_10_characters_of_app_name>

All scope names start with x_.

The **glide.appcreator.company.code** system property is a unique value ServiceNow sets to identify a company's instances as belonging to the same company. Your Personal Developer Instance (PDI) will have a numerical **glide.appcreator.company.code** value, for example 27266.

If you create an application called Hello World on your PDI, the scope would be similar to: x_27266_hello_worl

Extending an existing ServiceNow table means the new table inherits the parent table's columns as well as its business logic. The most commonly extended table is the Task table

ServiceNow adds 6 fields to all tables, including those that do not extend an existing table:

* Created by
* Created
* Sys ID
* Updates
* Updated by
* Updated

It is common for there to be many modules for a single table.

All tables in ServiceNow have a default list and form. The fields that appear in the default layouts depend on whether or not the custom table has extended an existing table.

To make your custom application look like a ServiceNow baseline application, there are a few conventions you may choose to follow:

Field names are short and do not use acronyms even if the acronym is industry-standard: Configuration item and not CI
Field names are one or two words: Short description and not Briefly describe what happened
Only the first letter of the first word is capitalized in field names with multiple words: Contact type and not Contact Type

Views are alternate form layouts for the same table. Why use a view? For example, application users may only need to see a subset of a record's fields, whereas application administrators need to see all of a record's fields.

All scripts, regardless of the script type, have two parts:

Configuration: specifies when to execute the script logic
Script: contains the script logic specifying what to do when the configuration criteria are met

Use the GlideForm and GlideUser APIs in scripts
Determine whether to use UI Policy scripts or Client Scripts

things client-side scripts can do include
* Place the cursor in a form field on form load
* Generate alerts, confirmations, and messages
* Populate a form field in response to another field's value
* Highlight a form field
* Validate form data
* Modify choice list options
* Hide/Show fields or sections

A Client Script executes client-side script logic when forms are:
* Loaded
* Changed
* Submitted

**onLoad** : Client Scripts execute script logic when forms are loaded. Use onLoad Client Scripts to manipulate a form's appearance or content. For example, setting field or form-level messages based on the presence of a value. Use onLoad Client Scripts sparingly as they impact form load times.

**onChange** : Client Scripts execute script logic when a particular field's value changes. Use onChange Client Scripts to respond to field values of interest and to modify another field's value or attributes. For example, if the State field's value changes to Closed Complete, generate an alert and make the Description field mandatory.

**onSubmit** : Client Scripts execute script logic when a form is submitted. Use onSubmit Client Scripts to validate field values. For example, if a user submits a Priority 1 record, the script can generate a confirmation dialog notifying the user that the executive staff are copied on all Priority 1 requests.

> NOTE: The Type field has a fourth option: onCellEdit. The onCellEdit Client Script type is for lists rather than forms. onCellEdit Client Scripts are not addressed in this module.

As with any script, the configuration tells the script when to execute. The Client Script configuration options are:

* Name: Name of Client Script. Use a standard naming scheme to identify custom scripts.
* Table: Table to which the script applies.
* UI Type: Select whether the script executes for Desktop and Tablet or Mobile/Service Portal or All.
* Type: Select when the script runs: onChange, onLoad, or onSubmit.
* Field Name: Used only if the script responds to a field value change (onChange); name of the field to which the script applies.
* Active: Controls whether the script is enabled. Inactive scripts do not execute.
* Inherited: If selected, this script applies to the specified table and all tables that inherit from it. For example, a client script on the Task table will also apply to the Change, Incident, Problem and all other tables which extend Task.
* Global: If Global is selected the script applies to all Views. If the Global field is not selected you must specify the View.
* View: Specifies the View to which the script applies. The View field is visible when Global is not selected. A script can only act on fields that are part of the selected form View. If the View field is blank the script applies to the Default view.

When a user selects a record to load, the form and form layout are rendered first and then the fields are populated with values from the database. From the technical perspective, all field values are changed, from nothing to the record's values, when a form loads. The if statement in the template assumes that onChange Client scripts should not execute their script logic when a form loads. The onChange Client Script also stops execution if the newValue for a field is no value

### The GlideForm client-side API provides methods for managing form and form fields including methods to:

* Retrieve a field value on a form
* Hide a field
* Make a field read-only
* Write a message on a form or a field
* Add fields to a choice list
* Remove fields from a choice list

The GlideForm methods are accessed through the global g_form object that is only available in client-side scripts

> NOTE: If you have annotations enabled, you will see an annotation: New client-scripts are run in strict mode, with direct DOM access disabled. Access to jQuery, prototype and the window object are likewise disabled. To disable this on a per-script basis, configure this form and add the "Isolate script" field. To disable this feature for all new globally-scoped client-side scripts set the system property "glide.script.block.client.globals" to false. The Client Scripts used in this module do not access the objects described in the annotation. You can ignore the message.

### Like Client Scripts, UI Policies are client-side logic that governs form and form field behavior. Unlike Client Scripts, UI Policies do not always require scripting.

### UI Policy Actions are client-side logic in a UI Policy used to set three field attributes:
* Mandatory
* Visible
* Read only

Write script logic inside the onCondition function which is automatically inserted in the scripting fields. The onCondition() function is called by the UI Policy at runtime.

UI Policies execute after Client Scripts. If there is conflicting logic between a Client Script and a UI Policy, the UI Policy logic applies.