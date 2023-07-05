# Build

```
mvn package
```

To skip the web build:
```
mvn package -Dskip.web.build=true
```

To only execute only the web tests:
```
./node/yarn/dist/bin/yarn test
```
Note: if node is not globally installed (or is too old), then do:
```
PATH=$(pwd)/node:$PATH ./node/yarn/dist/bin/yarn test
```
To execute just one test file:
```
./node/yarn/dist/bin/yarn test -- src/web/wizard/components/rules/AlertRuleList.test.jsx
```

To check the license headers:
```
mvn license:check
```

# Manage versions
## Update plugin version

The version of a plugin should be changed in different places:
* pom.xml, tag `<version></version>`
* package.json, field version
* CHANGELOG.md, version number of the latest entry

Then commit and push:
```
VERSION=$(mvn help:evaluate -Dexpression=project.version -q -DforceStdout) && echo $VERSION
git commit -m "Bump $VERSION"
git push
```

## Publish a new version

If this is a minor or major version, check that all dependencies are up to date before publication. Check the CHANGELOG.md content.

Then, tag with the version number and push:
```
VERSION=$(mvn help:evaluate -Dexpression=project.version -q -DforceStdout) && echo $VERSION
git tag -s $VERSION -m "Release $VERSION"
git push origin --tags
```
If everything goes well, the release will be automatically built and published on maven central.


# Branch operations

The name of a branch is either:
* M.m.X, for maintenance branches, or
* issueXXX, for issue branches

## Create a branch
```
git switch -c <branch-name>
git push --set-upstream origin <branch-name>
```

## Rebase a branch on master
```
git rebase master
```

## Merge a branch in master
```
git switch master
git merge <branch-name>
git push
```

* to resolve a conflict in favor of the branch we are on
```
git checkout --ours <path-to-conflicted-file>
git add 
```

* to resolve a conflict in favor of the branch that is merged
```
git checkout --theirs <path-to-conflicted-file>
git add 
```

## Delete a branch
```
git push --delete origin <branch-name>
git branch --delete <branch-name>
```

# Manage dependencies

## Update Graylog

* Review the releases descriptions (https://www.graylog.org/releases) and changelogs (https://docs.graylog.org/docs/changelog)
* Review the upgrade steps described in [UPGRADING.md](https://github.com/Graylog2/graylog2-server/blob/master/UPGRADING.md)
* Update tag `<parent><version></version></parent>` in pom.xml with the desired [graylog-plugin-web-parent](https://central.sonatype.com/artifact/org.graylog.plugins/graylog-plugin-web-parent) version
* Update version compatibility table in README.md
* update graylog version in the tests docker-compose (`runtime/docker-compose.yml`), and other services if necessary
* if necessary, update the version define in method getRequiredVersion of the class which implements interface org.graylog2.plugin.PluginMetaData in the plugin
* if necessary update the build docker
* if necessary update the github actions file (`.github/workflows/ci.yml`)

## Update JS dependencies

* Delete yarn.lock file
* Build: mvn package
* Commit the newly created yarn.lock

## Update License

* update tag licenses in pom.xml
* update configuration of plugin license-maven-plugin in pom.xml
* change license file LICENSE
* change license badge in README.md
* update License section in README.md
* update license header in all java, jsx, tsx, js and css files
