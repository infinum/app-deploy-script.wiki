If you have decided to migrate to the v2 flow and leverage the power of CI/CD to generate the final release tag, you'll have to make minor changes in your project workflow.

#### Script update
As a prerequisite, if you already haven't, update the script:
```bash
[sudo] app-deploy --update
```
> If you get an error that some `.app_deploy_tmp` already exists, just run `sudo rm -rf .app_deploy_tmp` and try update again

#### .deploy-options.sh update
Inside the root folder of the project you want to update, open `.deploy-options.sh` file and add this flag to the top of the file (set version to v2):
```bash
# Defines the version of workflow supported by this script. Currently, two versions are available, v1 and v2.
#
# v1 #
# An old workflow where the local script will ask you for the app version. 
# The script will generate the next build number that can be used on the CI/CD.
# Each selected environment will get its tag, e.g., for Staging and UAT, you'll get two tags internal-staging/v1.0.0-1 and internal-uat/v1.0.0-1
#
# v2 #
# New workflow, where the local script is used only as a CI/CD trigger.
# The script will not generate a build number or ask you for the app version.
# Each selected environment is concatenated into one tag. The tag will always start with `ci/` and end with `/{timestamp}.` E.g., ci/internal-staging/internal-uat/{timestamp}
#
# By default, this option is set to new workflow - v2
script_version=v2
```

#### Update CI/CD triggers
The new script will generate a triggering tag in a new format (`ci/..../date-time`). Open your CI/CD project and update triggers to conform to the new tag format. 
A simple example would be checking if the tag starts with `ci/`:
```bash
ci/*
```
or if it contains a specific environment:
```bash
ci/(.+)?internal-staging (+regex check)
```

More complex (and precise) regex would check the exact date-time format from the script, and that tag starts with `ci`:
```bash
^ci/(.+)/([0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}-[0-9]{2}-[0-9]{2})$
```
In this example, workflow will be triggered by any tag starting with `ci/` and ending with timestamp `/yyyy-mm-ddThh-mm` (e.g., `/2025-01-14T13-45`). If you want to define more precise triggers, replace `(.+)` with the exact environment you want to trigger (e.g., `internal-staging` -> `ci/internal-staging/([0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}-[0-9]{2}-[0-9]{2})$`).

#### Add tagging step
At the end of the CI/CD workflow, after the step for uploading the app to the deployment service, add a new script step and add logic for creating the deployment tag. For this, you can use `app-deploy tagging` command. For example:
```bash
# Install app deploy script silently
sudo /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/infinum/app-deploy-script/refs/heads/feature/v2/help-readme/install.sh)" --silent

# Take $BITRISE_BUILD_NUMBER. 
# In that case correct build number will be set to the tag if multiple builds are triggered in parallel.
app-deploy tagging -e "internal-develop" -p "$BITRISE_IPA_PATH" -b "$BITRISE_BUILD_NUMBER" -c "${TAG_MESSAGE}"
```
For more details about the tagging script, please check [Remote CI CD build tagging `app‐deploy tagging`](https://github.com/infinum/app-deploy-script/wiki/Remote-CI-CD-build-tagging-%60app%E2%80%90deploy-tagging%60) and [Helper command `app‐deploy environments`](https://github.com/infinum/app-deploy-script/wiki/Helper-command-%60app%E2%80%90deploy-environments%60) commands.
