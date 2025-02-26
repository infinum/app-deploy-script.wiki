Once the build is deployed, you can run the `tagging` option that will read the version from the installation file (ipa, apk, aab), combined with some input options, and as output, it will generate deployed build tag (e.g., `internal-staging/v1.0.0-45b46c100`). 

#### Mandatory parameters
- `-e` - **e**nvironment
- `-p` or `-v` - **p**ath to installation file or explicitly defined **v**ersion. Mutual excluded options.
- `-b` - CI/CD **b**uild counter

#### Optional parameters
- `-v` - custom **v**ersion number that overrides one from the installation file
- `-c` - can be used to set the tag message representing the **c**hangelog

#### Example
```bash
app-deploy tagging -e "internal-staging" -p path/to/app.ipa -b $CI_COUNTER
```