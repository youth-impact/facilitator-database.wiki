## Components

### cases_facilitators dataset on [SurveyCTO](https://www.notion.so/bd9c6deac1b14ee2bede511fc552c218?pvs=21)

Contains information related to Youth Impact’s facilitators, and is conncted to the facilitator_database_main Google Sheet by SurveyCTO’s cloud publishing, so any changes end up triggering updates to the views.

### [facilitator_database_main Google Sheet](https://docs.google.com/spreadsheets/d/1IbIMR_lV1fU-6lFG_PWSyZqwtmf8OZD9JR-gl4CTr7o/edit#gid=1664730797)

Contains the facilitator data and the definitions for the views and who should have access to them. The connected Google Apps Script detects whenever the Sheet changes and triggers the R code to run via GitHub Actions.

### [facilitator_database_mirror Google Sheet](https://docs.google.com/spreadsheets/d/1XKhly7lRqieTk9J1yq1EV6DupN0IJdthF-hhjWdpBZY/edit#gid=1394336517)

Contains the previous version of the faciliator data and the view definitions. Used by the R code to determine what has changed since the last time the code ran.

### [facilitator_database GitHub repository](https://github.com/youth-impact/facilitator_database)

Contains the R code that reads and writes the data on the Google Sheets. The repository uses GitHub Actions to run the code and to send an email about whether the run was successful. The repository is public but contains no sensitive information and provides no way for an unauthorized user to view the Google Sheets.

* .github/workflows/ci.yaml: GitHub Actions workflow that runs the code and sends emails conveying the outcome.
* DESCRIPTION: Used by ci.yaml to determine which R packages to install to run the code.
* code/setup.R: Loads packages, parameters, and functions used by update_views.R.
* code/update_views.R: Script run by ci.yaml to update the views.
* params/params.yaml: Parameters used by the code to update the views.

## Conceptual schematic

<img src="https://github.com/youth-impact/facilitator_database/assets/2295314/d38346ab-37b5-4ac6-8b3a-9a5a6273c9db" alt="facilitator_database_schematic" width="400"/>