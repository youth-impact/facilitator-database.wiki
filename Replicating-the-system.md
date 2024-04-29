_This section is kept for archival purposes, but should no longer be necessary, as the system now includes separate environments for production and testing._

## 0. Do not replicate these important steps

1. Sign out of all Google accounts.
2. Sign into [youthimpactautomation@gmail.com](mailto:youthimpactautomation@gmail.com)’s Gmail account.
3. Go to Settings → Forwarding and POP/IMAP, then enable forwarding to tech@agency.fund and mark Gmail’s copy as read. This will ensure that emails related to the Google Apps Script and to GitHub Actions are seen immediately.

## 1. Set up the main Google Sheet

1. Sign out of all Google accounts.
2. Sign into [youthimpactautomation@gmail.com](mailto:youthimpactautomation@gmail.com)’s Google Drive.
3. Create a new folder called mfl_test.
4. Open the facilitator_database_main Google Sheet.
5. Click on File → Make a copy.
    1. Name: mfl_test_main
    2. Folder: mfl_test
    3. Click Make a copy.
6. Close the facilitator_database_main Google Sheet.
7. In the github sheet of the new file, change the following:
    1. Cell below enabled: 0
    2. Cell below repo_url: https://github.com/youth-impact/mfl_test
8. In the groups sheet of the new file: delete the values in the file_url column.
9. In the data sheet of the new file: select all and delete.
10. Use the instructions in the Maintenance section above to make any desired changes to the other sheets. For example, you may wish to remove most of the groups and most or all of the viewers.
11. Click on Share, enter “googledrive@youth-impact-360318.iam.gserviceaccount.com” in the box for Add people and groups, select Editor, then click Send.
12. Click on Share and add your Youth Impact Google account as an Editor.

## 2. Add triggers for the Google Apps Script

1. In the mfl_test_main file, click on Extensions → Apps Script.
2. On the left side of the page, click Triggers.
3. Click Add Trigger.
    1. Choose which function to run: at_change
    2. Select event type: On change
    3. Click Save.
4. In the window that pops up, choose the [youthimpactautomation@gmail.com](mailto:youthimpactautomation@gmail.com) account, click Advanced, click “Go to webhook (unsafe)”, then click Allow.

## 3. Set up the mirror Google Sheet

1. In the mfl_test Google Drive folder, create a blank spreadsheet and name it mfl_test_mirror.
2. In the mirror file, create the following sheets and leave them empty: groups, show_columns, hide_rows, sorting, viewers, data.
3. Click on Share, enter “googledrive@youth-impact-360318.iam.gserviceaccount.com” in the box for Add people and groups, select Editor, then click Send.

## 4. Set up the Google Sheets for the views

1. In the mfl_test Google Drive folder, create a blank spreadsheet for each group in the groups sheet of the mfl_test_main file.
    1. Name each file according to its group_id.
    2. Rename Sheet1 to the value specified for view_sheet_name in the params.yaml file in the GitHub repository, e.g., “Cases”.
    3. In each view file, click on Share, enter “googledrive@youth-impact-360318.iam.gserviceaccount.com” in the box for Add people and groups, select Editor, then click Send.
2. Copy the URL for each view file into the appropriate row of the file_url column of the groups sheet of the mfl_test_main file.

## 5. Set up the GitHub repository

1. Go to https://github.com/youth-impact/facilitator_database.
2. Click on Fork → Create new fork.
    1. Owner: youth-impact
    2. Repository name: mfl_test
    3. Check “Copy the main branch only”.
    4. Click Create fork.
3. On the repository’s main page, click Settings, then Collaborators and teams, then Add teams.
4. In the Search box, enter wheel, select the youth-impact/wheel team, select the Write role, then click Add.
5. In a separate tab, go to the credentials folder of [youthimpactautomation@gmail.com](mailto:youthimpactautomation@gmail.com)’s Google Drive, and copy the contents of youth-impact-360318-27f76eed7e29.json.
6. On the repository’s Settings page, click Secrets, then Actions, then New repository secret.
    1. Name: GOOGLE_TOKEN
    2. Secret: Paste the text you just copied.
    3. Click Add Secret.
7. In a separate tab, go to https://myaccount.google.com/apppasswords.
    1. Select App: Mail
    2. Select device: Other (custom name)
    3. Select the app and device you want to generate the app password for: mfl_test
    4. Click Generate.
    5. Copy the app password.
8. On the repository’s Actions secrets page, click New repository secret.
    1. Name: MAIL_PASSWORD
    2. Secret: Paste the app password you just copied.
    3. Click Add Secret.
9. On the repository’s Actions secrets page, click New repository secret.
    1. Name: MAIL_USERNAME
    2. Secret: youthimpactautomation
    3. Click Add Secret.
10. On the repository’s main page, click on the params folder, then click on the params.yaml file.
11. Click the symbol that looks like a pencil, in order to modify the file.
12. In the Edit file box:
    1. Replace the URL for main_file_url with the URL for the mfl_test_main file.
    2. Replace the URL for mirror_file_url with the URL for the mfl_test_mirror file.
    3. At the bottom of the page, click Commit changes.
13. On the repository’s main page, click on the facilitator_database.Rproj file.
14. Click the symbol that looks like a pencil, rename the file mfl_test.Rproj, then click Commit changes.
15. On the repository’s main page, click Actions, then click “I understand my workflows, go ahead and enable them”.

## 6. Set up cloud publishing in SurveyCTO

1. Sign into [https://young1ovedata.surveycto.com/](https://young1ovedata.surveycto.com/).
2. Click on “4. Export”, then scroll down and click “Advanced: publishing form and dataset data to the cloud”. If necessary, click “Click to enable this feature”.
3. Next to the appropriate dataset, click Configure.
4. Next to GOOGLE SPREADSHEETS, click “+ Add connection”.
5. If a window pops up, choose the [youthimpactautomation@gmail.com](mailto:youthimpactautomation@gmail.com) account and click Allow.
6. Click “Select a Google Spreadsheet” and select the mfl_test_main file.
7. In the box for the New Google Spreadsheets connection:
    1. Click “Add all” for field mapping.
    2. For “Dataset field to identify unique records (optional)”, select “id”.
    3. Check “Publish existing data?”.
    4. Click Save.

## 7. Enable the replicated system

1. In the github sheet of the mfl_test_main file, change the value below enabled from 0 to 1.
2. Sign out of [youthimpactautomation@gmail.com](mailto:youthimpactautomation@gmail.com)’s Google account.
3. Sit back and relax.