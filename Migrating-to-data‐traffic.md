Migrating from youthimpactautomation@gmail.com to data-traffic@youth-impact.org, particularly to enable view statistics of the various Google Sheets.

Completed May 27 - June 4, 2024.

1. Workaround to transfer ownership of Google Drive files:
    1. As data-traffic@youth-impact.org, create a shared drive “Youth Impact Automation Migration”.
    1. Add youthimpactautomation@gmail.com as Manager on the shared drive.
    1. As youthimpactautomation@gmail.com, move the facilitator_database, mfl_test_a, and credentials folders into the shared drive.
    1. As data-traffic@youth-impact.org, move the facilitator_database, mfl_test_a, and credentials folders from the shared drive to My Drive.
    1. Verify that permissions of the Google Sheets besides ownership are preserved.
    1. Verify that the URL of github_pat.txt in the credentials folder is preserved.
    1. In the main Google Sheets (production and testing environments):
        1. Add youthimpactautomation@gmail.com as an Editor.
        1. As youthimpactautomation@gmail.com, open the Apps Script and delete the trigger, which may already be disabled.
        1. As data-traffic@youth-impact.org, add a trigger to run the at_change function with event type “on change”, with failures to notify immediately.
        1. Remove access for youthimpactautomation@gmail.com.
        1. Disable and re-enable the system and verify that the trigger runs and that the GitHub Actions run completes successfully.
    1. Sign out of youthimpactautomation@gmail.com.
1. Sign into GitHub as youthimpactautomation.
    1. Add data-traffic@youth-impact.org as an email address.
    1. Make it the primary email address.
    1. Remove youthimpactautomation@gmail.com as an email address.
    1. Change the username to youthimpactdatatraffic.
1. Go to https://myaccount.google.com/u/4/security.
    1. Add a recovery phone.
    1. Add a recovery email.
    1. Click on 2-step Verification.
    1. Add verification method for Phone number(s).
    1. Generate backup codes and add them to the data-traffic@youth-impact.org item in the Agency Fund BitWarden account.
1. Go to https://myaccount.google.com/apppasswords.
    1. Enter the App name as facilitator_database.
    1. Copy the app password.
1. In the GitHub repository, edit the repository secrets:
    1. MAIL_PASSWORD: paste the app password
    1. MAIL_USERNAME: data-traffic@youth-impact.org
1. Go to https://console.cloud.google.com/.
    1. Select the country, agree to terms of service, and click agree and continue.
    1. Create a new GCP project named youth-impact (id youth-impact-425012).
    1. Select the project, and enable the Google Drive API and Google Sheets API.
    1. Create a service account named facilitator-database-user.
    1. Create a JSON key, download the json file, and add it to the credentials folder of data-traffic’s Google Drive.
    1. In data-traffic’s Google Drive, add facilitator-database-user@youth-impact-425012.iam.gserviceaccount.com as an Editor to the facilitator_database and mfl_test_a folders.
    1. Copy the contents of the json file.
    1. In the GitHub repository, edit the repository secret GOOGLE_TOKEN by pasting the contents of the json file.
    1. Disable and re-enable the testing and production environments, and verify that the GitHub Actions runs complete successfully.
    1. In all the Google Sheets for production and testing environments, remove access for googledrive@youth-impact-360318.iam.gserviceaccount.com.
1. Update the git repository:
    1. Check out the testing branch.
    1. Make the following replacements:

        | file | old | new |
        | ---- | --- | --- |
        | code/setup.R | youthimpactautomation@gmail.com | data-traffic@youth-impact.org |
        | .github/workflows/ci.yaml | from: Youth Impact Automation <youthimpactautomation@gmail.com> | from: Youth Impact Data Traffic |
        | .github/workflows/ci.yaml | Youth Impact Automation | Youth Impact Data Traffic |

    1. Run the code locally to confirm it works. If necessary, authenticate in the browser.
    1. Commit and push.
    1. Disable and re-enable the testing environment, and confirm that the GitHub Actions run completes successfully.
    1. Create a pull request and merge it.
    1. Disable and re-enable the production environment, and confirm that the GitHub Actions run completes successfully.
1. In the GitHub repository’s Wiki, make the following replacements:

    | old | new |
    | --- | --- |
    | youthimpactautomation@gmail.com | data-traffic@youth-impact.org |
    | googledrive@youth-impact-360318.iam.gserviceaccount.com | facilitator-database-user@youth-impact-425012.iam.gserviceaccount.com |
    | youth-impact-360318-27f76eed7e29.json | youth-impact-425012-89d13218c49d.json |
    | (on home page) | In each group’s Google Sheet, go to Tools → Activity dashboard → Viewer trend. Unfortunately there’s no way to export the data. |

1. Go to data-traffic’s gmail account and set up email forwarding to jake@agency.fund and eberkhout@youth-impact.org.