# Set up development environment

## Set up build environment

### Installing Maven

```bash
sudo apt install maven
```

### Set up development libraries

1. Download Rodin plugin development environment - jar files that builds Rodin itself.
1. Placed inside of `/var/tmp`.
1. `pom.xml` in root folder of project need update project property named `rodinTargetSiteUrl` to contain correct name of Rodin development package. Other solution is to modify build command in `/vscode/tasks.json` by adding `-DrodinTargetSiteUrl=` with absolute location to Rodin development libraries.

### Building plugin

In VS Code can run task named `Task` or can run command from terminal:

```bash
mvn -Dtycho.localArtifacts=ignore\
    -DforceContextQualifier=\"$(git log -1 --format='%h')\"\
    clean package
```

## Set up development enviornment for Eclipse
