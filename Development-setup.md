# Set up development environment

## Preparing development packages

Download Rodin development package from: https://sourceforge.net/projects/rodin-b-sharp/files/Core_Rodin_Platform/

Name for development package starts with `org.rodinp.dev.`.


## Set up build environment

### Installing Maven

Linux:

```bash
sudo apt install maven
```

Mac:

```bash
brew install maven
```

### Set up development libraries

1. Download Rodin plugin development environment - jar files that builds Rodin itself.
1. Place Rodin development package inside of `/var/tmp` as archive file.
1. `pom.xml` in root folder of project need update project property named `rodinTargetSiteUrl` to contain correct name of Rodin development package. Other solution is to modify build command in `/vscode/tasks.json` by adding `-DrodinTargetSiteUrl=` with absolute location to Rodin development libraries.

### Building plugin

In VS Code can run task named `Task` or can run command from terminal:

```bash
mvn -Dtycho.localArtifacts=ignore\
    -DforceContextQualifier=\"$(git log -1 --format='%h')\"\
    clean package
```

### Updating verison of plugin

In github versioning works fine using version number taken from tag number. But locally for changing version number need to update version number in `MANIFEST.MF` and in `pom.xml` file that is located in root folder where version number is placed in `properties/plugin.version.number`.

## Set up development environment for Eclipse

> This documentation is for using Eclipse IDE for RCP and RAP development. At current moment best version to
  work with is 2021-12 (4.22.0). 

> Tested using Rodin development packages for Rodin 3.6 

To add target platform in Eclipse:

1. Windows → Preferences → Plugin-in Development → Target Platform
1. Add
1. Keep selection ”From nothing”
1. Next
1. Add name as example ”Rodin 3.6”
1. In current opened tab (”Location”) click on button ”Add”
1. Select ”Software Site”
1. Add → Archive → Select archive file from system → write name like ”Rodin 3.6” →
1. Add
1. Select category listed and press ”Finish”
1. Press ”Finish”
1. Select freshly created target platform and press ”Apply and close”

## Set up development environment for IntelliJ

> At current moment required plugins for IntelliJ works on version 2021.3.3 but does not work on later IDE. Plugins to work with Eclipse plugins are ”Eclipse PDE Partial” (https://plugins.jetbrains.com/plugin/16761-eclipse-pde-partial) and ”Eclipse Interoper-ability” plugin. 

> Before setting up IntelliJ for development Rodin development library archive file need to be extracted in location where files can reside permanently.

For adding eclipse target in IntelliJ:

1. Open Settings
1. In the left panel under Languages & Frameworks need to select Eclipse Target
1. In right side of settings dialog need to press +
1. Add alias and select folder where are extracted Rodin development libraries
1. Go to tab Content and press a button to reload libraries
1. If there is not selected recently added Rodin/Eclipse SDK than need to select it.