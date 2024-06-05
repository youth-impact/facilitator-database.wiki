Replace [country] with the name of the country, as appropriate.

## 1. Set up the Google Drive folders

1. Sign out of all Google accounts.
1. Sign into data-traffic@youth-impact.org's Google Drive.
1. Create two new folders named fac\_db\_[country]\_production and fac\_db\_[country]\_testing.
1. For both new folders, click Share and add facilitator-database-user@youth-impact-425012.iam.gserviceaccount.com as an Editor.
1. In the fac\_db\_[country]\_production folder, create a blank spreadsheet named fac\_db\_[country]\_production\_mirror.
1. In the fac\_db\_[country]\_testing folder, create a blank spreadsheet named fac\_db\_[country]\_testing\_mirror.

## 1. Set up the main Google Sheets

1. In the facilitator\_database\_botswana folder, open the facilitator\_database\_main Google Sheet.
1. Click on File → Make a copy.
    1. Name: fac\_db\_[country]\_production\_main
    1. Folder: fac\_db\_[country]\_production
    1. Click Make a copy.
1. Go back to facilitator\_database\_main and again click on File → Make a copy.
    1. Name: fac\_db\_[country]\_testing\_main
    1. Folder: fac\_db\_[country]\_testing
    1. Click Make a copy.
1. Close the facilitator\_database\_main Google Sheet.
1. In fac\_db\_[country]\_production\_main, make the following changes:
    1. In the github worksheet:
        1. Cell below enabled: 0
        1. Click on the cell below country, click on the pencil, replace "Botswana" with [country], click Done, then change the cell's value to [country].
    1. In the groups worksheet: delete the values in the file\_url column.
    1. In the data worksheet: select all and delete.
    1. In the documentation worksheet: delete all but the URL in the top-left cell.
    1. Use the instructions in the Maintenance section above to make any desired changes to the other worksheets. For example, you may wish to remove most of the groups and most or all of the viewers.
    1. Click on Share and add your Youth Impact Google account as an Editor.
1. In fac\_db\_[country]\_testing\_main, make the following changes:
    1. In the github worksheet:
        1. Cell below enabled: 0
        1. Click on the cell below country, click on the pencil, replace "Botswana" with [country], click Done, then change the cell's value to [country].
        1. Click on the cell below environment, click on the pencil, replace "production" with "testing", click Done, then change the cell's value to testing.
    1. In the groups worksheet: delete the values in the file\_url column.
    1. In the data worksheet: select all and delete.
    1. In the documentation worksheet: delete all but the URL in the top-left cell.
    1. Use the instructions in the Maintenance section above to make any desired changes to the other worksheets. For example, you may wish to remove most of the groups and most or all of the viewers.
    1. Click on Share and add your Youth Impact Google account as an Editor.

## 2. Set up the Apps Scripts

1. In fac\_db\_[country]\_production\_main:
    1. Click on Extensions → Apps Script.
    1. Rename the Apps Script to webhook\_[country]\_production\_main.
    1. On the left side of the page, click Triggers.
    1. Click Add Trigger.
        1. Choose which function to run: at\_change
        1. Select event type: On change
        1. Failure notification settings: Notify me immediately
        1. Click Save.
    1. In the window that pops up, choose the data-traffic@youth-impact.org account, click Advanced, click "Go to webhook (unsafe)", then click Allow.
1. In fac\_db\_[country]\_testing\_main:
    1. Click on Extensions → Apps Script.
    1. Rename the Apps Script to webhook\_[country]\_testing\_main.
    1. On the left side of the page, click Triggers.
    1. Click Add Trigger.
        1. Choose which function to run: at\_change
        1. Select event type: On change
        1. Failure notification settings: Notify me immediately
        1. Click Save.
    1. In the window that pops up, choose the data-traffic@youth-impact.org account, click Advanced, click "Go to webhook (unsafe)", then click Allow.

====================

## 4. Set up the views Google Sheets

1. In the fac\_db\_[country]\_production folder, create a blank spreadsheet for each group in the groups worksheet of fac\_db\_[country]\_production\_main.
    1. Name each file according to its group\_id, but don't worry too much about the name right now, because the file will be renamed once the code runs.
    1. Rename Sheet1 to the value specified for view\_sheet\_name in the params.yaml file in the GitHub repository, e.g., "Cases".
    1. Copy the URL for each view file into the appropriate row of the file\_url column of the groups worksheet.
1. In the fac\_db\_[country]\_testing folder, create a blank spreadsheet for each group in the groups worksheet of fac\_db\_[country]\_testing\_main.
    1. Name each file according to its group\_id, but don't worry too much about the name right now, because the file will be renamed once the code runs.
    1. Rename Sheet1 to the value specified for view\_sheet\_name in the params.yaml file in the GitHub repository, e.g., "Cases".
    1. Copy the URL for each view file into the appropriate row of the file\_url column of the groups worksheet.

## 5. (TODO) Update the GitHub repository

1. Go to https://github.com/youth-impact/facilitator\_database.
1. On the repository’s main page, click on the params folder, then click on the params.yaml file.
1. Click the symbol that looks like a pencil, in order to modify the file.
1. In the Edit file box:
    1. Replace the URL for main\_file\_url with the URL for the mfl\_test\_main file.
    1. Replace the URL for mirror\_file\_url with the URL for the mfl\_test\_mirror file.
    1. At the bottom of the page, click Commit changes.

## 6. Set up cloud publishing in SurveyCTO

1. Sign into https://young1ovedata.surveycto.com.
1. Click on "4. Export", then scroll down and click "Advanced: publishing form and dataset data to the cloud". If necessary, click "Click to enable this feature".
1. Next to the new country's production dataset, click Configure.
    1. Next to GOOGLE SPREADSHEETS, click "+ Add connection".
    1. If a window pops up, choose the data-traffic@youth-impact.org account and click Allow.
    1. Click "Select a Google Spreadsheet" and select the fac\_db\_[country]\_production\_main file.
    1. In the box for the New Google Spreadsheets connection:
        1. Click "Add all" for field mapping.
        1. For "Dataset field to identify unique records (optional)", select id.
        1. Check "Publish existing data?".
        1. Click Save.
1. Next to the new country's testing dataset, click Configure.
    1. Next to GOOGLE SPREADSHEETS, click "+ Add connection".
    1. If a window pops up, choose the data-traffic@youth-impact.org account and click Allow.
    1. Click "Select a Google Spreadsheet" and select the fac\_db\_[country]\_testing\_main file.
    1. In the box for the New Google Spreadsheets connection:
        1. Click "Add all" for field mapping.
        1. For "Dataset field to identify unique records (optional)", select id.
        1. Check "Publish existing data?".
        1. Click Save.

## 7. Enable the systems

1. In the github worksheet of fac\_db\_[country]\_testing\_main, change the value below enabled from 0 to 1.
1. In the github worksheet of fac\_db\_[country]\_production\_main, change the value below enabled from 0 to 1.
1. Verify that the GitHub Actions runs complete successfully.
1. Sign out of data-traffic@youth-impact.org’s Google account.
1. Enjoy the rest of the day.