The system includes two environments: production and testing. The Google Sheets for the two environments are completely separate. The environment is specified in the github worksheet of the main Google Sheet, and is mentioned in emails to maintainers. 

A change to the main Google Sheet of the production environment will trigger a GitHub Actions run on the repository’s “main” branch and use the “production” section of the params.yaml file, whereas a change to the main Google Sheet of the testing environment will trigger a GitHub Actions run on the repository’s “testing” branch and use the “testing” section of the params.yaml file.

When fixing bugs or adding features, the suggested workflow is:

1. Make sure your local repo is on the testing branch.
2. Make any changes to the repo and/or corresponding Google Sheets or Google Apps script.
3. Commit and push changes to the GitHub repo’s testing branch.
4. Create a pull request on the GitHub repo to merge the testing branch into the main branch.
5. When fully satisfied, merge the pull request.

To run the code locally, first open R or RStudio to the project directory. Next run `source(file.path('code', 'setup.R'))`, which should load all the functions and parameters. When asked to authenticate with Google Drive, select youthimpactautomation@gmail.com. Next run `update_views(params)` and see what happens.