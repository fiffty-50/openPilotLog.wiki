# 1: multi-edit pilots and aircraft entries

Selecting various entries is already possible in the flights dialog, however currently only batch deleting is supported.

It would be nice to batch-edit pilots or tails, for example: 
* to group pilots together by adding company information that was previously omitted.
* to change an aircraft variant. When adding 1 by 1 over time, user has entered B 737 800, B 737 800 W, B 737 800 WSFP and wants to unify all entries to display the same

## Requirements

* Determine what fields are eligible to be batch-edited (e.g. names should not be)
* write the batch execution logic for Db

# 2: Importing from previous logbooks

Most people already have an electronic logbook. In order for them to be able to continue without having to manually add all data, it would be nice to have the possibility to import data from other logbook formats.

## Requirements
* Determine the various formats other apps use
* Develop framework for parsing CSV, xls or JSON
* Develop DB functionality to mass-import entries

# 3: Support for decimal time support

In some areas it is common to log time in decimal format, i.e. 1h45m would be 1.75

## Requirements
* No changes to database required, time is already logged as minutes and would only have
to be parsed differently
* Adjustments to views
* NewFlightDialog needs support added for decimal time

# 4: CustomViewDialog
At the moment we provide 2 default views of the logbook. It would be nice if the user could customize what layout and data he would like to see displayed in his logbook.
## Requirements
* Create a dialog(or wigdet) in which the user can create his own view of the database.