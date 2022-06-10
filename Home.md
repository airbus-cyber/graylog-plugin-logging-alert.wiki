Welcome to the graylog-plugin-logging-alert wiki!

# Activities

## Update plugin version

The version of a plugin should be changed in different places:
* pom.xml, tag <version></version>
* package.json, field version
* CHANGELOG.md, version number of the latest entry

Then commit and push:
```
git commit -m "Bump M.m.p"
git push
```

## Publish a new version

Check the CHANGELOG.md content.

Then, tag with the version number and push:
```
VERSION=$(mvn help:evaluate -Dexpression=project.version -q -DforceStdout)
git tag -s $VERSION -m "Release $VERSION"
git push origin --tags
```
If everything goes well, the release will be automatically built and published on maven central.
