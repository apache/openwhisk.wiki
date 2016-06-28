## Package Structure
```
install.sh
uninstall.sh
actions/YourNewAction.js
feeds/YourNewFeed.js
feeds/TriggerProvider/
tests/src/YourNewPackage.scala
tests/credentials.json           # credentials stored using VCAP_SERVICES Cloud Foundry format, but can be use with none Cloud Foundry services (i.e. Slack, Github, etc..)
tests/credentials.json.enc
tools/travis/build.sh
README.md
LICENSE.md
CONTRIBUTING.md
.gitignore                       #ignore `tests/credentials.json` `tests/vcap_services.json`
.travis.yml
```

## Install 
```
./install.sh $APIHOST $AUTH $WSK_CLI
```

## Uninstall
```
./uninstall.sh $APIHOST $AUTH $WSK_CLI
```

## Test
- Add your any credentials required for the test cases in `tests/credentials.json`
- Install the package
- Run the test cases
  ```
  gradlew tests:test
  ```

## Travis CI
To protect credentials encrypt the contents of `tests/credentials.json` into `tests/credentials.json.enc`.

Then checking into source control `credentials.json.enc`

In `.travis.yml` decrypt content of `credentials.json.enc` into `credentials.json`.

