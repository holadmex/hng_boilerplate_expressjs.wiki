# Welcome to the hng_boilerplate_expressjs wiki!

Hello, in this guide, we will walk you through setting up the production CI/CD workflow for our project. Before heading to production, certain prerequisites need to be completed under local development testing.

## Pre-requisites
Here are the primary prerequisites that need to be carried out during local development testing:

**Clone the Project Repository**

First, we need to clone our project repository in a directory/path accessible by everyone on the server (e.g., /var/www/aihomework/dev).

**Note:** Create the directory explicitly using 'mkdir aihomeworker' if it does not exist.

``sh
sudo git clone <project-url> /var/www/aihomework/dev
``
## Install Dependencies

**Navigate to the project repository and install the necessary dependencies.**
```sh
Copy code
cd /var/www/aihomework/dev
sudo npm install -g yarn pnpm
yarn -v
sudo yarn install
sudo yarn start (dev)
sudo yarn build
sudo yarn prod
```
On successful installation of the above commands, your application should be up and running and exposed to the default port 8080 using the server's IP address. (e.g http://ipaddress:8080).

*Writing the prod.yml CI/CD Workflow after ensuring that the local development CI/CD workflow runs successfully, we will proceed to write the prod.yml CI/CD workflow and also our 'aihomeworkprod.service' file and also 'startappprod.sh' file  under a specified directory named 'server-script' in the cause of running our prod.yml workflow script below*

```sh
name: Build, Test, and Deploy for Prod Branch

on:
  push:
    branch:
      - main

jobs:
  build:
    runs-on: self-hosted
    defaults:
      run:
        working-directory: /var/www/aihomework/prod

    steps:
      - name: Pull from github
        id: pull
        run: |
          git pull origin prod

      - name: install dependencies
        run: yarn install

      - name: buld the dist
        run: yarn build

      - name: setup service file
        run: sudo cp server-script/aihomeworkprod.service /etc/systemd/system

      - name: start the app
        run: |
          sudo systemctl daemon-reload
          sudo systemctl restart aihomeworkprod
```

**Create and configure your prod.yml on push to Dev Branch**

A prod.yml CI/CD workflow should be written on the dev branch and configured to pushed to the dev branch.

After this, an open request has to be created for a deployment merge request to the main branch.

##Additional NB: 
When working with team Collaboration, it's important to follow these guidelines:

Any code merge that takes place should be synchronized by the next teammate who will be pushing a new code change. This ensures that everyone is working with the most recent codebase.
Always perform a git pull to sync with remote upstream code changes before pushing local commit changes.


##Some challenges encountered are:

New commit merges from the backend team, which require recurrent code changes in the package.json file to run our CI/CD for both development and production GitHub Actions workflows.

These are all the required installation and steps carried for the successful deployment of this project, to run a smooth and efficient CI/CD workflow.