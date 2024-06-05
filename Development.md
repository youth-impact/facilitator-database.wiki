## Overview

Each country has two environments: production and testing. The Google Sheets for the two environments are completely separate. The environment is specified in the github worksheet of the main Google Sheet, and is mentioned in emails to maintainers. 

A change to the main Google Sheet of the production environment will trigger a GitHub Actions run on the repository’s main branch and use the production section of the params.yaml file, whereas a change to the main Google Sheet of the testing environment will trigger a GitHub Actions run on the repository's testing branch and use the testing section of the params.yaml file.

## Setup

1. Clone the GitHub repository to your local machine.
2. Within the repository folder, create a folder called secrets.
3. Sign into data-traffic@youth-impact.org's Google Drive and go to the credentials folder.
4. Download the youth-impact-425012-89d13218c49d.json file to your local machine.
5. Move the json file into the secrets folder and rename it google-token.json.

## Workflow

When fixing bugs or adding features, the suggested workflow is:

1. Make sure your local repo is on the testing branch.
2. Make any changes to the repo and/or corresponding Google Sheets or Google Apps script.
3. Commit and push changes to the GitHub repo's testing branch.
4. Create a pull request on the GitHub repo to merge the testing branch into the main branch.
5. When fully satisfied, merge the pull request.

To run the code locally, first open R or RStudio to the project directory. Next run `source(file.path('code', 'setup.R'))`, which should load all the functions and parameters. When asked to authenticate with Google Drive, select data-traffic@youth-impact.org. Next run `update_views(params)` and see what happens.