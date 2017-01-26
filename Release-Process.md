# QA Release Process

Code freeze is COB on the second Tuesday of each sprint. At this point develop is branched into an isolated release branch.  For example, if we are preparing to release version 1.0.0, create a release branch called 1.0.

NOTE: You must be set up to deploy to AWS for this to work.

All example below assume a release called 1.0 being pushed to an AWS server.

1. Alert QA Team

    Ask the QA team politely if you may update the QA servers.

1. Create a release branch

     ```
     git checkout master     # Make that you are on develop
     git pull origin master  # Get the latest code from GitHub
     git checkout -b 1.0     # Create a new branch based on develop
     ```

1.  Edit index.html

     change the version number to be `v1.0.0-rc.1`

    Note: Each time the QA servers are updated, increment the release candidate number.  e.g.,  `v1.0.0-rc.2`, etc.

1.  Push Changes to GitHub
  
     ```
     git add app/index.html
     git commit -m "Updating version."
     git push origin 1.0
     ```

1.  Build App and Push to AWS

    ```grunt --force``` to build the app.
    run the QA shell script: ```./deploy.qa.sh```

1.  Mark tickets that are ready for QA as "Ready for QA".

   Alert everyone on the team that the QA servers have been updated and the developers are responsible for moving their own tickets.

## Fixing Bugs on QA Release

All bug fixes should be committed to the release branch (e.g. 1.0) and pushed to GitHub. Work with QA team to push these fixes back up to QA.